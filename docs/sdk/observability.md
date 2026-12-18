可觀察性、評估與錯誤 - Antigravity SDK
sdk
Antigravity SDK
Antigravity SDK
可觀察性、評估與錯誤 - Antigravity SDK Antigravity SDK Antigravity SDK
Antigravity SDK
# 可觀察性、評估與錯誤

標題為「可觀測性、評估與錯誤」的章節

測量每輪次與每個子代理的權杖用量、匯出分散式 OpenTelemetry 追蹤、設定標準化評估預設值，搭配 `.eval()`，並於生產應用程式中乾淨地處理 SDK 例外狀況。

## 權杖用量追蹤

標題為「權杖用量追蹤」的章節

SDK 會透過以下方式回報權杖消耗 `UsageMetadata` （自兩者匯出 `google.antigravity` 和 `google.antigravity.types`）以三種粒度：

- **每輪次（`response.usage_metadata`)**：所有模型呼叫於該回合中的累計用量。快照至每個 `ChatResponse` （以及 `WorkflowResult`）在其串流完成時，讓後續回合不會覆寫保留的回應物件。 `agent.conversation.last_turn_usage` 傳回最近一輪的差異（或 `None` 若記錄到零個權杖）。
- **累計工作階段（`agent.conversation.total_usage`)**：所有回合與子代理於作用中工作階段中的執行總計。
- **每條軌跡（`agent.conversation.trajectory_usages`)**: `dict[str, UsageMetadata]` 對應根對話軌跡 ID 與每個衍生的 [子代理](/docs/sdk/subagents) 軌跡 ID 至其自身的累計使用量。

### `UsageMetadata` 欄位

標題為「UsageMetadata 欄位」的章節

欄位為 `None` 當未回報且 `0` 當模型明確記錄該類別為零權杖時：

| 欄位 | 類型 | 描述 |
| --- | --- | --- |
| `prompt_token_count` | `int | None` | 提示詞中的輸入權杖（包括任何快取的權杖）。 |
| `cached_content_token_count` | `int | None` | 的子集 `prompt_token_count` 由內容快取提供。 |
| `candidates_token_count` | `int | None` | 產生的輸出權杖，不含思考權杖。 |
| `thoughts_token_count` | `int | None` | 內部模型推理／思考所消耗的權杖。 |
| `total_token_count` | `int | None` | 提示詞、候選與思考權杖的總和。 |
| `service_tier` | `ServiceTier | None` | 有效推論層級（`STANDARD`, `PRIORITY`，或 `FLEX`），適用於偵測優先順序層級備援至 `STANDARD` （請參閱 [模型與設定](/docs/sdk/models)). |

```
import asyncio
from google.antigravity import Agent, LocalAgentConfig, UsageMetadata

async def main() -> None:
    turn_usages: list[UsageMetadata] = []

    async with Agent(LocalAgentConfig()) as agent:
        for prompt in [
            "List the Python modules in this directory.",
            "Delegate a quick summary of the largest module to a subagent.",
        ]:
            response = await agent.chat(prompt)
            await response.text()
            if response.usage_metadata is not None:
                turn_usages.append(response.usage_metadata)
                print(
                    f"Turn total={response.usage_metadata.total_token_count} "
                    f"(thoughts={response.usage_metadata.thoughts_token_count}, "
                    f"cached={response.usage_metadata.cached_content_token_count})"
                )

        # Session and per-trajectory breakdown (root + each subagent)
        print("Session total:", agent.conversation.total_usage.total_token_count)
        for traj_id, usage in agent.conversation.trajectory_usages.items():
            print(f"  trajectory {traj_id}: {usage.total_token_count} tokens")

    # UsageMetadata arithmetic: +, -, scalar *, and built-in sum()
    combined = sum(turn_usages, start=UsageMetadata())
    delta = turn_usages[1] - turn_usages[0] if len(turn_usages) == 2 else UsageMetadata()
    buffered_estimate = combined * 1.2
    print("Combined:", combined.total_token_count)
    print("Turn 2 - Turn 1:", delta.total_token_count)
    print("1.2x buffer:", buffered_estimate.total_token_count)

if __name__ == "__main__":
    asyncio.run(main())
```

