政策與沙箱機制 - Antigravity SDK
sdk
Antigravity SDK
Antigravity SDK
政策與沙箱機制 - Antigravity SDK Antigravity SDK Antigravity SDK
Antigravity SDK
# 政策與沙箱機制

標題為「政策與沙箱」的章節

控制代理可執行哪些工具、要求敏感操作須經人工確認，並以 OS 層級沙箱限制 shell 指令。在內建工具、自訂 Python 工具之間使用宣告式政策作為執行階段防護機制， [MCP 伺服器](/docs/sdk/mcp)，與 [子代理](/docs/sdk/subagents)，並與其配對 `RunCommandConfig(enable_sandbox=True)` 適用於縱深防禦。

## 預設安全狀態

標題為「預設安全狀態」的章節

`LocalAgentConfig`, `LiteRTAgentConfig`，與 `LocalOpenAIAgentConfig` 隨附保守的預設值：

- **殼層指令預設遭到拒絕**: `policies` 預設為 `policy.confirm_run_command()`，其會封鎖 `run_command` 並核准所有其他已啟用的工具（包括檔案讀取與編輯、網頁工具、自訂 Python 工具、MCP 工具與子代理）。
- **工作區路徑包含已啟用**：工作區路徑操作（檔案與目錄工具， `run_command` 工作目錄，以及 `run_workflow` 指令碼路徑）的作用範圍為 `workspaces` （預設為 `[os.getcwd()]`，加上 `app_data_dir`，已設定 `skills_paths`，以及 OS 暫存目錄）搭配 `..` 以及符號連結解析，以及工作區內的敏感檔案（例如 `.env` 檔案並寫入 `.git`）需要確認（在預設情況下會自動拒絕 `confirm_run_command()` 當未提供核准處理常式時）。如需 `@hooks.pre_tool_call_decide` 掛鉤與已記錄的 `Step.tool_calls`, `ToolCall.canonical_path` 也會摺疊 `.` 和 `..` 區段。
- **啟動安全防護**：若寫入工具或 MCP 伺服器處於作用中，且您傳入空的 `policies=[]` 不註冊 `PreToolCallDecideHook`，進入 `async with Agent(config)` 引發 `ValueError`.
- **子代理繼承**：根代理上設定的政策亦會強制執行其內部的每個工具呼叫 [子代理](/docs/sdk/subagents) 和 [工作流程](/docs/sdk/workflows) 軌跡。

### 移除工具與拒絕呼叫的比較

標題為「移除工具與拒絕呼叫的比較」的章節

您可以根據模型是否應看到工具定義，在兩個不同層級限制工具：

| 機制 | 圖層 | 模型可見 | 適用於 |
| --- | --- | --- | --- |
| `CapabilitiesConfig.enabled_tools` / `disabled_tools` | 工作階段設定 | 否（已從提示詞中移除） | 代理絕不需要的工具，可節省內容權杖並防止嘗試呼叫。 |
| `policy.deny()` / `policy.ask_user()` | 執行階段掛鉤評估 | 是（按每次呼叫拒絕或設限） | 針對引數的條件檢查、互動式確認，或傳回特定拒絕原因。 |

請參閱 [工具與技能](/docs/sdk/tools) 供 `CapabilitiesConfig` 和 `BuiltinTools` 預設集。

## 匯入

標題為「匯入」的章節

從頂層匯入政策建構器與預設： `google.antigravity.policy` 套件：

```
from google.antigravity import policy
```

`google.antigravity.policy` 匯出 `allow`, `allow_all`, `ask_user`, `auto`, `AutoPolicy`, `confirm_run_command`, `Decision`, `deny`, `deny_all`, `Policy`, `safe_defaults`，與 `workspace_only`.

針對低階掛鉤接線與型別別名（`enforce`, `flatten_policies`, `Predicate`，與 `AskUserHandler`），自以下項目匯入 `google.antigravity.hooks.policy`:

```
from google.antigravity.hooks.policy import (
    AskUserHandler,
    Predicate,
    enforce,
    flatten_policies,
)
```

傳遞單一… `Policy` 執行個體或巢狀政策清單，傳遞至 `LocalAgentConfig(policies=[...])`。SDK 會自動展平巢狀序列。

## 政策規則建構器

標題為「政策規則建構器」的章節

