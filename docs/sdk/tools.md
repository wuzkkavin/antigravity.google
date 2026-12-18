工具與技能 - Antigravity SDK
sdk
Antigravity SDK
Antigravity SDK
工具與技能 - Antigravity SDK Antigravity SDK Antigravity SDK
Antigravity SDK
# 工具與技能

標題為「工具與技能」的章節

設定您的代理可看到哪些內建系統與網路工具、註冊同步或非同步 Python 函式作為自訂工具，並從以下位置附加可重複使用的 Agent Skills： `SKILL.md` 目錄或記憶體內定義。若要連線至外部 Model Context Protocol 伺服器，請參閱 [MCP](/docs/sdk/mcp).

## 內建工具參考

「內建工具參考」章節

SDK 透過以下方式識別內建工具 [`BuiltinTools`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/google/antigravity/types.py) 字串列舉（`google.antigravity.BuiltinTools`，亦自以下項目匯出 `google.antigravity.types`）。預設情況下， `LocalAgentConfig` 啟用其中的 11 個工具 `BuiltinTools.default()` 並省略 `ASK_QUESTION` 加上 3 個已淘汰的目錄搜尋工具。

| 列舉成員 | 連線名稱 | 預設狀態 | 目的 |
| --- | --- | --- | --- |
| `BuiltinTools.VIEW_FILE` | `view_file` | 已啟用 | 從磁碟讀取檔案內容。 |
| `BuiltinTools.CREATE_FILE` | `create_file` | 已啟用 | 建立新檔案。 |
| `BuiltinTools.EDIT_FILE` | `edit_file` | 已啟用 | 編輯現有檔案。 |
| `BuiltinTools.RUN_COMMAND` | `run_command` | 已啟用（預設政策拒絕） | 執行 shell 指令。在您更新以下項目之前，會在執行階段遭到拒絕： `policies` 來自預設值 `policy.confirm_run_command()`. |
| `BuiltinTools.INVOKE_SUBAGENT` | `invoke_subagent` | 已啟用 | 在…時呼叫子代理 `enable_subagents=True`. `BuiltinTools.START_SUBAGENT` (`"start_subagent"`）是已棄用的別名，會解析為 `INVOKE_SUBAGENT`. |
| `BuiltinTools.RUN_WORKFLOW` | `run_workflow` | 已啟用 | 在以下情況執行多代理 Python 工作流程指令碼： `enable_subagents=True`. |
| `BuiltinTools.SCHEDULE` | `schedule` | 已啟用 | 在工作階段期間排程一次性計時器或定期 cron 工作。 |
| `BuiltinTools.GENERATE_IMAGE` | `generate_image` | 已啟用 | 使用已設定的以下項目產生或編輯圖片： `ModelType.IMAGE` 模型。 |
| `BuiltinTools.SEARCH_WEB` | `search_web` | 已啟用 | 執行 Google 搜尋查詢以取得即時網路資訊。 |
| `BuiltinTools.READ_URL_CONTENT` | `read_url_content` | 已啟用 | 從 HTTP 或 HTTPS URL 擷取並讀取內容。 |
| `BuiltinTools.FINISH` | `finish` | 自動搭配 `response_schema` | 在以下情況結束回合並傳回已驗證的輸出： `response_schema` 已設定（自動註冊，而非由……切換 `enabled_tools` 或 `disabled_tools`；仍受安全性政策限制）。 |
| `BuiltinTools.ASK_QUESTION` | `ask_question` | 已停用（選擇加入） | 提示人類提供結構化或自由形式的輸入。須明確納入 `enabled_tools`. |
| `BuiltinTools.LIST_DIR` | `list_directory` | 已停用（已淘汰） | 列出目錄內容。舊版工具；請透過…明確啟用 `enabled_tools` 若有需要。 |
| `BuiltinTools.SEARCH_DIR` | `search_directory` | 已停用（已淘汰） | 在目錄內搜尋檔案內容（grep）。舊版工具；預設為關閉。 |
| `BuiltinTools.FIND_FILE` | `find_file` | 已停用（已淘汰） | 依名稱在目錄內尋找檔案。舊版工具；預設為關閉。 |

### 工具群組輔助程式

標題為「工具群組輔助程式」的章節

`BuiltinTools` 提供 8 個 classmethod 輔助函式，可傳回 `list[BuiltinTools]` 集合，用於建置工具允許清單與拒絕清單：

| 輔助方法 | 包含的工具 | 典型用途 |
| --- | --- | --- |
| `BuiltinTools.default()` | 全部 11 個預設工具（`VIEW_FILE`, `CREATE_FILE`, `EDIT_FILE`, `RUN_COMMAND`, `INVOKE_SUBAGENT`, `RUN_WORKFLOW`, `GENERATE_IMAGE`, `SEARCH_WEB`, `READ_URL_CONTENT`, `SCHEDULE`, `FINISH`) | 標準自主代理基準；使用…加入選用工具 `[*BuiltinTools.default(), BuiltinTools.ASK_QUESTION]`. |
| `BuiltinTools.read_only()` | `VIEW_FILE`, `READ_URL_CONTENT`, `SCHEDULE`, `FINISH` | 以下情況的僅檢查代理與預設子代理功能： `SubagentConfig.capabilities` 是 `None`. |
| `BuiltinTools.nondestructive()` | `VIEW_FILE`, `CREATE_FILE`, `EDIT_FILE`, `ASK_QUESTION`, `INVOKE_SUBAGENT`, `RUN_WORKFLOW`, `GENERATE_IMAGE`, `SEARCH_WEB`, `READ_URL_CONTENT`, `SCHEDULE`, `FINISH` | 可在不執行 shell 指令的情況下讀取、寫入檔案並提出問題的代理。 |
| `BuiltinTools.minimal()` | `RUN_COMMAND`, `VIEW_FILE`, `CREATE_FILE`, `EDIT_FILE` | 以下項目使用的核心軟體工程工具組： `.lightweight()` 以及小型上下文模型。 |
| `BuiltinTools.file_tools()` | `VIEW_FILE`, `CREATE_FILE`, `EDIT_FILE` | 檔案讀取、建立與編輯操作（以下項目發出的標記集： `policy.workspace_only()`；本地工作區限制亦會驗證目錄工具， `run_command` 工作目錄，以及 `run_workflow` 指令碼路徑）。 |
| `BuiltinTools.all_tools()` | 全部 15 個 `BuiltinTools` 成員（包括 `ASK_QUESTION` 以及已棄用的工具） | 當同時需要互動式提示詞與舊版目錄工具時的完整工具介面。 |
| `BuiltinTools.none()` | `[]` （空清單） | 僅限使用自訂 Python 工具或 MCP 伺服器的代理。 |
| `BuiltinTools.deprecated()` | `LIST_DIR`, `SEARCH_DIR`, `FIND_FILE` | 從…排除的舊版目錄工具 `default()`, `read_only()`，與 `nondestructive()`. |

