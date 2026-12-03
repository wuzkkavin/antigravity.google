生命週期與掛鉤 - Antigravity SDK
sdk
Antigravity SDK
Antigravity SDK
生命週期與掛鉤 - Antigravity SDK Antigravity SDK Antigravity SDK
Antigravity SDK
# 生命週期掛鉤、觸發條件與工作階段持久化

「生命週期掛鉤、觸發器與工作階段持續性」章節

SDK 提供生命週期掛鉤、自動上下文壓縮、背景事件排程、工作階段狀態保存與預覽功能的機制，位於 `beta` namespace.

## 生命週期掛鉤與成本稽核

「生命週期掛鉤與成本稽核」章節

您可以使用以下來源的生命週期掛鉤裝飾器， 攔截代理輪次、控管或檢查工具呼叫、處理工具錯誤， 以及稽核權杖用量 `google.antigravity.hooks`.

可用的掛鉤裝飾器包括：

| Decorator | 生命週期階段 | 目的 |
| --- | --- | --- |
| `@hooks.on_session_start` | 工作階段開始 | 在工作階段開啟時執行初始化或記錄。 |
| `@hooks.on_session_end` | 工作階段結束 | 在工作階段關閉時清理資源或清除遙測資料。 |
| `@hooks.pre_turn` | 回合前 | 檢查或封鎖傳入的使用者提示詞（`HookResult`). |
| `@hooks.post_turn` | 回合後 | 觀察已完成的模型回應文字。 |
| `@hooks.pre_tool_call_decide` | 工具呼叫前 | 核准、拒絕或改寫引數（`modified_args`）才執行。 |
| `@hooks.post_tool_call` | 工具呼叫後 | 檢查 `ToolResult` 承載，於執行完成後。 |
| `@hooks.on_tool_error` | 工具失敗 | 記錄錯誤，或向模型傳回自訂的復原訊息字串。 |
| `@hooks.on_interaction` | 使用者提示詞 | 處理互動式 `ask_question` 以程式設計方式提出要求。 |
| `@hooks.on_compaction` | 上下文壓縮 | Observe `Step` 中繼資料，每當對話記錄壓縮時。 |
| `@hooks.stop` | 代理閒置 | 返回 `StopDecision.CONTINUE` 使用 `reason` 以繼續執行迴圈，或 `ALLOW_STOP`. |

### 批次掛鉤註冊

標題為「Bulk hook registration」的章節

傳入一系列裝飾函式，或 `Hook` 子類別執行個體至 `LocalAgentConfig(hooks=[...])` （或直接前往 `HookRunner(hooks=[...])`）以 一次註冊多個生命週期掛鉤，無須手動建構各事件的掛鉤 清單。SDK 會檢查每個掛鉤的類型，並將其路由至每個 相符的生命週期管線，包括繼承多個掛鉤 介面的類別。

例如，您可以在單一清單中一起註冊回合、工具決策、工具執行後與錯誤掛鉤：

```
from google.antigravity import Agent, LocalAgentConfig, hooks, types

@hooks.pre_turn
async def log_turn(prompt: types.Content) -> types.HookResult:
    print(f"User prompt: {prompt}")
    return types.HookResult(allow=True)

@hooks.pre_tool_call_decide
async def audit_tool_call(call: types.ToolCall) -> types.HookResult:
    print(f"Approving tool call: {call.name}")
    return types.HookResult(allow=True)

@hooks.post_tool_call
async def record_tool_result(result: types.ToolResult) -> None:
    print(f"Completed tool call: {result.name}")

@hooks.on_tool_error
async def handle_error(err: Exception) -> str | None:
    print(f"Tool execution failed: {err}")
    return None

hook_suite = [log_turn, audit_tool_call, record_tool_result, handle_error]
config = LocalAgentConfig(hooks=hook_suite)

async with Agent(config) as agent:
    response = await agent.chat("Analyze repository status.")
    print(await response.text())

    # Token usage auditing
    if response.usage_metadata:
        print(f"Turn tokens: {response.usage_metadata.total_token_count}")
```

## 上下文壓縮

標題為「Context compaction」的章節

當代理執行多回合工作階段時，其對話軌跡會不斷增長。您可 使用以下方式，為長時間執行的工作階段設定自動滑動視窗上下文壓縮 `CompactionConfig(token_threshold=...)`.

