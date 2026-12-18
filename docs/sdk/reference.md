API 參考資料 - Antigravity SDK
sdk
Antigravity SDK
Antigravity SDK
API 參考資料 - Antigravity SDK Antigravity SDK Antigravity SDK
Antigravity SDK
# API 參考資料

標題為「API 參考資料」的章節

公開類別、函式、列舉、例外狀況與環境變數的逐模組參考，位於 `google-antigravity` Python SDK（`v0.1.24`，Python 3.10+、Apache-2.0）。

## 套件總覽與頂層匯出

標題為「套件總覽與頂層匯出」的章節

安裝自 [PyPI](https://pypi.org/project/google-antigravity/) （平台 wheel 適用於 macOS `arm64`/`x86_64`，Linux `manylinux_2_17` 和 `musllinux_1_1` `aarch64`/`x86_64`，以及 Windows `amd64`/`arm64`):

```
pip install google-antigravity
pip install "google-antigravity[otel]"  # Optional OpenTelemetry tracing hooks
```

### 公開模組

標題為「公開模組」的章節

| 模組 | 目錄 | 指南 |
| --- | --- | --- |
| `google.antigravity` | `Agent`，代理設定、模型型別、系統指示、媒體輔助程式， `CapabilitiesConfig`, `BuiltinTools`, `CompactionConfig`, `InlineSkill`, `ToolContext`, `UsageMetadata`, `SandboxStatus`, `ToolExecutionError`, `beta`. | [總覽](/docs/sdk/overview), [快速入門](/docs/sdk/quickstart) |
| `google.antigravity.models` | `DEFAULT_MODEL`, `DEFAULT_IMAGE_GENERATION_MODEL`，端點、選項， `ThinkingLevel`, `ServiceTier`, `ModelTarget`, `ModelType`. | [驗證](/docs/sdk/authentication), [模型與設定](/docs/sdk/models) |
| `google.antigravity.types` | 完整的 Pydantic V2 邊界型別程式庫（全部 73 種設定、回應、步驟、工具、MCP、子代理、預算、互動、停止、多模態與錯誤型別）。 | [結構化輸出](/docs/sdk/structured-output), [工作階段與內容](/docs/sdk/sessions) |
| `google.antigravity.policy` | 政策建構器、預設值、 `Policy`, `AutoPolicy`，與 `Decision` （加上 `enforce`, `flatten_policies`, `Predicate`, `AskUserHandler` 於 `google.antigravity.hooks.policy`). | [政策與沙箱機制](/docs/sdk/policies) |
| `google.antigravity.hooks` | 生命週期掛鉤基礎類別、10 個掛鉤類別與裝飾器， `HookContext`, `policy` （加上 `HookRunner` 於 `google.antigravity.hooks.hook_runner`). | [生命週期掛鉤與觸發器](/docs/sdk/lifecycle) |
| `google.antigravity.triggers` | `trigger`, `Trigger`, `TriggerContext`, `every`, `on_file_change`, `FileChange`, `FileChangeKind` （加上 `TriggerRunner` 於 `google.antigravity.triggers.trigger_runner`). | [生命週期掛鉤與觸發器](/docs/sdk/lifecycle) |
| `google.antigravity.tools` | `ToolContext` (`tools.tool_context`), `ToolRunner` 和 `ToolWithSchema` (`tools.tool_runner`). | [工具與技能](/docs/sdk/tools) |
| `google.antigravity.conversation.conversation` | `Conversation` 有狀態的 Layer 2 工作階段 API。 | [工作階段與內容](/docs/sdk/sessions) |
| `google.antigravity.connections.connection` | `AgentConfig`, `Connection`, `ConnectionStrategy`, `DebugConfig`, `resolve_active_tools`. | [模型與設定](/docs/sdk/models) |
| `google.antigravity.connections.local` | `LocalAgentConfig`, `LiteRTAgentConfig`, `LiteRTBackend`, `LocalOpenAIAgentConfig`, `LocalConnection`, `LocalConnectionStrategy`, `LocalConnectionStep`, `callable_to_tool_proto`，以及結構化內建工具結果模型（`ToolOutput`). | [本機模型](/docs/sdk/local-models), [工具與技能](/docs/sdk/tools) |
| `google.antigravity.beta` | `beta` 裝飾器， `BetaNamespace`, `is_beta`, `workflows`, `WorkflowResult`, `WorkflowProgress`. | [工作流程](/docs/sdk/workflows) |
| `google.antigravity.utils` | `utils.interactive` （終端機 REPL 與核准掛鉤）， `utils.otel` （OpenTelemetry 掛鉤）， `utils.state` (`StateStore`). | [政策與沙箱機制](/docs/sdk/policies), [可觀察性、評估與錯誤](/docs/sdk/observability) |

### 頂層 `google.antigravity.__all__`

標題為「頂層 google.antigravity.__all__」的章節

根套件使用以下方式直接匯出 39 個符號 `from google.antigravity import ...`:

- **進入點與設定**: `Agent`, `AgentConfig`, `LocalAgentConfig`, `LiteRTAgentConfig`, `LiteRTBackend`, `LocalOpenAIAgentConfig`
- **模型、端點與重試**: `ModelTarget`, `ModelType`, `ModelEndpoint`, `GeminiAPIEndpoint`, `VertexEndpoint`, `GeminiModelOptions`, `ThinkingLevel`, `ServiceTier`, `RetryConfig`, `ModelAPIRetryConfig`, `ModelOutputRetryConfig`
- **功能、技能與上下文**: `CapabilitiesConfig`, `BuiltinTools`, `AgentBehavior`, `CompactionConfig`, `ToolOutputTruncationConfig`, `InlineSkill`, `ToolContext`
- **系統指示**: `SystemInstructions`, `TemplatedSystemInstructions`, `SystemInstructionSection`, `CustomSystemInstructions`
- **多模態內容**: `Content`, `Image`, `Document`, `Audio`, `Video`, `from_file`, `from_bytes`
- **遙測、狀態、錯誤與 Beta 版**: `UsageMetadata`, `SandboxStatus`, `ToolExecutionError`, `beta`