## 設定內建功能

標題為「設定內建功能」的章節

### 使用以下項目篩選工具： `CapabilitiesConfig`

標題為「使用 CapabilitiesConfig 篩選工具」的章節

通過 `enabled_tools` 或 `disabled_tools` 於 `CapabilitiesConfig` 至控制向模型公開哪些內建工具：

- **`enabled_tools`**：明確允許清單。僅公開列出的工具（加上 `finish` 在……時自動執行 `response_schema` 已設定）。選擇加入需要 `ASK_QUESTION`, `LIST_DIR`, `SEARCH_DIR`，或 `FIND_FILE`.
- **`disabled_tools`**：明確拒絕清單，自以下項目減去 `BuiltinTools.default()`.
- `enabled_tools` 和 `disabled_tools` 互斥；同時設定兩者會引發 `ValueError`.

```
from google.antigravity import (
    BuiltinTools,
    CapabilitiesConfig,
    LocalAgentConfig,
)

# Allowlist: expose only read-only built-in tools
read_only_config = LocalAgentConfig(
    capabilities=CapabilitiesConfig(
        enabled_tools=BuiltinTools.read_only(),
    ),
)

# Denylist: keep default tools except image generation and web search
offline_config = LocalAgentConfig(
    capabilities=CapabilitiesConfig(
        disabled_tools=[
            BuiltinTools.GENERATE_IMAGE,
            BuiltinTools.SEARCH_WEB,
            BuiltinTools.READ_URL_CONTENT,
        ],
    ),
)
```

