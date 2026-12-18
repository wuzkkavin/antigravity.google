串流與多模態 - Antigravity SDK
sdk
Antigravity SDK
Antigravity SDK
串流與多模態 - Antigravity SDK Antigravity SDK Antigravity SDK
Antigravity SDK
# 串流與多模態

標題為「串流與多模態」的章節

每次呼叫 `await agent.chat(prompt)` 傳送您的提示詞並立即 傳回一個延遲、緩衝的 `types.ChatResponse` 串流。您可以一次讀取完整的 回覆、即時串流文字增量、推理想法與工具呼叫、傳遞多模態附件（`Image`, `Document`, `Audio`，與 `Video`）， 產生圖片，並乾淨地取消作用中的回合。

## 取用 `ChatResponse` 串流

標題為「取用 ChatResponse 串流」的章節

`ChatResponse` 維護共用的內部區塊緩衝區。…上的每個迭代器 `ChatResponse` 會在該緩衝區上建立獨立的游標，讓您可以 依序取用串流（例如先取用思考內容，再取用文字），或 同時搭配 `asyncio.gather` 不會遺失事件。內部鎖定 會將上游拉取序列化，任何串流錯誤都會被記錄，並重新引發至 到達緩衝區結尾的每個游標。

| 成員 | 傳回型別 | 描述 |
| --- | --- | --- |
| `async for token in response` | `AsyncIterator[str]` | 串流遞增對話文字差異 (`types.Text.text`). |
| `await response.text()` | `str` | 排空回合並傳回串連後的回應文字。 |
| `response.thoughts` | `AsyncIterator[str]` | 串流遞增模型推理差異 (`types.Thought.text`). |
| `response.tool_calls` | `AsyncIterator[types.ToolCall]` | 串流已去除重複的 `ToolCall` 物件（`name`, `args`, `id`, `step_id`, `canonical_path`, `server_name`）隨著工具分派。 |
| `response.chunks` | `AsyncIterator[StreamChunk | ToolCall | ToolResult]` | 依抵達順序串流所有語意事件，包括 `types.Text`, `types.Thought`, `types.ToolCall`，與 `types.ToolResult`. |
| `await response.resolve()` | `list[StreamChunk | ToolCall | ToolResult]` | 排空串流，並以清單形式傳回該回合期間產生的每個區塊。 |
| `await response.structured_output()` | `Any | None` | 排空串流，並在以下情況傳回已剖析的承載： `response_schema` 已設定（請參閱 [結構化輸出](/docs/sdk/structured-output)). |
| `await response.cancel()` | `None` | 於後端中止作用中的回合（若已完成則為安全的無操作）。 |
| `response.usage_metadata` | `UsageMetadata | None` | 所有模型呼叫於回合中的累計權杖用量，於串流完成時快照。 |
| `response.stop_reason` | `types.StopReason` | 本輪的終端機停止原因（`StopReason.UNSPECIFIED` 正常完成時；請參閱 [工作階段與內容](/docs/sdk/sessions)). |

### 串流文字、想法與完整回覆

標題為「串流文字、想法與完整回覆」的章節

直接迭代 `response` 適用於即時文字權杖，請逐一處理 `response.thoughts` 適用於內部推理差異，或等待 `response.text()` 當您只需要最終字串時：

```
from google.antigravity import Agent, LocalAgentConfig

async with Agent(LocalAgentConfig()) as agent:
    response = await agent.chat(
        "Solve this riddle and explain your reasoning: I speak without a mouth "
        "and hear without ears. What am I?"
    )

    print("Thoughts:")
    async for thought in response.thoughts:
        print(thought, end="", flush=True)
    print("\n")

    print("Answer:")
    async for token in response:
        print(token, end="", flush=True)
    print()

    # Or collect the full reply in one call (also works after streaming because
    # all chunks are retained in the response buffer):
    full_text = await response.text()
```

迭代中 `response.thoughts` 至先完成完整回合串流 再立即重播已緩衝的答案權杖，位於 `async for token in response:`。 若要於思考與文字增量到達時即時顯示，請逐一查看 `response.chunks` 或同時使用兩個游標與… `asyncio.gather` （如下所示）。

### 檢查工具呼叫與統一區塊串流

標題為「檢查工具呼叫與統一區塊串流」的章節

使用 `response.tool_calls` 至監看工具分派，或 `response.chunks` 當 您的 UI 需要跨所有事件類型的單一有序串流時。 `types.Text` 和 `types.Thought` 繼承自 `types.StreamChunk` （凍結的 Pydantic 模型，搭配 `step_index: int` 和 `text: str`; `Thought` 還包含 `signature: bytes | None = None`):