子模組 (`types`, `policy`, `hooks`, `triggers`, `beta`, `models`）亦可透過以下方式匯入 `from google.antigravity import types, policy, hooks, triggers, beta, models`.

## `Agent`

「代理」章節

`google.antigravity.Agent(config: AgentConfig)` 是 Layer 1 非同步內容管理器的進入點。它會深層複製宣告式設定（保留物件身分，適用於 `tools`, `hooks`, `triggers`，與 `policies`），驗證安全性政策、啟動連線策略與觸發條件，並接線 `ToolContext`.

| 成員 | 簽名或類型 | 描述 |
| --- | --- | --- |
| `__aenter__` / `__aexit__` | `async with Agent(config) as agent:` | 啟動並妥善拆除工作階段、子處理程序、WebSocket 傳輸與背景觸發器。引發 `ValueError` 若寫入工具或 MCP 伺服器在沒有政策或……的情況下處於作用中 `PreToolCallDecideHook`. |
| `chat` | `async chat(prompt: Content) -> ChatResponse` | 傳送非空白的文字或多模態提示詞，並傳回延遲串流 `ChatResponse` 立即執行。引發 `ValueError` 供 `None`，空／空白字串，或空序列。 |
| `beta.run_workflow` | `async beta.run_workflow(workflow=None, script_path=None, description="", args=None) -> WorkflowResult` | *（Beta 版）* 執行以下任一項： `@beta.workflows.define` 函式（`workflow`）或 `.py` 檔案（`script_path`）搭配選用的 JSON 可序列化 `args: Mapping[str, Any]`。需要 `enable_subagents=True` 和 `BuiltinTools.RUN_WORKFLOW` 使用中。 |
| `is_started` | `bool` | `True` 當代理工作階段處於作用中 `Conversation`. |
| `conversation` | `Conversation` | 作用中的第 2 層 `Conversation`。引發 `RuntimeError` 在進入……之前 `async with Agent(config)`. |
| `conversation_id` | `str | None` | 執行階段指派的工作階段 ID（收到某輪的第一個即時步驟後填入），或 `None` 在一輪對話執行前。 |
| `sandbox_status` | `SandboxStatus | None` | 啟動時回報的 OS 指令沙箱狀態，或 `None` 在啟動前或未回報時。 |

## 代理設定類別

標題為「代理設定類別」的章節

### 通用欄位（`AgentConfig` 以及本機設定）

標題為「通用欄位（AgentConfig 與本機設定）」的章節

`LocalAgentConfig`, `LiteRTAgentConfig`，與 `LocalOpenAIAgentConfig` 接受僅關鍵字參數並共用這些基本選項（請參閱 [模型與設定](/docs/sdk/models)):

| 參數 | 類型 | 本機設定預設值 | 描述 |
| --- | --- | --- | --- |
| `system_instructions` | `str | SystemInstructions | None` | `None` | 純文字 `str` （以範本化區段附加）， `TemplatedSystemInstructions`，或 `CustomSystemInstructions` （完整取代）。 |
| `capabilities` | `CapabilitiesConfig` | `CapabilitiesConfig()` | 內建工具選擇， `agent_behavior`，子代理深度／允許清單， `run_command_config`，輸出截斷與 MCP 位元組限制。（基礎抽象 `AgentConfig` 預設為 `BuiltinTools.read_only()`.) |
| `tools` | `list[Callable[..., Any] | str]` | `[]` | 自訂 Python 可呼叫物件（同步、非同步、 `functools.partial`，可呼叫類別／資料類別，或 `ToolWithSchema`）。根與子代理間名稱相同但可呼叫物件不同的項目會引發 `ValueError`. |
| `policies` | `Sequence[Policy | Sequence[Policy]]` | `policy.confirm_run_command()` | 宣告式工具政策。巢狀清單會自動攤平。 |
| `hooks` | `list[Hook]` | `[]` | 已裝飾的函式或 `Hook` 子類別執行個體，依類型路由。 |
| `triggers` | `list[Trigger]` | `[]` | 為工作階段啟動的長效背景非同步觸發器可呼叫物件。 |
| `mcp_servers` | `list[McpServerConfig]` | `[]` | `McpStdioServer` 和 `McpStreamableHttpServer` 設定。 |
| `subagents` | `list[SubagentConfig]` | `[]` | 可供…使用的靜態子代理定義 `invoke_subagent` 和 `workflows.agent(type_name=...)`. |
| `workspaces` | `list[str]` | `[os.getcwd()]` | 工作區目錄。展開 `~`，正規化 `file://` URI，並根據以下內容解析相對路徑 `os.getcwd()`. |
| `env` | `dict[str, str] | None` | `None` | 本機執行階段子程序的環境變數覆寫與 `run_command` 執行作業。 |
| `conversation_id` | `str | None` | `None` | 要建立或繼續的工作階段 ID。必須 `>= 32` 字元並比對 `^[a-zA-Z0-9-]+$`. |
| `session_continuation_mode` | `SessionContinuationMode | None` | `None` | `RESUME` （需要 `conversation_id`), `CREATE_OR_RESUME`，或 `CREATE_ONLY`. |
| `save_dir` | `str | None` | `None` | 保存工作階段軌跡的目錄（會自動建立暫時 `antigravity_*` 目錄，當 `None`). |
| `app_data_dir` | `str | None` | `None` | 覆寫預設值的絕對路徑 `~/.gemini/antigravity` 產出物、暫存檔與媒體的儲存空間。拒絕相對路徑與未展開的 `~` 路徑。 |
| `response_schema` | `dict[str, Any] | type[BaseModel] | str | None` | `None` | Pydantic `BaseModel` 子類別、JSON Schema `dict`，或 JSON `str` 透過……強制執行結構化輸出 `finish`. |
| `skills_paths` | `list[str]` | `[]` | 包含以下項目的目錄： `SKILL.md` 檔案或技能子資料夾。與……互斥 `inline_skills` 在本機設定上。 |
| `inline_skills` | `list[InlineSkill]` | `[]` | 記憶體內技能定義。與以下項目互斥： `skills_paths` 在本機設定上。 |
| `retry_config` | `RetryConfig | None` | `None` | API 指數退避與模型輸出重試設定。 |
| `budget_config` | `BudgetConfig | None` | `None` | 呼叫與權杖預算上限（`LIFETIME` 或 `FORWARD_LOOKING`). |
| `compaction_config` | `CompactionConfig | None` | `None` | 上下文壓縮權杖上限（`token_threshold`). |
| `debug_config` | `DebugConfig | bool | dict | None` | `None` | 啟用 `"google.antigravity"` 記錄器層級與後端追蹤（`True` 建構 `DebugConfig()`). |

### `LocalAgentConfig` 參數

標題為「LocalAgentConfig 參數」的章節

Cloud Gemini API 與 Gemini Enterprise（舊稱 Vertex AI）設定（`google.antigravity.LocalAgentConfig`）。新增下列關鍵字參數：

| 參數 | 類型 | 預設 | 描述 |
| --- | --- | --- | --- |
| `model` | `str | ModelTarget | None` | `None` | 簡寫文字模型名稱或 `ModelTarget`。退回至 `DEFAULT_MODEL` (`"gemini-4-hydrogen"`). |
| `models` | `list[ModelTarget] | None` | `None` | 明確的模型目標清單。合併優先順序： `models` > `model` ＞ 預設值（`DEFAULT_MODEL` 供 `TEXT`, `DEFAULT_IMAGE_GENERATION_MODEL` 供 `IMAGE`). |
| `api_key` | `str | None` | `None` | Gemini Developer API 的 API 金鑰（預設值）或 Gemini Enterprise Express 模式（當 `vertex=True`). |
| `vertex` | `bool | None` | `None` | 路由至 Gemini Enterprise（`VertexEndpoint`）。自動設定為 `True` 當 `GOOGLE_GENAI_USE_VERTEXAI` 或 `GOOGLE_GENAI_USE_ENTERPRISE` 是 `"true"` 或 `"1"`. |
| `project` | `str | None` | `None` | Gemini Enterprise Standard Mode 的 Google Cloud 專案 ID（ADC）。若未設定，會改用 `GOOGLE_CLOUD_PROJECT`. |
| `location` | `str | None` | `None` | Gemini Enterprise Standard Mode 的 Google Cloud 區域（例如， `"us-central1"`）。退回至 `GOOGLE_CLOUD_LOCATION`. |