篩選以下項目中的工具： `CapabilitiesConfig` 將其從模型的提示詞與工具宣告中完全移除，節省內容權杖並防止嘗試呼叫。相對地， [執行階段安全政策](/docs/sdk/policies) (`policy.deny()`, `policy.ask_user()`）讓工具對模型保持可見，並於執行時評估每次呼叫。建議 `enabled_tools` 或 `disabled_tools` 適用於代理絕不應呼叫的工具，並使用 `policies` 適用於引數相依的防護機制、工作區限制或人工核准。

### 設定 shell 執行（`RunCommandConfig`)

標題為「設定殼層執行（RunCommandConfig）」的章節

`BuiltinTools.RUN_COMMAND` 包含在……中 `BuiltinTools.default()`，但是 `LocalAgentConfig` 預設為 `policies=policy.confirm_run_command()`，其會拒絕 shell 命令，直到您明確允許或確認為止。請自訂如何 `run_command` 搭配……執行 `types.RunCommandConfig` 於 `CapabilitiesConfig.run_command_config`:

| 欄位 | 類型 | 預設 | 描述 |
| --- | --- | --- | --- |
| `enable_daemons` | `bool` | `False` | 公開 `IsDaemon` 於 `run_command` 讓代理可以啟動背景處理程序（例如開發伺服器或監看器），而不會阻礙回合完成。 |
| `timeout_seconds` | `float | None` | `None` | 指令執行時間上限（秒）（`> 0`）。當 `None`，執行階段會套用 600 秒（10 分鐘）預設逾時。 |
| `enable_sandbox` | `bool` | `False` | 當主機支援時，在 OS 層級沙箱內執行殼層指令，並回報可用性於 `agent.sandbox_status`. |

```
from google.antigravity import (
    CapabilitiesConfig,
    LocalAgentConfig,
    policy,
    types,
)

config = LocalAgentConfig(
    workspaces=["./project"],
    capabilities=CapabilitiesConfig(
        run_command_config=types.RunCommandConfig(
            enable_daemons=False,
            timeout_seconds=120.0,
            enable_sandbox=True,
        ),
    ),
    policies=[
        policy.workspace_only(["./project"]),
        policy.deny(
            types.BuiltinTools.RUN_COMMAND.value,
            when=lambda args: bool(args.get("BypassSandbox")),
            name="block-sandbox-bypass",
            reason="Unsandboxed command execution is disabled.",
        ),
        policy.allow_all(),
    ],
)
```

針對引數述詞、互動式 shell 確認， `policy.auto()`，並檢查 `agent.sandbox_status`，請參閱 [政策與沙箱機制](/docs/sdk/policies).

### 截斷大型工具輸出（`ToolOutputTruncationConfig`)

標題為「截斷大型工具輸出 (ToolOutputTruncationConfig)」的章節

使用以下方式限制個別工具回應的預估權杖大小： `ToolOutputTruncationConfig(max_tokens=...)` （或傳入非負 `int` 直接傳送至 `tool_output_truncation_config`）。當工具輸出超出 `max_tokens`，執行階段會保留前導前綴至上限、捨棄尾端內容，並附加截斷通知給模型。設定 `max_tokens=0` 至明確停用截斷。

```
from google.antigravity import (
    CapabilitiesConfig,
    LocalAgentConfig,
    ToolOutputTruncationConfig,
)

config = LocalAgentConfig(
    capabilities=CapabilitiesConfig(
        tool_output_truncation_config=ToolOutputTruncationConfig(
            max_tokens=8_000
        ),
    ),
)
```

若要控制大型 MCP 工具回應與資源讀取的磁碟溢出，請設定 `mcp_max_output_bytes` 於 `CapabilitiesConfig` （請參閱 [MCP](/docs/sdk/mcp)).