`UsageMetadata` 支援加法（`u1 + u2`），減法（`u2 - u1` 和 `0 - u1`），非負有限純量乘法（`u * 1.5` 和 `1.5 * u`，四捨五入計數），以及 `sum(items, start=UsageMetadata())` （或 `sum(items)` 當非空白時，因為 `0 + u` 傳回…的副本 `u`）。當新增兩筆具有不同非`None` `service_tier` 值，合併的層級預設為 `ServiceTier.STANDARD`.

若要對模型呼叫、工具呼叫或權杖強制執行主動限制，請設定 `types.BudgetConfig` （請參閱 [工作階段與內容](/docs/sdk/sessions)).

## OpenTelemetry 追蹤

標題為「OpenTelemetry 追蹤」的章節

安裝選用的 `otel` 額外項目，用於以 OpenTelemetry 跨度檢測代理工作階段：

```
pip install "google-antigravity[otel]"
```

這會安裝 `opentelemetry-api` 和 `opentelemetry-sdk`。使用以下項目註冊追蹤掛鉤套件 `otel.get_otel_hooks(agent_name="Antigravity")` 來自 `google.antigravity.utils.otel` （為每個建立新的清單 `Agent` 執行個體）：

```
import asyncio
from opentelemetry import trace
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import (
    ConsoleSpanExporter,
    SimpleSpanProcessor,
)
from google.antigravity import Agent, LocalAgentConfig
from google.antigravity.utils import otel

def lookup_release(service: str) -> str:
    """Returns the currently deployed version of a service."""
    return f"{service}@2.4.1"

async def main() -> None:
    provider = TracerProvider()
    provider.add_span_processor(SimpleSpanProcessor(ConsoleSpanExporter()))
    trace.set_tracer_provider(provider)

    config = LocalAgentConfig(
        tools=[lookup_release],
        hooks=otel.get_otel_hooks(agent_name="ReleaseBot"),
    )

    async with Agent(config) as agent:
        response = await agent.chat("What version of billing-api is deployed?")
        print(await response.text())

    provider.shutdown()

if __name__ == "__main__":
    asyncio.run(main())
```

### 跨度階層與屬性

標題為「跨度階層與屬性」的章節

所有 span 皆以此追蹤器名稱發出： `"google-antigravity-sdk"` 並以下列階層巢狀排列：

| 跨度名稱 | 父層 | 屬性與狀態 |
| --- | --- | --- |
| `antigravity.session` | 根目錄 | 涵蓋完整的 `async with Agent(config)` 工作階段生命週期。 |
| `invoke_agent <agent_name>` | `antigravity.session` | 每輪次一個。設定 `gen_ai.operation.name="invoke_agent"` 和 `gen_ai.agent.name`. |
| `invoke_agent <subagent_name>` | `invoke_agent <agent_name>` | 建立時機： `invoke_subagent` 啟動（從以下項目解析名稱 `TypeName`, `Role`，或 `"subagent"`）讓子子代理步驟在其下作為父項。設定 `gen_ai.operation.name="invoke_agent"`, `gen_ai.agent.name`，與 `antigravity.subagent.trajectory_id`. |
| `antigravity.step.<step_index>` | 回合或子代理 Span | 設定 `antigravity.step.index`, `antigravity.step.trajectory_id`, `antigravity.step.type`，與 `antigravity.step.status`；設定 `StatusCode.ERROR` 於 `StepStatus.ERROR`. |
| `execute_tool <tool_name>` | 作用中的步驟 span | 設定 `gen_ai.operation.name="execute_tool"` 和 `gen_ai.tool.name`。記錄例外狀況並設定 `StatusCode.ERROR` 在工具失敗時。 |

## 記錄與偵錯診斷

標題為「記錄與偵錯診斷」的章節

SDK 會記錄在標準 Python `"google.antigravity"` 記錄器階層。直接設定，或傳遞 `debug_config` 在任何 `AgentConfig` 子類別：