### `LiteRTAgentConfig` 和 `LiteRTBackend`

標題為「LiteRTAgentConfig 與 LiteRTBackend」的章節

代管裝置端推論設定（`google.antigravity.LiteRTAgentConfig`；需要 `litert-lm`, `>= 0.19.1` 適用於影像視覺；請參閱 [本機模型](/docs/sdk/local-models)）。自動套用 `.lightweight()` 預設集，搭配衍生的 `CompactionConfig(token_threshold=40960)`.

| 參數 | 類型 | 預設 | 描述 |
| --- | --- | --- | --- |
| `model_path` | `str` | *（必要）* | 以下項目的絕對路徑 `.litertlm` 檢查點（使用 `os.path.expanduser()` 供 `~`). |
| `backend` | `LiteRTBackend | str` | `LiteRTBackend.GPU` | 硬體後端： `LiteRTBackend.CPU` (`"cpu"`), `LiteRTBackend.GPU` (`"gpu"`), or `LiteRTBackend.NPU` (`"npu"`). |
| `enable_speculative_decoding` | `bool` | `False` | 啟用多權杖預測推測解碼。 |
| `cache_dir` | `str | None` | `None` | 引擎編譯快取的可寫入目錄。 |
| `audio_backend` | `LiteRTBackend | str | None` | `None` | 音訊處理的硬體後端覆寫。 |
| `vision_backend` | `LiteRTBackend | str | None` | `None` | 圖片／視覺處理的硬體後端覆寫（自動從以下項目偵測： `litert_lm.ModelInfo` 當 `None`). |
| `port` | `int` | `0` | 本機回送伺服器連接埠（`0` 會選取一個暫時連接埠）。 |
| `download_if_missing` | `bool` | `False` | 自動權重下載的保留旗標（目前在…中未強制執行 `v0.1.24`; `model_path` 必須存在於磁碟上，否則啟動會引發 `AntigravityValidationError`). |

### `LocalOpenAIAgentConfig` 參數

標題為「LocalOpenAIAgentConfig 參數」的章節

外部 OpenAI 相容伺服器的設定，例如 Ollama、LM Studio 或 vLLM（`google.antigravity.LocalOpenAIAgentConfig`；呼叫 `.lightweight()` 明確針對小型上下文模型）：

| 參數 | 類型 | 預設 | 描述 |
| --- | --- | --- | --- |
| `model` | `str | ModelTarget | None` | `None` | 外部端點提供的模型識別碼（例如， `"gemma-4-26B-A4B-it"`). |
| `base_url` | `str | None` | `None` | 非空白的基準 URL（例如， `"http://localhost:11434/v1"`）。引發 `AntigravityValidationError` 在啟動時，如果為空且未在……上設定 `model.endpoint.base_url`. |

### `AgentConfig` 預設集方法與 `DebugConfig`

標題為「AgentConfig 預設值方法與 DebugConfig」的章節

| 符號 | 簽名／欄位 | 描述 |
| --- | --- | --- |
| `config.lightweight()` | `lightweight() -> Self` | 傳回具備…的副本 `enabled_tools=BuiltinTools.minimal()`, `agent_behavior=AgentBehavior.MINIMAL`, `enable_subagents=False`，與 `compaction_config=CompactionConfig(token_threshold=65536)` (`40960` 於 `LiteRTAgentConfig`），保留呼叫端覆寫。 |
| `config.eval(...)` | `eval(thinking_level: ThinkingLevel | None = ThinkingLevel.HIGH) -> Self` | 傳回具備…的基準預設值副本 `disabled_tools=[BuiltinTools.GENERATE_IMAGE]`, `enable_subagents=False`, `RunCommandConfig(enable_daemons=True)`, `policies=[policy.allow_all()]`, `retry_config=RetryConfig.benchmark()`，與 `thinking_level` 在文字 Gemini/Vertex 模型上，保留明確的呼叫者欄位（包括 `LiteRTAgentConfig`自動套用的輕量預設值）。傳遞 `thinking_level=None` 在本機或預先設定的目標上。 |
| `config.create_strategy(...)` | `create_strategy(*, tool_runner, hook_runner) -> ConnectionStrategy` | 具現化 Layer 3 `ConnectionStrategy` 適用於設定。 |
| `DebugConfig` | `enable_server_side_tracing: bool = True`, `logging_level: int | str | None = logging.DEBUG`, `apply_logging() -> None` | 匯入自 `google.antigravity.connections.connection`。設定 `google.antigravity` Python 記錄器層級（附加標準 logging 處理常式以顯示輸出； `enable_server_side_tracing` 對本地代理設定沒有影響）。 |

## 模型、端點與重試

標題為「模型、端點與重試」的章節

定義於 `google.antigravity.models` 並從……重新匯出 `google.antigravity` 和 `google.antigravity.types` （常數 `DEFAULT_MODEL` 和 `DEFAULT_IMAGE_GENERATION_MODEL` 位於 `google.antigravity.models`）。請參閱 [驗證](/docs/sdk/authentication) 和 [模型與設定](/docs/sdk/models).

| 符號 | 定義／欄位 | 描述 |
| --- | --- | --- |
| `DEFAULT_MODEL` | `"gemini-4-hydrogen"` | 以下項目的預設文字產生模型： `LocalAgentConfig`. |
| `DEFAULT_IMAGE_GENERATION_MODEL` | `"gemini-3.1-flash-lite-image"` | 以下項目的預設圖片產生模型： `LocalAgentConfig`. |
| `ModelTarget` | `name: str | None = None`, `types: list[ModelType] = [ModelType.TEXT]`, `endpoint: ModelEndpoint | None = None` | 將模型名稱與模態與驗證端點建立關聯。 |
| `ModelType` | `TEXT = "text"`, `IMAGE = "image"` | 模型用途判別列舉。 |
| `ModelEndpoint` | `base_url: str | None = None`, `http_headers: dict[str, str] | None = None`, `validate_endpoint() -> None` | 模型端點的抽象基礎類別。 |
| `GeminiAPIEndpoint` | `api_key: str | None = None`, `options: GeminiModelOptions | None = None`, `base_url=None`, `http_headers=None` | Gemini Developer API 端點（需要 `api_key` 或 `GEMINI_API_KEY` 除非 `base_url` 已設定）。 |
| `VertexEndpoint` | `project: str | None = None`, `location: str | None = None`, `api_key: str | None = None`, `options: GeminiModelOptions | None = None`, `base_url=None`, `http_headers=None` | Gemini Enterprise（Vertex AI）端點。支援 Express Mode（`api_key`），標準模式（`project` + `location` 使用 ADC），或自訂 `base_url` 代理伺服器（`api_key` 和 `project`/`location` 在……時互斥 `base_url` 未設定）。 |
| `GeminiModelOptions` | `thinking_level: ThinkingLevel | None = None`, `service_tier: ServiceTier | None = None`, `max_output_tokens: int | None = None` | Gemini 產生選項（`max_output_tokens` 於 `(0, 2^31 - 1]`；使用模型已註冊的輸出上限，或退回至 `65535`). |
| `ThinkingLevel` | `MINIMAL = "minimal"`, `LOW = "low"`, `MEDIUM = "medium"`, `HIGH = "high"`, `EXTRA_HIGH = "xhigh"` | 適用於具思考能力的 Gemini 模型的推理深度列舉。 |
| `ServiceTier` | `STANDARD = "standard"`, `PRIORITY = "priority"`, `FLEX = "flex"` | 推論運算層級列舉。 |
| `RetryConfig` | `api_retry: ModelAPIRetryConfig | None = None`, `model_output_retry: ModelOutputRetryConfig | None = None`, `RetryConfig.benchmark() -> RetryConfig` | 合併的重試設定。 `benchmark()` 設定 `max_retries=4294967295` 和 `initial_sleep_duration_ms=1000`。執行階段預設值：8 次 API 重試（`4000` 毫秒初始休眠， `2.0` 乘數， `0.4` 抖動）與 4 次輸出重試。 |
| `ModelAPIRetryConfig` | `max_retries: int | None = None`, `initial_sleep_duration_ms: int | None = None`, `exponential_multiplier: float | None = None`, `jitter_range: float | None = None` | 暫時性 API 錯誤的指數退避設定（非負數）。 |
| `ModelOutputRetryConfig` | `max_retries: int | None = None` | 重試上限（`>= 0`）適用於格式錯誤的工具呼叫或 `response_schema` 驗證失敗。 |

