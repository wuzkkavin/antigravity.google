生命週期掛鉤與觸發器 - Antigravity SDK
sdk
Antigravity SDK
Antigravity SDK
生命週期掛鉤與觸發器 - Antigravity SDK Antigravity SDK Antigravity SDK
Antigravity SDK
# 生命週期掛鉤與觸發器

標題為「生命週期掛鉤與觸發器」的章節

攔截輪次、工具呼叫、錯誤、壓縮、互動提示詞與停止轉換，搭配 `google.antigravity.hooks`，並執行並行背景計時器、檔案監看程式或自訂事件監聽器，搭配 `google.antigravity.triggers`。透過以下項目以宣告方式註冊兩者 `LocalAgentConfig(hooks=[...], triggers=[...])`.

## 掛鉤模型

標題為「掛鉤模型」的章節

中的每個掛鉤 `google.antigravity.hooks` ([`google/antigravity/hooks/hooks.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/google/antigravity/hooks/hooks.py)）延伸三種通用基礎類別之一：

- **`hooks.InspectHook[T]`**：唯讀可觀察性掛鉤（`run(context, data) -> None`）用於記錄、指標與追蹤。
- **`hooks.DecideHook[T]`**：封鎖閘道（`run(context, data) -> types.HookResult`）允許或拒絕動作，並於 `PreToolCallDecideHook`，可使用以下項目重寫工具引數 `modified_args`.
- **`hooks.TransformHook[T, R]`**：封鎖處理常式（`run(context, data) -> R`）塑造或產生值，例如取代工具錯誤訊息、回答 `ask_question` 提示詞，或繼續閒置的輪次。

您可以用兩種方式撰寫掛鉤，並在以下位置自由混用 `LocalAgentConfig(hooks=[...])` （或將其傳遞給 `HookRunner(hooks=[...])` 來自 `google.antigravity.hooks.hook_runner` 在工作階段層級）：

1. **函式裝飾器（`@hooks.<event>`)**：包裝同步或 `def` 或非同步 `async def` 函式轉換為具體的掛鉤執行個體。您可以選擇宣告一個 `context` （或 `ctx: hooks.HookContext`）參數，用於跨事件共用狀態。
2. **類別子類別（`class MyHook(hooks.<Event>Hook)`)**：實作 `async def run(self, context: hooks.HookContext, data: T) -> R`。單一類別可繼承多個具體 `*Hook` 介面（例如， `OnSessionStartHook` 和 `OnSessionEndHook`），與 `HookRunner` 自動將執行個體註冊至每個相符的管線。

## 生命週期掛鉤參考

標題為「生命週期掛鉤參考」的章節

SDK 從以下位置匯出 10 個公開生命週期掛鉤 `google.antigravity.hooks`:

| 裝飾器 | 類別 | 類別 | 輸入 `data` | 傳回型別 | 觸發時機 |
| --- | --- | --- | --- | --- | --- |
| `@hooks.on_session_start` | `OnSessionStartHook` | `InspectHook[None]` | `None` （裝飾器中省略） | `None` | 當代理工作階段開啟時。 |
| `@hooks.on_session_end` | `OnSessionEndHook` | `InspectHook[None]` | `None` （裝飾器中省略） | `None` | 當代理工作階段關閉時。 |
| `@hooks.pre_turn` | `PreTurnHook` | `DecideHook[types.Content]` | `types.Content` | `types.HookResult` | 在 SDK 使用者回合開始之前。首先 `allow=False` 會封鎖這一輪對話（引發 `AntigravityExecutionError` 與 `message` 當排空時 `ChatResponse`). |
| `@hooks.post_turn` | `PostTurnHook` | `InspectHook[str]` | `str` | `None` | 回合結束後，連同彙總的回應文字。 |
| `@hooks.pre_tool_call_decide` | `PreToolCallDecideHook` | `DecideHook[types.ToolCall]` | `types.ToolCall` | `types.HookResult` | 在內建、自訂、MCP 或子代理工具呼叫執行之前（於宣告式之前執行 `policies`）。可允許、拒絕或合併 `modified_args`. |
| `@hooks.post_tool_call` | `PostToolCallHook` | `InspectHook[types.ToolResult]` | `types.ToolResult` | `None` | 工具呼叫成功後，連同其輸出（失敗或取消的呼叫會分派 `@hooks.on_tool_error` 改為）。 |
| `@hooks.on_tool_error` | `OnToolErrorHook` | `TransformHook[Exception, Any]` | `ToolExecutionError` (`Exception`) | `str | None` | 當內建、自訂或 MCP 工具失敗時。非空的 `str` 取代傳遞給模型的錯誤。 |
| `@hooks.on_interaction` | `OnInteractionHook` | `TransformHook[AskQuestionInteractionSpec, QuestionHookResult]` | `types.AskQuestionInteractionSpec` | `types.QuestionHookResult` | 當代理叫用 `ask_question` 至提示人類。 |
| `@hooks.on_compaction` | `OnCompactionHook` | `InspectHook[types.Step]` | `types.Step` | `None` | 在對話記錄超過權杖門檻後壓縮時。 |
| `@hooks.stop` | `StopHook` | `TransformHook[StopArgs, StopHookResult]` | `types.StopArgs` | `types.StopHookResult` | 當根軌跡達到閒置狀態時。傳回 `StopDecision.CONTINUE` 使用 `reason` 至繼續，或 `ALLOW_STOP`. |

## 常見掛鉤模式

標題為「常見掛鉤模式」的章節

### 控管並改寫工具呼叫（`@hooks.pre_tool_call_decide`)

標題為「控管並改寫工具呼叫 (@hooks.pre_tool_call_decide)」的章節

`@hooks.pre_tool_call_decide` 收到 `types.ToolCall` (`name`, `args`, `id`, `step_id`, `canonical_path`, `server_name`）並傳回 `types.HookResult(allow=True, message="", modified_args=None)`:

- 返回 `types.HookResult(allow=False, message="...")` 至立即封鎖執行並回報 `message` 回到模型。
- 返回 `types.HookResult(allow=True, modified_args={...})` 至淺層合併 `modified_args` 進入 `call.args`，僅覆寫指定的鍵，同時保留其餘引數。
- 當多個 `PreToolCallDecideHook` 執行個體註冊後，會在宣告式……之前依註冊順序執行 `policies`。每個掛鉤（以及任何後續政策規則）會看到累積的 `args` 由較早的掛鉤合併，第一個 `allow=False` 會使鏈結短路，且傳回 `allow=True` 不會覆寫政策拒絕。內部編排呼叫（`schedule`, `manage_task`，以及內建技能查詢工具）會略過 `pre_tool_call_decide`.
- `call.canonical_path` 正規化常見路徑鍵（`path`, `file_path`, `directory_path`, `TargetFile`, `output_path`, `script_path`, `ScriptPath`）：也請檢查 `call.args.get("AbsolutePath")` （由內建使用 `view_file`）以及目錄／命令引數（用於限制內建讀取）。

```
import os
from google.antigravity import Agent, LocalAgentConfig, hooks, policy, types

@hooks.pre_tool_call_decide
def block_env_files(call: types.ToolCall) -> types.HookResult:
    raw_path = (
        call.canonical_path
        or call.args.get("AbsolutePath")
        or call.args.get("Path")
    )
    target = os.path.normpath(str(raw_path)) if raw_path else ""
    if os.path.basename(target) == ".env" or target.endswith(".env"):
        return types.HookResult(
            allow=False,
            message="Reading or modifying .env files is prohibited.",
        )
    return types.HookResult(allow=True)

@hooks.pre_tool_call_decide
async def clamp_search_limit(call: types.ToolCall) -> types.HookResult:
    if call.name == "search_logs" and call.args.get("limit", 0) > 50:
        # Shallow-merges into call.args; other keys (like "query") stay intact
        return types.HookResult(allow=True, modified_args={"limit": 50})
    return types.HookResult(allow=True)

def search_logs(query: str, limit: int = 20) -> str:
    """Searches recent service logs."""
    return f"Returned {limit} log entries matching {query!r}."

config = LocalAgentConfig(
    tools=[search_logs],
    hooks=[block_env_files, clamp_search_limit],
    policies=[policy.confirm_run_command()],
)
```

### 轉換工具失敗（`@hooks.on_tool_error`)

標題為「轉換工具失敗 (@hooks.on_tool_error)」的章節

`@hooks.on_tool_error` 每當內建工具、自訂 Python 工具或 MCP 伺服器工具失敗時，都會對稱執行。在本機工作階段上，執行階段會傳遞 `ToolExecutionError` (`from google.antigravity import ToolExecutionError`, a `RuntimeError` 子類別，也匯出於 `types`）搭配結構化關聯屬性：

- `err.tool_name`：標準工具名稱（`str`).
- `err.server_name`：MCP 伺服器名稱（`str | None`), or `None` 適用於內建與自訂工具。
- `err.call_id`：工具呼叫識別碼（`str | None`).
- `err.step_id`：關聯步驟識別碼（`str | None`).

傳回非空白的 `str` 至取代向模型顯示的原始錯誤訊息（使任何後續錯誤掛鉤短路），或傳回 `None` 至移交給下一個掛鉤與預設錯誤格式（請勿傳回 `""`，其會停止後續的錯誤掛鉤，即使僅含空白字元的字串會退回預設錯誤文字）：

```
from google.antigravity import (
    Agent,
    LocalAgentConfig,
    ToolExecutionError,
    hooks,
)

def fetch_metrics(service: str) -> str:
    """Fetches live latency metrics for a service."""
    raise TimeoutError(f"Metrics backend timed out for {service}")

@hooks.on_tool_error
async def guide_recovery(err: Exception) -> str | None:
    if isinstance(err, ToolExecutionError):
        source = (
            f"{err.server_name}/{err.tool_name}"
            if err.server_name
            else err.tool_name
        )
        if err.tool_name == "fetch_metrics":
            return (
                f"[{source} failed (call_id={err.call_id}): {err}] "
                "Do not retry fetch_metrics; report that live metrics are unavailable."
            )
    return None

config = LocalAgentConfig(tools=[fetch_metrics], hooks=[guide_recovery])

async with Agent(config) as agent:
    response = await agent.chat("Check live latency metrics for checkout.")
    print(await response.text())
```

### 處理互動式問題（`@hooks.on_interaction`)

標題為「處理互動式問題 (@hooks.on_interaction)」的章節

使用 `@hooks.on_interaction` 至橋接 `ask_question` 提示詞至網頁 UI、聊天機器人、桌面用戶端或自動化測試 harness。從…匯入互動模型 `google.antigravity.types`:

- **輸入**: `types.AskQuestionInteractionSpec`，包含 `questions: list[types.AskQuestionEntry]`。每個項目皆有 `question: str`, `options: list[types.AskQuestionOption]` （各含 `id: str` 和 `text: str`），與 `is_multi_select: bool` （預設為 `False` 在本機設定中，位於 `v0.1.24`).
- **返回**: `types.QuestionHookResult(responses=[...], cancelled=False)`，其中每個項目都是 `types.QuestionResponse(selected_option_ids=None, freeform_response="", skipped=False)`。於本地設定中，於 `v0.1.24`, `cancelled=True` 不會另外轉送；請傳遞 `QuestionResponse(skipped=True)` （或傳回 `responses=[]`）讓問題保持未回答。

因為 `BuiltinTools.ASK_QUESTION` 已排除於 `BuiltinTools.default()`，於以下項目中明確啟用 `CapabilitiesConfig.enabled_tools` 並排 `agent_behavior=AgentBehavior.INTERACTIVE`:

```
from google.antigravity import (
    Agent,
    AgentBehavior,
    BuiltinTools,
    CapabilitiesConfig,
    LocalAgentConfig,
    hooks,
    types,
)

@hooks.on_interaction
async def answer_questions(
    spec: types.AskQuestionInteractionSpec,
) -> types.QuestionHookResult:
    responses: list[types.QuestionResponse] = []
    for entry in spec.questions:
        if entry.options:
            # Select the first option ID
            responses.append(
                types.QuestionResponse(
                    selected_option_ids=[entry.options[0].id]
                )
            )
        else:
            responses.append(
                types.QuestionResponse(freeform_response="Use PostgreSQL 16.")
            )
    return types.QuestionHookResult(responses=responses)

config = LocalAgentConfig(
    hooks=[answer_questions],
    capabilities=CapabilitiesConfig(
        agent_behavior=AgentBehavior.INTERACTIVE,
        enabled_tools=[*BuiltinTools.default(), BuiltinTools.ASK_QUESTION],
    ),
)
```

針對本機開發期間的標準終端機提示，請傳遞 `AskQuestionHook()` 來自 `google.antigravity.utils.interactive` (或執行 `await interactive.run_interactive_loop(config)`).

### 閒置時繼續執行（`@hooks.stop`)

標題為「在閒置時繼續執行（@hooks.stop）」的章節

`@hooks.stop` 會在根軌跡完成產生且即將閒置時觸發。它會接收 `types.StopArgs` (`response_text`, `trajectory_id`, `continuation_count`, `stop_reason`, `error_message`）並傳回 `types.StopHookResult`:

- `types.StopHookResult(decision=types.StopDecision.CONTINUE, reason="...")`：封鎖終止、注入 `reason` 作為系統提示詞，並恢復代理迴圈。 `reason` 必須是非空、非空白字串，否則 Pydantic 驗證會引發 `ValueError`.
- `types.StopHookResult(decision=types.StopDecision.ALLOW_STOP)`：讓回合正常結束（預設值）。

多個停止掛鉤會依序執行，並在第一個觸發時短路 `CONTINUE`。一律檢查 `args.continuation_count` （目前回合內的 0 起算編號）與 `args.stop_reason` 讓驗證迴圈乾淨地終止：

```
from google.antigravity import LocalAgentConfig, hooks, types

@hooks.stop
async def require_verification(args: types.StopArgs) -> types.StopHookResult:
    if (
        args.continuation_count == 0
        and args.stop_reason == types.StopReason.UNSPECIFIED
        and not args.error_message
        and "Verification:" not in args.response_text
    ):
        return types.StopHookResult(
            decision=types.StopDecision.CONTINUE,
            reason="Add a concise 'Verification:' section listing the checks you ran.",
        )
    return types.StopHookResult(decision=types.StopDecision.ALLOW_STOP)

config = LocalAgentConfig(hooks=[require_verification])
```

### 控管回合並稽核工作階段

標題為「控管回合並稽核工作階段」的章節

合併 `@hooks.pre_turn`, `@hooks.post_turn`, `@hooks.post_tool_call`, `@hooks.on_session_start`, `@hooks.on_session_end`，與 `@hooks.on_compaction` （或多介面掛鉤類別）以進行輸入驗證與結構化稽核追蹤：

```
from google.antigravity import (
    Agent,
    CompactionConfig,
    LocalAgentConfig,
    hooks,
    types,
)

@hooks.pre_turn
def reject_secret_prompts(prompt: types.Content) -> types.HookResult:
    if isinstance(prompt, str) and "BEGIN PRIVATE KEY" in prompt:
        return types.HookResult(
            allow=False,
            message="Remove private key material before sending prompts.",
        )
    return types.HookResult(allow=True)

@hooks.post_tool_call
def audit_tool(result: types.ToolResult) -> None:
    print(f"[tool] {result.name} (ok) id={result.id}")

@hooks.post_turn
def audit_turn(response_text: str) -> None:
    print(f"[turn] Completed ({len(response_text)} chars)")

@hooks.on_compaction
def audit_compaction(step: types.Step) -> None:
    print(f"[compaction] Step {step.step_index} (status={step.status.value})")

class SessionAuditHook(hooks.OnSessionStartHook, hooks.OnSessionEndHook):
    """Class-based hook registered for both session start and session end."""

    def __init__(self, label: str) -> None:
        self.label = label
        self.started = False

    async def run(self, context: hooks.HookContext, data: None) -> None:
        if not self.started:
            self.started = True
            print(f"[{self.label}] Session opened")
        else:
            print(f"[{self.label}] Session closed")

config = LocalAgentConfig(
    compaction_config=CompactionConfig(token_threshold=80_000),
    hooks=[
        SessionAuditHook("audit"),
        reject_secret_prompts,
        audit_tool,
        audit_turn,
        audit_compaction,
    ],
)

async with Agent(config) as agent:
    response = await agent.chat("Summarize the repository layout.")
    print(await response.text())
```

## 跨掛鉤共用狀態 (`HookContext`)

標題為「跨掛鉤共用狀態 (HookContext)」的章節

`HookRunner` 傳遞階層式 `hooks.HookContext` （以下項目的執行緒安全子類別 `google.antigravity.utils.state.StateStore`）套用至每個掛鉤呼叫：

1. **`SessionContext`** （根， `parent=None`）：每個建立一次 `HookRunner` 並直接傳遞給 `on_session_start` 和 `on_session_end`.
2. **`TurnContext`** (`parent=session_context`）：於已註冊的項目建立時建立 `pre_turn` 掛鉤執行並傳遞至 `pre_turn`, `post_turn`，與 `stop` （註冊 `@hooks.pre_turn` 每當工具掛鉤需要共用的……時使用的掛鉤 `TurnContext` 跨 `pre_tool_call_decide` 和 `post_tool_call`；若無，掛鉤分派時每個工具都會收到獨立的暫存 `TurnContext`).
3. **`OperationContext`** (`parent=turn_context`）：依掛鉤操作分派建立（於以下項目間共用 `pre_tool_call_decide` 鏈結，用於呼叫，搭配個別的 `OperationContext` 繼承自……的執行個體 `turn_context` 供 `post_tool_call`, `on_tool_error`, `on_interaction`，與 `on_compaction`）。於以下項目儲存每次呼叫的狀態 `context.parent` (`TurnContext`）依鍵分組 `call.id` / `result.id` 當相關聯時 `pre_tool_call_decide` 與 `post_tool_call`.

每個 `HookContext` 公開 `get_state(key, default=None)`, `set_state(key, value)`, `update_state(key, updater_fn, default=None)`, `lock()`，與 `with context:`。讀取會向上走訪 `self.parent` 當本機缺少金鑰時，而 `set_state()` 和 `update_state()` 寫入本機範圍（使每輪或每次操作的更新不會覆寫父工作階段值；存取 `context.parent` 當您有意要修改祖先範圍時）。

在已裝飾的函式中，為參數命名 `context` 或以確切的…為其加上註解 `hooks.HookContext` 類型（非子類別，例如 `TurnContext` 或 `| None` 聯集；第一或第二個參數）會自動接收它：

```
import time
from google.antigravity import hooks, types

@hooks.on_session_start
def init_session(context: hooks.HookContext) -> None:
    context.set_state("environment", "staging")

@hooks.pre_turn
def init_turn(_prompt: str) -> types.HookResult:
    # Registering a pre_turn hook creates a shared TurnContext across tool hooks
    return types.HookResult(allow=True)

@hooks.pre_tool_call_decide
def start_timer(
    ctx: hooks.HookContext, call: types.ToolCall
) -> types.HookResult:
    # Store start timestamp on the parent TurnContext keyed by tool call ID
    if ctx.parent is not None and call.id:
        ctx.parent.update_state(
            "timers",
            lambda d: {**d, call.id: time.monotonic()},
            default={},
        )
    return types.HookResult(allow=True)

@hooks.post_tool_call
def log_duration(result: types.ToolResult, context: hooks.HookContext) -> None:
    # Reads timers from TurnContext and environment from SessionContext
    timers = context.get_state("timers", {})
    started = timers.get(result.id) if result.id else None
    env = context.get_state("environment", "default")
    elapsed_ms = (time.monotonic() - started) * 1000 if started is not None else 0.0
    print(f"[{env}] {result.name} finished in {elapsed_ms:.1f} ms")
```

## 背景觸發器

標題為「背景觸發條件」的章節

中的觸發器 `google.antigravity.triggers` ([`google/antigravity/triggers/triggers.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/google/antigravity/triggers/triggers.py)）為長效型 `async def` 會以背景方式同時執行的函式 `asyncio` 任務，持續時間為 `async with Agent(config)` 工作階段。每個觸發條件會收到自己的 `triggers.TriggerContext` 並呼叫 `await ctx.send(content: str)` 至將事件通知推送至作用中的代理連線。

### 定期觸發條件（`triggers.every`)

標題為「定期觸發器 (triggers.every)」的章節

`triggers.every(interval_seconds: float, callback)` 執行 `await callback(ctx)` 以固定間隔重複（`interval_seconds` 必須為正數，否則會引發 `ValueError`）。觸發條件會在第一次呼叫前完整休眠一個間隔：

```
import asyncio
from google.antigravity import Agent, LocalAgentConfig, triggers

async def poll_queue(ctx: triggers.TriggerContext) -> None:
    # Replace with an async health check or queue poll
    await ctx.send("[ALERT] Queue depth exceeded 500 messages on payments-worker.")

config = LocalAgentConfig(
    system_instructions="Track incoming system alerts and summarize them on request.",
    triggers=[triggers.every(60.0, poll_queue)],
)

async def main() -> None:
    async with Agent(config) as agent:
        initial = await agent.chat("Stand by and monitor incoming queue alerts.")
        await initial.resolve()
        await asyncio.sleep(65)
        response = await agent.chat("Summarize any alerts that arrived.")
        print(await response.text())

if __name__ == "__main__":
    asyncio.run(main())
```

### 檔案變更觸發器（`triggers.on_file_change`)

標題為「檔案變更觸發器 (triggers.on_file_change)」的章節

`triggers.on_file_change(path: str | pathlib.Path, callback)` 會監看檔案或目錄的 OS 檔案系統事件並呼叫 `await callback(ctx, changes)` 使用 `Sequence[triggers.FileChange]`。每個凍結的 `FileChange` 模型公開：

- `change.kind`: `triggers.FileChangeKind` enum（`FileChangeKind.ADDED = "added"`, `FileChangeKind.MODIFIED = "modified"`, `FileChangeKind.DELETED = "deleted"`).
- `change.path`：受影響檔案的絕對路徑字串。