```
import logging
from google.antigravity import LocalAgentConfig
from google.antigravity.connections.connection import DebugConfig

# Option 1: Standard Python logging (for example, INFO in staging/production)
logging.basicConfig(level=logging.INFO)
logging.getLogger("google.antigravity").setLevel(logging.INFO)

# Option 2: Shorthand boolean enables DebugConfig() (sets logger level to DEBUG)
quick_debug = LocalAgentConfig(debug_config=True)

# Option 3: Explicit DebugConfig for fine-grained control
custom_debug = LocalAgentConfig(
    debug_config=DebugConfig(
        enable_server_side_tracing=True,
        logging_level=logging.INFO,
    ),
)
```

`DebugConfig` 設定 `"google.antigravity"` 記錄器層級，在設定具現化時立即生效（`logging_level` 接受 `int`，層級名稱 `str`，或 `None` 至保持記錄器層級不變；設定標準 Python 記錄處理常式，例如 `logging.basicConfig()` 因此 `DEBUG` 和 `INFO` 記錄已發出）。 `enable_server_side_tracing` （預設 `True`）於本地代理設定上會被忽略（`LocalAgentConfig`, `LiteRTAgentConfig`，與 `LocalOpenAIAgentConfig`）。將記錄與以下項目結合 `@hooks.post_tool_call`, `@hooks.on_tool_error`，或 `@hooks.on_compaction` 適用於結構化應用程式稽核軌跡（請參閱 [生命週期掛鉤與觸發器](/docs/sdk/lifecycle)).

## 評估與基準測試

標題為「評估與基準」的章節

使用流暢 `.eval()` 預設集，位於 `AgentConfig` (`LocalAgentConfig`, `LiteRTAgentConfig`，或 `LocalOpenAIAgentConfig`）以在標準化、自主設定下對程式撰寫與代理任務進行基準測試：

```
def eval(
    self,
    thinking_level: ThinkingLevel | None = ThinkingLevel.HIGH,
) -> Self: ...
```

### 什麼 `.eval()` 設定

標題為「.eval() 設定的項目」的章節

呼叫 `.eval()` 傳回設定的修改後副本，並保留您在基礎設定上明確設定的所有欄位：

| 設定 | `.eval()` 預設 | 覆寫行為 |
| --- | --- | --- |
| `capabilities.disabled_tools` | `[BuiltinTools.GENERATE_IMAGE]` | 若您明確設定…，則省略 `capabilities.enabled_tools`，或由您的項目取代 `disabled_tools`. |
| `capabilities.enable_subagents` | `False` | 若明確設定於…則保留 `capabilities`. |
| `capabilities.run_command_config` | `RunCommandConfig(enable_daemons=True)` | 與任何明確的…合併 `RunCommandConfig` 欄位（例如 `enable_sandbox=True` 或 `timeout_seconds`). |
| `policies` | `[policy.allow_all()]` | 若您明確傳入則保留 `policies=[...]`. |
| `retry_config` | `RetryConfig.benchmark()` | 若您明確傳入則保留 `retry_config=...`。最多使用 `4,294,967,295` API 重試（`initial_sleep_duration_ms=1000`）適用於暫時性 429/503 錯誤，同時保留預設模型輸出驗證重試。 |
| 文字模型 `thinking_level` | `ThinkingLevel.HIGH` | 套用到每個 `ModelType.TEXT` 目標，使用 `GeminiAPIEndpoint` 或 `VertexEndpoint`。傳入 `thinking_level=ThinkingLevel.EXTRA_HIGH` （或另一個層級）以自訂。 |

### 執行評估並檢查軌跡

標題為「執行評估並檢查軌跡」的章節

配對 `.eval()` 與 `agent.conversation.history`, `response.stop_reason`，與 `response.usage_metadata` 至評分最終輸出與中間動作：