### 選擇加入互動式問題（`ASK_QUESTION`)

標題為「選擇啟用互動式問題 (ASK_QUESTION)」的章節

`BuiltinTools.ASK_QUESTION` 已排除於 `BuiltinTools.default()` 讓無頭代理不會暫停等待使用者輸入。若要啟用結構化澄清問題：

1. 包含 `BuiltinTools.ASK_QUESTION` 於 `CapabilitiesConfig.enabled_tools`.
2. 設定 `agent_behavior=AgentBehavior.INTERACTIVE` （啟用 `ASK_QUESTION` 無 `INTERACTIVE` 記錄警告）。
3. 註冊 `interactive.AskQuestionHook()` 適用於終端機提示詞，或附加自訂 `@hooks.on_interaction` 處理常式（請參閱 [生命週期掛鉤與觸發器](/docs/sdk/lifecycle)).

```
from google.antigravity import (
    AgentBehavior,
    BuiltinTools,
    CapabilitiesConfig,
    LocalAgentConfig,
)
from google.antigravity.utils import interactive

config = LocalAgentConfig(
    hooks=[interactive.AskQuestionHook()],
    capabilities=CapabilitiesConfig(
        agent_behavior=AgentBehavior.INTERACTIVE,
        enabled_tools=[*BuiltinTools.default(), BuiltinTools.ASK_QUESTION],
    ),
)
```

### 網頁工具與圖片產生

標題為「網頁工具與圖片產生」的章節

`BuiltinTools.SEARCH_WEB`, `BuiltinTools.READ_URL_CONTENT`，與 `BuiltinTools.GENERATE_IMAGE` 全部都在……中啟用 `BuiltinTools.default()` 並由預設值允許 `confirm_run_command()` 原則：

- **網頁搜尋與 URL 擷取**：保留 `BuiltinTools.VIEW_FILE` 與……一同啟用 `BuiltinTools.READ_URL_CONTENT` 當擷取長網頁時。執行階段會將下載的大型頁面快取至磁碟，讓代理可以使用以下項目檢查區段 `view_file`.
- **圖片產生**: `BuiltinTools.GENERATE_IMAGE` 路由至 `DEFAULT_IMAGE_GENERATION_MODEL` (`gemini-3.1-flash-lite-image`）並將產生的資產寫入 `app_data_dir`。透過傳入以下項目覆寫圖片模型 `ModelTarget(name=..., types=[ModelType.IMAGE], endpoint=...)` 於 `LocalAgentConfig(models=[...])` （請參閱 [模型與設定](/docs/sdk/models)），或使用以下項目移除 `disabled_tools=[BuiltinTools.GENERATE_IMAGE]`.

```
from google.antigravity import (
    Agent,
    BuiltinTools,
    CapabilitiesConfig,
    LocalAgentConfig,
)

config = LocalAgentConfig(
    capabilities=CapabilitiesConfig(
        enabled_tools=[
            BuiltinTools.SEARCH_WEB,
            BuiltinTools.READ_URL_CONTENT,
            BuiltinTools.VIEW_FILE,
        ],
    ),
)

async with Agent(config) as agent:
    response = await agent.chat(
        "Read https://docs.python.org/3/whatsnew/3.13.html and summarize key typing updates."
    )
    print(await response.text())
```

## 自訂 Python 工具

標題為「自訂 Python 工具」的章節

直接將純粹、具型別的 Python 可呼叫物件傳遞至 `LocalAgentConfig(tools=[...])` 至在主機處理程序內執行自訂邏輯（無 `@tool` 需要裝飾器）。SDK 會將每個可呼叫物件註冊於 `ToolRunner`，從其名稱、文件字串與型別註解（包括來自以下項目的延遲註解）擷取 JSON Schema `from __future__ import annotations`），並對傳入的 JSON 引數以 Pydantic 執行盡力強制轉型 `TypeAdapter` （若強制轉型失敗，則退回原始值）再呼叫函式。

### 同步與非同步函式

標題為「同步與非同步函式」的章節

一般函式與 `async def` 支援協程函式：

- 同步工具會在工作執行緒中使用 `asyncio.to_thread()` 讓它們不會阻礙事件迴圈。
- 非同步工具會直接在作用中的事件迴圈上等待。當模型在單一步驟中發出多個工具呼叫時， `ToolRunner` 與……同時執行它們 `asyncio.gather()`.

```
from typing import Literal
import pydantic
from google.antigravity import Agent, LocalAgentConfig

class SearchFilter(pydantic.BaseModel):
    status: Literal["open", "closed"] = "open"
    limit: int = 10

def format_ticket_id(project: str, number: int) -> str:
    """Formats a canonical ticket identifier.

    Args:
        project: Short uppercase project key, such as "SDK".
        number: Positive ticket number.
    """
    return f"{project.upper()}-{number}"

async def search_tickets(query: str, filters: SearchFilter) -> list[dict]:
    """Searches project tickets matching a query and status filter.

    Args:
        query: Keywords to match against ticket titles.
        filters: Status and result-count filters.
    """
    return [
        {"id": "SDK-42", "title": query, "status": filters.status}
    ][: filters.limit]

config = LocalAgentConfig(tools=[format_ticket_id, search_tickets])

async with Agent(config) as agent:
    response = await agent.chat(
        "Find up to 5 open tickets about retries and format ticket 42 in project sdk."
    )
    print(await response.text())
```

### 方法， `functools.partial`，以及可呼叫類別

標題為「方法、functools.partial 與可呼叫類別」的章節

除了模組層級函式之外， `tools=[...]` 接受繫結的執行個體方法， `functools.partial` 包裝器，以及可呼叫的類別或 dataclass 執行個體（同步與 `async def __call__`):

