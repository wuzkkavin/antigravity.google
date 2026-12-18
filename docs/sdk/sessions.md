工作階段與內容 - Antigravity SDK
sdk
Antigravity SDK
Antigravity SDK
工作階段與內容 - Antigravity SDK Antigravity SDK Antigravity SDK
Antigravity SDK
# 工作階段與內容

標題為「工作階段與內容」的章節

使用第 2 層在代理的生命週期中管理多輪次狀態 `Conversation` API、磁碟支援的工作階段持續性（`save_dir` 和 `conversation_id`），隔離的應用程式資料目錄（`app_data_dir`）， 自動上下文壓縮（`CompactionConfig`），以及執行預算 （`types.BudgetConfig`).

## 使用 `Conversation` API

標題為「使用 Conversation API」的章節

每個已啟動的 `Agent` 擁有 Layer 2 `Conversation` 可在以下位置存取 `agent.conversation` （在進入之前存取它 `async with Agent(config)` 引發 `RuntimeError`）。大多數應用程式會以以下項目傳送回合 `agent.chat()`，然後 使用 `agent.conversation` 至檢查步驟歷史記錄、每個軌跡的權杖使用量、 壓縮事件或低階步驟串流。

```
from google.antigravity import Agent, LocalAgentConfig, types

async with Agent(LocalAgentConfig()) as agent:
    # Low-level send + step-by-step trajectory streaming
    await agent.conversation.send("List the main modules in this project.")
    async for step in agent.conversation.receive_steps():
        if (
            step.source == types.StepSource.MODEL
            and step.type == types.StepType.TEXT_RESPONSE
            and step.is_complete_response
        ):
            print(step.content)

    print(f"Turns: {agent.conversation.turn_count}")
    print(f"Recorded steps: {len(agent.conversation.history)}")
    print(f"Total tokens: {agent.conversation.total_usage.total_token_count}")
```

### 獨立 `Conversation.create(strategy)`

標題為「獨立的 Conversation.create(strategy)」的章節

當您需要直接控制第 2 層工作階段，而不需要第 1 層 `Agent` 包裝器，開啟 `Conversation` 直接搭配 `Conversation.create(strategy)` 非同步上下文管理器與一個 `ConnectionStrategy` 例如 `LocalConnectionStrategy`:

```
from google.antigravity import GeminiAPIEndpoint, ModelTarget, ModelType, policy
from google.antigravity.connections.local import LocalConnectionStrategy
from google.antigravity.conversation.conversation import Conversation
from google.antigravity.models import DEFAULT_MODEL

strategy = LocalConnectionStrategy(
    workspaces=["."],
    models=[
        ModelTarget(
            name=DEFAULT_MODEL,
            types=[ModelType.TEXT],
            endpoint=GeminiAPIEndpoint(),
        ),
    ],
    policies=policy.confirm_run_command(),
)

async with Conversation.create(strategy) as conversation:
    response = await conversation.chat("Summarize README.md.")
    print(await response.text())
    print(f"Session ID: {conversation.conversation_id}")
```

### `Conversation` 方法與屬性

標題為「對話方法與屬性」的章節

`Conversation(conn, *, max_history_size=10_000, history=None)` 限制其 記憶體內 `history` 緩衝區，位於 **10,000** `Step` 預設為多個項目，會修剪 最舊的項目（並在較新的步驟到達時移動輪次與壓縮索引）。