每條規則都會產生凍結的 `Policy` dataclass（`tool`, `decision`, `when`, `ask_user`, `name`, `reason`）搭配 `Decision` 列舉結果（`Decision.APPROVE`, `Decision.DENY`，或 `Decision.ASK_USER`):

| 建置者 | 簽名 | 描述 |
| --- | --- | --- |
| `policy.allow` | `allow(tool, mcp_tools=None, *, when=None, name="")` | 核准相符的呼叫（`Decision.APPROVE`）。傳回 `Policy` 適用於工具字串或 `list[Policy]` 適用於 MCP 伺服器設定。 |
| `policy.deny` | `deny(tool, mcp_tools=None, *, when=None, name="", reason="")` | 封鎖相符的呼叫（`Decision.DENY`）並傳回 `reason` （或預設政策訊息）傳送給模型。 |
| `policy.ask_user` | `ask_user(tool, mcp_tools=None, *, handler=None, when=None, name="", reason="")` | 提示詞 `handler` (`Decision.ASK_USER`）執行前。於以下情況時核准 `handler` 傳回 `True` 並在……時拒絕 `False` （提供非`None` `handler`；省略它會在本地設定上於執行階段自動拒絕，並引發 `ValueError` 於 `enforce()`). |

The `tool` 目標接受確切的內建工具名稱（例如 `types.BuiltinTools.VIEW_FILE.value` 或 `"run_command"`），精確的自訂 Python 工具函式名稱， `"*"` 適用於所有工具，或一個 `types.BaseMcpServerConfig` 執行個體（適用於伺服器範圍的 `server/*` 或依工具制定的規則；一般 glob 或 regex 模式不會被解譯）。傳遞 `policies=[...]` 取代預設 `confirm_run_command()`，且未相符的工具呼叫在有明確規則而無萬用字元備援時會預設拒絕（拒絕）。

```
import asyncio
from google.antigravity import Agent, LocalAgentConfig, policy, types

def approve_shell(tool_call: types.ToolCall, reason: str = "") -> bool:
    print(f"Confirm {tool_call.name}: {tool_call.args} ({reason})")
    return False

async def main() -> None:
    config = LocalAgentConfig(
        policies=[
            policy.deny_all(),
            policy.allow(types.BuiltinTools.VIEW_FILE.value),
            policy.allow(types.BuiltinTools.SEARCH_WEB.value),
            policy.ask_user(
                types.BuiltinTools.RUN_COMMAND.value,
                handler=approve_shell,
                name="confirm-shell",
                reason="Shell commands require explicit review.",
            ),
        ],
    )
    async with Agent(config) as agent:
        response = await agent.chat("Inspect the README in this directory.")
        print(await response.text())

if __name__ == "__main__":
    asyncio.run(main())
```

### MCP 伺服器政策多載

標題為「MCP 伺服器政策多載」的章節

`allow`, `deny`，與 `ask_user` 已多載以接受 MCP 伺服器設定物件（`types.McpStdioServer` 或 `types.McpStreamableHttpServer`）以及選用的 `mcp_tools` 工具名稱序列（`list[str]` 或 `tuple[str, ...]`，並非單一字串）：

- 省略 `mcp_tools` 至產生伺服器層級的前置詞規則（`"server_name/*"`).
- 通過 `mcp_tools=["tool_a", "tool_b"]` 至產生特定規則（`"server_name/tool_a"`, `"server_name/tool_b"`).

```
from google.antigravity import LocalAgentConfig, policy, types

db_server = types.McpStdioServer(
    name="analytics_db",
    command="python3",
    args=["db_mcp_server.py"],
    force_all_tools_eager=True,  # Needed when deny_all() blocks view_file
)

config = LocalAgentConfig(
    mcp_servers=[db_server],
    policies=[
        policy.deny_all(),
        policy.allow(db_server),
        policy.deny(
            db_server,
            ["drop_table", "truncate_table"],
            reason="Destructive schema operations are blocked.",
        ),
        policy.ask_user(
            db_server,
            ["run_migration"],
            handler=my_approval_handler,
        ),
    ],
)
```

因為特定規則的優先順序高於伺服器前置詞規則， `drop_table` 遭到拒絕，且 `run_migration` 即使…仍需要確認 `policy.allow(db_server)` 核准其餘的 `analytics_db`.

### 搭配以下項目的條件述詞： `when`

標題為「使用 when 的條件述詞」的章節

