MCP - Antigravity SDK
sdk
Antigravity SDK
Antigravity SDK
MCP - Antigravity SDK Antigravity SDK Antigravity SDK
Antigravity SDK
# MCP

標題為「MCP」的章節

連接外部 [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) 伺服器至您的 Antigravity SDK 代理，同時搭配內建工具與自訂 Python 函式。傳入一或多個 `types.McpStdioServer` 或 `types.McpStreamableHttpServer` 項目至 `mcp_servers=[...]` 於 `LocalAgentConfig` （或本地模型設定 `LiteRTAgentConfig` 和 `LocalOpenAIAgentConfig`).

## 連接 MCP 伺服器

標題為「連線 MCP 伺服器」的章節

這兩個 MCP 設定類別都是從以下位置匯出的： `google.antigravity.types` （定義為以下項目的子類別 `types.BaseMcpServerConfig`，搭配聯集別名 `types.McpServerConfig = McpStdioServer | McpStreamableHttpServer`）。每個伺服器都需要唯一的 `name` 相符 `^[a-zA-Z0-9_-]+$` （僅限字母、數字、底線與連字號）。

### 本機 `stdio` 伺服器（`McpStdioServer`)

標題為「本機 stdio 伺服器 (McpStdioServer)」的章節

使用 `types.McpStdioServer` 當執行階段應產生並管理本機 MCP 伺服器子程序，並透過標準輸入與輸出進行通訊時。環境變數中的 `env` 會合併至衍生的子程序環境中，且子程序會在……時自動關閉 `async with Agent(config)` 工作階段結束。

```
import asyncio
import os
from google.antigravity import Agent, LocalAgentConfig, types

sqlite_server = types.McpStdioServer(
    name="sqlite_explorer",
    command="npx",
    args=["-y", "@example/sqlite-mcp-server"],
    env={"SQLITE_DB_PATH": os.path.abspath("./data/app.db")},
    timeout_seconds=30,
)

config = LocalAgentConfig(mcp_servers=[sqlite_server])

async def main() -> None:
    async with Agent(config) as agent:
        response = await agent.chat(
            "List the tables in the database and count active users."
        )
        print(await response.text())

if __name__ == "__main__":
    asyncio.run(main())
```

### 遠端可串流 HTTP 伺服器（`McpStreamableHttpServer`)

標題為「遠端可串流 HTTP 伺服器 (McpStreamableHttpServer)」的章節

使用 `types.McpStreamableHttpServer` 至連線至透過 Streamable HTTP 託管或本機迴路 MCP 服務。請在以下位置傳遞不記名權杖、API 金鑰或自訂路由中繼資料 `headers`，並以以下項目限制已繫結的伺服器連線與工具清單等待 `timeout_seconds`:

```
import os
from google.antigravity import Agent, LocalAgentConfig, types

issue_tracker = types.McpStreamableHttpServer(
    name="issue-tracker",
    url="https://mcp.example.com/mcp",
    headers={
        "Authorization": f"Bearer {os.environ['ISSUE_TRACKER_TOKEN']}",
        "X-Client-Env": "production",
    },
    timeout_seconds=20,
)

config = LocalAgentConfig(mcp_servers=[issue_tracker])

async with Agent(config) as agent:
    response = await agent.chat("Summarize open P1 issues assigned to the SDK team.")
    print(await response.text())
```

您可以合併多個 `McpStdioServer` 和 `McpStreamableHttpServer` 同一組中的項目 `mcp_servers` 清單，前提是每部伺服器都有不同的 `name`.

## 設定參考

標題為「設定參考資料」的章節

### `types.McpStdioServer`

標題為「types.McpStdioServer」的章節