通過 `triggers.on_file_change()` 於 `triggers` 清單，用於回應相符的檔案更新：

```
from collections.abc import Sequence
from google.antigravity import LocalAgentConfig, triggers

async def handle_docs_edit(
    ctx: triggers.TriggerContext,
    changes: Sequence[triggers.FileChange],
) -> None:
    modified = [
        c.path
        for c in changes
        if c.kind in (triggers.FileChangeKind.ADDED, triggers.FileChangeKind.MODIFIED)
        and c.path.endswith(".py")
    ]
    if modified:
        joined = ", ".join(modified)
        await ctx.send(f"Check docstrings in updated Python files: {joined}")

config = LocalAgentConfig(
    workspaces=["./src"],
    triggers=[triggers.on_file_change("./src", handle_docs_edit)],
)
```

### 自訂長效觸發器（`@triggers.trigger`)

標題為「自訂長效觸發條件（@triggers.trigger）」的章節

針對 webhook、訊息代理、通訊端或自訂排程，請裝飾 `async def` 接受單一……的函式 `TriggerContext` 引數，搭配 `@triggers.trigger` （引發 `ValueError` 在裝飾時期，如果函式是同步的或不接受一個參數）：

```
import asyncio
from google.antigravity import LocalAgentConfig, triggers

def make_queue_trigger(queue: asyncio.Queue[str]) -> triggers.Trigger:
    @triggers.trigger
    async def queue_listener(ctx: triggers.TriggerContext) -> None:
        try:
            while True:
                event = await queue.get()
                await ctx.send(f"[CI EVENT] {event}")
        finally:
            # Runs automatically when the Agent context exits and cancels tasks
            pass

    return queue_listener

events: asyncio.Queue[str] = asyncio.Queue()
config = LocalAgentConfig(triggers=[make_queue_trigger(events)])
```