傳遞一個 `when` 述詞，可根據執行階段呼叫引數限制規則。述詞可以是同步或 `async` 傳回……的函式 `bool`，並支援三種參數樣式：

1. **引數字典（預設）**：接收 `tool_call.args` 為 `dict[str, Any]` 當未標註或標註為 `dict`.
2. **型別化的 Pydantic 模型**：使用以下項目註解第一個參數 `pydantic.BaseModel` 子類別，用於驗證與剖析 `tool_call.args` 在檢查欄位之前。
3. **完整 `ToolCall`**：使用以下項目註解第一個參數 `types.ToolCall` 檢查 `name`, `args`，與 `server_name` （於本地代理設定上， `canonical_path`, `id`，與 `step_id` 是 `None` 在動態政策內部 `when` 和 `ask_user` 回呼；直接從……正規化路徑項目 `call.args`).

```
import os
import pydantic
from google.antigravity import LocalAgentConfig, policy, types

class RunCommandArgs(pydantic.BaseModel):
    command_line: str = pydantic.Field(
        validation_alias=pydantic.AliasChoices("command_line", "CommandLine")
    )

def blocks_destructive_rm(args: RunCommandArgs) -> bool:
    return "rm " in f"{args.command_line} "

async def touches_secret_file(call: types.ToolCall) -> bool:
    raw = (
        call.args.get("TargetFile")
        or call.args.get("AbsolutePath")
        or call.args.get("file_path")
        or call.args.get("path")
        or ""
    )
    path = os.path.normpath(str(raw)) if raw else ""
    return path.endswith((".env", ".pem", ".key"))

config = LocalAgentConfig(
    policies=[
        policy.allow(types.BuiltinTools.VIEW_FILE.value),
        policy.allow(types.BuiltinTools.EDIT_FILE.value),
        policy.allow(types.BuiltinTools.RUN_COMMAND.value),
        policy.allow(types.BuiltinTools.READ_URL_CONTENT.value),
        # Dict predicate (specific deny overrides the allow rule above)
        policy.deny(
            types.BuiltinTools.READ_URL_CONTENT.value,
            when=lambda args: "internal.example" in str(args.get("Url", "")),
            name="block-internal-urls",
        ),
        # Typed Pydantic predicate
        policy.deny(
            types.BuiltinTools.RUN_COMMAND.value,
            when=blocks_destructive_rm,
            name="block-rm",
            reason="File deletion commands are prohibited.",
        ),
        # Full ToolCall async predicate (normalizes TargetFile from call.args)
        policy.deny(
            types.BuiltinTools.EDIT_FILE.value,
            when=touches_secret_file,
            name="protect-secrets",
            reason="Credential files cannot be modified.",
        ),
    ],
)
```

## 內建政策預設

標題為「內建政策預設值」的章節

使用內建預設函式設定常見的安全防護設定，無需逐一列舉每個工具：

| 預設集 | 傳回 | 行為 |
| --- | --- | --- |
| `policy.confirm_run_command(handler=None)` | `list[Policy]` | 本機代理設定的預設值。允許所有搭配以下項目的工具： `"*"` 同時拒絕 `run_command` （當 `handler` 是 `None`）或提示 `handler` 於 `run_command` （提供時）。 |
| `policy.safe_defaults(handler)` | `list[Policy]` | 允許唯讀工具（`view_file`, `read_url_content`, `schedule`, `finish`，加上舊版 `list_directory`, `search_directory`, `find_file`）以及提示詞 `handler` 與 `ask_user("*")` 適用於其他所有項目。 |
| `policy.workspace_only(workspaces)` | `list[Policy]` | 與…搭配使用時，保留原生執行階段工作區路徑的包含範圍 `policy.allow_all()` （傳入 `config.workspaces`；限制一律強制執行 `config.workspaces` 加上 `app_data_dir`，已設定的技能路徑，以及跨檔案／目錄工具的 OS 暫存目錄， `run_command` 工作目錄，以及 `run_workflow` 指令碼，且本身不會授予允許規則）。 |
| `policy.deny_all()` | `Policy` | 等同於 `deny("*", name="deny_all")`。搭配特定 `allow()` 和 `ask_user()` 適用於嚴格 allowlist 態勢的規則。 |
| `policy.allow_all()` | `Policy` | 等同於 `allow("*", name="allow_all")`。無需確認即可核准每個工具呼叫，包括 `run_command`. |

## 自動化安全評估（`policy.auto`)

標題為「自動化安全性評估（policy.auto）」的章節

