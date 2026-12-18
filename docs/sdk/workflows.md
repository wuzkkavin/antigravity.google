工作流程 - Antigravity SDK
sdk
Antigravity SDK
Antigravity SDK
工作流程 - Antigravity SDK Antigravity SDK Antigravity SDK
Antigravity SDK
# 工作流程

「工作流程」章節

使用…在 Python 中編排多代理展開、分階段管線、程式化工具呼叫與多輪次專家對話 `google.antigravity.beta.workflows` 和 `await agent.beta.run_workflow(...)`。不同於開放式 [子代理委派](/docs/sdk/subagents)，工作流程會直接於 Python 程式碼中表達控制流程，同時將個別推理步驟委派給受結構描述限制的代理。

## 必要條件與匯入

標題為「必要條件與匯入」的章節

匯入 `workflows` 來自 `google.antigravity.beta` （或存取 `beta.workflows` 來自頂層 `beta` 匯出）：

```
from google.antigravity import Agent, LocalAgentConfig, beta
from google.antigravity.beta import workflows

assert beta.is_beta(workflows)
assert beta.is_beta(beta.WorkflowResult)
```

執行工作流程需要在以下項目上具備兩種功能： `CapabilitiesConfig`，兩者皆預設於以下項目上啟用 `LocalAgentConfig`:

- `enable_subagents=True`
- `BuiltinTools.RUN_WORKFLOW` 包含在作用中的內建工具中（呼叫 `agent.beta.run_workflow()` 當任一項目停用時會引發 `ValueError`，以及任何自訂 `enabled_tools` 允許清單必須包含 `BuiltinTools.RUN_WORKFLOW`)

您目前使用中的 [安全政策](/docs/sdk/policies) 也必須允許 `run_workflow` 加上由衍生的工作流程代理呼叫的任何工具（直接 `workflows.call_tool()` 呼叫會執行由父代理的……啟用的固定內建子集 `CapabilitiesConfig` 且不要執行宣告式 `policies` 或工具掛鉤）。預設 `policy.confirm_run_command()` 政策允許 `run_workflow` 以及檔案工具，同時封鎖 `run_command`.

## 撰寫模式

標題為「撰寫模式」的章節

您可以將工作流程撰寫為具型別 Python 函式，並以裝飾 `@workflows.define` 或作為獨立 `.py` 磁碟上的指令碼檔案。

### 已裝飾的 Python 函式（`@workflows.define`)

標題為「裝飾的 Python 函式（@workflows.define）」的章節

裝飾零引數 `async def` （或 `def`）函式，搭配 `@workflows.define` （或 `@beta.workflows.define`）。於裝飾時，SDK 會擷取函式主體的 AST、去除其前導文件字串、重寫 `workflows.<primitive>` （以及 `beta.workflows.<primitive>`）將參照轉換為獨立的工作流程指令碼基本項目、驗證語法規則，並傳回凍結的 `workflows.WorkflowDefinition` dataclass（`name`, `description`, `source`, `fn`）。這讓您獲得完整的 IDE 自動完成、靜態型別檢查，以及於匯入時快速失敗的驗證。

```
import asyncio
import os
from google.antigravity import Agent, LocalAgentConfig, types
from google.antigravity.beta import workflows

@workflows.define
async def security_audit() -> None:
    """Reads target files, audits them in parallel, and synthesizes findings."""
    workflows.phase("Read and audit files")

    async def audit_file(path: str):
        content = await workflows.call_tool("read_file", Path=path)
        return await workflows.agent(
            f"Identify the primary security issue in `{path}` in one sentence:\n{content}",
            schema={"type": "string"},
            role=f"Audit {path.rsplit('/', 1)[-1]}",
            type_name="file_auditor",
        )

    findings = await workflows.parallel(workflows.args["paths"], audit_file)

    workflows.phase("Synthesize report")
    combined = "\n".join(str(item).strip() for item in findings)
    lead = workflows.agent(
        "You are the lead security reviewer.",
        role="Lead Reviewer",
        type_name="lead_synthesizer",
    )
    summary = await lead(
        f"Summarize these findings:\n{combined}",
        schema={
            "type": "object",
            "properties": {
                "total_issues": {"type": "integer"},
                "highest_severity": {"type": "string"},
                "summary": {"type": "string"},
            },
            "required": ["total_issues", "highest_severity", "summary"],
        },
    )
    remediation = await lead(
        "Propose a one-sentence fix for the highest-severity issue.",
        schema={"type": "string"},
    )
    workflows.log(
        f"{summary['total_issues']} issues "
        f"(highest={summary['highest_severity']}): {summary['summary']}"
    )
    workflows.log(f"Fix: {remediation}")

async def main() -> None:
    file_auditor = types.SubagentConfig(
        name="file_auditor",
        description="Audits a single code snippet for vulnerabilities.",
        system_instructions="Report the key vulnerability in one concise sentence.",
        capabilities=types.SubagentCapabilities(enabled_tools=[]),
    )
    lead_synthesizer = types.SubagentConfig(
        name="lead_synthesizer",
        description="Combines security findings across multiple turns.",
        system_instructions="Synthesize findings and match each turn's JSON schema.",
        capabilities=types.SubagentCapabilities(enabled_tools=[]),
    )

    config = LocalAgentConfig(
        workspaces=["./project"],
        subagents=[file_auditor, lead_synthesizer],
    )

    async with Agent(config) as agent:
        result = await agent.beta.run_workflow(
            security_audit,
            args={
                "paths": [
                    os.path.abspath("./project/auth.py"),
                    os.path.abspath("./project/db.py"),
                ]
            },
        )
        print(result.output)

if __name__ == "__main__":
    asyncio.run(main())
```