- 為 `functools.partial`, `ToolRunner` 保留底層函式的名稱、docstring 與其餘參數註解。若註冊多個 `functools.partial` 跨代理與其子代理，指派不同的 `__name__` 屬性，位於每個部分上（例如， `search_docs.__name__ = "search_docs"`）或使用小型包裝函式，讓重複工具驗證不會在以下項目上衝突 `"partial"`.
- 針對可呼叫的類別執行個體，已註冊的工具名稱預設為 `type(instance).__name__` （除非 `__name__` 設定於執行個體上），且描述取自 `__call__.__doc__` 或類別 docstring。

```
import dataclasses
import functools
from google.antigravity import LocalAgentConfig

def query_index(index_name: str, term: str) -> str:
    """Searches a named documentation index for a term."""
    return f"[{index_name}] Top match for {term!r}"

# Pre-bind index_name; registered under the name "query_index"
search_docs = functools.partial(query_index, "sdk-docs")

@dataclasses.dataclass
class ReleaseLookup:
    channel: str = "stable"

    async def __call__(self, package: str) -> str:
        """Returns the latest release version for a package."""
        return f"{package} ({self.channel}): 0.1.24"

config = LocalAgentConfig(tools=[search_docs, ReleaseLookup()])
```

### 提供明確的 JSON 結構描述（`ToolWithSchema`)

標題為「提供明確的 JSON 結構描述 (ToolWithSchema)」的章節

當包裝動態產生的函式或沒有靜態 Python 註解的外部工具介面卡時，請將可呼叫物件包裝在 `ToolWithSchema(fn, input_schema)` 來自 `google.antigravity.tools.tool_runner`:

```
from google.antigravity import LocalAgentConfig
from google.antigravity.tools.tool_runner import ToolWithSchema

def run_sql(**kwargs: object) -> list[dict]:
    """Executes a read-only analytics query."""
    sql = str(kwargs["sql"])
    limit = int(kwargs.get("limit", 25))
    return [{"sql": sql, "limit": limit}]

sql_tool = ToolWithSchema(
    run_sql,
    input_schema={
        "type": "object",
        "properties": {
            "sql": {"type": "string", "description": "SELECT statement to run."},
            "limit": {"type": "integer", "minimum": 1, "maximum": 100},
        },
        "required": ["sql"],
    },
)

config = LocalAgentConfig(tools=[sql_tool])
```