`policy.auto()` 傳回 `AutoPolicy` 會在執行與網路工具（`run_command` 和 `read_url_content`），同時保持內建工作區路徑限制作用中，且（當作為唯一政策使用時）允許未評估的工作區與自訂工具而不提示：

```
def auto(
    *,
    name: str = "auto",
    handler: AskUserHandler | None = None,
    model: str | None = None,
) -> AutoPolicy: ...
```

- **無頭模式（`handler=None`)**：標示的工具呼叫會自動拒絕（`Decision.DENY`）。透過以下項目啟動時 `run_interactive_loop()`，無處理常式的 `policy.auto()` 會升級為提示，內容為 `interactive.ask_user_handler`.
- **互動式或自訂審查（`handler=...`)**：標示的呼叫會呼叫 `handler(tc, reason)` (`Decision.ASK_USER`），傳遞待處理的 `types.ToolCall` 以及一個 `reason: str` 說明觸發審查的安全風險。處理常式可以是同步或非同步，並接受 `(tc)` 或 `(tc, reason="")`.
- **評估模型（`model=...`)**：可選擇覆寫用於安全性評估的 Gemini 模型識別碼。請保留 `None` 至使用執行階段預設值。
- **單一規則限制**：最多包含一個 `policy.auto()` 每個設定的規則；傳遞多個 `AutoPolicy` 規則會引發 `ValueError`。單獨使用（`policies=[policy.auto(...)]`），原生工作區路徑限制會自動保持作用中，未評估的工具會被允許；若您結合 `policy.auto()` 搭配其他明確規則（包括 `policy.workspace_only(workspaces)`），也請包含萬用字元備援，例如 `policy.allow_all()` （包含 `policy.workspace_only(workspaces)`）或明確 `allow()` 規則，使未評估的工具不會以 fail closed 收場。

```
from google.antigravity import Agent, LocalAgentConfig, policy, types
from google.antigravity.utils import interactive

workspaces = ["/abs/path/to/project"]

config = LocalAgentConfig(
    workspaces=workspaces,
    policies=[
        policy.auto(handler=interactive.ask_user_handler),
    ],
    hooks=[interactive.AskQuestionHook()],
    capabilities=types.CapabilitiesConfig(
        agent_behavior=types.AgentBehavior.INTERACTIVE,
        enabled_tools=[
            *types.BuiltinTools.default(),
            types.BuiltinTools.ASK_QUESTION,
        ],
    ),
)
```

## 政策評估優先順序

標題為「政策評估優先順序」的章節

無論規則出現的順序為何 `policies=[...]`，本地執行階段會優先強制執行內建工作區路徑限制（除非獨立設定停用） `policy.allow_all()` 無 `policy.workspace_only()`）接著依目標特定性與安全性結果將規則分組。在同一優先順序層級內，規則會依宣告順序評估， **第一個相符的規則獲勝** （短路求值），且任何未符合規則的呼叫在有明確規則時皆會被拒絕（預設拒絕）：

| 優先順序 | 範圍 | 決策 | 範例 |
| --- | --- | --- | --- |
| 1（最高） | 特定工具或 `server/tool` | `DENY` | `policy.deny("run_command", when=...)`, `policy.deny(mcp_cfg, ["drop_table"])` |
| 2 | 特定工具或 `server/tool` | `ASK_USER` | `policy.ask_user("edit_file", handler=..., when=...)` |
| 3 | 特定工具或 `server/tool` | `APPROVE` | `policy.allow("view_file")`, `policy.allow(mcp_cfg, ["query"])` |
| 4 | MCP 伺服器前置詞（`server/*`) | `DENY` | `policy.deny(mcp_cfg)` |
| 5 | MCP 伺服器前置詞（`server/*`) | `ASK_USER` | `policy.ask_user(mcp_cfg, handler=...)` |
| 6 | MCP 伺服器前置詞（`server/*`) | `APPROVE` | `policy.allow(mcp_cfg)` |
| *自動* | 已評估的執行／網路工具（`run_command`, `read_url_content`) | `DENY` / `ASK_USER` / `APPROVE` | `policy.auto(handler=...)` （在特定與伺服器前綴規則之後執行；未評估的工具繼續套用全域萬用字元，或於以下情況時允許 `policy.auto()` 是唯一政策） |
| 7 | 全域萬用字元（`*`) | `DENY` | `policy.deny_all()`, `policy.deny("*")` |
| 8 | 全域萬用字元（`*`) | `ASK_USER` | `policy.ask_user("*", handler=...)` |
| 9（最低） | 全域萬用字元（`*`) | `APPROVE` | `policy.allow_all()`, `policy.allow("*")` |