### 生命週期關閉與錯誤隔離

標題為「生命週期關閉與錯誤隔離」的章節

`TriggerRunner` 在以下情況發生時，同時啟動所有已註冊的觸發條件 `async with Agent(config)` 會在工作階段結束時進入並取消每個執行中的觸發器任務：

- `asyncio.CancelledError` 傳播至每個觸發條件，使 `try...finally` 和 `async with` 清理區塊會正常執行。
- 觸發器內任何其他未處理的例外都會被記錄，且只會停止該觸發器的任務，不會自動重新啟動，也不會導致同層觸發器或作用中的 `Agent` 工作階段。將暫時性網路或輪詢呼叫包裝在您自己的 `try...except` 區塊，如果觸發條件在可復原的失敗後應繼續執行。

## 相關的生命週期與預覽功能

標題為「相關生命週期與預覽功能」的章節

- **工作階段持續性與繼續 ([工作階段與內容](/docs/sdk/sessions))**：使用以下項目跨重新啟動持續對話 `LocalAgentConfig(save_dir="./sessions", conversation_id=..., session_continuation_mode=...)`，其中 `conversation_id` 至少包含 32 個英數字元或連字號字元（或從……擷取 `agent.conversation_id`），並將產出物與暫存儲存空間重新導向至絕對 `app_data_dir`.
- **上下文壓縮（[工作階段與內容](/docs/sdk/sessions))**：控制長軌跡何時使用以下項目摘要較早的回合 `LocalAgentConfig(compaction_config=CompactionConfig(token_threshold=...))`，檢查已完成的根壓縮步驟，使用 `agent.conversation.compaction_indices`，並以以下項目即時觀察事件 `@hooks.on_compaction`.
- **OpenTelemetry 追蹤與權杖稽核（[可觀察性、評估與錯誤](/docs/sdk/observability))**：安裝 `pip install "google-antigravity[otel]"` 並傳遞 `hooks=otel.get_otel_hooks(agent_name="Antigravity")` 來自 `google.antigravity.utils` 至發出階層式工作階段、回合、子代理、步驟與工具跨度，同時 `response.usage_metadata` 和 `agent.conversation.total_usage`.
- **預覽 API 與動態工作流程（[工作流程](/docs/sdk/workflows))**：實驗性 SDK 符號位於 `google.antigravity.beta` 和 `.beta` 類別或執行個體命名空間（`BetaNamespace`，可使用以下項目檢查 `beta.is_beta()`），包括以程式碼驅動的多代理編排，搭配 `@beta.workflows.define` 和 `await agent.beta.run_workflow(...)`.

## 相關範例

標題為「相關範例」的章節

- [`examples/getting_started/hooks.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/hooks.py) 和 [`examples/deep_dives/host_tool_hooks.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/deep_dives/host_tool_hooks.py)：全部 10 個生命週期掛鉤連接在一起（包括 `@hooks.stop` 繼續），位於 `hooks.py`，加上對稱的內建、自訂與子代理工具掛鉤稽核，於 `host_tool_hooks.py`.
- [`examples/getting_started/error_handler.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/error_handler.py) 和 [`examples/deep_dives/agent_middleware.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/deep_dives/agent_middleware.py)：工具錯誤復原與可組合的掛鉤中介軟體。
- [`examples/getting_started/triggers.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/triggers.py)：定期 `every()` 以及自訂 `@triggers.trigger` 背景代理。

上一個
工作流程

下一步
政策與沙箱機制

您的下載已開始您如何得知我們？請選一個。這有助於我們接觸更多像您一樣的人。感謝您讓我們知道！