## 回應、串流與對話

標題為「回應、串流與對話」的章節

請參閱 [串流與多模態](/docs/sdk/streaming), [結構化輸出](/docs/sdk/structured-output)，與 [工作階段與內容](/docs/sdk/sessions).

### `ChatResponse` 以及串流區塊（`google.antigravity.types`)

標題為「ChatResponse 與串流區塊（google.antigravity.types）」的章節

上的每個串流迭代器 `ChatResponse` 傳回共用緩衝區上的獨立游標（可依序或與…並行使用，安全無虞） `asyncio.gather`):

| 成員 | 簽名或類型 | 描述 |
| --- | --- | --- |
| `__aiter__` | `async for token in response: ...` (`AsyncIterator[str]`) | 串流對話 `Text.text` 差異。 |
| `thoughts` | `AsyncIterator[str]` | 串流內部模型推理 `Thought.text` 差異。 |
| `tool_calls` | `AsyncIterator[ToolCall]` | 串流已去除重複的 `ToolCall` 即時分派。 |
| `chunks` | `AsyncIterator[StreamChunk | ToolCall | ToolResult]` | 未篩選的項目串流（`Agent.chat()` 和 `Conversation.chat()` 發出 `Text`, `Thought`，與 `ToolCall` 項目；檢查 `ToolResult` 使用 `@hooks.post_tool_call`). |
| `text()` | `async text() -> str` | 排空串流並傳回串連後的回應文字。 |
| `resolve()` | `async resolve() -> list[StreamChunk | ToolCall | ToolResult]` | 排空串流並傳回所有已緩衝的項目。 |
| `structured_output()` | `async structured_output() -> Any | None` | 排空串流（重新引發任何串流錯誤）並傳回已剖析的根回合 `response_schema` 承載，或 `None`. |
| `cancel()` | `async cancel() -> None` | 於後端中止作用中的回合（若已完成則為無操作），引發 `AntigravityCancelledError` 至消費者。 |
| `usage_metadata` | `UsageMetadata | None` | 每輪累計的權杖用量（完成時快照）。 |
| `stop_reason` | `StopReason` | 每輪的停止原因（完成時快照）。 |

區塊與遙測模型：

- `StreamChunk(step_index: int)` （凍結的基礎）， `Text(step_index: int, text: str)`, `Thought(step_index: int, text: str, signature: bytes | None = None)`.
- `ToolCall(name: BuiltinTools | str, args: dict[str, Any] = {}, id: str | None = None, step_id: str | None = None, canonical_path: str | None = None, server_name: str | None = None)`.
- `ToolResult(name: BuiltinTools | str, id: str | None = None, step_id: str | None = None, result: Any = None, error: str | None = None, exception: Exception | None = None, server_name: str | None = None)`.
- `UsageMetadata(prompt_token_count=None, cached_content_token_count=None, candidates_token_count=None, thoughts_token_count=None, total_token_count=None, service_tier=None)`：支援 `+`, `-`，純量 `*`，與 `sum()`.
- `SandboxStatus(available: bool, unavailable_reason: str | None = None)`.

### `Conversation` (`google.antigravity.conversation.conversation`)

標題為「對話（google.antigravity.conversation.conversation）」的章節

可透過以下項目存取 `agent.conversation` 或獨立搭配 `async with Conversation.create(strategy) as conversation:` （建構子 `Conversation(conn, *, max_history_size=10_000, history=None)`):