| 成員 | 簽名／類型 | 描述 |
| --- | --- | --- |
| `Conversation.create` | `async with Conversation.create(strategy) as conv` | 進入以下內容的類別方法非同步上下文管理器： `strategy`，連接，並產生 `Conversation` 以任何還原的歷史紀錄作為種子。 |
| `chat(prompt=None, **kwargs)` | `async -> types.ChatResponse` | 呼叫 `send(prompt, **kwargs)` 並傳回延遲串流 `ChatResponse` （請參閱 [串流與多模態](/docs/sdk/streaming)). |
| `send(prompt, **kwargs)` | `async -> None` | 傳送 `Content` 提示詞。若上一輪仍在進行中，會將剩餘步驟排入歷程（或等待 `wait_for_idle()`）優先。 |
| `receive_steps()` | `AsyncIterator[types.Step]` | 產生 `Step` 物件依抵達順序，將每個附加至 `history`，並於回合閒置時結束（並行呼叫會引發 `RuntimeError`). |
| `receive_chunks()` | `AsyncIterator[StreamChunk | ToolCall]` | 包裝 `receive_steps()` 並產生即時 `types.Thought`, `types.Text`，以及重複資料刪除 `types.ToolCall` 事件。 |
| `get_last_structured_output()` | `-> Any | None` | 傳回最近一次根目錄的已剖析結構化輸出 `FINISH` 步驟，或 `None` （請參閱 [結構化輸出](/docs/sdk/structured-output)). |
| `history` | `list[types.Step]` | 依抵達順序對累積步驟進行淺層複製（最多 `max_history_size`，預設 `10_000`). |
| `clear_history()` | `-> None` | 清除已記錄的步驟、回合索引、壓縮索引與快取的回合輸出，以回收記憶體，且不會關閉工作階段。 |
| `compaction_indices` | `list[int]` | 位置（於） `history` 已完成 `COMPACTION` 步驟，使用 `depth == 0` （當子代理於本地工作階段上處於作用中時，也請檢查 `not step.parent_trajectory_id` 至僅限於根壓縮）。 |
| `turn_count` | `int` | 數量 `send()` 呼叫已記錄於目前的記錄視窗中。 |
| `last_response` | `str` | `content` 最近步驟，包含 `is_complete_response=True`，或 `""`. |
| `last_turn_usage` | `UsageMetadata | None` | 最近一輪的權杖用量差異，或 `None` 若為零或無法使用。 |
| `total_usage` | `UsageMetadata` | 工作階段中所有回合的累計權杖用量。 |
| `trajectory_usages` | `dict[str, UsageMetadata]` | 以以下項目為鍵的累計權杖用量： `trajectory_id` （根對話加上每個子代理軌跡）。 |
| `conversation_id` | `str` | 連線回報的作用中對話識別碼（`""` 在本機工作階段上，以及 `None` 於 `agent.conversation_id`，直到收到回合的第一個即時步驟為止）。 |
| `sandbox_status` | `SandboxStatus | None` | 交握時回報的 OS 指令沙箱可用性（請參閱 [政策與沙箱機制](/docs/sdk/policies)). |
| `connection` | `Connection` | 進階整合的底層第 3 層傳輸。 |
| `is_idle` | `bool` | `True` 當沒有任何輪次正在執行，且工作階段已準備好接收輸入時。 |
| `wait_for_idle()` | `async -> None` | 會封鎖，直到作用中的回合完成且工作階段閒置為止。 |
| `wait_for_wakeup(timeout=300.0)` | `async -> bool` | 委派給 `Connection.wait_for_wakeup(timeout)`。最多封鎖 `timeout` 自訂的秒數 `Connection` 支援背景喚醒的實作（`True` 喚醒時， `False` 逾時時）；傳回 `False` 立即執行，不會阻塞本機連線（`LocalAgentConfig`, `LiteRTAgentConfig`，與 `LocalOpenAIAgentConfig`). |
| `cancel()` | `async -> None` | 取消目前進行中的回合。 |
| `disconnect()` | `async -> None` | 關閉底層連線傳輸並釋放背景資源。 |

### `Step` 結構與列舉

標題為「步驟結構與列舉」的章節

中的每個項目 `conversation.history` （或由以下項目產生 `receive_steps()`）是 `types.Step` 模型，用於擷取跨根代理或 巢狀子代理的單一軌跡事件：

