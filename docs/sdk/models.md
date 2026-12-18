模型與設定 - Antigravity SDK
sdk
Antigravity SDK
Antigravity SDK
模型與設定 - Antigravity SDK Antigravity SDK Antigravity SDK
Antigravity SDK
# 模型與設定

標題為「模型與設定」的章節

設定哪些模型為您的代理提供動力、調整推理工作量、服務層級、輸出權杖上限與重試，並透過以下方式自訂執行階段行為： `LocalAgentConfig` 及其流暢式預設值。上面的所有欄位 `LocalAgentConfig` 會以關鍵字引數傳遞， 並在建構時以 Pydantic 驗證。

## 預設模型與合併優先順序

標題為「預設模型與合併優先順序」的章節

當您建立 `LocalAgentConfig()` 不帶任何模型引數時，SDK 會填入 定義於的兩個預設目標 `google.antigravity.models`:

| 常數 | 預設模型 ID | `ModelType` | 目的 |
| --- | --- | --- | --- |
| **`DEFAULT_MODEL`** | `"gemini-4-hydrogen"` | `ModelType.TEXT` (`"text"`) | 主要代理的推理、對話與工具協調。 |
| **`DEFAULT_IMAGE_GENERATION_MODEL`** | `"gemini-3.1-flash-lite-image"` | `ModelType.IMAGE` (`"image"`) | 以下情況的圖片產生： `BuiltinTools.GENERATE_IMAGE` 已呼叫。 |

您可以直接從以下位置檢查或匯入兩個常數 `google.antigravity.models`。當 `LocalAgentConfig` 解析最終目標 清單時，會依嚴格優先順序合併來源：