```
import asyncio
from google.antigravity import (
    Agent,
    CapabilitiesConfig,
    LocalAgentConfig,
    ThinkingLevel,
    types,
)

async def evaluate_task(workspace: str, task_prompt: str) -> dict[str, object]:
    config = LocalAgentConfig(
        workspaces=[workspace],
        capabilities=CapabilitiesConfig(
            run_command_config=types.RunCommandConfig(
                enable_sandbox=True,
                timeout_seconds=300,
            ),
        ),
        budget_config=types.BudgetConfig(max_model_calls=40),
    ).eval(thinking_level=ThinkingLevel.HIGH)

    async with Agent(config) as agent:
        response = await agent.chat(task_prompt)
        final_text = await response.text()

        tool_calls = [call.name async for call in response.tool_calls]
        steps = agent.conversation.history
        failed_steps = [
            (step.step_index, step.error)
            for step in steps
            if step.status == types.StepStatus.ERROR
        ]
        usage = agent.conversation.total_usage

        return {
            "conversation_id": agent.conversation_id,
            "stop_reason": response.stop_reason.value,
            "final_text": final_text,
            "step_count": len(steps),
            "compactions": len(agent.conversation.compaction_indices),
            "tool_calls": tool_calls,
            "failed_steps": failed_steps,
            "total_tokens": usage.total_token_count,
            "thought_tokens": usage.thoughts_token_count,
            "trajectory_tokens": {
                tid: u.total_token_count
                for tid, u in agent.conversation.trajectory_usages.items()
            },
        }

if __name__ == "__main__":
    result = asyncio.run(
        evaluate_task(
            "/abs/path/to/fixture_repo",
            "Run the test suite, fix any failing tests, and re-run to verify.",
        )
    )
    print(result)
```

每個 `types.Step` 於 `agent.conversation.history` 公開 `id`, `step_index`, `trajectory_id`, `parent_trajectory_id` （子代理步驟為非空）， `depth` (`0` 適用於根對話；仍 `0` 適用於本地代理設定上的子代理步驟，因此請使用……篩選子代理軌跡 `step.parent_trajectory_id`), `type` (`StepType`), `source` (`StepSource`), `target` (`StepTarget`), `status` (`StepStatus`), `content`, `thinking`, `tool_calls`, `error`, `is_complete_response`, `structured_output`，與 `workflow_progress`.

## 錯誤處理

標題為「錯誤處理」的章節

### 例外階層

標題為「例外狀況階層」的章節

| 例外 | 匯入 | 基礎類別 | 額外屬性 | 觸發時機 |
| --- | --- | --- | --- | --- |
| `AntigravityConnectionError` | `google.antigravity.types` | `Exception` | 無 | 非預期的 WebSocket 傳輸關閉／讀取器失敗，或無法重試的 HTTP `400`, `401`，或 `403` 系統錯誤步驟（包括在 `LocalOpenAIAgentConfig`). |
| `AntigravityExecutionError` | `google.antigravity.types` | `Exception` | 無 | 終端機代理迴圈錯誤（包括 `StopReason.QUOTA_EXHAUSTED`，其他終端機 HTTP 錯誤，例如 `404` 或已耗盡 `429`/`5xx` 重試，或 `@hooks.pre_turn` 拒絕）或非零的本機執行階段結束代碼。 |
| `AntigravityCancelledError` | `google.antigravity.types` | `asyncio.CancelledError` | 無 | 使用以下項目以程式設計方式中止的作用中回合 `await response.cancel()` 或 `await agent.conversation.cancel()`. |
| `AntigravityValidationError` | `google.antigravity.types` | `Exception` | `message: str`, `errors: list[dict[str, Any]]` | 工作階段啟動驗證失敗（例如缺少 `GEMINI_API_KEY` 或 Vertex 憑證， `ModelTarget` 於 `models` 無 `endpoint`，缺少的 `base_url` 於 `LocalOpenAIAgentConfig`，或不存在的 `LiteRTAgentConfig.model_path`). |
| `ToolExecutionError` | `google.antigravity` （以及 `types`) | `RuntimeError` | `tool_name: str`, `server_name: str | None`, `call_id: str | None`, `step_id: str | None` | 已交付給 `@hooks.on_tool_error` 在工具失敗時，並由…引發 `await agent.beta.run_workflow(...)` 當 `run_workflow` 未叫用或以……結尾 `StepStatus.ERROR`. |
| `RuntimeError` | 內建 | `Exception` | 標準 | 缺少 `localharness` 二進位或 `litert-lm` 相依性、本機子程序／WebSocket 啟動或交握失敗（例如缺少 `LocalOpenAIAgentConfig.model`），或存取 `agent.conversation` 在工作階段開始之前。 |
| `WorkflowError` | `google.antigravity.beta.workflows` | `Exception` | 無 | 工作流程語法／AST 驗證失敗（上的引數 `@workflows.define`，頂層 `return`，任何 `yield`，或 `print()`). |
| `ToolError` | `google.antigravity.beta.workflows` | `WorkflowError` | `tool: str`, `message: str` | 在執行中的工作流程指令碼內引發，當 `await workflows.call_tool(...)` 失敗，或以不支援或已停用的工具為目標。 |
| `pydantic.ValidationError` / `ValueError` | `pydantic` ／ 內建 | `ValueError` | 標準 | 無效的設定引數，空白 `chat()` 提示詞、缺少安全政策，或互斥欄位。 |