當進行中的軌跡超過 `token_threshold`，較早的回合會 壓縮為摘要，近期回合則逐字保留在上下文中。當 `compaction_config` 已省略，或 `token_threshold` 是 `None`，執行階段會使用 其預設閾值。

```
from google.antigravity import (
    Agent,
    CompactionConfig,
    LocalAgentConfig,
    hooks,
    types,
)

@hooks.on_compaction
async def log_compaction(step: types.Step) -> None:
    print(f"Compacted conversation history at step {step.step_index}")

config = LocalAgentConfig(
    compaction_config=CompactionConfig(token_threshold=50_000),
    hooks=[log_compaction],
)

async with Agent(config) as agent:
    response = await agent.chat(
        "Perform a multi-step audit across all packages in this repository."
    )
    print(await response.text())
```

## 觸發條件

「觸發器」章節

觸發條件可讓您依據特定排程或事件自動執行任務。

例如，你可以設定觸發器每 60 秒監控服務狀態：

```
import asyncio
from google.antigravity import Agent, LocalAgentConfig
from google.antigravity.triggers import every

async def check_status(ctx):
    print("Checking background service status...")

config = LocalAgentConfig(triggers=[every(60, check_status)])

async def main():
    async with Agent(config) as agent:
        print("Agent running. Monitoring status every 60 seconds...")
        await asyncio.sleep(120)

if __name__ == "__main__":
    asyncio.run(main())
```

## 工作階段持續性

「工作階段持續性」章節

工作階段持續性可讓您在應用程式重新啟動後保留並還原具狀態的工作階段。請注意， `conversation_id` 至少 32 個字元長，僅由英數字元與連字號組成 （不允許底線）。

若要設定儲存或載入工作階段所需的儲存目錄與工作階段識別碼：

```
from google.antigravity import LocalAgentConfig

# conversation_id persists or restores an existing session
conversation_id = "session-12345678901234567890123456789012"

config = LocalAgentConfig(
    save_dir="./sessions",
    conversation_id=conversation_id,
    app_data_dir="/path/to/custom/storage",
)
```

## 實驗性 API 與 Beta 命名空間

標題為「Experimental APIs and beta namespace」的章節

預覽與實驗性 SDK 功能隔離於 `google.antigravity.beta` 模組命名空間與 `.beta` 類別或執行個體 存取子（`BetaNamespace`），以免讓穩定的 API 介面過於雜亂。請注意， 位於以下位置的 API `beta` 在穩定之前，可能會在次要版本之間變更。

- **模組層級預覽符號（`google.antigravity.beta`)**：以以下方式裝飾的頂層 類別、函式與子模組 `@beta` 會匯出至 `google.antigravity.beta` （例如 `beta.workflows`).
- **類別與執行個體 `.beta` accessors**：以以下方式裝飾的 方法與屬性 `@beta` 在現有的 SDK 類別上（例如 `Agent`）可於以下位置存取 `.beta` 屬性（例如， `agent.beta.run_workflow(...)`），而非 根物件。
- **標記與檢查 Beta 符號**：檢視， `@beta` 裝飾器，來自 `google.antigravity.beta` 以標示預覽符號或類別成員，並使用 `beta.is_beta(obj)` 以在執行階段檢查符號是否標示為 Beta 版。

```
from google.antigravity import Agent, LocalAgentConfig, beta
from google.antigravity.hooks import policy

@beta.workflows.define
async def summarize_repo():
    beta.workflows.phase("Inspect")
    summary = await beta.workflows.agent(
        "Summarize the top-level files in this repository.",
        schema={"type": "string"},
        role="Summarizer",
    )
    beta.workflows.log(summary)

config = LocalAgentConfig(policies=[policy.allow_all()])

async with Agent(config) as agent:
    # Call experimental Agent methods through the .beta namespace
    result = await agent.beta.run_workflow(summarize_repo)
    print(result.output)
```

## 範例程式碼

「範例程式碼」章節

關於完整的可運作程式碼範例，請查看 GitHub 儲存庫：

- [`triggers.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/triggers.py)
- [`hooks.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/hooks.py)
- [`compaction.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/compaction.py)
- [`persistence.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/persistence.py)
- [`workflows.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/workflows.py)

上一個
結構化輸出

您的下載已開始您如何得知我們？請選一個。這有助於我們接觸更多像您一樣的人。感謝您讓我們知道！
