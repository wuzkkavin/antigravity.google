角色與指示 - Antigravity SDK
sdk
Antigravity SDK
Antigravity SDK
角色與指示 - Antigravity SDK Antigravity SDK Antigravity SDK
Antigravity SDK
# 角色與指示

標題為「角色與指示」的章節

透過自訂以下項目，設定 Antigravity SDK 代理的行為： `system_instructions`，選擇 `AgentBehavior` 模式，呼叫內建斜線 指令，例如 `/plan`，並處理互動式澄清問題。 相同 `system_instructions` 選項適用於 `LocalAgentConfig`, `LiteRTAgentConfig`, `LocalOpenAIAgentConfig`，以及靜態 `types.SubagentConfig` 定義。

## 選擇系統指示格式

標題為「選擇系統指示格式」的章節

通過 `system_instructions` 作為純粹的 `str`, a `TemplatedSystemInstructions` 執行個體，或一個 `CustomSystemInstructions` 執行個體（聯集型別 `SystemInstructions = CustomSystemInstructions | TemplatedSystemInstructions`）。 所有指示類別皆自以下項目匯出 `google.antigravity` 和 `google.antigravity.types`.

| 格式 | 預設鷹架 | 身分覆寫 | 具名區段 | 何時使用 |
| --- | --- | --- | --- | --- |
| `str` | 已保留 | 保留預設值 | 自動包裝在一個 `user_system_instructions` 區段 | 快速的單區塊規則或網域上下文。 |
| `TemplatedSystemInstructions` | 已保留 | 選填 `identity` | 零或多個 `SystemInstructionSection` 項目 | 建議用於需要自訂角色與結構化指南的正式環境代理。 |
| `CustomSystemInstructions` | 已完全取代 | 手動，位於 `text` | 手動，位於 `text` （選用的外部 `title` 標籤） | 需要完整控制系統提示詞中每個權杖的進階案例。 |

### 純字串簡寫

標題為「純字串簡寫」的章節

當您傳遞純 `str`，SDK 會自動將其正規化為 `TemplatedSystemInstructions(sections=[SystemInstructionSection(content=...)])` 搭配預設區段標題 `"user_system_instructions"`。代理會保留其 預設執行階段指示、工作區上下文、技能探索指引與 工具使用慣例。

```
from google.antigravity import Agent, LocalAgentConfig

config = LocalAgentConfig(
    system_instructions=(
        "Focus on Python 3.10+ type safety. Prefer concise explanations and "
        "cite exact file paths and line numbers for every finding."
    ),
)

async with Agent(config) as agent:
    response = await agent.chat("Review src/parser.py for typing issues.")
    print(await response.text())
```

### 範本化系統指示

「範本化系統指示」章節

使用 `TemplatedSystemInstructions` 當您想要以 覆寫代理的角色設定 `identity` 並附加一或多個具名的 `SystemInstructionSection` 區塊， 同時保持預設測試框架骨架完整。

- `TemplatedSystemInstructions(identity: str | None = None, sections: list[SystemInstructionSection] = [])`
- `SystemInstructionSection(content: str, title: str = "user_system_instructions")`

不同的區段標題有助於組織特定項目的領域規則、輸出慣例與指引： [自訂或內建工具](/docs/sdk/tools):

```
from google.antigravity import (
    Agent,
    LocalAgentConfig,
    SystemInstructionSection,
    TemplatedSystemInstructions,
)

def check_style_guide(language: str) -> str:
    """Returns style guide rules for the specified programming language."""
    if language.lower() == "python":
        return "Use snake_case for functions and variables, CamelCase for classes."
    return "No language-specific rules configured."

instructions = TemplatedSystemInstructions(
    identity=(
        "You are a senior code quality reviewer. Review changes for "
        "readability, maintainability, and adherence to project style rules."
    ),
    sections=[
        SystemInstructionSection(
            title="review_criteria",
            content=(
                "- Prioritize correctness and clarity over micro-optimizations.\n"
                "- Require descriptive function and variable names."
            ),
        ),
        SystemInstructionSection(
            title="tool_guidance",
            content=(
                "Always call `check_style_guide` before commenting on naming "
                "or formatting conventions."
            ),
        ),
    ],
)

config = LocalAgentConfig(
    system_instructions=instructions,
    tools=[check_style_guide],
)

async with Agent(config) as agent:
    response = await agent.chat(
        "Review this Python function: `def COMPUTE_TOTAL(X): return X * 2`"
    )
    print(await response.text())
```