| 成員 | 簽名或類型 | 描述 |
| --- | --- | --- |
| `create` | `async with Conversation.create(strategy) as conv:` | 進入以下內容的上下文管理器： `ConnectionStrategy` 並產生一個 `Conversation` 以任何還原的歷史紀錄作為種子。 |
| `chat` | `async chat(prompt: Content | None = None, **kwargs) -> ChatResponse` | 傳送 `prompt` （先排空任何未消耗的先前回合）並傳回 `ChatResponse`. |
| `send` | `async send(prompt: Content | None, **kwargs) -> None` | 低階非阻塞提示詞傳送。 |
| `receive_steps` | `receive_steps() -> AsyncIterator[Step]` | 產生並記錄 `Step` 更新，直到回合變為閒置。 |
| `receive_chunks` | `receive_chunks() -> AsyncIterator[StreamChunk | ToolCall]` | 產生語意 `Thought`, `Text`，以及重複資料刪除 `ToolCall` 區塊，適用於進行中的輪次。 |
| `get_last_structured_output` | `get_last_structured_output() -> Any | None` | 傳回最近一次根目錄的已剖析結構化輸出 `FINISH` 步驟，或 `None`. |
| `clear_history` | `clear_history() -> None` | 清除記憶體中的步驟記錄、回合索引與壓縮索引，且不會關閉工作階段。 |
| `history` | `list[Step]` | 所有回合中已記錄步驟的副本（最多 `max_history_size`; `0` 停用修剪）。 |
| `last_response` | `str` | 最新步驟的內容，搭配 `is_complete_response=True`，或 `""`. |
| `turn_count` | `int` | 數量 `send()` 呼叫已記錄於記錄中。 |
| `compaction_indices` | `list[int]` | 以下項目中的索引： `history` 已完成（`StepStatus.DONE`) `StepType.COMPACTION` 步驟，使用 `depth == 0` （於本地設定上，也請檢查 `not step.parent_trajectory_id` 至排除子代理壓縮）。 |
| `total_usage` / `last_turn_usage` / `trajectory_usages` | `UsageMetadata` / `UsageMetadata | None` / `dict[str, UsageMetadata]` | 累計工作階段用量、上一回合差異，以及每個軌跡的累計用量對應表。 |
| `conversation_id` / `sandbox_status` / `is_idle` / `connection` | `str` / `SandboxStatus | None` / `bool` / `Connection` | 工作階段 ID、OS 沙箱狀態、閒置狀態與底層 Layer 3 `Connection`. |
| `cancel` / `wait_for_idle` / `wait_for_wakeup` / `disconnect` | `async cancel()`, `async wait_for_idle()`, `async wait_for_wakeup(timeout=300.0) -> bool`, `async disconnect()` | 回合取消、閒置／喚醒同步與傳輸關閉。 |

### `Step` 以及步驟列舉（`google.antigravity.types`)

標題為「步驟與步驟列舉 (google.antigravity.types)」的章節

- `Step` 欄位： `id: str = ""`, `step_index: int = 0`, `trajectory_id: str = ""`, `parent_trajectory_id: str = ""` （子代理步驟為非空）， `depth: int = 0` （維持 `0` 適用於本地代理設定上的子代理步驟；請使用……篩選子代理步驟 `parent_trajectory_id`), `type: StepType = UNKNOWN`, `source: StepSource = UNKNOWN`, `target: StepTarget = UNKNOWN`, `status: StepStatus = UNKNOWN`, `content: str = ""`, `content_delta: str = ""`, `thinking: str = ""`, `thinking_delta: str = ""`, `tool_calls: list[ToolCall] = []`, `error: str = ""`, `is_complete_response: bool | None = None`, `structured_output: Any | None = None`, `workflow_progress: WorkflowProgress | None = None`, `usage_metadata: UsageMetadata | None = None` *（已棄用）*. (`LocalConnectionStep` 於 `connections.local` 擴充 `Step` 與 `http_code: int = 0`.)
- `StepType`: `TEXT_RESPONSE`, `TOOL_CALL`, `SYSTEM_MESSAGE`, `COMPACTION`, `FINISH`, `THINKING`, `UNKNOWN`.
- `StepSource`: `SYSTEM`, `USER`, `MODEL`, `UNKNOWN`.
- `StepTarget`: `USER` (`"TARGET_USER"`), `ENVIRONMENT` (`"TARGET_ENVIRONMENT"`), `UNSPECIFIED` (`"TARGET_UNSPECIFIED"`), `UNKNOWN` (`"UNKNOWN"`).
- `StepStatus`: `ACTIVE`, `DONE`, `WAITING_FOR_USER`, `ERROR`, `CANCELED`, `UNKNOWN`.

## 邊界型別（`google.antigravity.types`)

標題為「邊界型別（google.antigravity.types）」的章節

### 功能與 `BuiltinTools`

標題為「功能與 BuiltinTools」的章節