| 參數 | 類型 | 預設 | 描述 |
| --- | --- | --- | --- |
| `name` | `str` | 必要 | 與以下項目相符的唯一伺服器識別碼 `^[a-zA-Z0-9_-]+$`. |
| `command` | `str` | 必要 | 用於啟動子程序的可執行檔路徑或指令名稱。 |
| `args` | `list[str]` | `[]` | 傳遞給以下項目的命令列引數： `command`. |
| `env` | `dict[str, str] | None` | `None` | 已合併到所產生子程序環境中的環境變數。 |
| `type` | `Literal["stdio"]` | `"stdio"` | 傳輸鑑別子（固定為 `"stdio"`). |
| `timeout_seconds` | `int | None` | `None` | 連接伺服器並列出其工具的選用逾時（秒）（預設為 `300` 秒（當 `None`). |
| `enabled_tools` | `list[str] | None` | `None` | 要從此伺服器公開的工具名稱明確允許清單。與以下項目互斥： `disabled_tools`. |
| `disabled_tools` | `list[str] | None` | `None` | 要從此伺服器隱藏的工具名稱明確拒絕清單。與以下項目互斥： `enabled_tools`. |
| `force_all_tools_eager` | `bool` | `False` | 何時 `True`，將此伺服器的所有作用中工具宣告急切地載入模型提示詞，而非針對隨選載入撰寫個別工具結構描述。 |

### `types.McpStreamableHttpServer`

標題為「types.McpStreamableHttpServer」的章節

| 參數 | 類型 | 預設 | 描述 |
| --- | --- | --- | --- |
| `name` | `str` | 必要 | 與以下項目相符的唯一伺服器識別碼 `^[a-zA-Z0-9_-]+$`. |
| `url` | `str` | 必要 | 可串流 HTTP 端點網址（例如 `"https://example.com/mcp"`). |
| `headers` | `dict[str, str] | None` | `None` | 隨連線請求傳送的選用 HTTP 標頭（例如 `Authorization`). |
| `timeout` | `float` | `30.0` | HTTP 要求逾時（秒）（不會由本機代理設定轉送；請設定 `timeout_seconds` 改為）。 |
| `sse_read_timeout` | `float` | `300.0` | SSE 回應串流的閒置等待時間上限（秒）（本機代理設定不會轉送；請設定 `timeout_seconds` 改為）。 |
| `terminate_on_close` | `bool` | `True` | 關閉時的工作階段終止旗標（本機代理設定不會轉送）。 |
| `type` | `Literal["http"]` | `"http"` | 傳輸鑑別子（固定為 `"http"`). |
| `timeout_seconds` | `int | None` | `None` | 連接伺服器並列出其工具的選用逾時（秒）（預設為 `300` 秒（當 `None`). |
| `enabled_tools` | `list[str] | None` | `None` | 要從此伺服器公開的工具名稱明確允許清單。與以下項目互斥： `disabled_tools`. |
| `disabled_tools` | `list[str] | None` | `None` | 要從此伺服器隱藏的工具名稱明確拒絕清單。與以下項目互斥： `enabled_tools`. |
| `force_all_tools_eager` | `bool` | `False` | 何時 `True`，將此伺服器的所有作用中工具宣告急切地載入模型提示詞，而非針對隨選載入撰寫個別工具結構描述。 |

## 篩選工具並控制載入

標題為「篩選工具並控制載入」的章節

### 允許或拒絕清單中的伺服器工具

標題為「允許清單或拒絕清單伺服器工具」的章節

根據預設，MCP 伺服器宣傳的所有工具都會公開給代理。若要在模型看到工具之前削減上下文負擔或移除破壞性操作，請設定以下任一項： `enabled_tools` 或 `disabled_tools` 在伺服器設定上（同時設定兩者會引發 `ValueError`):

```
from google.antigravity import types

# Expose only read operations from a broad repository server
repo_reader = types.McpStreamableHttpServer(
    name="repo_mcp",
    url="https://repo-mcp.example.com/mcp",
    enabled_tools=["get_file", "search_code", "list_commits"],
)

# Expose all tools except destructive operations on a local server
db_server = types.McpStdioServer(
    name="analytics_db",
    command="python3",
    args=["analytics_mcp.py"],
    disabled_tools=["drop_table", "truncate_table"],
)
```

### 延遲結構描述載入與積極載入（`force_all_tools_eager`)