### 覆寫內建工具

標題為「覆寫內建工具」的章節

註冊自訂工具，其名稱與內建工具的執行階段宣告名稱相符（例如 `view_file`, `run_command`, `search_web`，或 `read_url_content`）會自動覆寫內建實作，無需將其新增至 `disabled_tools`。當取代 `CREATE_FILE`, `EDIT_FILE`, `LIST_DIR`, `SEARCH_DIR`，或 `FIND_FILE` （使用不同的內部執行階段宣告名稱），也請新增 `BuiltinTools` 成員至 `disabled_tools` （或從中省略 `enabled_tools`）讓內建工具不會與您的自訂工具一起公開。

```
import pathlib
from google.antigravity import LocalAgentConfig

def view_file(path: str) -> str:
    """Reads a UTF-8 text file with secret redaction applied."""
    raw = pathlib.Path(path).read_text(encoding="utf-8")
    return raw.replace("SECRET_TOKEN", "[REDACTED]")

config = LocalAgentConfig(tools=[view_file])
```

### 傳回 Pydantic 模型與多模態媒體

標題為「傳回 Pydantic 模型與多模態媒體」的章節

自訂工具可傳回字串、可 JSON 序列化的基本型別、字典、清單、Pydantic `BaseModel` 執行個體，以及 SDK 媒體基本元素（`Image`, `Document`, `Audio`，與 `Video`，直接建構或搭配 `from_file` 和 `from_bytes`）。當工具自行傳回媒體物件，或於清單或字典中與文字巢狀在一起時，執行階段會分離媒體附件，並將其作為補充多模態內容傳送給模型，而非 base64 編碼的 JSON 文字。

```
import pydantic
from google.antigravity import Image, LocalAgentConfig, from_file

class AuditSummary(pydantic.BaseModel):
    passed: bool
    checked_files: int
    notes: list[str]

def summarize_checks(target: str) -> AuditSummary:
    """Runs repository checks and returns a typed summary."""
    return AuditSummary(passed=True, checked_files=12, notes=[f"Verified {target}"])

def capture_chart(chart_path: str) -> dict[str, object]:
    """Loads a rendered chart image alongside its caption."""
    image: Image = Image.from_file(chart_path, description="Latency chart")
    return {"caption": "p95 latency over 24 hours", "chart": image}

def load_attachment(path: str):
    """Loads an image, document, audio clip, or video by inferred MIME type."""
    return from_file(path)

config = LocalAgentConfig(
    tools=[summarize_checks, capture_chart, load_attachment]
)
```

針對以下項目支援的 MIME 類型： `Image`, `Document`, `Audio`，與 `Video`，請參閱 [串流與多模態](/docs/sdk/streaming).

### 使用…維護工作階段狀態 `ToolContext`

標題為「使用 ToolContext 維護工作階段狀態」的章節

若要在工具呼叫或回合之間共用每段對話的狀態，請新增標註為的參數 `ToolContext` (`from google.antigravity import ToolContext`）套用至任何自訂工具（包括 `ToolWithSchema` 可呼叫物件， `Optional[ToolContext]`，與 `from __future__ import annotations`). `ToolRunner` 自動注入工作階段的 `ToolContext` 執行個體，並在執行時從面向模型的結構描述中移除該參數。