```
from google.antigravity import Agent, LocalAgentConfig, types

async with Agent(LocalAgentConfig()) as agent:
    response = await agent.chat("Summarize the top-level README.md file.")

    async for chunk in response.chunks:
        if isinstance(chunk, types.Thought):
            print(f"[thought step={chunk.step_index}] {chunk.text}", end="")
        elif isinstance(chunk, types.Text):
            print(chunk.text, end="", flush=True)
        elif isinstance(chunk, types.ToolCall):
            print(f"\n[tool call] {chunk.name}({chunk.args})")
        elif isinstance(chunk, types.ToolResult):
            print(f"\n[tool result] {chunk.name}: error={chunk.error}")
    print()
```

當您希望緩衝每個區塊以供後處理，而非逐漸 處理增量時，請呼叫 `chunks = await response.resolve()`.

### 同時取用多個游標

標題為「同時取用多個游標」的章節

因為 `.thoughts`, `.tool_calls`，與 `async for token in response` 在相同緩衝區上維持 獨立位置，即可使用… 平行處理 `asyncio.gather` 讓文字權杖與工具呼叫立即算繪，而無須 等待其他消費者先完成：

```
import asyncio
from google.antigravity import Agent, LocalAgentConfig, types

async def consume_thoughts(response: types.ChatResponse) -> str:
    parts = [delta async for delta in response.thoughts]
    return "".join(parts)

async def consume_tools(response: types.ChatResponse) -> list[str]:
    return [str(call.name) async for call in response.tool_calls]

async def consume_text(response: types.ChatResponse) -> str:
    tokens: list[str] = []
    async for token in response:
        print(token, end="", flush=True)
        tokens.append(token)
    return "".join(tokens)

async with Agent(LocalAgentConfig()) as agent:
    response = await agent.chat("Read pyproject.toml and list the dependencies.")
    thoughts, tools_used, answer = await asyncio.gather(
        consume_thoughts(response),
        consume_tools(response),
        consume_text(response),
    )
    print(f"\nCalled tools: {tools_used} ({len(thoughts)} thought chars)")
```

### 讀取輪次權杖用量與停止原因

標題為「讀取回合權杖用量與停止原因」的章節

排空之後 `ChatResponse`，檢查 `response.usage_metadata` 和 `response.stop_reason` 至記錄每個回合的成本，並驗證回合是否 正常完成或觸及執行限制。兩個屬性都會快照至 該 `ChatResponse`，因此同一代理上的後續回合不會覆寫 它們：

```
from google.antigravity import Agent, LocalAgentConfig, types

async with Agent(LocalAgentConfig()) as agent:
    response = await agent.chat("Explain Python async generators in two sentences.")
    text = await response.text()

    if response.stop_reason != types.StopReason.UNSPECIFIED:
        print(f"Turn halted early: {response.stop_reason.value}")

    if usage := response.usage_metadata:
        print(
            f"Prompt: {usage.prompt_token_count} "
            f"(cached: {usage.cached_content_token_count}), "
            f"Candidates: {usage.candidates_token_count}, "
            f"Thoughts: {usage.thoughts_token_count}, "
            f"Total: {usage.total_token_count}"
        )
```

針對累計工作階段用量（`agent.conversation.total_usage`）與預算 強制執行，請參閱 [工作階段與內容](/docs/sdk/sessions) 和 [可觀察性、評估與錯誤](/docs/sdk/observability).

## 傳送多模態提示詞

標題為「傳送多模態提示詞」的章節

`agent.chat(prompt)` 接受 `Content`，其為單一基本項目或 基本項目的序列，結合 `str`, `Image`, `Document`, `Audio`, `Video`， 與 `types.SlashCommand`。四種媒體類別與兩個載入函式皆 直接自以下項目匯出 `google.antigravity` （以及 `google.antigravity.types`).

### 載入媒體附件

標題為「載入媒體附件」的章節

您可以用四種方式建構媒體基本元素：

- **`from_file(path, description=None)`**：展開 `~`，自以下項目讀取位元組 `str` 或 `pathlib.Path`，推斷 MIME 型別，並傳回相符的 `Image`, `Document`, `Audio`，或 `Video` 執行個體。引發 `ValueError` 若 MIME 類型 無法推斷或不受支援。
- **`from_bytes(data, mime_type, description=None)`**：解析原始 `bytes` 以及 MIME 類型字串（已正規化為小寫），轉換為相符的媒體類別。
- **`<Media>.from_file(path, description=None)`**：載入本地檔案（搭配 `~` 展開）並強制執行特定的媒體類別，例如 `Image.from_file(...)` 或 `Document.from_file(...)`，引發 `ValueError` 若檔案的 MIME 類型 屬於不同類別。
- **直接建構子**：執行個體化 `Image(data=..., mime_type=..., description=None)` （或 `Document`, `Audio`, `Video`）作為具有已驗證欄位的凍結 Pydantic 模型 `mime_type`.