| 欄位 | 類型 | 描述 |
| --- | --- | --- |
| `id` | `str` | 步驟識別碼 (`""` 未設定時）。 |
| `step_index` | `int` | 軌跡內步驟的零基索引。 |
| `trajectory_id` | `str` | 發出該步驟的軌跡識別碼（與以下項目相符： `conversation_id` 或 `"main"` 適用於根代理；每個子代理皆唯一）。 |
| `parent_trajectory_id` | `str` | 子代理步驟的父軌跡識別碼（`""` 適用於根步驟）。 |
| `depth` | `int` | 巢狀深度（預設為 `0`；本地框架步驟不會填入 `depth` 供 [子代理](/docs/sdk/subagents)，因此請檢查 `bool(step.parent_trajectory_id)` 至識別子代理步驟）。 |
| `type` | `types.StepType` | `TEXT_RESPONSE`, `TOOL_CALL`, `SYSTEM_MESSAGE`, `COMPACTION`, `FINISH`, `THINKING`，或 `UNKNOWN`. |
| `source` | `types.StepSource` | `SYSTEM`, `USER`, `MODEL`，或 `UNKNOWN`. |
| `target` | `types.StepTarget` | `USER` (`"TARGET_USER"`), `ENVIRONMENT` (`"TARGET_ENVIRONMENT"`), `UNSPECIFIED` (`"TARGET_UNSPECIFIED"`), or `UNKNOWN`. |
| `status` | `types.StepStatus` | `ACTIVE`, `DONE`, `WAITING_FOR_USER`, `ERROR`, `CANCELED`，或 `UNKNOWN`. |
| `content` / `content_delta` | `str` | 該步驟的完整文字內容或增量文字差異。 |
| `thinking` / `thinking_delta` | `str` | 該步驟的完整推理文字或增量推理差異。 |
| `tool_calls` | `list[types.ToolCall]` | 與該步驟相關的工具叫用。 |
| `error` | `str` | 以下情況的錯誤訊息： `status` 是 `StepStatus.ERROR`. |
| `is_complete_response` | `bool | None` | `True` 當該步驟帶有已定稿的回應訊息時。 |
| `structured_output` | `Any | None` | 在…上擷取的已解析 JSON 承載 `StepType.FINISH` 步驟（當 `response_schema` 已設定。 |
| `workflow_progress` | `beta.WorkflowProgress | None` | 進度中繼資料（適用於） `run_workflow` 步驟（請參閱 [工作流程](/docs/sdk/workflows)). |

## 儲存並繼續工作階段

標題為「持續保存並繼續工作階段」的章節

根據預設，當 `save_dir` 是 `None`，SDK 會建立新的每個工作階段 暫存目錄（`antigravity_*`）位於 OS 暫存目錄中（工作階段結束時不會 自動刪除）。若要在處理程序重新啟動後保留對話 軌跡，請設定 `save_dir` 至持續性目錄 並傳遞相同的 `conversation_id` 重新連線時：

```
from google.antigravity import Agent, LocalAgentConfig, types

save_dir = "./agent_sessions"

# Session 1: Create a persisted conversation and record its ID
async with Agent(LocalAgentConfig(save_dir=save_dir)) as agent:
    response = await agent.chat(
        "We are migrating the billing service from REST to gRPC."
    )
    print(await response.text())
    saved_id = agent.conversation_id
    print(f"Saved conversation ID: {saved_id}")

# Session 2: Resume the saved trajectory in a later process
resume_config = LocalAgentConfig(
    save_dir=save_dir,
    conversation_id=saved_id,
    session_continuation_mode=types.SessionContinuationMode.RESUME,
)

async with Agent(resume_config) as agent:
    response = await agent.chat("Which service and protocol are we migrating?")
    print(await response.text())
```

### 自訂對話 ID

標題為「自訂對話 ID」的章節

您可以擷取執行階段指派的 `agent.conversation_id` 來自 初始工作階段，或提供您自己的確定性 `conversation_id` 於 `LocalAgentConfig`。自訂 ID 會於設定建構時驗證，且 必須：

- 至少為 **32 個字元** 長（`len(conversation_id) >= 32`).
- 僅包含 ASCII 字母、數字與連字號（`^[a-zA-Z0-9-]+$`）。 底線與空格會引發 `ValueError`.

```
config = LocalAgentConfig(
    save_dir="./agent_sessions",
    conversation_id="customer-42-session-2026-11-18-0001",
    session_continuation_mode=types.SessionContinuationMode.CREATE_OR_RESUME,
)
```

### 使用以下項目控制重新連線： `SessionContinuationMode`

標題為「使用 SessionContinuationMode 控制重新連線」的章節

設定 `session_continuation_mode` (`types.SessionContinuationMode | None`，預設 `None`）強制執行嚴格的建立或繼續語意：

| 模式 | 值 | 行為 |
| --- | --- | --- |
| `SessionContinuationMode.RESUME` | `"resume"` | 在…中繼續現有工作階段 `save_dir` 並在沒有相符的工作階段時失敗（包括在 `save_dir` 是 `None`，其會自新的暫存目錄開始，並引發 `RuntimeError`）。需要 `conversation_id` （省略它會引發 `ValueError`). |
| `SessionContinuationMode.CREATE_OR_RESUME` | `"create_or_resume"` | 若…則繼續工作階段 `conversation_id` 已存在於 `save_dir`，或若不存在則建立新的工作階段。 |
| `SessionContinuationMode.CREATE_ONLY` | `"create_only"` | 建立全新的工作階段；若已有相同名稱的工作階段，則會失敗 `conversation_id` 已存在。 |