1. **明確 `models`** (`list[ModelTarget]`）：最先加入，完全如 設定所示。
2. **簡寫 `model`** (`str` 或 `ModelTarget`）：附加於之後 `models`。若 `ModelTarget` 省略 `endpoint`，它會繼承自以下項目建構的簡寫端點 `vertex`, `api_key`, `project`，與 `location`.
3. **每個缺失項目的預設值 `ModelType`**: `DEFAULT_MODEL` 僅在沒有 較早的項目涵蓋……時才會新增 `ModelType.TEXT`，與 `DEFAULT_IMAGE_GENERATION_MODEL` 僅在沒有較早的項目涵蓋……時才會新增 `ModelType.IMAGE`。當多個 項目宣告相同的 `ModelType`，第一個相符的項目獲勝。

---

## 選取並路由模型

標題為「選取並路由模型」的章節

### 使用…覆寫文字模型 `model`

標題為「使用 model 覆寫文字模型」的章節

傳遞模型 ID 字串至 `model` 至取代預設值 `ModelType.TEXT` 模型， 同時繼承您的頂層驗證設定並保留 `DEFAULT_IMAGE_GENERATION_MODEL` 供 `ModelType.IMAGE`:

```
from google.antigravity import LocalAgentConfig

config = LocalAgentConfig(
    model="gemini-4-hydrogen",
)
```

您也可以傳遞單一 `ModelTarget` 至 `model` 當您想要附加 `GeminiModelOptions` 或自訂端點，無須建置完整的 `models` 清單：

```
from google.antigravity import (
    GeminiAPIEndpoint,
    GeminiModelOptions,
    LocalAgentConfig,
    ModelTarget,
    ThinkingLevel,
)

config = LocalAgentConfig(
    model=ModelTarget(
        name="gemini-4-hydrogen",
        endpoint=GeminiAPIEndpoint(
            options=GeminiModelOptions(thinking_level=ThinkingLevel.HIGH),
        ),
    ),
)
```

### 使用…路由多種模態 `ModelTarget`

標題為「使用 ModelTarget 路由多種模態」的章節

使用 `models` 與 `ModelTarget(name, types, endpoint)` 和 `ModelType` 至 為文字推理設定不同的模型 ID（`ModelType.TEXT`）以及圖片 生成（`ModelType.IMAGE`). `ModelTarget.types` 預設為 `[ModelType.TEXT]`，以及每個 `ModelTarget` 於 `models` 必須指定有效的 `endpoint` (`GeminiAPIEndpoint` 或 `VertexEndpoint`）。於本地工作階段上， 執行階段會從第一個項目建置其 API 用戶端 `ModelType.TEXT` 目標的端點 （共用其後端、憑證、 `base_url`，跨圖片 生成要求傳遞標頭與選項，同時使用第一個 `ModelType.IMAGE` 目標的 `name`):

```
from google.antigravity import (
    GeminiAPIEndpoint,
    GeminiModelOptions,
    LocalAgentConfig,
    ModelTarget,
    ModelType,
    ThinkingLevel,
)

config = LocalAgentConfig(
    models=[
        ModelTarget(
            name="gemini-4-hydrogen",
            types=[ModelType.TEXT],
            endpoint=GeminiAPIEndpoint(
                options=GeminiModelOptions(thinking_level=ThinkingLevel.HIGH),
            ),
        ),
        ModelTarget(
            name="gemini-3.1-flash-lite-image",
            types=[ModelType.IMAGE],
            endpoint=GeminiAPIEndpoint(),
        ),
    ],
)
```

若要為特定子代理指派不同的模型 ID（在父 代理的端點上執行），請設定 `model` 於 `SubagentConfig`。請參閱 [子代理](/docs/sdk/subagents).

---

## Gemini 模型選項

標題為「Gemini 模型選項」的章節

附加 `GeminiModelOptions` 至 `GeminiAPIEndpoint(options=...)` 或 `VertexEndpoint(options=...)` 至控制思考深度、推論服務層級 與每步驟輸出權杖限制。

| 欄位 | 類型 | 預設 | 描述 |
| --- | --- | --- | --- |
| **`thinking_level`** | `ThinkingLevel` 或 `None` | `None` （模型預設值） | 回應前執行的延伸推理量。 |
| **`service_tier`** | `ServiceTier` 或 `None` | `None` （後端預設值） | 計算佇列優先順序與速率限制備援層級。 |
| **`max_output_tokens`** | `int` 或 `None` | `None` (`65,535` 備援預設值） | 每個模型步驟的輸出權杖上限（`0 < n <= 2,147,483,647`). |

### 思考等級

標題為「思考層級」的章節

`ThinkingLevel` 調整具備思考能力的 Gemini 模型在輸出文字或工具呼叫前 進行多少推理（請參閱 [Gemini 思考層級指南](https://aistudio.google.com/docs/thinking#thinking-levels)):

| 列舉成員 | 連線值 | 典型用途 |
| --- | --- | --- |
| `ThinkingLevel.MINIMAL` | `"minimal"` | 適用於簡單查詢與路由的最低延遲。 |
| `ThinkingLevel.LOW` | `"low"` | 適用於快速互動輪次的輕量推理。 |
| `ThinkingLevel.MEDIUM` | `"medium"` | 為日常編碼任務提供平衡的延遲與深度。 |
| `ThinkingLevel.HIGH` | `"high"` | 深度多步驟規劃、偵錯與 `.eval()` 基準測試。 |
| `ThinkingLevel.EXTRA_HIGH` | `"xhigh"` | 適用於受支援模型上最困難任務的最大推理預算。 |

### 服務層級與動態備援

標題為「服務層級與動態備援」的章節

`ServiceTier` 會為模型端點選取推論處理佇列：

- **`ServiceTier.STANDARD`** (`"standard"`）：標準隨選處理。
- **`ServiceTier.PRIORITY`** (`"priority"`）：適用於 低、可預測延遲的高優先順序運算佇列（按優先順序層級費率計費；請參閱 [Gemini Priority Inference](https://ai.google.dev/gemini-api/docs/priority-inference)).
- **`ServiceTier.FLEX`** (`"flex"`）：適用於 延遲容忍批次或背景工作負載的彈性處理層級。

當以下位置的流量 `ServiceTier.PRIORITY` 超過動態速率限制時，後端 可自動在……上處理溢出的請求 `ServiceTier.STANDARD` （以 標準費率計費）而非因 HTTP 而失敗 `429` 或 `503`。檢查 `response.usage_metadata.service_tier` 在一輪對話完成後，檢查是哪個 層級處理了該請求（請參閱 [`prioritized_inference.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/prioritized_inference.py)):

```
import asyncio
from google.antigravity import (
    Agent,
    GeminiAPIEndpoint,
    GeminiModelOptions,
    LocalAgentConfig,
    ModelTarget,
    ServiceTier,
    ThinkingLevel,
)

async def main() -> None:
    config = LocalAgentConfig(
        model=ModelTarget(
            name="gemini-4-hydrogen",
            endpoint=GeminiAPIEndpoint(
                options=GeminiModelOptions(
                    thinking_level=ThinkingLevel.MEDIUM,
                    service_tier=ServiceTier.PRIORITY,
                    max_output_tokens=100_000,
                ),
            ),
        ),
    )

    async with Agent(config) as agent:
        response = await agent.chat("Audit the error handling in this package.")
        text = await response.text()
        print(text)

        usage = response.usage_metadata
        if usage and usage.service_tier == ServiceTier.STANDARD:
            print("Note: request fell back from PRIORITY to STANDARD tier.")

asyncio.run(main())
```

### 輸出權杖上限

標題為「輸出權杖上限」的章節

何時 `max_output_tokens` 是 `None`，本地執行階段會使用模型的 已註冊輸出上限（若已知），否則預設為 `65,535` 輸出 權杖，每步驟（包括 `gemini-4-hydrogen`）。設定 `max_output_tokens` 至 任何正 32 位元有號整數（`1` 透過 `2,147,483,647`）降低 每步驟輸出上限，或允許在 支援較大輸出上限的模型上解碼超過 64k 個權杖。

---

## 重試與退避設定

標題為「重試與退避設定」的章節

執行階段會在以下情況自動重試暫時性模型 API 失敗與格式錯誤的 模型輸出 `retry_config` 已省略：

- **API 重試（`ModelAPIRetryConfig`)**：預設為 `8` 重試（`9` 總計 嘗試次數）使用 `4,000` 毫秒初始休眠， `2.0` 指數乘數，以及 `0.4` 抖動範圍（上限為 4 分鐘），適用於暫時性錯誤，例如 HTTP `429` 速率限制， `5xx` 回應與已中斷的連線。支援 `max_retries` (`0` 至 `4,294,967,295`；傳入 `0` 至快速失敗）， `initial_sleep_duration_ms` （使用 `> 0` 至覆寫 `4,000` 毫秒預設值）， `exponential_multiplier` （使用 `> 0.0` 至覆寫 `2.0` 預設值，例如 `1.0` 適用於固定退避），以及 `jitter_range` (`>= 0.0`).
- **模型輸出重試（`ModelOutputRetryConfig`)**：預設為 `4` 在模型發出格式錯誤的工具呼叫或違反已設定的…時重試 `response_schema`。支援 `max_retries` (`0` 至 `4,294,967,295`).
- **基準測試預設（`RetryConfig.benchmark()`)**：設定 `ModelAPIRetryConfig(max_retries=4_294_967_295, initial_sleep_duration_ms=1000)` （最大值 `uint32`, `2^32 - 1`）讓暫時性 `429` 和 `503` 節流不會 中止長時間的評估或負載測試執行，同時保留 `model_output_retry` 以 其標準執行階段預設值。

```
from google.antigravity import (
    LocalAgentConfig,
    ModelAPIRetryConfig,
    ModelOutputRetryConfig,
    RetryConfig,
)

# Custom retry policy for production services
service_config = LocalAgentConfig(
    retry_config=RetryConfig(
        api_retry=ModelAPIRetryConfig(
            max_retries=5,
            initial_sleep_duration_ms=1000,
            exponential_multiplier=2.0,
            jitter_range=0.1,
        ),
        model_output_retry=ModelOutputRetryConfig(max_retries=2),
    ),
)

# High-resilience preset for evaluation suites
benchmark_config = LocalAgentConfig(
    retry_config=RetryConfig.benchmark(),
)
```

---

## 流暢設定預設

標題為「流暢設定預設值」的章節

每個 `AgentConfig` 子類別會公開 `.lightweight()` 和 `.eval()`。兩種 方法皆會傳回已修改的設定副本，並保留您於原始執行個體上 明確傳入的任何欄位。

| 設定 | `.lightweight()` | `.eval(thinking_level=ThinkingLevel.HIGH)` |
| --- | --- | --- |
| **內建工具** | `enabled_tools=BuiltinTools.minimal()` (`run_command`, `view_file`, `create_file`, `edit_file`) | `disabled_tools=[BuiltinTools.GENERATE_IMAGE]` （若您設定以下項目則跳過 `enabled_tools`) |
| **代理行為** | `AgentBehavior.MINIMAL` （精簡的提示詞鷹架） | 未變更（`AgentBehavior.AUTONOMOUS` 依預設） |
| **子代理** | `enable_subagents=False` | `enable_subagents=False` |
| **指令執行** | 未變更 | `run_command_config=RunCommandConfig(enable_daemons=True)` （與您的合併 `run_command_config`) |
| **政策** | 未變更（`policy.confirm_run_command()` 依預設） | `policies=[policy.allow_all()]` |
| **重試** | 未變更 | `retry_config=RetryConfig.benchmark()` |
| **壓縮** | `CompactionConfig(token_threshold=65536)` (`40960` 於 `LiteRTAgentConfig`) | 未變更 |
| **思考層級** | 未變更 | `ThinkingLevel.HIGH` 於 `ModelType.TEXT` Gemini 與 Vertex 目標 |

```
from google.antigravity import (
    CompactionConfig,
    LocalAgentConfig,
    LocalOpenAIAgentConfig,
    ThinkingLevel,
)

# Small-context preset with a custom compaction override preserved
local_config = LocalOpenAIAgentConfig(
    model="gemma4:26b",
    base_url="http://localhost:11434/v1",
    compaction_config=CompactionConfig(token_threshold=32768),
).lightweight()

# Standardized evaluation preset (autonomous tools, benchmark retries, HIGH thinking)
eval_config = LocalAgentConfig(
    workspaces=["/tmp/eval-task"],
).eval()

# Override the eval thinking level, or pass None to keep existing ModelTarget options
medium_eval_config = LocalAgentConfig().eval(
    thinking_level=ThinkingLevel.MEDIUM
)
```

---

## `LocalAgentConfig` 欄位參照

標題為「LocalAgentConfig 欄位參考」的章節

上的所有參數 `LocalAgentConfig` 僅限關鍵字：

| 欄位 | 類型 | 預設 | 描述 |
| --- | --- | --- | --- |
| **`model`** | `str`, `ModelTarget`，或 `None` | `None` | 簡寫模型覆寫。合併於…之後 `models` 以及在……之前 `DEFAULT_MODEL` (`"gemini-4-hydrogen"`). |
| **`models`** | `list[ModelTarget]` 或 `None` | 預設文字＋圖片目標 | 明確 `ModelTarget` 清單，在…中具有最高的合併優先順序 `ModelType.TEXT` 和 `ModelType.IMAGE`. |
| **`api_key`** | `str` 或 `None` | `None` | Gemini Developer API 的 API 金鑰（退回至 `GEMINI_API_KEY`）或 Gemini Enterprise Express 模式（`vertex=True`）。請參閱 [驗證](/docs/sdk/authentication). |
| **`vertex`** | `bool` 或 `None` | `None` | 將簡寫模型路由至 `VertexEndpoint` 當 `True`。自動設定為 `True` if `GOOGLE_GENAI_USE_VERTEXAI` 或 `GOOGLE_GENAI_USE_ENTERPRISE` 是 `"true"` 或 `"1"`。請參閱 [驗證](/docs/sdk/authentication). |
| **`project`** | `str` 或 `None` | `None` | Gemini Enterprise Standard Mode 的 Google Cloud 專案 ID（若未設定，會改用 `GOOGLE_CLOUD_PROJECT`；與以下項目互斥 `api_key`）。請參閱 [驗證](/docs/sdk/authentication). |
| **`location`** | `str` 或 `None` | `None` | Gemini Enterprise Standard Mode 的 Google Cloud 區域（若未設定，會改用 `GOOGLE_CLOUD_LOCATION`；與以下項目互斥 `api_key`）。請參閱 [驗證](/docs/sdk/authentication). |
| **`system_instructions`** | `str`, `SystemInstructions`，或 `None` | `None` | 純字串（包裝為 `TemplatedSystemInstructions`), `TemplatedSystemInstructions`，或完整取代 `CustomSystemInstructions`。請參閱 [角色與指示](/docs/sdk/personas). |
| **`workspaces`** | `list[str]` 或 `None` | `[os.getcwd()]` | 代理可存取的工作區目錄。展開 `~` 並將相對路徑解析為絕對路徑；檔案工具預設僅限於這些目錄。 |
| **`env`** | `dict[str, str]` 或 `None` | `None` | 合併到以下項目的環境變數覆寫： `os.environ` 適用於 `localharness` 子處理程序與 `run_command` 執行作業（亦會就……諮詢 `ANTIGRAVITY_HARNESS_PATH` 和 `GOOGLE_GEMINI_BASE_URL`). |
| **`app_data_dir`** | `str` 或 `None` | `None` (`~/.gemini/antigravity`) | 執行階段資料的根目錄， `brain/` 產出物、暫存檔與產生的媒體。必須是絕對路徑；未展開的 `~` 或相對路徑會引發 `ValueError` （使用 `os.path.expanduser()` 或 `pathlib.Path.resolve()`）。請參閱 [工作階段與內容](/docs/sdk/sessions). |
| **`capabilities`** | `CapabilitiesConfig` 或 `None` | `CapabilitiesConfig()` | 控制可見的內建工具（`enabled_tools` 或 `disabled_tools`), `agent_behavior`, `enable_subagents`, `max_subagent_depth`, `allowed_subagents`, `run_command_config`, `tool_output_truncation_config`，與 `mcp_max_output_bytes`。請參閱 [工具與技能](/docs/sdk/tools). |
| **`policies`** | `Sequence[Policy]`，巢狀 `Sequence`，或 `None` | `policy.confirm_run_command()` | 宣告式工具執行政策（巢狀清單會自動攤平）。允許標準工具並拒絕 `run_command` 依預設。傳遞 `policies=[]` 當寫入工具或 MCP 伺服器在沒有 `PreToolCallDecideHook` 引發 `ValueError` 在啟動時。請參閱 [政策與沙箱機制](/docs/sdk/policies). |
| **`hooks`** | `list[Hook]` 或 `None` | `[]` | 生命週期掛鉤（`InspectHook`, `DecideHook`, `TransformHook`）適用於工作階段、回合、工具、錯誤、互動、壓縮與停止攔截。請參閱 [生命週期掛鉤與觸發器](/docs/sdk/lifecycle). |
| **`triggers`** | `list[Trigger]` 或 `None` | `[]` | 背景非同步觸發器（例如 `triggers.every()` 和 `triggers.on_file_change()`）於工作階段期間傳送主動提示詞。請參閱 [生命週期掛鉤與觸發器](/docs/sdk/lifecycle). |
| **`tools`** | `list[Callable[..., Any]]` 或 `None` | `[]` | 自訂同步或非同步 Python 函式、可呼叫物件，或 `ToolWithSchema` 以工具形式公開的包裝器（附選用自動注入的 `ToolContext`）。請參閱 [工具與技能](/docs/sdk/tools). |
| **`mcp_servers`** | `list[McpServerConfig]` 或 `None` | `[]` | 外部 `McpStdioServer` 和 `McpStreamableHttpServer` 定義。請參閱 [MCP](/docs/sdk/mcp). |
| **`subagents`** | `list[SubagentConfig]` 或 `None` | `[]` | 具有專屬指示、功能、工具、模型覆寫與技能設定的靜態子代理定義。請參閱 [子代理](/docs/sdk/subagents). |
| **`skills_paths`** | `list[str]` 或 `None` | `[]` | 包含以下項目的檔案系統路徑： `SKILL.md` 目錄。與……互斥 `inline_skills` （同時結合兩者會提高 `ValueError`）。請參閱 [工具與技能](/docs/sdk/tools). |
| **`inline_skills`** | `list[InlineSkill]` 或 `None` | `[]` | 記憶體內 `InlineSkill` 未附檔案系統目錄而傳遞的定義。與……互斥 `skills_paths`。請參閱 [工具與技能](/docs/sdk/tools). |
| **`response_schema`** | `dict[str, Any]`, `type[BaseModel]`, `str`，或 `None` | `None` | Pydantic `BaseModel` 子類別、JSON Schema 字典或 JSON 字串，用於限制代理的最終輸出（讀取方式為 `await response.structured_output()`）。請參閱 [結構化輸出](/docs/sdk/structured-output). |
| **`save_dir`** | `str` 或 `None` | `None` （暫存目錄） | 用於跨執行保存對話軌跡的目錄。當 `None`，SDK 會建立暫存 `antigravity_*` 目錄。請參閱 [工作階段與內容](/docs/sdk/sessions). |
| **`conversation_id`** | `str` 或 `None` | `None` | 用於建立或繼續已儲存對話的工作階段識別碼。設定時，長度至少須為 `32` 字元相符 `^[a-zA-Z0-9-]+$`。當以下情況時為必要 `session_continuation_mode` 是 `RESUME`。請參閱 [工作階段與內容](/docs/sdk/sessions). |
| **`session_continuation_mode`** | `SessionContinuationMode` 或 `None` | `None` | 工作階段繼續政策 (`RESUME`, `CREATE_OR_RESUME`，或 `CREATE_ONLY` 來自 `google.antigravity.types`）。請參閱 [工作階段與內容](/docs/sdk/sessions). |
| **`compaction_config`** | `CompactionConfig` 或 `None` | `None` （後端預設值） | 設定 `CompactionConfig(token_threshold=...)` 適用於自動歷史記錄壓縮（取代已淘汰的 `CapabilitiesConfig.compaction_threshold`）。請參閱 [工作階段與內容](/docs/sdk/sessions). |
| **`budget_config`** | `BudgetConfig` 或 `None` | `None` | 對模型呼叫、工具呼叫，以及輸入、輸出或總權杖強制執行上限（`BudgetScope.LIFETIME` 或 `FORWARD_LOOKING`）。請參閱 [工作階段與內容](/docs/sdk/sessions). |
| **`retry_config`** | `RetryConfig` 或 `None` | `None` （8 次 API／4 次輸出重試） | 覆寫 API 退避重試（`ModelAPIRetryConfig`）以及輸出驗證重試（`ModelOutputRetryConfig`). |
| **`debug_config`** | `DebugConfig`, `bool`, `dict`，或 `None` | `None` | 設定用戶端 SDK 記錄（`google.antigravity` 記錄器層級，預設為 `logging.DEBUG` 當 `debug_config=True`；附加標準 Python 記錄處理常式，例如 `logging.basicConfig()` 至發出輸出，同時 `enable_server_side_tracing` 在本機設定上未使用）。傳遞 `debug_config=True` 或 `DebugConfig` 來自 `google.antigravity.connections.connection`。請參閱 [可觀察性、評估與錯誤](/docs/sdk/observability). |

`LiteRTAgentConfig` 和 `LocalOpenAIAgentConfig` 繼承相同的核心執行階段 欄位，來自 `BaseLocalAgentConfig` 並將 Gemini/Vertex 模型與驗證 簡寫，替換為本機後端參數。請參閱 [本機模型](/docs/sdk/local-models) 和 [API 參考資料](/docs/sdk/reference).

上一個
驗證

下一步
本機模型

您的下載已開始您如何得知我們？請選一個。這有助於我們接觸更多像您一樣的人。感謝您讓我們知道！