標題為「延遲結構描述載入與積極載入的比較 (force_all_tools_eager)」的章節

根據預設（`force_all_tools_eager=False`），執行階段會於提示詞中列出作用中的 MCP 工具名稱，並將每個工具的 JSON Schema 寫入 `<app_data_dir>/mcp/<server>/<tool>.json` 適用於隨需讀取，搭配 `view_file`，並透過以下項目分派延遲呼叫 `call_mcp_tool` （政策與掛鉤仍會以未包裝的形式看見 `name="<tool>"`, `server_name="<server>"`）讓大型工具目錄不會使每個回合膨脹。設定 `force_all_tools_eager=True` 當伺服器公開一組小型、聚焦的工具集，而您希望在第 1 回合綁定，或在任何時候 `BuiltinTools.VIEW_FILE` 已停用（或遭到……封鎖 `policy.deny_all()`), `agent_behavior=AgentBehavior.MINIMAL` 已使用，或 `CustomSystemInstructions` 取代預設提示詞：

```
from google.antigravity import types

fast_lookup = types.McpStreamableHttpServer(
    name="feature_flags",
    url="https://flags.example.com/mcp",
    enabled_tools=["get_flag", "list_flags"],
    force_all_tools_eager=True,
)
```

### 控制大型 MCP 輸出溢出（`mcp_max_output_bytes`)

標題為「控制大型 MCP 輸出溢出（mcp_max_output_bytes）」的章節

當 MCP 工具呼叫或資源讀取傳回超過 `10240` 位元組（`10` KiB），執行階段會將承載寫入磁碟上的檔案，而非將整個回應內嵌至對話上下文。增加 `mcp_max_output_bytes` 於 `CapabilitiesConfig` （最大為正整數 `2**31 - 1`）適用於 MCP 伺服器傳回較大結構化回應且應保持內嵌的情況，特別是當您已停用 `BuiltinTools.VIEW_FILE` （搭配 `force_all_tools_eager=True` 當 `VIEW_FILE` 已停用）：

```
from google.antigravity import CapabilitiesConfig, LocalAgentConfig, types

config = LocalAgentConfig(
    mcp_servers=[
        types.McpStreamableHttpServer(
            name="docs_index",
            url="https://docs-mcp.example.com/mcp",
            force_all_tools_eager=True,
        )
    ],
    capabilities=CapabilitiesConfig(
        mcp_max_output_bytes=65_536,  # Inline MCP outputs up to 64 KiB
    ),
)
```

## 對 MCP 工具強制執行安全政策

標題為「對 MCP 工具強制執行安全政策」的章節

`LocalAgentConfig` 預設為 `policies=policy.confirm_run_command()`，其會限制 `run_command` 並允許 MCP 工具呼叫。對於正式環境代理，請從……傳遞明確的宣告式政策 `google.antigravity.policy` （或 `google.antigravity.hooks.policy`).

政策建立器 `policy.allow()`, `policy.deny()`，與 `policy.ask_user()` 接受任何 `McpStdioServer` 或 `McpStreamableHttpServer` 直接物件，加上選用的 `mcp_tools` 工具名稱序列（`list[str]`，並非裸 `str`):

- 省略中 `mcp_tools` 建立伺服器範圍的萬用字元規則（`"<server>/*"`).
- 通過中 `mcp_tools=["tool_a", "tool_b"]` 建立特定的每項工具規則（`"<server>/tool_a"`, `"<server>/tool_b"`），其優先順序高於伺服器範圍與全域萬用字元規則。
- 您也可以附加 `when=` 述詞（檢查 `args: dict`，Pydantic 模型，或 `types.ToolCall`，其中 `call.server_name` 識別 MCP 伺服器），另外 `reason=` 訊息，位於 `policy.deny()` 和 `policy.ask_user()`. `LocalAgentConfig` 會自動扁平化巢狀政策清單。