### 自訂系統指示

「自訂系統指示」章節

使用 `CustomSystemInstructions(text: str, title: str | None = None)` 僅在 需要取代整個預設系統提示詞時。

- `text`：直接傳送至執行階段的原始系統提示詞主體。
- `title`：選用的區段標籤名稱（`None` 依預設）。當設為 非空字串時，執行階段會算繪 `text` 內部 `<title>...</title>` 標籤 （將任何空格替換為 `title` 使用底線，例如 `"My Agent"` 成為 `<My_Agent>`）而非預設通用 `<System>` 包裝器。

```
import os
import sys
from google.antigravity import Agent, CustomSystemInstructions, LocalAgentConfig

workspace = os.getcwd()
prompt_text = f"""
<identity>
You are a security-focused code auditor. Report concrete vulnerabilities with
file paths, severity ratings, and minimal remediation diffs.
</identity>

<environment>
Operating system: {sys.platform}
Workspace root: {workspace}
</environment>

<rules>
- Never modify files or execute destructive commands.
- Quote the relevant lines before recommending a fix.
</rules>
""".strip()

config = LocalAgentConfig(
    system_instructions=CustomSystemInstructions(
        text=prompt_text,
        title="auditor_system_prompt",
    ),
)

async with Agent(config) as agent:
    response = await agent.chat("Audit this snippet: `eval(user_input)`")
    print(await response.text())
```

### 子代理指示

標題為「子代理指示」的章節

使用…設定的靜態子代理 `types.SubagentConfig` 接受相同 `system_instructions: str | SystemInstructions | None` 欄位：

- `None` 繼承根代理的 `system_instructions`.
- 純文字 `str` 和 `TemplatedSystemInstructions` 附加至（或覆寫）子代理預設指示的 身分。
- `CustomSystemInstructions` 取代子代理的預設 `<identity>` 區段，同時保留其餘內建子代理執行階段區段（與 根層級不同 `CustomSystemInstructions`，其會取代整個系統 提示詞）。

```
from google.antigravity import (
    LocalAgentConfig,
    SystemInstructionSection,
    TemplatedSystemInstructions,
    types,
)

reviewer = types.SubagentConfig(
    name="security_reviewer",
    description="Audits diffs for injection, auth, and secret-handling issues.",
    system_instructions=TemplatedSystemInstructions(
        identity="You are an application security specialist.",
        sections=[
            SystemInstructionSection(
                title="scope",
                content="Report high-confidence security findings only.",
            ),
        ],
    ),
)

config = LocalAgentConfig(subagents=[reviewer])
```

請參閱 [子代理](/docs/sdk/subagents) 適用於子代理工具範圍、模型覆寫 與技能繼承。

## 使用以下項目控制互動風格： `AgentBehavior`

標題為「使用 AgentBehavior 控制互動風格」的章節

設定 `AgentBehavior` 於 `CapabilitiesConfig(agent_behavior=...)` （或於 `types.SubagentCapabilities(agent_behavior=...)` 適用於靜態子代理），用於調整 執行階段如何框定規劃、自主性與提示詞大小。

| 列舉成員 | 值 | 預設 | 行為 |
| --- | --- | --- | --- |
| `AgentBehavior.AUTONOMOUS` | `"autonomous"` | 是 | 非互動執行。指示代理端對端解決任務，無需等待人工輸入。 |
| `AgentBehavior.INTERACTIVE` | `"interactive"` | 否 | 協作式執行。指示代理提出計畫、檢查假設，並跨回合與使用者合作；啟用規劃模式與內建斜線指令。 |
| `AgentBehavior.MINIMAL` | `"minimal"` | 否 | 適用於小型上下文與裝置端模型的精簡提示詞設定檔。將預設指示篩選為核心身分、準則與溝通風格。 |