靜態規則（無 `when` 述詞，而非 `ASK_USER`）直接於本地執行階段內評估，無需 IPC 來回。動態規則（具有 `when`, `ask_user`，或 `AutoPolicy` 處理常式）回呼至您的 Python 處理程序。

## 互動式核准與低階強制執行

標題為「互動式核准與低階強制執行」的章節

### 終端機確認公用程式

標題為「終端機確認公用程式」的章節

`google.antigravity.utils.interactive` 提供開發階段的終端機輔助函式，適用於人機協作工作流程（顯示的工具名稱與引數會經過 ANSI 與控制字元清理）：

- `await run_interactive_loop(config, agent_class=Agent)`：啟動終端機 REPL（`exit`, `quit`，或 Ctrl + C 至停止）會自動附加 `AskQuestionHook`，設定 `AgentBehavior.INTERACTIVE` （包括 `BuiltinTools.ASK_QUESTION` 於 `capabilities.enabled_tools` 如果您希望代理呼叫……，也一樣 `ask_question`），將無條件項目升級 `deny("run_command")` 規則（包括預設 `confirm_run_command()`）以 `ask_user("run_command", handler=ask_user_handler)`，並將無處理常式的項目升級 `policy.auto()` 要使用的規則 `ask_user_handler`.
- `await ask_user_handler(tc: ToolCall, reason: str = "") -> bool`：內建 `AskUserHandler` 會列印工具名稱、可選的安全 `reason`，以及引數，然後提示 `Allow execution? (y/n) [n]:` 使用非阻礙式 `async_input()`.
- `ToolConfirmationHook`: `PreToolCallDecideHook` 子類別，您可以傳遞給 `hooks=[ToolConfirmationHook()]` 至在每次工具呼叫時直接透過以下位置提示 [掛鉤](/docs/sdk/lifecycle) 管線。

```
import asyncio
from google.antigravity import LocalAgentConfig, policy
from google.antigravity.utils import interactive

config = LocalAgentConfig(
    policies=policy.safe_defaults(handler=interactive.ask_user_handler),
)

if __name__ == "__main__":
    asyncio.run(interactive.run_interactive_loop(config))
```

### 低階 `enforce()` 掛鉤工廠

標題為「低階 enforce() 掛鉤工廠」的章節

直接在第 2 層上建置時（`Conversation` 和 `HookRunner`）而非 `Agent`，將政策清單轉換為 `PreToolCallDecideHook` 與 `google.antigravity.hooks.policy.enforce`:

```
from google.antigravity import policy
from google.antigravity.hooks.hook_runner import HookRunner
from google.antigravity.hooks.policy import enforce

policy_hook = enforce(
    [
        policy.deny_all(),
        policy.allow("view_file"),
        policy.ask_user("run_command", handler=my_approval_handler),
    ],
    # Required whenever any rule targets an MCP server ("server/*" or "server/tool"):
    mcp_servers=None,
)

hook_runner = HookRunner(hooks=[policy_hook])
```

`enforce()` 在建構時驗證每個 `ASK_USER` 規則具有非`None` `handler` 以及該 `mcp_servers` 只要存在 MCP 範圍規則就會提供，引發 `ValueError` 否則。包含 `policy.deny_all()` 使用時 `enforce()` 作為允許清單（獨立的 `enforce()` 允許未比對的呼叫、忽略 `policy.auto()` 規則，且不強制執行原生 `workspace_only()` 路徑檢查）。

## OS 層級指令沙箱

標題為「作業系統層級指令沙箱」的章節

政策決定是否 `run_command` 獲准執行；OS 層級沙箱會限制已核准的殼層指令可存取的主機檔案系統與系統介面。請設定 `run_command` 行為，搭配 `types.RunCommandConfig` 於 `CapabilitiesConfig.run_command_config` （子代理繼承 `enable_sandbox` 和 `enable_daemons` 來自根代理，而 `SubagentCapabilities.run_command_config` 可以覆寫每個子代理的 `timeout_seconds`):