```
from google.antigravity import (
    Agent,
    Audio,
    Document,
    Image,
    LocalAgentConfig,
    Video,
    from_bytes,
    from_file,
)

async with Agent(LocalAgentConfig()) as agent:
    # Auto-detect media classes from file extensions (supports ~ expansion)
    spec = from_file("~/specs/architecture.pdf", description="System design PDF")
    diagram = Image.from_file("assets/topology.png", description="Network chart")

    # Build attachments from in-memory bytes
    metrics_csv = from_bytes(
        b"service,p99_ms\napi,42\nworker,118\n",
        mime_type="text/csv",
        description="Latency sample",
    )
    changelog = Document(
        data=b'{"version": "0.1.24", "breaking": false}',
        mime_type="application/json",
    )

    response = await agent.chat([
        "Compare the diagram and latency sample against the specification:",
        spec,
        diagram,
        metrics_csv,
        changelog,
    ])
    print(await response.text())

    # Send audio or video clips for transcription and analysis
    recording = Audio.from_file("recordings/standup.wav")
    walkthrough = Video.from_file("recordings/demo.mp4")
    summary = await agent.chat([
        "Summarize the action items from the standup and demo walkthrough:",
        recording,
        walkthrough,
    ])
    print(await summary.text())
```

### 支援的 MIME 類型

標題為「支援的 MIME 類型」的章節

SDK 會驗證每個附件的 MIME 類型是否符合其 媒體類別支援的集合：

| 媒體類別 | 支援的 MIME 類型 |
| --- | --- |
| `Image` | `image/bmp`, `image/jpeg`, `image/png`, `image/webp` |
| `Document` | `application/pdf`, `application/json`, `text/css`, `text/csv`, `text/html`, `text/javascript`, `text/plain`, `text/rtf`, `text/xml` |
| `Audio` | `audio/aac`, `audio/flac`, `audio/l16`, `audio/m4a`, `audio/mp3`, `audio/mp4`, `audio/mpeg`, `audio/ogg`, `audio/opus`, `audio/vnd.wave`, `audio/wav`, `audio/wave`, `audio/webm`, `audio/x-wav` |
| `Video` | `video/3gpp`, `video/avi`, `video/mp4`, `video/mpeg`, `video/mpg`, `video/quicktime`, `video/webm`, `video/wmv`, `video/x-flv` |

## 從自訂工具傳回多模態媒體

標題為「從自訂工具傳回多模態媒體」的章節

自訂 Python 工具可傳回 `Image`, `Document`, `Audio`，或 `Video` 執行個體，可直接使用或置於……內部 `list`, `tuple`，或 `dict` （包括 巢狀組合）以及文字；巢狀於 Pydantic 內的媒體 `BaseModel` 或 `dataclass` 傳回值不會自動擷取。SDK 會將 傳回的媒體以補充內容的形式，在同一輪內傳遞給模型，因此 模型無須後續使用者提示詞，即可檢查工具產生的螢幕截圖、圖表或音訊：

```
from google.antigravity import Agent, Image, LocalAgentConfig

def capture_chart(report_name: str) -> list[object]:
    """Loads a rendered PNG chart for visual inspection."""
    return [
        f"Loaded rendered chart for {report_name}.",
        Image.from_file(f"reports/{report_name}.png"),
    ]

config = LocalAgentConfig(tools=[capture_chart])

async with Agent(config) as agent:
    response = await agent.chat(
        "Call capture_chart for 'q4_latency' and describe any anomalies."
    )
    print(await response.text())
```

請參閱 [工具與技能](/docs/sdk/tools) 適用於完整的自訂工具型別、非同步 執行，以及 `ToolContext` 狀態模式。

## 使用以下項目產生圖片： `BuiltinTools.GENERATE_IMAGE`

標題為「使用 BuiltinTools.GENERATE_IMAGE 產生圖片」的章節