- `CapabilitiesConfig`: `enable_subagents: bool = True`, `agent_behavior: AgentBehavior = AgentBehavior.AUTONOMOUS`, `enabled_tools: list[BuiltinTools] | None = None`, `disabled_tools: list[BuiltinTools] | None = None` （互斥）， `finish_tool_schema_json: str | None = None`, `max_subagent_depth: int | None = None` (`>= 1`，預設 `1`), `allowed_subagents: list[str] | None = None`, `run_command_config: RunCommandConfig | None = None`, `tool_output_truncation_config: ToolOutputTruncationConfig | int | None = None`, `mcp_max_output_bytes: int | None = None` (`(0, 2^31 - 1]`，執行階段預設值 `10240`), `compaction_threshold: int | None = None` *（已棄用；請使用 `CompactionConfig`)*.
- `RunCommandConfig(enable_daemons: bool = False, timeout_seconds: float | None = None, enable_sandbox: bool = False)` （預設逾時 `600`s).
- `ToolOutputTruncationConfig(max_tokens: int)` (`0 <= max_tokens <= 2^31 - 1`；保留前綴、截斷尾端； `0` 停用）。
- `BuiltinTools` (`str, Enum`):  預設啟用（`BuiltinTools.default()`，11 位成員）： `VIEW_FILE` (`"view_file"`), `CREATE_FILE` (`"create_file"`), `EDIT_FILE` (`"edit_file"`), `RUN_COMMAND` (`"run_command"`), `INVOKE_SUBAGENT` (`"invoke_subagent"`; `START_SUBAGENT` / `"start_subagent"` 是已淘汰的別名）， `RUN_WORKFLOW` (`"run_workflow"`), `GENERATE_IMAGE` (`"generate_image"`), `SEARCH_WEB` (`"search_web"`), `READ_URL_CONTENT` (`"read_url_content"`), `SCHEDULE` (`"schedule"`), `FINISH` (`"finish"`）。執行階段亦會自動啟用 `manage_task` 每當 `RUN_COMMAND` 或 `SCHEDULE` 處於作用中。 僅限選擇加入（包含於 `enabled_tools`): `ASK_QUESTION` (`"ask_question"`），以及舊版 `BuiltinTools.deprecated()` 成員 `LIST_DIR` (`"list_directory"`), `SEARCH_DIR` (`"search_directory"`), `FIND_FILE` (`"find_file"`). 類別方法設定： `default()`, `read_only()` (`VIEW_FILE`, `READ_URL_CONTENT`, `SCHEDULE`, `FINISH`), `nondestructive()` （除以下項目外所有未棄用者 `RUN_COMMAND`), `minimal()` (`RUN_COMMAND`, `VIEW_FILE`, `CREATE_FILE`, `EDIT_FILE`), `file_tools()` (`VIEW_FILE`, `CREATE_FILE`, `EDIT_FILE`), `deprecated()`, `all_tools()`, `none()`.

### 指示、行為與斜線指令

標題為「指示、行為與斜線指令」的章節

- `TemplatedSystemInstructions(identity: str | None = None, sections: list[SystemInstructionSection] = [])` 和 `SystemInstructionSection(content: str, title: str = "user_system_instructions")` （請參閱 [角色與指示](/docs/sdk/personas)).
- `CustomSystemInstructions(text: str, title: str | None = None)`：取代所有預設系統指示；選用 `title` 算繪 `<title>` 而非 `<System>`.
- `SystemInstructions = CustomSystemInstructions | TemplatedSystemInstructions`.
- `AgentBehavior`: `AUTONOMOUS = "autonomous"`, `INTERACTIVE = "interactive"`, `MINIMAL = "minimal"`.
- `SlashCommand(name: BuiltinSlashCommandName)` （凍結）與 `BuiltinSlashCommandName`: `PLAN = "plan"`.

### 多模態內容

標題為「多模態內容」的章節

- `ContentPrimitive = str | Image | Document | Audio | Video | SlashCommand` 和 `Content = ContentPrimitive | Sequence[ContentPrimitive]`.
- `Image`, `Document`, `Audio`, `Video`：搭配凍結模型的 `data: bytes`, `mime_type: str` （精簡、不區分大小寫的驗證）， `description: str | None = None`，以及 classmethod `from_file(path: str | Path, description: str | None = None)`.  `Image`: `image/bmp`, `image/jpeg`, `image/png`, `image/webp`. `Document`: `application/pdf`, `application/json`, `text/css`, `text/csv`, `text/html`, `text/javascript`, `text/plain`, `text/rtf`, `text/xml`. `Audio`: `audio/wav`, `audio/x-wav`, `audio/wave`, `audio/vnd.wave`, `audio/mp3`, `audio/mp4`, `audio/webm`, `audio/aac`, `audio/ogg`, `audio/flac`, `audio/opus`, `audio/mpeg`, `audio/m4a`, `audio/l16`. `Video`: `video/3gpp`, `video/avi`, `video/mp4`, `video/mpeg`, `video/mpg`, `video/quicktime`, `video/webm`, `video/wmv`, `video/x-flv`.
- `from_file(path: str | Path, description: str | None = None) -> Image | Document | Audio | Video` （展開 `~` 並推斷 MIME 類型），以及 `from_bytes(data: bytes, mime_type: str, description: str | None = None) -> Image | Document | Audio | Video`.

### 技能、MCP 伺服器與子代理

標題為「技能、MCP 伺服器與子代理」的章節

- `InlineSkill(name: str, description: str, content: str, allowed_tools: list[str] = [], dependent_tools: list[str] = [], dependent_skills: list[str] = [], metadata: dict[str, str] = {})` （請參閱 [工具與技能](/docs/sdk/tools)).
- `BaseMcpServerConfig`: `name: str` （模式 `^[a-zA-Z0-9_-]+$`), `timeout_seconds: int | None = None` （適用於兩者 `McpStdioServer` 和 `McpStreamableHttpServer`；預設為 `300`，用於連線／探索與 `180`每次工具呼叫的秒數）, `enabled_tools: list[str] | None = None`, `disabled_tools: list[str] | None = None` （互斥）， `force_all_tools_eager: bool = False` （請參閱 [MCP](/docs/sdk/mcp)).  `McpStdioServer(name, command: str, args: list[str] = [], env: dict[str, str] | None = None, type: Literal["stdio"] = "stdio", ...)` `McpStreamableHttpServer(name, url: str, headers: dict[str, str] | None = None, timeout: float = 30.0, sse_read_timeout: float = 300.0, terminate_on_close: bool = True, type: Literal["http"] = "http", ...)` （本地代理設定遵循 `timeout_seconds` 並忽略 `timeout`, `sse_read_timeout`，與 `terminate_on_close`) `McpServerConfig = McpStdioServer | McpStreamableHttpServer`
- `SubagentConfig(name: str, description: str, system_instructions: str | SystemInstructions | None = None, capabilities: SubagentCapabilities | None = None, tools: list[Callable[..., Any] | str] | None = [], model: str | None = None, skills_config: SubagentSkillsConfig | SubagentInheritSkillsConfig | SubagentNoneSkillsConfig | SubagentOverrideSkillsConfig | None = None)` （請參閱 [子代理](/docs/sdk/subagents)）。當 `capabilities` 是 `None`，預設為唯讀工具。 `model` 覆寫父代理端點上的模型名稱。
- `SubagentCapabilities(agent_behavior: AgentBehavior = AUTONOMOUS, allowed_subagents: list[str] | None = None, enabled_tools: list[BuiltinTools] | None = None, disabled_tools: list[BuiltinTools] | None = None, run_command_config: RunCommandConfig | None = None)` （於本地設定上， `run_command_config` 依子代理覆寫 `timeout_seconds` 同時 `enable_sandbox` 和 `enable_daemons` 繼承自根設定）。
- 子代理技能： `SubagentSkillsConfig(inherit_config=None, none_config=None, override_config=None)` （最多設定一組）， `SubagentInheritSkillsConfig(skill_names: list[str] = [], extra_skills_paths: list[str] = [])`, `SubagentNoneSkillsConfig()`, `SubagentOverrideSkillsConfig(skills_paths: list[str] = [], inline_skills: list[InlineSkill] = [])` （至少一個非空；於 `LocalAgentConfig`, `LiteRTAgentConfig`，與 `LocalOpenAIAgentConfig`，僅 `skills_paths` 受支援且非空 `inline_skills` 引發 `ValueError`).

### 工作階段、壓縮、預算、掛鉤承載與錯誤

標題為「工作階段、壓縮、預算、掛鉤承載與錯誤」的章節