```
from google.antigravity import (
    AgentBehavior,
    CapabilitiesConfig,
    LocalAgentConfig,
)

config = LocalAgentConfig(
    capabilities=CapabilitiesConfig(
        agent_behavior=AgentBehavior.INTERACTIVE,
    ),
)
```

## 以程式化方式執行內建斜線指令

標題為「以程式方式執行內建斜線指令」的章節

您可以前置結構化 `types.SlashCommand` 部分至提示詞序列，以 觸發內建 harness 指令，無須仰賴原始字串剖析。兩者 `SlashCommand` 和 `BuiltinSlashCommandName` 從……匯出 `google.antigravity.types`:

- `types.BuiltinSlashCommandName.PLAN` (`"plan"`）：指示代理 檢查任務、產生結構化 Markdown 實作計畫產出物， 置於 `app_data_dir`，並於實作前暫停以供審查。
- `types.SlashCommand(name: BuiltinSlashCommandName)`：不可變 `Content` 基本型別，包含在提示詞清單中，與文字或媒體附件並列。

配對 `SlashCommand(name=BuiltinSlashCommandName.PLAN)` 與 `AgentBehavior.INTERACTIVE` 以及允許檔案操作的政策，讓 代理可以將計畫產出物寫入 `app_data_dir` （必須是絕對 路徑；請參閱 [工作階段與內容](/docs/sdk/sessions)):

```
import pathlib
import tempfile
from google.antigravity import (
    Agent,
    AgentBehavior,
    CapabilitiesConfig,
    LocalAgentConfig,
    policy,
    types,
)

with tempfile.TemporaryDirectory() as tmpdir:
    config = LocalAgentConfig(
        workspaces=[tmpdir],
        app_data_dir=tmpdir,
        policies=[policy.allow_all()],
        capabilities=CapabilitiesConfig(
            agent_behavior=AgentBehavior.INTERACTIVE,
        ),
    )

    async with Agent(config) as agent:
        prompt = [
            types.SlashCommand(name=types.BuiltinSlashCommandName.PLAN),
            "Build a CLI utility that validates CSV files against a schema.",
        ]
        response = await agent.chat(prompt)
        print(await response.text())

        # Inspect generated Markdown plan artifacts in app_data_dir
        for plan_path in pathlib.Path(tmpdir).rglob("*.md"):
            print(f"Generated plan artifact: {plan_path}")
```

## 設定人機協作問題

標題為「設定人機協作問題」的章節

當提示詞不明確時，互動式代理可以在回合中途暫停，並使用以下方式向 使用者提出結構化多選或自由形式問題 `ask_question` 工具。啟用此流程需要三個部分：

- **選擇加入 `BuiltinTools.ASK_QUESTION`**: `BuiltinTools.ASK_QUESTION` 未包含 於 `BuiltinTools.default()`。使用以下項目明確新增 `enabled_tools=[*BuiltinTools.default(), BuiltinTools.ASK_QUESTION]` 讓 執行階段公開 `ask_question` 至模型。
- **使用 `AgentBehavior.INTERACTIVE`**：設定 `CapabilitiesConfig(agent_behavior=AgentBehavior.INTERACTIVE)` 讓代理 協作，而非默默猜測。
- **註冊互動掛鉤**：附加 `interactive.AskQuestionHook()` 針對 終端機提示詞，請實作自訂 `@hooks.on_interaction` 適用於網頁 或應用程式 UI 的處理常式，或以……啟動工作階段 `interactive.run_interactive_loop()`.

### 在終端機中使用提示詞搭配 `AskQuestionHook`

標題為「在終端機中使用 AskQuestionHook 進行提示」的章節

`AskQuestionHook` （來自 `google.antigravity.utils.interactive`）會於終端機中呈現傳入的 問題，並將使用者的選擇傳回作用中的回合：