`BuiltinTools.GENERATE_IMAGE` (`"generate_image"`）包含於 `BuiltinTools.default()`，讓代理合成圖片並將其儲存 至磁碟（於 `app_data_dir` 依預設）。當您限制 `enabled_tools`， 包含 `BuiltinTools.GENERATE_IMAGE` 明確地。

預設情況下， `LocalAgentConfig` 將圖片產生路由至 `gemini-3.1-flash-lite-image` (`DEFAULT_IMAGE_GENERATION_MODEL` 於 `google.antigravity.models`）。若要在保留 預設文字模型的同時自訂圖片模型，請傳入 `ModelTarget` 與 `types=[ModelType.IMAGE]` 以及一個 明確的 `endpoint` （每個項目皆須具備 `models`，因為簡寫 端點不會自動填入 `models` 項目）：

```
from google.antigravity import (
    Agent,
    BuiltinTools,
    CapabilitiesConfig,
    GeminiAPIEndpoint,
    LocalAgentConfig,
    ModelTarget,
    ModelType,
)

config = LocalAgentConfig(
    models=[
        ModelTarget(
            name="gemini-3.1-flash-lite-image",
            types=[ModelType.IMAGE],
            # Or use VertexEndpoint(...) on Gemini Enterprise (see Authentication)
            endpoint=GeminiAPIEndpoint(),
        ),
    ],
    capabilities=CapabilitiesConfig(
        enabled_tools=[BuiltinTools.GENERATE_IMAGE],
    ),
)

async with Agent(config) as agent:
    response = await agent.chat(
        "Generate a 16:9 isometric diagram of an event-driven pipeline named "
        "'event_pipeline' and return the saved file path."
    )
    print(await response.text())
```

如需多模型路由、端點與驗證選項，請參閱 [模型與設定](/docs/sdk/models).

## 取消進行中的回合

標題為「取消進行中的輪次」的章節

呼叫 `await response.cancel()` （或 `await agent.conversation.cancel()`）從 另一個協程中止後端上的作用中回合。若該回合已 完成， `response.cancel()` 是安全的無操作。

當回合以程式方式中止時，的作用中取用者 `response` 引發 `types.AntigravityCancelledError`，其為 Python 內建項目的子類別 `asyncio.CancelledError`。一律攔截 `types.AntigravityCancelledError` **之前** `asyncio.CancelledError` 讓您可以區分 SDK 回合中止 （之後代理工作階段仍可接受新回合）與原生 `task.cancel()` 取消：

```
import asyncio
from google.antigravity import Agent, LocalAgentConfig, types

async def stream_turn(response: types.ChatResponse) -> None:
    async for thought in response.thoughts:
        print(thought, end="", flush=True)
    async for token in response:
        print(token, end="", flush=True)

async with Agent(LocalAgentConfig()) as agent:
    response = await agent.chat(
        "Write an exhaustive guide to distributed consensus protocols."
    )
    render_task = asyncio.create_task(stream_turn(response))

    # Let streaming start, then abort the turn programmatically
    await asyncio.sleep(2.0)
    if not render_task.done():
        await response.cancel()

    try:
        await render_task
    except types.AntigravityCancelledError as err:
        print(f"\nTurn cancelled by client: {err}")
    except asyncio.CancelledError:
        print("\nPython consumer task cancelled via task.cancel()")

    # The session remains usable for subsequent turns
    follow_up = await agent.chat("Give a one-sentence summary of Raft instead.")
    print(await follow_up.text())
```

## 範例程式碼

「範例程式碼」章節

探索 GitHub 上 SDK 存放區中的可執行指令碼：

- [`streaming.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/streaming.py)：即時串流 `response.thoughts` 以及回應文字權杖。
- [`multimodal.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/multimodal.py)：圖片、文件與音訊輸入，以及使用以下項目產生圖片 `BuiltinTools.GENERATE_IMAGE`，以及傳回媒體的自訂工具。
- [`multimodal_pipeline.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/deep_dives/multimodal_pipeline.py)：結合圖片生成與多模態視覺分析的雙代理管線。
- [`cancellation.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/cancellation.py)：程式化 `response.cancel()` 與 `AntigravityCancelledError` 與原生……相較 `task.cancel()`.

## 後續步驟

「後續步驟」章節

- [結構化輸出](/docs/sdk/structured-output)：將代理回應限制為 Pydantic 模型或 JSON Schema。
- [工作階段與內容](/docs/sdk/sessions)：使用 `Conversation` 步驟 串流、工作階段持續性、內容壓縮與執行預算。
- [本機模型](/docs/sdk/local-models)：於本地執行多模態視覺與串流， 搭配 `LiteRTAgentConfig`.
- [模型與設定](/docs/sdk/models)：設定 `ModelTarget`, `ModelType.IMAGE`，以及推理工作量。

上一個
角色與指示

下一步
結構化輸出

您的下載已開始您如何得知我們？請選一個。這有助於我們接觸更多像您一樣的人。感謝您讓我們知道！