### 外部 `.py` 工作流程指令碼（`script_path`)

標題為「外部 .py 工作流程指令碼（script_path）」的章節

將可重複使用的工作流程儲存為獨立的 `.py` 檔案並以……執行它們 `script_path=` （接受 `str` 或 `os.PathLike[str]`）。於獨立指令碼檔案中，執行階段會注入 `phase`, `log`, `agent`, `call_tool`, `parallel`, `pipeline`, `args`，與 `ToolError` 直接作為頂層全域變數（沒有 `workflows.` 需要匯入），以及頂層 `await` 已啟用：

```
# workflows/release_checklist.py
phase("Sequential verification")
checks = args.get("checks", ["unit_tests", "type_check", "lint"])

results = await pipeline(
    checks,
    lambda item: agent(
        f"Verify the '{item}' release gate and report status in one sentence.",
        schema={"type": "string"},
        role=f"Verify {item}",
    ),
)

for name, outcome in zip(checks, results):
    log(f"{name}: {str(outcome).strip()}")
```

從主應用程式執行獨立指令碼，方式是傳入 `script_path`:

```
from google.antigravity import Agent, LocalAgentConfig

async with Agent(LocalAgentConfig(workspaces=["./project"])) as agent:
    result = await agent.beta.run_workflow(
        script_path="workflows/release_checklist.py",
        description="Run the sequential release verification checklist",
        args={"checks": ["unit_tests", "docs_links"]},
    )
    print(result.output)
```

相對 `script_path` 值會根據每個目錄進行檢查，位於 `config.workspaces` 首先，接著對照目前工作目錄解析。SDK 會使用……讀取並驗證檔案 `workflows.validate_workflow_source()` 在開始這一輪對話之前，引發 `FileNotFoundError` 若缺少或 `workflows.WorkflowError` 若無效。

## 工作流程基本元素參考

標題為「工作流程基本元件參考」的章節