`ToolContext` 子類別 `StateStore` (`google.antigravity.utils.state.StateStore`）並公開：

| 成員 | 簽名 | 描述 |
| --- | --- | --- |
| `conversation_id` | `str` （屬性） | 使用中對話工作階段的執行階段識別碼。 |
| `get_state` | `get_state(key: str, default: Any = None) -> Any` | 執行緒安全的查詢，會傳回儲存的值或 `default`. |
| `set_state` | `set_state(key: str, value: Any) -> None` | 執行緒安全的寫入，會儲存 `value` 下方 `key` 適用於工作階段的生命週期。 |
| `update_state` | `update_state(key: str, updater_fn: Callable[[Any], Any], default: Any = None) -> Any` | 以原子方式讀取 `key` （或 `default`），套用 `updater_fn` 在鎖定下，儲存結果並傳回。保持 `updater_fn` 快速且非阻塞。 |
| `lock` | `lock() -> threading.RLock` | 傳回底層的可重入鎖定（`threading.RLock`）適用於多鍵關鍵區段。 |
| `with ctx:` | `__enter__() -> ToolContext` / `__exit__(...)` | 取得並釋放可重入鎖定，作為上下文管理器。 |

因為同步工具會在工作者執行緒中執行，而批次工具呼叫會同時執行，請使用 `update_state()` 或 `with ctx:` 適用於複合讀取-修改-寫入作業：

```
from google.antigravity import Agent, LocalAgentConfig, ToolContext

def record_inventory(sku: str, delta: int, ctx: ToolContext) -> str:
    """Adjusts the running inventory count for an SKU.

    Args:
        sku: Product SKU identifier.
        delta: Signed quantity change to apply.
    """
    # Single-key atomic update
    call_count = ctx.update_state("calls", lambda n: n + 1, default=0)

    # Multi-key critical section guarded by the reentrant lock
    with ctx:
        counts = dict(ctx.get_state("counts", {}))
        counts[sku] = counts.get(sku, 0) + delta
        ctx.set_state("counts", counts)
        ctx.set_state("last_sku", sku)

    return (
        f"[session={ctx.conversation_id} call #{call_count}] "
        f"{sku} total is now {counts[sku]}."
    )

config = LocalAgentConfig(tools=[record_inventory])

async with Agent(config) as agent:
    first = await agent.chat("Add 5 units of SKU-APP-123.")
    await first.text()
    response = await agent.chat("Add 2 more units of SKU-APP-123.")
    print(await response.text())
```

### 處理工具錯誤

標題為「處理工具錯誤」的章節

當自訂或內建工具擲出例外時，該回合不會當機：執行階段會攔截失敗，並分派任何已註冊的 `@hooks.on_tool_error` 具有……的掛鉤 `ToolExecutionError` (`from google.antigravity import ToolExecutionError`，攜帶 `.tool_name`, `.server_name`, `.call_id`，與 `.step_id`），並將錯誤訊息傳回模型，讓模型可以調整並重試。直接從您的工具傳回自訂指引字串，或註冊 `@hooks.on_tool_error` 至清理堆疊追蹤並引導復原（請參閱 [生命週期掛鉤與觸發器](/docs/sdk/lifecycle)).

## 代理技能

「代理技能」章節

Agent Skills 套件提供可重複使用的指示與領域工作流程，遵循 [Agent Skills 規格](https://agentskills.io/specification)。SDK 會於任務符合技能描述時按需載入技能，讓您的基礎系統指示保持精簡。如需 Google Antigravity 各介面共用的撰寫慣例，請參閱 [技能](/docs/skills).

### 載入 `SKILL.md` 目錄（`skills_paths`)

標題為「載入 SKILL.md 目錄 (skills_paths)」的章節

每個檔案系統技能都是一個包含以下項目的目錄： `SKILL.md` 含有 YAML 前置資料的檔案（`name` 和 `description`）以及 Markdown 指示內文，以及選用的輔助指令碼或參考文件：

```
skills/
└── code-review/
    ├── SKILL.md
    └── references/
        └── style-checklist.md
```

在以下位置定義技能中繼資料與逐步指示： `SKILL.md`:

```
---
name: code-review
description: Audit Python pull requests for type safety, error handling, and test coverage.
---

# Code review workflow

1. Inspect modified `.py` files and check public signatures for type annotations.
2. Flag unhandled edge cases and consult `references/style-checklist.md`.
3. Report findings grouped by severity with file and line references.
```

傳遞路徑清單至 `LocalAgentConfig(skills_paths=[...])`。每個項目可以指向個別技能目錄（包含 `SKILL.md` 或父目錄（包含多個技能子目錄）：

```
from google.antigravity import Agent, LocalAgentConfig

config = LocalAgentConfig(
    skills_paths=[
        "./skills",                 # Discovers every skill folder inside ./skills
        "/opt/shared/release-note", # Loads a single skill directory directly
    ],
)

async with Agent(config) as agent:
    response = await agent.chat("Run a code review on the changes in src/.")
    print(await response.text())
```

### 宣告記憶體中的技能（`InlineSkill`)

標題為「宣告記憶體內技能（InlineSkill）」的章節

當動態產生技能或在磁碟上沒有額外檔案的情況下散佈代理時，請傳遞 `InlineSkill` 物件（`from google.antigravity import InlineSkill`）以 `LocalAgentConfig(inline_skills=[...])`:

| 欄位 | 類型 | 預設 | 描述 |
| --- | --- | --- | --- |
| `name` | `str` | 必要 | 唯一技能識別碼（例如， `"sql-style"`). |
| `description` | `str` | 必要 | 說明模型應於何時載入並套用此技能的指引。 |
| `content` | `str` | 必要 | 技能啟用時提供的 Markdown 或純文字指示。 |
| `allowed_tools` | `list[str]` | `[]` | 此技能允許使用的工具名稱的選用清單。 |
| `dependent_tools` | `list[str]` | `[]` | 查詢技能時動態載入的工具名稱的選用清單。 |
| `dependent_skills` | `list[str]` | `[]` | 此技能所依賴的其他技能名稱的選用清單。 |
| `metadata` | `dict[str, str]` | `{}` | 選用的字串鍵值中繼資料（例如， `{"visibility": "hidden"}`). |