### 捕捉 SDK 例外與取消

標題為「捕捉 SDK 例外狀況與取消」的章節

因為 `AntigravityCancelledError` 繼承自 `asyncio.CancelledError`，一律攔截 `types.AntigravityCancelledError` 之前 `asyncio.CancelledError` 讓程式化 `response.cancel()` 呼叫與工作逾時或取消分開處理：

```
import asyncio
import pydantic
from google.antigravity import (
    Agent,
    LocalAgentConfig,
    ToolExecutionError,
    hooks,
    types,
)

@hooks.on_tool_error
def recover_tool_error(err: Exception) -> str | None:
    if isinstance(err, ToolExecutionError):
        print(
            f"Tool failed: name={err.tool_name} server={err.server_name} "
            f"call_id={err.call_id} step_id={err.step_id}: {err}"
        )
        # Return a non-empty string to replace the raw error sent to the model
        return f"Tool '{err.tool_name}' failed ({err}). Try an alternative approach."
    return None

async def run_safely(prompt: str) -> str | None:
    response: types.ChatResponse | None = None
    try:
        config = LocalAgentConfig(hooks=[recover_tool_error])
        async with asyncio.timeout(120), Agent(config) as agent:
            response = await agent.chat(prompt)
            return await response.text()
    except types.AntigravityCancelledError as err:
        print(f"Turn cancelled by caller: {err}")
    except (TimeoutError, asyncio.CancelledError):
        print("Session timed out or parent task was cancelled; runtime cleaned up.")
    except (types.AntigravityValidationError, pydantic.ValidationError, ValueError) as err:
        print(f"Invalid configuration or input: {err}")
    except types.AntigravityConnectionError as err:
        print(f"Backend connection error: {err}")
    except types.AntigravityExecutionError as err:
        if (
            response is not None
            and response.stop_reason == types.StopReason.QUOTA_EXHAUSTED
        ):
            print("Halted: model API quota exhausted.")
        else:
            print(f"Agent execution failed: {err}")
    except ToolExecutionError as err:
        print(f"Workflow or tool failure ({err.tool_name}): {err}")
    except RuntimeError as err:
        print(f"Runtime startup or handshake failure: {err}")
    return None
```

請注意，內部的一般工具失敗 `agent.chat()` 不要中止本輪次：執行階段會擷取它們、叫用任何 `@hooks.on_tool_error` 掛鉤做為 `ToolExecutionError` （原始 Python 例外狀況子類別，例如 `ValueError` 不會跨越執行階段邊界保留），並將錯誤訊息回饋給模型，讓模型可以自我修正。請參閱 [生命週期掛鉤與觸發器](/docs/sdk/lifecycle) 適用於掛鉤模式與 [模型與設定](/docs/sdk/models) 適用於自訂 `RetryConfig`.