何時 `session_continuation_mode` 已省略（`None`），提供 `save_dir` 以及 現有的 `conversation_id` 若已儲存的工作階段存在則予以還原，否則加以 建立。

## 使用…隔離應用程式資料 `app_data_dir`

標題為「使用 app_data_dir 隔離應用程式資料」的章節

當 `save_dir` 儲存序列化工作階段軌跡， `app_data_dir` 控制 本機執行階段將每個對話的……寫入何處 `brain/<conversation_id>/` 產出物（例如 `/plan` 文件與報告）、暫存檔，以及產生 或上傳的媒體。

- **預設**: `~/.gemini/antigravity` （當以下情況時自動解析 `app_data_dir` 是 `None`).
- **驗證**: `app_data_dir` 必須是 **絕對路徑** (`os.path.isabs(app_data_dir)`）。相對路徑與未展開的 `~` 字串 （例如 `"~/my-agent-data"`）引發 `ValueError`；使用以下項目展開使用者或相對 路徑 `pathlib.Path(...).expanduser().resolve()` 先。

覆寫 `app_data_dir` 至依租戶、測試執行或沙箱化 工作隔離產出物（設定 `AgentBehavior.INTERACTIVE` 讓代理收到內建的 `brain/<conversation_id>/` 產出物目錄指示）：

```
import pathlib
import tempfile
from google.antigravity import (
    Agent,
    AgentBehavior,
    CapabilitiesConfig,
    LocalAgentConfig,
)

app_data = pathlib.Path(tempfile.mkdtemp(prefix="agent_appdata_")).resolve()

config = LocalAgentConfig(
    app_data_dir=str(app_data),
    capabilities=CapabilitiesConfig(
        agent_behavior=AgentBehavior.INTERACTIVE,
    ),
)

async with Agent(config) as agent:
    response = await agent.chat(
        "Create an artifact named 'audit_summary.md' outlining key checks."
    )
    print(await response.text())

    artifact = app_data / "brain" / str(agent.conversation_id) / "audit_summary.md"
    if artifact.exists():
        print(f"Artifact stored at: {artifact}")
```

## 設定上下文壓縮

標題為「設定上下文壓縮」的章節

長時間多輪次且大量使用工具的工作階段會累積龐大的軌跡。設定 `CompactionConfig(token_threshold: int | None = None)` 於 `compaction_config` 至 自動摘要較舊的對話回合，一旦作用中內容超出 `token_threshold` （必須是 `> 0`），在保持最近回合逐字內容的同時， 維持於您的上下文與延遲目標內。

- 何時 `compaction_config` 是 `None` （或 `token_threshold` 是 `None`）， 執行階段會套用其內建預設閾值。
- 呼叫 `.lightweight()` 在設定執行個體上（例如， `LocalAgentConfig().lightweight()`）傳回設定以下項目的副本 `CompactionConfig(token_threshold=65536)` 除非您提供明確的 `compaction_config`.
- `LiteRTAgentConfig` 自動衍生 `CompactionConfig(token_threshold=40960)` 自其預設的 65,536 個權杖 KV 快取容量（保留 16,384 個輸出權杖與 8,192 個權杖安全 緩衝區），除非您覆寫 `compaction_config`。請參閱 [本機模型](/docs/sdk/local-models).

您可以使用以下方式即時觀察壓縮事件 `@hooks.on_compaction` （接收 `types.Step` 適用於壓縮）以及在一輪次之後透過 `agent.conversation.compaction_indices`。壓縮後的步驟仍保留於 `agent.conversation.history` 即使在它們離開 模型的活動提示詞視窗後，仍可用於稽核與文字記錄：

```
from google.antigravity import (
    Agent,
    CompactionConfig,
    LocalAgentConfig,
    hooks,
    types,
)

@hooks.on_compaction
async def on_compacted(step: types.Step) -> None:
    print(f"Context compacted at trajectory step {step.step_index}")

config = LocalAgentConfig(
    compaction_config=CompactionConfig(token_threshold=50_000),
    hooks=[on_compacted],
)

async with Agent(config) as agent:
    response = await agent.chat(
        "Inspect each package directory and compile an architecture overview."
    )
    print(await response.text())

    # History indices of completed compaction steps (filter out subagent steps if any)
    for idx in agent.conversation.compaction_indices:
        compaction_step = agent.conversation.history[idx]
        if not compaction_step.parent_trajectory_id:
            print(
                f"History[{idx}]: {compaction_step.type.value} ({compaction_step.status.value})"
            )
```

請參閱 [生命週期掛鉤與觸發器](/docs/sdk/lifecycle) 適用於註冊 以類別為基礎的 `OnCompactionHook` 處理常式，以及將壓縮與其他 工作階段掛鉤結合。

## 強制執行預算並處理停止原因

標題為「強制執行執行預算並處理停止原因」的章節

通過 `budget_config=types.BudgetConfig(...)` 於 `LocalAgentConfig` 至限制模型 呼叫、工具執行與權杖支出，涵蓋根對話與任何 產生的子代理合計。所有數值限制預設為 `None` （無限制）且 必須是 `>= 1` 指定時；您可以同時設定任意組合的限制。

| 欄位 | 類型 | 預設 | 衡量內容 |
| --- | --- | --- | --- |
| `max_model_calls` | `int | None` | `None` | 模型呼叫次數上限（推理或產生呼叫），位於 `scope`. |
| `max_tool_calls` | `int | None` | `None` | 內建、自訂與 MCP 工具的工具呼叫次數上限，位於 `scope`. |
| `max_input_tokens` | `int | None` | `None` | 最大值 **淨未快取** 輸入權杖（`prompt_token_count - cached_content_token_count`）於模型呼叫中累積 `scope`. |
| `max_output_tokens` | `int | None` | `None` | 累計輸出權杖上限（`candidates_token_count + thoughts_token_count`）以內 `scope`. |
| `max_total_tokens` | `int | None` | `None` | 累計總淨權杖上限（未快取的淨輸入權杖加上輸出權杖），位於 `scope`. |
| `scope` | `types.BudgetScope` | `BudgetScope.LIFETIME` | 是否將限制套用至從步驟 0 起的累計支出（`LIFETIME`）或僅設定或繼續後的新支出（`FORWARD_LOOKING`). |