```
import asyncio
from google.antigravity import Agent, LocalAgentConfig, policy, types

async def confirm_mutation(call: types.ToolCall) -> bool:
    answer = await asyncio.to_thread(
        input,
        f"Allow {call.server_name}/{call.name} with {call.args}? [y/N]: ",
    )
    return answer.strip().lower() == "y"

db_server = types.McpStdioServer(
    name="billing_db",
    command="python3",
    args=["billing_mcp.py"],
    # Eagerly load schemas since policy.deny_all() blocks view_file
    force_all_tools_eager=True,
)

config = LocalAgentConfig(
    mcp_servers=[db_server],
    policies=[
        policy.deny_all(),
        # Allow all tools on billing_db unless a more specific rule matches
        policy.allow(db_server),
        # Require confirmation for write queries
        policy.ask_user(
            db_server,
            ["update_invoice", "issue_refund"],
            handler=confirm_mutation,
        ),
        # Unconditionally block schema changes (specific deny beats server allow)
        policy.deny(
            db_server,
            ["drop_table"],
            reason="Schema deletion is blocked in this environment.",
        ),
    ],
)

async with Agent(config) as agent:
    response = await agent.chat("Look up unpaid invoices from this week.")
    print(await response.text())
```

如需完整的 9 層政策優先順序規則、引數述詞與 `policy.auto()`，請參閱 [政策與沙箱機制](/docs/sdk/policies).

## 處理 MCP 錯誤並檢查呼叫

標題為「處理 MCP 錯誤並檢查呼叫」的章節

- **執行階段工具錯誤**：當 MCP 工具傳回錯誤或於執行期間逾時，執行階段會呼叫任何已註冊的 `@hooks.on_tool_error` 具有……的掛鉤 `ToolExecutionError` 其 `.tool_name` 是 MCP 工具名稱，且其 `.server_name` 符合已設定的伺服器 `name`。傳回非空字串會取代傳送回模型的錯誤文字；傳回 `None` 保留預設訊息。
- **稽核 MCP 呼叫**: In `@hooks.pre_tool_call_decide` 和 `@hooks.post_tool_call`，檢查 `call.server_name` 和 `result.server_name` 至區分 MCP 叫用與內建及自訂 Python 工具（`server_name` 是 `None` 適用於非 MCP 工具）。
- **啟動與傳輸失敗**：無法連線的 HTTP 端點、錯誤命令或緩慢初始化會於伺服器於第一個回合初始化時快速失敗，顯示為 `AntigravityExecutionError` （設定 `timeout_seconds` 至降低預設值 `300`—秒啟動與工具清單逾時）。請參閱 [生命週期掛鉤與觸發器](/docs/sdk/lifecycle) 和 [可觀察性、評估與錯誤](/docs/sdk/observability).

```
from google.antigravity import ToolExecutionError, hooks

@hooks.on_tool_error
async def handle_mcp_error(err: Exception) -> str | None:
    if isinstance(err, ToolExecutionError) and err.server_name:
        return (
            f"MCP tool '{err.server_name}/{err.tool_name}' failed: {err}. "
            "Continue with cached data or report the outage to the user."
        )
    return None
```

## 相關範例與後續步驟

標題為「相關範例與後續步驟」的章節

- [`examples/getting_started/mcp_tools.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/mcp_tools.py)：端對端 `McpStdioServer`, `McpStreamableHttpServer`, `disabled_tools` 篩選，以及多載的 `policy.allow` / `policy.deny` 規則。
- **[工具與技能](/docs/sdk/tools)**：設定 `BuiltinTools`，程序內 Python 工具，以及 `SKILL.md` 或 `InlineSkill` 定義。
- **[政策與沙箱機制](/docs/sdk/policies)**：將 MCP 規則與工作區限制、述詞與互動式確認結合。
- **[生命週期掛鉤與觸發器](/docs/sdk/lifecycle)**：攔截、重寫或稽核 MCP 工具呼叫與錯誤。

上一個
工具與技能

下一步
子代理

您的下載已開始您如何得知我們？請選一個。這有助於我們接觸更多像您一樣的人。感謝您讓我們知道！