當工作階段因以下原因結束時 `asyncio.timeout()`, `asyncio.CancelledError`，或啟動例外狀況， `Agent.__aexit__` 會終止並回收本機執行階段子處理程序，並確定性地關閉 stdio 管道與 WebSocket 傳輸。

## 疑難排解

「疑難排解」章節

- **從 GitHub 複製後缺少執行階段二進位檔**：複製 `antigravity-sdk-python` 不包含編譯後的 `localharness` 二進位檔。請使用……從 PyPI 安裝平台 wheel `pip install google-antigravity` 在您的虛擬環境中。對於將二進位檔分開暫存的自訂部署，請設定 `ANTIGRAVITY_HARNESS_PATH` （在環境中或於 `LocalAgentConfig(env={"ANTIGRAVITY_HARNESS_PATH": "/abs/path/to/localharness"})`).
- **缺少憑證（`AntigravityValidationError: A Gemini API key is required`)**：匯出 `GEMINI_API_KEY` 於 `os.environ`, 傳遞 `LocalAgentConfig(api_key="...")`，使用以下項目啟用 Gemini Enterprise `vertex=True` （請參閱 [驗證](/docs/sdk/authentication)），或切換至 `LiteRTAgentConfig` / `LocalOpenAIAgentConfig`.
- **相對或 `~` 路徑因…而遭拒 `app_data_dir`**: `app_data_dir` 需要已展開的絕對路徑（`os.path.abspath(os.path.expanduser("~/my-agent-data"))`）。相對路徑與原始 `"~/..."` 字串會引發驗證錯誤。
- **未展開 `~` 於 `LiteRTAgentConfig.model_path`**: `model_path` 不會自動展開波浪號。請使用……包裝路徑 `os.path.expanduser("~/.litert-lm/models/gemma4-26b/model.litertlm")`。（相較之下， `workspaces` 和 `from_file()` 會展開 `~`.)
- **缺少 GPU 警告或…上的緩慢推論 `LiteRTAgentConfig`**：SDK 會檢查 Metal（Apple Silicon）或 CUDA（Linux/Windows），當 `backend="gpu"`。若未偵測到支援的 GPU 且您刻意想要 CPU 備援，請設定 `backend=LiteRTBackend.CPU` （或 `backend="cpu"`）或匯出 `ANTIGRAVITY_ALLOW_CPU=1` 至使硬體警告靜音。請參閱 [本機模型](/docs/sdk/local-models).
- **無效 `conversation_id`**：自訂 `conversation_id` 值長度至少須為 32 個字元，且須符合 `^[a-zA-Z0-9-]+$` （僅限字母、數字與連字號；底線會引發驗證錯誤）。
- **`Write tools or MCP servers are enabled without a safety policy`**：避免 `policies=[]` 除非您限制 `capabilities=CapabilitiesConfig(enabled_tools=BuiltinTools.read_only())` 或附加 `PreToolCallDecideHook`。使用預設值 `confirm_run_command()` 或明確的政策清單（請參閱 [政策與沙箱機制](/docs/sdk/policies)).

## 後續步驟

「後續步驟」章節

- **[工作階段與內容](/docs/sdk/sessions)**：設定 `BudgetConfig`, `CompactionConfig`，工作階段繼續，以及程式化取消。
- **[生命週期掛鉤與觸發器](/docs/sdk/lifecycle)**：使用以下項目攔截工具錯誤 `@hooks.on_tool_error` 並建置自訂稽核掛鉤。
- **[API 參考資料](/docs/sdk/reference)**：查詢每個公開類別、方法、列舉與環境變數。
- **[範例](/docs/sdk/examples)**：執行 [`observability.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/observability.py), [`observability_otel.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/deep_dives/observability_otel.py)，與 [`error_handler.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/error_handler.py).

上一個
政策與沙箱機制

下一步
API 參考資料

您的下載已開始您如何得知我們？請選一個。這有助於我們接觸更多像您一樣的人。感謝您讓我們知道！