```
import sys
from google.antigravity import (
    Agent,
    AgentBehavior,
    BuiltinTools,
    CapabilitiesConfig,
    LocalAgentConfig,
)
from google.antigravity.utils import interactive

config = LocalAgentConfig(
    system_instructions=(
        "When a request is underspecified, call `ask_question` to clarify "
        "requirements before making changes."
    ),
    hooks=[interactive.AskQuestionHook()],
    capabilities=CapabilitiesConfig(
        agent_behavior=AgentBehavior.INTERACTIVE,
        enabled_tools=[*BuiltinTools.default(), BuiltinTools.ASK_QUESTION],
    ),
)

async with Agent(config) as agent:
    response = await agent.chat("Set up testing for this project.")
    async for token in response:
        sys.stdout.write(token)
        sys.stdout.flush()
    print()
```

### 執行互動式開發 REPL

標題為「執行互動式開發 REPL」的章節

如需本機原型製作， `run_interactive_loop(config, agent_class=Agent)` 啟動 一個多回合終端機 REPL，會自動附加 `AskQuestionHook`，設定 `AgentBehavior.INTERACTIVE`，並將預設值升級 `confirm_run_command()` 拒絕規則，改為互動式確認提示。請包含 `BuiltinTools.ASK_QUESTION` 於 `enabled_tools` 讓代理在工作階段期間提出結構化 問題：

```
from google.antigravity import (
    AgentBehavior,
    BuiltinTools,
    CapabilitiesConfig,
    LocalAgentConfig,
)
from google.antigravity.utils.interactive import run_interactive_loop

config = LocalAgentConfig(
    system_instructions="Collaborate with the user and clarify ambiguous goals.",
    capabilities=CapabilitiesConfig(
        agent_behavior=AgentBehavior.INTERACTIVE,
        enabled_tools=[*BuiltinTools.default(), BuiltinTools.ASK_QUESTION],
    ),
)

await run_interactive_loop(config)
```

### 以程式設計方式處理問題

標題為「以程式方式處理問題」的章節

在非終端機應用程式中，註冊 `@hooks.on_interaction` 接受 ……的掛鉤 `types.AskQuestionInteractionSpec` 並傳回 `types.QuestionHookResult`:

```
from google.antigravity import hooks, types

@hooks.on_interaction
async def answer_questions(
    spec: types.AskQuestionInteractionSpec,
) -> types.QuestionHookResult:
    responses: list[types.QuestionResponse] = []
    for entry in spec.questions:
        # Route entry.question and entry.options to your UI or workflow
        if entry.options:
            responses.append(
                types.QuestionResponse(
                    selected_option_ids=[entry.options[0].id],
                )
            )
        else:
            responses.append(
                types.QuestionResponse(freeform_response="Use pytest.")
            )
    return types.QuestionHookResult(responses=responses)
```

如需完整的工具群組設定，請參閱 [工具與技能](/docs/sdk/tools)。如需 完整 `on_interaction` 掛鉤介面與生命週期階段，請參閱 [生命週期掛鉤與觸發器](/docs/sdk/lifecycle).

## 範例程式碼

「範例程式碼」章節

探索 GitHub 上 SDK 存放區中的可執行指令碼：

- [`persona_config.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/persona_config.py)：具備自訂區段的範本化系統指示，以及完整 `CustomSystemInstructions` 覆寫。
- [`slash_commands.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/slash_commands.py)：程式化 `/plan` 搭配……執行 `types.SlashCommand` 和 `AgentBehavior.INTERACTIVE`.
- [`human_in_the_loop.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/human_in_the_loop.py)：互動式澄清提示，搭配 `AskQuestionHook` （新增 `BuiltinTools.ASK_QUESTION` 至 `enabled_tools` 如先前所示）。

## 後續步驟

「後續步驟」章節

- [串流與多模態](/docs/sdk/streaming)：串流回應權杖與 想法、附加媒體，並取消進行中的回合。
- [工具與技能](/docs/sdk/tools)：設定 `BuiltinTools`，自訂 Python 工具與 Agent Skills。
- [生命週期掛鉤與觸發器](/docs/sdk/lifecycle)：使用掛鉤攔截互動、 回合與工具呼叫。
- [政策與沙箱機制](/docs/sdk/policies)：將互動式代理與以下項目配對 `ask_user` 核准規則與命令沙箱。

上一個
本機模型

下一步
串流與多模態

您的下載已開始您如何得知我們？請選一個。這有助於我們接觸更多像您一樣的人。感謝您讓我們知道！