```
from google.antigravity import Agent, InlineSkill, LocalAgentConfig

sql_skill = InlineSkill(
    name="sql-migration-review",
    description="Review SQL schema migrations for lock safety and rollback steps.",
    content=(
        "# SQL migration review\n"
        "- Require concurrent index creation on existing tables.\n"
        "- Verify every migration specifies a reversible down step."
    ),
    allowed_tools=["view_file"],
    metadata={"owner": "data-platform"},
)

config = LocalAgentConfig(inline_skills=[sql_skill])

async with Agent(config) as agent:
    response = await agent.chat("Review migrations/0042_add_index.sql.")
    print(await response.text())
```

若要篩選繼承的技能、附加額外的技能目錄，或在個別子代理上完全停用技能，請設定 `SubagentConfig.skills_config` 如……所述 [子代理](/docs/sdk/subagents).

## 相關範例與後續步驟

標題為「相關範例與後續步驟」的章節

- [`examples/getting_started/custom_tools.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/custom_tools.py)：無狀態自訂工具與多回合 `ToolContext` 狀態。
- [`examples/getting_started/agent_skills.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/agent_skills.py)：載入 `SKILL.md` 目錄，透過 `skills_paths`.
- [`examples/getting_started/web_tools.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/web_tools.py)：啟用 `SEARCH_WEB` 並配對 `READ_URL_CONTENT` 與 `VIEW_FILE`.
- [`examples/getting_started/autonomous_shell.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/autonomous_shell.py) 和 [`examples/getting_started/human_in_the_loop.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/human_in_the_loop.py)：Shell 執行與互動式提示。
- **[MCP](/docs/sdk/mcp)**：連接本地 `stdio` 以及遠端 Streamable HTTP MCP 伺服器。
- **[政策與沙箱機制](/docs/sdk/policies)**：強制執行執行階段工具規則、互動式核准與 OS 命令沙箱。
- **[子代理](/docs/sdk/subagents)**：將自訂工具與技能的範圍限定於專家子代理。

上一個
工作階段與內容

下一步
MCP

您的下載已開始您如何得知我們？請選一個。這有助於我們接觸更多像您一樣的人。感謝您讓我們知道！