以下所有基本型別皆以此方式存取： `workflows.<name>` 內部 `@workflows.define` 函式，以及做為裸 `<name>` 獨立程式內的全域變數 `.py` 指令碼（[`google/antigravity/workflows.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/google/antigravity/workflows.py)).

| 基本型別 | 簽名或類型 | 描述 |
| --- | --- | --- |
| `phase` | `phase(name: str) -> str` | 啟動具名工作流程階段，以組織進度報告與輸出記錄。 |
| `log` | `log(*values: Any) -> None` | 將進度或結果行（至少需要 1 個值）附加到目前階段，並 `result.output`。取代 `print()`. |
| `agent` | `agent(prompt: str | None = None, schema: Any = None, role: str | None = None, type_name: str = "self", workspace: WorkspaceMode = "inherit") -> WorkflowAgent` | 直接等待時會產生單回合代理（非空白 `schema` 必要），或傳回可重複使用的多輪 `WorkflowAgent` 在指派並以……呼叫時處理 `await handle(prompt, schema=...)` (`schema` 每輪皆為必要）。 |
| `call_tool` | `call_tool(name: str, **tool_args: Any) -> Coroutine[Any, Any, str]` | 呼叫受支援的內建工具（`read_file`, `write_file`, `edit_file`, `search_web`, `invoke_subagent`, `send_message`，或 `manage_task`）可直接從 Python 呼叫，無需模型回合，並傳回其輸出字串。引發 `ToolError` 失敗時，或工具不受支援或已停用時。 |
| `parallel` | `parallel(items: Iterable[Any], fn: Callable[[Any], Awaitable[Any]]) -> Coroutine[Any, Any, list[Any]]` | 執行 `await fn(item)` 同時處理……中的每個元素 `items` 並依輸入順序傳回結果。 |
| `pipeline` | `pipeline(items: Iterable[Any], fn: Callable[[Any], Awaitable[Any]]) -> Coroutine[Any, Any, list[Any]]` | 執行 `await fn(item)` 一次依序處理一個項目，並傳回收集的結果清單。 |
| `args` | `dict[str, Any]` | 透過以下項目傳遞的 JSON 可序列化執行階段引數字典： `agent.beta.run_workflow(..., args={...})`. |
| `ToolError` | `ToolError(tool: str, message: str)` | 例外（以下項目的子類別： `WorkflowError`）於工作流程內引發，當 `call_tool()` 失敗或遭到拒絕。公開 `.tool` 和 `.message`. |

### 單回合與多回合 `WorkflowAgent` 處理

標題為「單回合與多回合 WorkflowAgent 控制代碼」的章節

`workflows.agent(...)` 支援兩種執行模式，並搭配必要的結構化輸出結構描述，以及可選的專家代理類型與工作區隔離：

- **單回合執行**: `await workflows.agent(prompt, schema={...}, role="...")` 執行一項工作，並傳回相符的已剖析 JSON 值 `schema` （例如， `list[str]`, `dict`，或 `str`）。非空的 JSON Schema `dict` （或 JSON 字串），例如 `{"type": "string"}`，每當以下情況時皆為必要 `workflows.agent(...)` 會直接等待；省略 `schema` 引發 `ValueError("agent: schema is required")`.
- **多輪次對話**：繫結 `reviewer = workflows.agent("Standing instructions", role="Reviewer")` 不等待它，然後呼叫 `await reviewer(prompt, schema=...)` 跨多個回合。代理會在多次呼叫之間保留對話記錄；請傳遞非空的 `schema` 在每個個別 `await reviewer(...)` 回合（省略它，當沒有預設值時 `schema` 已設定時會引發 `ValueError("agent: schema is required")`).
- **針對已宣告的子代理（`type_name`)**：預設為 `"self"` （複製父代理）。設定 `type_name` 至 `name` 的 `types.SubagentConfig` 於 `LocalAgentConfig(subagents=[...])` 至釘選自訂 `model`, `system_instructions`, `capabilities`, `tools`，或 `skills_config` （請參閱 [子代理](/docs/sdk/subagents)）。使用 `role` 適用於進度記錄中每次叫用的人類可讀標籤，當多個平行呼叫共用一個 `type_name`.
- **工作區隔離（`workspace: WorkspaceMode`)**：控制產生的代理如何存取您的工作區（`WorkspaceMode = Literal["inherit", "branch", "share"]`):  `"inherit"` （預設值）：直接於父代理現有的工作區目錄中執行。最適合唯讀分析或循序編輯。 `"branch"`：將隔離的工作區副本分叉（Git 儲存庫為 git worktree，非 Git 目錄則為目錄副本）。分叉的工作樹不會於工作流程結束時自動刪除。 `"share"`：建立獨立的工作樹，與父項共用底層 Git 儲存庫儲存空間（需要 Git/VCS 儲存庫；適用於平行代理同時編輯或測試的情況）。建立的工作樹會於工作流程完成後保留於磁碟上，讓您可以檢查、整合或修剪。

```
from google.antigravity.beta import workflows

@workflows.define
async def patch_and_verify() -> None:
    workflows.phase("Explore variants in parallel")
    approaches = ["iterative", "memoized"]
    proposals = await workflows.parallel(
        approaches,
        lambda approach: workflows.agent(
            f"Prototype a {approach} fix and report benchmark output.",
            schema={
                "type": "object",
                "properties": {
                    "approach": {"type": "string"},
                    "passed": {"type": "boolean"},
                    "summary": {"type": "string"},
                },
                "required": ["approach", "passed", "summary"],
            },
            role=f"Try {approach}",
            workspace="branch",
        ),
    )

    workflows.phase("Compare results")
    judge = workflows.agent("Compare candidate patches objectively.", role="Judge")
    winner = await judge(
        f"Pick the strongest passing proposal: {proposals}",
        schema={"type": "string"},
    )
    rationale = await judge(
        "List any follow-up edge cases to test before merging.",
        schema={"type": "array", "items": {"type": "string"}},
    )
    workflows.log(f"Selected: {winner}")
    for item in rationale:
        workflows.log(f"- {item}")
```

### 直接工具呼叫與 `ToolError` 處理

標題為「直接工具呼叫與 ToolError 處理」的章節

使用 `await workflows.call_tool(name, **tool_args)` 至直接從 Python 執行支援的內建作業，而無須花費模型呼叫，並攔截 `workflows.ToolError` 至妥善處理缺少的輸入或無法使用的工具：

```
from google.antigravity.beta import workflows

@workflows.define
async def read_configs() -> None:
    workflows.phase("Load configuration files")
    for path in workflows.args.get("files", []):
        try:
            text = await workflows.call_tool("read_file", Path=path)
            workflows.log(f"Loaded {path} ({len(text)} chars)")
        except workflows.ToolError as err:
            workflows.log(f"Skipped {path} ({err.tool} failed: {err.message})")
```

## AST 驗證規則與原始碼輔助程式

標題為「AST 驗證規則與來源協助程式」的章節

兩者皆是 `@workflows.define` 和 `agent.beta.run_workflow()` 驗證工作流程原始碼是否符合 `run_workflow` 執行前先套用 AST 規則並引發 `workflows.WorkflowError` 當規則遭到違反時：

| 建構 | 允許嗎？ | 備註 |
| --- | --- | --- |
| 頂層 `await`, `for` / `while` 迴圈， `if` / `try` | 是 | 使用以下項目編譯： `ast.PyCF_ALLOW_TOP_LEVEL_AWAIT`. |
| 巢狀 `def` / `async def` 輔助工具與 `lambda` | 是 | `return` 陳述式允許出現在傳遞給以下項目的巢狀輔助函式內 `parallel()` 或 `pipeline()`. |
| 位於…上的參數 `@workflows.define` 函式 | 否 | 引發 `WorkflowError`。透過以下項目傳入執行階段輸入 `args={...}` 並讀取 `workflows.args`. |
| 空的函式主體（或僅有文件字串的主體） | 否 | 引發 `WorkflowError`. |
| 頂層 `return` 陳述式 | 否 | 引發 `WorkflowError`。使用以下項目發出最終輸出 `workflows.log(...)`. |
| `yield` 或 `yield from` （頂層或巢狀） | 否 | 引發 `WorkflowError`. |
| `print(...)` （包括 `builtins.print(...)`) | 否 | 引發 `WorkflowError` 腳本中的所有位置（包括巢狀輔助函式）。使用 `workflows.log(...)`. |

您也可以直接在測試或 CI 管線中執行驗證與來源擷取：

- **`workflows.validate_workflow_source(source: str) -> None`**：解析並驗證原始獨立工作流程指令碼文字，引發 `workflows.WorkflowError` 在語法錯誤或不允許的 AST 節點上。
- **`workflows.extract_workflow_source(fn_or_def: Callable[[], Any] | WorkflowDefinition) -> str`**：擷取、去除限定詞、驗證並傳回獨立 Python 原始碼，適用於零參數函式或 `WorkflowDefinition` （也儲存在 `my_workflow.source`).

```
from google.antigravity.beta import workflows

# Validate an external workflow script in unit tests without starting an Agent
with open("workflows/release_checklist.py", encoding="utf-8") as f:
    workflows.validate_workflow_source(f.read())
```

## 執行工作流程並檢查結果

標題為「執行工作流程並檢查結果」的章節

### `agent.beta.run_workflow()`

標題為「agent.beta.run_workflow()」的章節

呼叫 `await agent.beta.run_workflow()` 至執行已裝飾的工作流程或獨立指令碼檔案：

```
result: beta.WorkflowResult = await agent.beta.run_workflow(
    workflow=None,      # WorkflowDefinition or zero-arg callable (mutually exclusive with script_path)
    script_path=None,   # str | os.PathLike[str] to a .py script (mutually exclusive with workflow)
    description="",     # Optional run label; defaults to workflow docstring or function/file name
    args=None,          # Optional JSON-serializable Mapping[str, Any] exposed as workflows.args
)
```

金鑰驗證與錯誤行為：

- 嚴格提供以下其中一項 `workflow` 或 `script_path`；同時提供兩者或皆不提供會引發 `ValueError`.
- `args` 必須是可 JSON 序列化的 `Mapping` （非對應會引發 `TypeError`；無法序列化的值或 `NaN`/`Infinity` 浮點數會引發 `ValueError`).
- 針對已裝飾的函式，SDK 會將擷取的原始碼寫入暫時 `.py` 位於第一個可寫入工作區內的檔案（唯讀掛載時會退回系統暫存目錄），並在呼叫完成時自動刪除。
- 如果 `run_workflow` 步驟以錯誤結束（或未被叫用）， `run_workflow()` 引發 `ToolExecutionError` (`tool_name="run_workflow"`).

### `beta.WorkflowResult` 和 `step.workflow_progress`

標題為「beta.WorkflowResult 與 step.workflow_progress」的章節

`agent.beta.run_workflow()` 傳回 `beta.WorkflowResult` 執行個體。 `WorkflowResult` 子類別 `types.ChatResponse`，讓您同時獲得工作流程專屬屬性與所有標準回合回應存取子：

| 屬性或方法 | 類型 | 描述 |
| --- | --- | --- |
| `result.output` | `str` | 由工作流程指令碼產生的格式化階段、記錄與執行輸出。 |
| `result.response_text` | `str` | 摘要已完成工作流程回合的最終助理回應文字。 |
| `result.script_path` | `str` | 解析後指向…的路徑 `.py` 已執行的工作流程指令碼。 |
| `result.script` | `str` | 行內工作流程指令碼原始碼（當模型呼叫以下項目時填入： `run_workflow` 搭配行內來源）。 |
| `result.description` | `str` | 工作流程執行時使用的有效說明。 |
| `result.usage_metadata` | `UsageMetadata | None` | 工作流程回合的累計權杖用量快照（繼承自 `ChatResponse`). |
| `result.stop_reason` | `StopReason` | 回合停止原因，例如預算或配額終止（繼承自 `ChatResponse`). |
| `result.chunks` / `.thoughts` / `.tool_calls` | `AsyncIterator[...]` | 已緩衝的串流游標加上 `await result.text()`, `await result.resolve()`，與 `await result.structured_output()` （繼承自 `ChatResponse`). |

您也可以直接在以下位置的軌跡步驟上檢查工作流程執行中繼資料 `agent.conversation.history` （包括模型呼叫的回合 `run_workflow` 本身在…期間 `agent.chat()`）。每個 `run_workflow` 步驟會填入 `step.workflow_progress` 使用 `beta.WorkflowProgress` 包含…的 Pydantic 模型 `script_path`, `script`, `description`，與 `output`:

```
import os
from google.antigravity import Agent, beta

# Reuse `config` (declaring `file_auditor` and `lead_synthesizer`) and `security_audit` from above
async with Agent(config) as agent:
    result: beta.WorkflowResult = await agent.beta.run_workflow(
        security_audit,
        args={
            "paths": [
                os.path.abspath("./project/auth.py"),
                os.path.abspath("./project/db.py"),
            ]
        },
    )

    print("Description:", result.description)
    print("Workflow log:\n", result.output)
    print("Assistant summary:", result.response_text)
    if result.usage_metadata:
        print("Total tokens:", result.usage_metadata.total_token_count)

    # Inspect step-level WorkflowProgress entries in conversation history
    for step in agent.conversation.history:
        if step.workflow_progress is not None:
            prog: beta.WorkflowProgress = step.workflow_progress
            print(
                f"Step {step.step_index} ({step.status.value}): "
                f"desc={prog.description!r} path={prog.script_path!r}"
            )
```

如需完整 `ChatResponse` 游標與 `Conversation` 歷史記錄 API，請參閱 [串流與多模態](/docs/sdk/streaming) 和 [工作階段與內容](/docs/sdk/sessions).

## 相關範例與後續步驟

標題為「相關範例與後續步驟」的章節

- [`examples/getting_started/workflows.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/workflows.py)：完整可執行的範例，涵蓋 `@workflows.define`, `call_tool`, `parallel`，多回合 `WorkflowAgent` 綜合 `SubagentConfig`，以及獨立 `script_path` 搭配……執行 `pipeline`.
- **[子代理](/docs/sdk/subagents)**：設定 `types.SubagentConfig` 專家（模型、工具、功能與技能），由以下項目參照 `type_name`.
- **[工具與技能](/docs/sdk/tools)**：控制 `BuiltinTools.RUN_WORKFLOW`，供以下項目使用的內建功能 `workflows.call_tool()`，以及可供產生的工作流程代理使用的自訂工具。
- **[政策與沙箱機制](/docs/sdk/policies)**：跨工作流程產生的代理與工具呼叫強制執行執行階段政策。

上一個
子代理

下一步
生命週期掛鉤與觸發器

您的下載已開始您如何得知我們？請選一個。這有助於我們接觸更多像您一樣的人。感謝您讓我們知道！