| 欄位 | 類型 | 預設 | 描述 |
| --- | --- | --- | --- |
| `enable_sandbox` | `bool` | `False` | 執行 `run_command` 在主機環境支援時，於 OS 層級命令沙箱內呼叫。 |
| `enable_daemons` | `bool` | `False` | 公開 `IsDaemon=True` 於 `run_command` 讓代理可以啟動在單一命令呼叫之後仍持續存在的背景伺服器或監看器。 |
| `timeout_seconds` | `float | None` | `None` | 指令執行時間上限（秒）（`> 0`）。當 `None`，使用以下項目的執行階段預設值 `600` 秒（10 分鐘）。 |

### 在執行階段驗證沙箱強制執行

標題為「在執行階段驗證沙箱強制執行」的章節

檢查 `agent.sandbox_status` （也 `agent.conversation.sandbox_status`）進入工作階段後驗證主機如何強制執行命令沙箱：

- **預檢時無法使用**：當主機預檢檢查偵測到無法強制執行 OS 層級沙箱時（例如不具備無特權使用者命名空間的 Linux，或不具備處理程序安全性環境的 Windows 組建），SDK 會記錄啟動警告並設定 `SandboxStatus(available=False, unavailable_reason="...")`.
- **Linux、macOS 與 Windows 後端**：沙箱初始化失敗（包括受限容器，其中預檢會回報 `available=True` 但命名空間或掛載系統呼叫遭到封鎖）會使……失敗 `run_command` 呼叫，而非在無沙箱的情況下默默執行。
- **無操作平台**：具備 no-op 沙箱後端的平台會執行 `run_command` 不使用作業系統沙箱。

以下設定會啟用命令沙箱、驗證 `sandbox_status`，並拒絕 `BypassSandbox` 請求：

```
import asyncio
from google.antigravity import (
    Agent,
    CapabilitiesConfig,
    LocalAgentConfig,
    policy,
    types,
)

async def main() -> None:
    workspaces = ["/abs/path/to/project"]
    config = LocalAgentConfig(
        workspaces=workspaces,
        capabilities=CapabilitiesConfig(
            run_command_config=types.RunCommandConfig(
                enable_sandbox=True,
                timeout_seconds=120,
                enable_daemons=False,
            ),
        ),
        # Permit sandboxed commands while blocking BypassSandbox and confining paths
        policies=[
            policy.workspace_only(workspaces),
            policy.deny(
                types.BuiltinTools.RUN_COMMAND.value,
                when=lambda args: bool(args.get("BypassSandbox")),
                name="block-sandbox-bypass",
                reason="Unsandboxed command execution is disabled.",
            ),
            policy.allow_all(),
        ],
    )

    async with Agent(config) as agent:
        status = agent.sandbox_status
        if status is not None and not status.available:
            raise RuntimeError(
                f"OS sandbox unavailable: {status.unavailable_reason}"
            )

        response = await agent.chat("Run pytest and summarize any failures.")
        print(await response.text())

if __name__ == "__main__":
    asyncio.run(main())
```

`agent.sandbox_status` 傳回 `None` 在工作階段進入……之前 `async with Agent(config)` 或後端未回報沙箱狀態時。結合 `enable_sandbox=True` 搭配明確的 `policy.deny()`, `policy.ask_user()`，或 `policy.auto()` 規則，而非仰賴 `allow_all()` 單獨用於不受信任的環境。

## 後續步驟

「後續步驟」章節

- **[生命週期掛鉤與觸發器](/docs/sdk/lifecycle)**：使用以下項目重寫工具引數 `@hooks.pre_tool_call_decide`，以以下項目稽核結果 `@hooks.post_tool_call`，並處理 `ask_question` 提示詞。
- **[工具與技能](/docs/sdk/tools)**：透過以下項目控制模型可見的內建工具與輸出截斷 `CapabilitiesConfig`.
- **[可觀察性、評估與錯誤](/docs/sdk/observability)**：使用 OpenTelemetry 追蹤工具執行，並強制執行權杖與呼叫預算。
- **[範例](/docs/sdk/examples)**：執行 [`policies.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/policies.py), [`sandboxing.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/sandboxing.py)，與 [`auto_policy_cli.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/deep_dives/auto_policy_cli.py) 來自 SDK 存放區。

上一個
生命週期掛鉤與觸發器

下一步
可觀察性、評估與錯誤

您的下載已開始您如何得知我們？請選一個。這有助於我們接觸更多像您一樣的人。感謝您讓我們知道！