五個數值預算上限會在每次呼叫後評估；一旦累計用量達到任一已設定的上限，待處理的工具呼叫會遭到拒絕，且後續模型呼叫會以相應的 `StopReason`.

### 選擇 `BudgetScope` 適用於已恢復的工作階段

標題為「為繼續的工作階段選擇 BudgetScope」的章節

`types.BudgetScope` 控制當您恢復已 保存的對話時，如何評估計數器：

- **`BudgetScope.LIFETIME`** (`"LIFETIME"`，預設值）：計算從對話開始（步驟 0）起的所有呼叫與 權杖，包括從以下項目還原的先前 工作階段 `save_dir`.
- **`BudgetScope.FORWARD_LOOKING`** (`"FORWARD_LOOKING"`）：僅測量 目前工作階段開始或繼續後消耗的增量，讓您可以在現有軌跡之上 授予新的每次執行額度。

```
from google.antigravity import Agent, LocalAgentConfig, types

save_dir = "./agent_sessions"

# Initial session with a tight lifetime budget
initial_config = LocalAgentConfig(
    save_dir=save_dir,
    budget_config=types.BudgetConfig(
        max_model_calls=5,
        max_tool_calls=10,
        max_total_tokens=25_000,
    ),
)

async with Agent(initial_config) as agent:
    res = await agent.chat("Analyze failing unit tests in tests/.")
    print(await res.text())
    print(f"Stop reason: {res.stop_reason.value}")
    conv_id = agent.conversation_id

# Resume later with a fresh forward-looking budget for follow-up work
resumed_config = LocalAgentConfig(
    save_dir=save_dir,
    conversation_id=conv_id,
    session_continuation_mode=types.SessionContinuationMode.RESUME,
    budget_config=types.BudgetConfig(
        max_model_calls=3,
        max_output_tokens=4_000,
        scope=types.BudgetScope.FORWARD_LOOKING,
    ),
)

async with Agent(resumed_config) as agent:
    follow_up = await agent.chat("Propose the smallest fix for the top failure.")
    try:
        text = await follow_up.text()
        if follow_up.stop_reason != types.StopReason.UNSPECIFIED:
            print(f"Budget stop: {follow_up.stop_reason.value}")
        else:
            print(text)
    except types.AntigravityExecutionError as err:
        print(f"Stopped ({follow_up.stop_reason.value}): {err}")
```

### `StopReason` 參考

標題為「StopReason 參考」的章節

預算耗盡（`MAX_*_EXCEEDED`）會乾淨地停止回合，而非引發 例外狀況。排空 `ChatResponse` （例如搭配 `await response.text()` 或 `await response.resolve()`）並檢查 `response.stop_reason`。相較之下， `StopReason.QUOTA_EXHAUSTED` 伴隨終端機後端配額失敗而 擲出 `types.AntigravityExecutionError` 當排空回應時，使用 `response.stop_reason` 仍會填入以供在處理常式中檢查：

| `types.StopReason` 成員 | 值 | 含義 |
| --- | --- | --- |
| `StopReason.UNSPECIFIED` | `"UNSPECIFIED"` | 預設值，表示回合正常完成，未因預算或配額而停止。 |
| `StopReason.MAX_MODEL_CALLS_EXCEEDED` | `"MAX_MODEL_CALLS_EXCEEDED"` | 工作階段已達到或超過 `BudgetConfig.max_model_calls`. |
| `StopReason.MAX_TOOL_CALLS_EXCEEDED` | `"MAX_TOOL_CALLS_EXCEEDED"` | 工作階段已達到或超過 `BudgetConfig.max_tool_calls`. |
| `StopReason.MAX_INPUT_TOKENS_EXCEEDED` | `"MAX_INPUT_TOKENS_EXCEEDED"` | 已達到或超過未快取的淨輸入權杖 `BudgetConfig.max_input_tokens`. |
| `StopReason.MAX_OUTPUT_TOKENS_EXCEEDED` | `"MAX_OUTPUT_TOKENS_EXCEEDED"` | 累計輸出權杖（候選項目加上思考內容）已達到或超過 `BudgetConfig.max_output_tokens`. |
| `StopReason.MAX_TOTAL_TOKENS_EXCEEDED` | `"MAX_TOTAL_TOKENS_EXCEEDED"` | 累計淨權杖（未快取的輸入加上輸出）已達到或超過 `BudgetConfig.max_total_tokens`. |
| `StopReason.QUOTA_EXHAUSTED` | `"QUOTA_EXHAUSTED"` | 後端模型 API 配額已於該回合耗盡（會引發 `AntigravityExecutionError` 耗盡時）。 |

## 範例程式碼

「範例程式碼」章節

探索 GitHub 上 SDK 存放區中的可執行指令碼：

- [`persistence.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/persistence.py)：儲存 `agent.conversation_id` 與 `save_dir` 並在新的……中恢復上下文 `Agent` 執行個體。
- [`app_data_dir_override.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/app_data_dir_override.py)：指示 `brain/` 產出物與工作階段媒體，存入自訂的絕對 `app_data_dir`.
- [`compaction.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/compaction.py)：使用以下項目設定滑動視窗軌跡壓縮 `CompactionConfig`.
- [`budget_limits.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/budget_limits.py)：全部五個 `BudgetConfig` 限制， `StopReason` 處理，以及 `BudgetScope.FORWARD_LOOKING` 在已恢復的工作階段上。

## 後續步驟

「後續步驟」章節

- [生命週期掛鉤與觸發器](/docs/sdk/lifecycle)：掛鉤工作階段開始／結束、 壓縮、回合與背景觸發條件。
- [可觀察性、評估與錯誤](/docs/sdk/observability)：跨軌跡稽核權杖用量、 匯出 OpenTelemetry span，並處理 SDK 例外狀況。
- [串流與多模態](/docs/sdk/streaming)：串流回合區塊並取消 作用中的回合，搭配 `AntigravityCancelledError`.
- [API 參考資料](/docs/sdk/reference)：完整類別、方法與列舉 參考，適用於 `google.antigravity`.

上一個
結構化輸出

下一步
工具與技能

您的下載已開始您如何得知我們？請選一個。這有助於我們接觸更多像您一樣的人。感謝您讓我們知道！