- `SessionContinuationMode`: `RESUME = "resume"`, `CREATE_OR_RESUME = "create_or_resume"`, `CREATE_ONLY = "create_only"`.
- `CompactionConfig(token_threshold: int | None = None)` (`> 0`).
- `BudgetConfig(max_model_calls: int | None = None, max_tool_calls: int | None = None, max_input_tokens: int | None = None, max_output_tokens: int | None = None, max_total_tokens: int | None = None, scope: BudgetScope = BudgetScope.LIFETIME)` （所有限制 `>= 1`; `max_input_tokens` 和 `max_total_tokens` 衡量淨未快取輸入權杖）。
- `BudgetScope`: `LIFETIME = "LIFETIME"`, `FORWARD_LOOKING = "FORWARD_LOOKING"`.
- `StopReason`: `UNSPECIFIED`, `MAX_MODEL_CALLS_EXCEEDED`, `MAX_TOOL_CALLS_EXCEEDED`, `MAX_INPUT_TOKENS_EXCEEDED`, `MAX_OUTPUT_TOKENS_EXCEEDED`, `MAX_TOTAL_TOKENS_EXCEEDED`, `QUOTA_EXHAUSTED`.
- 掛鉤承載：  `HookResult(allow: bool = True, message: str = "", modified_args: dict[str, Any] | None = None)` `AskQuestionInteractionSpec(questions: list[AskQuestionEntry])`, `AskQuestionEntry(question: str, options: list[AskQuestionOption], is_multi_select: bool = False)`, `AskQuestionOption(id: str, text: str)` `QuestionHookResult(responses: list[QuestionResponse], cancelled: bool = False)`, `QuestionResponse(selected_option_ids: list[str] | None = None, freeform_response: str = "", skipped: bool = False)` `StopArgs(response_text: str = "", trajectory_id: str = "", continuation_count: int = 0, stop_reason: StopReason = UNSPECIFIED, error_message: str = "")`, `StopHookResult(decision: StopDecision = ALLOW_STOP, reason: str = "")` （非空 `reason` 在…時為必要 `CONTINUE`), `StopDecision` (`ALLOW_STOP`, `CONTINUE`).
- 例外： `AntigravityConnectionError`, `AntigravityExecutionError`, `AntigravityCancelledError` （子類別 `asyncio.CancelledError`), `AntigravityValidationError(message, errors=None)`, `ToolExecutionError(message, tool_name, server_name=None, call_id=None, step_id=None)` （子類別 `RuntimeError`）。請參閱 [可觀察性、評估與錯誤](/docs/sdk/observability#error-handling).

## 政策（`google.antigravity.policy`)

標題為「政策 (google.antigravity.policy)」的章節

請參閱 [政策與沙箱機制](/docs/sdk/policies) 適用於評估優先順序與範例。

- **類型**: `Decision` (`APPROVE`, `DENY`, `ASK_USER`), `Policy(tool, decision, when=None, ask_user=None, name="", reason="")`, `AutoPolicy(ask_user=None, name="auto", model=None)`.
- **建置者**: `allow(tool, mcp_tools=None, *, when=None, name="")`, `deny(tool, mcp_tools=None, *, when=None, name="", reason="")`, `ask_user(tool, mcp_tools=None, *, handler=None, when=None, name="", reason="")`.
- **預設值**: `confirm_run_command(handler=None)`, `safe_defaults(handler)`, `workspace_only(workspaces)`, `allow_all()`, `deny_all()`, `auto(*, name="auto", handler=None, model=None)`.
- **其他匯出項目，位於 `google.antigravity.hooks.policy`**: `enforce(policies, *, mcp_servers=None) -> PreToolCallDecideHook`, `flatten_policies(policies) -> list[Policy]`, `Predicate`, `AskUserHandler`.

## 掛鉤（`google.antigravity.hooks`)

標題為「掛鉤 (google.antigravity.hooks)」的章節

請參閱 [生命週期掛鉤與觸發器](/docs/sdk/lifecycle)。裝飾器接受同步或非同步可呼叫物件，並注入 `HookContext` 當參數命名為 `context` 或以…為型別 `HookContext`。基礎類別： `InspectHook[T]`, `DecideHook[T]`, `TransformHook[T, R]`。上下文階層（繼承 `StateStore`): `HookContext` (`SessionContext` -> `TurnContext` -> `OperationContext` 於 `google.antigravity.hooks.hooks`）。執行器： `HookRunner(hooks=None, ...)` 於 `google.antigravity.hooks.hook_runner`.

| 裝飾器 | 類別 | 類別 | 輸入 `data` | 返回 |
| --- | --- | --- | --- | --- |
| `@on_session_start` | `OnSessionStartHook` | `InspectHook` | 無（`None` 於 `.run()`) | `None` |
| `@on_session_end` | `OnSessionEndHook` | `InspectHook` | 無（`None` 於 `.run()`) | `None` |
| `@pre_turn` | `PreTurnHook` | `DecideHook` | `Content` | `HookResult` |
| `@post_turn` | `PostTurnHook` | `InspectHook` | `str` | `None` |
| `@pre_tool_call_decide` | `PreToolCallDecideHook` | `DecideHook` | `ToolCall` | `HookResult` （選用 `modified_args`) |
| `@post_tool_call` | `PostToolCallHook` | `InspectHook` | `ToolResult` | `None` |
| `@on_tool_error` | `OnToolErrorHook` | `TransformHook` | `Exception` (`ToolExecutionError`) | `str | None` |
| `@on_interaction` | `OnInteractionHook` | `TransformHook` | `AskQuestionInteractionSpec` | `QuestionHookResult` |
| `@on_compaction` | `OnCompactionHook` | `InspectHook` | `Step` | `None` |
| `@stop` | `StopHook` | `TransformHook` | `StopArgs` | `StopHookResult` |

## 觸發器（`google.antigravity.triggers`)

標題為「觸發器 (google.antigravity.triggers)」的章節

請參閱 [生命週期掛鉤與觸發器](/docs/sdk/lifecycle).

| 符號 | 簽名／欄位 | 描述 |
| --- | --- | --- |
| `@trigger` | `trigger(func: Callable[[TriggerContext], Awaitable[None]])` | 驗證單一引數 `async def` 觸發條件並標記 `__is_trigger__ = True`. |
| `Trigger` | `Callable[[TriggerContext], Awaitable[None]]` | 觸發器可呼叫型別別名。 |
| `TriggerContext` | `async send(content: str) -> None` | 每個觸發條件的控制代碼，可將通知推送至使用中的代理連線。 |
| `every` | `every(interval_seconds: float, callback) -> Trigger` | 呼叫 `await callback(ctx)` 在每次…後重複 `interval_seconds` (`> 0`). |
| `on_file_change` | `on_file_change(path: str | Path, callback) -> Trigger` | 監看 `path` 並叫用 `await callback(ctx, changes: Sequence[FileChange])`。延遲匯入 `watchfiles` （請另外安裝）。 |
| `FileChange` / `FileChangeKind` | `FileChange(kind: FileChangeKind, path: str)`; `ADDED = "added"`, `MODIFIED = "modified"`, `DELETED = "deleted"` | 以下項目發出的凍結變更記錄： `on_file_change`. |
| `TriggerRunner` | `TriggerRunner(triggers, connection)` (`start()`, `stop()`, `is_running`, `async with`) | 匯入自 `google.antigravity.triggers.trigger_runner` 適用於第 2 層工作階段。 |

## 工具與結構化工具輸出

標題為「工具與結構化工具輸出」的章節

請參閱 [工具與技能](/docs/sdk/tools).

- `ToolContext` (`google.antigravity.ToolContext` / `google.antigravity.tools.tool_context`）：自動注入至任何自訂工具參數（其型別為 `ToolContext` （包括 `Optional`, `Union`, `Annotated`，以及延遲字串註解）並自模型可見的結構描述中去除。公開 `conversation_id: str` 並繼承執行緒安全的 `StateStore` 方法（獨立於 `HookContext`).
- `ToolWithSchema(fn: Callable[..., Any], input_schema: dict[str, Any])` (`google.antigravity.tools.tool_runner`）：將可呼叫物件包裝為明確的 JSON Schema，同時保留中繼資料與 `ToolContext` 注入。
- `ToolRunner(tools=None)` (`google.antigravity.tools.tool_runner`）：第 2 層登錄，搭配 `register(tool, name=None)`, `unregister(name)`, `set_context(ctx)`, `get_public_callable(tool_name)`, `async execute(tool_name, **kwargs)`, `async process_tool_calls(tool_calls) -> list[ToolResult]`, `tool_names`，與 `tools`.
- 結構化內建工具輸出 (`google.antigravity.connections.local`): `RunCommandResult(output="")`, `ListDirectoryEntry(name="", is_directory=False, file_size=0)`, `ListDirectoryResult(entries=[])`, `SearchDirectoryResult(num_results=0)`, `FindFileResult(output="")`, `EditFileResult(summary="")`, `GenerateImageResult(image_name="", aspect_ratio="", output_path="")`, `SearchWebResult(summary="")`, `ReadUrlContentResult(title="", summary="", content_path="")`, `TextResult(text="")`，以及其聯集 `ToolOutput`.

## Beta 命名空間與工作流程（`google.antigravity.beta`)

標題為「Beta 命名空間與工作流程（google.antigravity.beta）」的章節

實驗性 API 位於 `google.antigravity.beta` 和 `.beta` 類別／執行個體存取子，且可能在次要版本之間變更。請參閱 [工作流程](/docs/sdk/workflows).

- **命名空間輔助程式**: `@beta` （或 `@beta("CustomName")`), `BetaNamespace`, `is_beta(obj) -> bool`.
- **工作流程結果**: `beta.WorkflowResult` （子類別 `ChatResponse`；新增 `script_path: str`, `script: str`, `description: str`, `output: str`, `response_text: str`）與 `beta.WorkflowProgress(script_path="", script="", description="", output="")`.
- **`google.antigravity.beta.workflows`**:  撰寫與驗證： `@workflows.define(fn) -> WorkflowDefinition(name, description, source, fn)` （零參數函式；禁止頂層 `return`，任何 `yield`，與 `print()`), `extract_workflow_source(fn_or_def) -> str`, `validate_workflow_source(source: str) -> None`, `WorkspaceMode = Literal["inherit", "branch", "share"]`, `WorkflowError`, `ToolError(tool: str, message: str)`. 工作流程指令碼基本元素（編譯時期具型別的 Stub；在工作流程執行之外直接呼叫會擲出 `RuntimeError`):  `workflows.phase(name: str) -> str` `workflows.log(*values: Any) -> None` `workflows.agent(prompt: str | None = None, schema: Any = None, role: str | None = None, type_name: str = "self", workspace: WorkspaceMode = "inherit") -> WorkflowAgent` （直接等待以進行單一回合，或繫結並呼叫 `await handle(prompt: str, schema: Any = None)` 適用於多輪次） `await workflows.call_tool(name: str, **tool_args: Any) -> str` `await workflows.parallel(items: Iterable[Any], fn: Callable[[Any], Awaitable[Any]]) -> list[Any]` `await workflows.pipeline(items: Iterable[Any], fn: Callable[[Any], Awaitable[Any]]) -> list[Any]` `workflows.args: dict[str, Any]` （填入自 `agent.beta.run_workflow(..., args={...})`)

## 公用程式（`google.antigravity.utils`)

標題為「公用程式 (google.antigravity.utils)」的章節

- **`google.antigravity.utils.interactive`** （開發 CLI 輔助程式）： `async run_interactive_loop(config: AgentConfig, agent_class: type[Agent] = Agent) -> None`, `AskQuestionHook` (`OnInteractionHook`), `ToolConfirmationHook` (`PreToolCallDecideHook`), `async ask_user_handler(tc: ToolCall, reason: str = "") -> bool`, `async async_input(prompt: str = "") -> str`, `Spinner(message: str = "Thinking...")`.
- **`google.antigravity.utils.otel`** （需要 `google-antigravity[otel]`): `get_otel_hooks(agent_name: str = "Antigravity") -> list[Hook]`，加上個別掛鉤類別 `OTelSessionStartHook`, `OTelSessionEndHook`, `OTelPreTurnHook(agent_name="Antigravity")`, `OTelPostTurnHook`, `OTelPreStepHook`, `OTelPostStepHook`, `OTelPreToolCallHook`, `OTelPostToolCallHook`, `OTelOnToolErrorHook`.
- **`google.antigravity.utils.state`**: `StateStore(parent: StateStore | None = None)` 與 `threading.RLock`—受保護 `get_state(key, default=None)`, `set_state(key, value)`, `update_state(key, updater_fn, default=None)`, `lock() -> RLock`，與 `with store:` 上下文管理器通訊協定。

## 環境變數

標題為「環境變數」的章節

上的明確關鍵字引數 `LocalAgentConfig`, `GeminiAPIEndpoint`，與 `VertexEndpoint` 一律優先於環境變數：

| 變數 | 供以下項目使用 | 描述 |
| --- | --- | --- |
| `GEMINI_API_KEY` | `GeminiAPIEndpoint`, `LocalAgentConfig` | 預設 Gemini Developer API 後端的 API 金鑰（驗證自 `os.environ`，不是 `config.env`；亦為以下項目所需 `localharness` 在執行階段，當 `GeminiAPIEndpoint(base_url=...)` 在未設定……的情況下設定 `api_key`). |
| `GOOGLE_GEMINI_BASE_URL` | `LocalConnectionStrategy` | 以下項目的備援基底 URL： `GeminiAPIEndpoint` 當 `endpoint.base_url` 未設定（也會從 `config.env`；仍需要 `api_key` 或 `GEMINI_API_KEY`). |
| `GOOGLE_GENAI_USE_VERTEXAI` | `LocalAgentConfig` | 設為 `"True"` 或 `"1"` （不區分大小寫）以啟用 Gemini Enterprise（`vertex=True`）預設。 |
| `GOOGLE_GENAI_USE_ENTERPRISE` | `LocalAgentConfig` | 別名： `GOOGLE_GENAI_USE_VERTEXAI` (`"True"` 或 `"1"` 啟用 `vertex=True`). |
| `GOOGLE_CLOUD_PROJECT` | `VertexEndpoint` | Standard 模式的預設 Google Cloud 專案 ID（在以下情況會被忽略： `api_key` 或 `base_url` 已設定）。 |
| `GOOGLE_CLOUD_LOCATION` | `VertexEndpoint` | Standard 模式的預設 Google Cloud 區域（在以下情況會被忽略： `api_key` 或 `base_url` 已設定）。 |
| `ANTIGRAVITY_HARNESS_PATH` | `LocalConnectionStrategy` | 覆寫以下項目的絕對路徑 `localharness` 執行階段二進位檔（亦可透過…套用） `LocalAgentConfig(env=...)`). |
| `ANTIGRAVITY_ALLOW_CPU` | `LiteRTConnectionStrategy` | 設為 `"1"` 至在執行時隱藏啟動警告 `LiteRTAgentConfig` 在未經驗證 Metal 或 CUDA 加速的主機上。 |

上一個
可觀察性、評估與錯誤

下一步
範例

您的下載已開始您如何得知我們？請選一個。這有助於我們接觸更多像您一樣的人。感謝您讓我們知道！
