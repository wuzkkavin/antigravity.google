子代理 - Antigravity SDK
sdk
Antigravity SDK
Antigravity SDK
子代理 - Antigravity SDK Antigravity SDK Antigravity SDK
Antigravity SDK
# 子代理

標題為「Subagents」的章節

將聚焦的子任務委派給在各自上下文視窗中執行的子代理，並將精煉後的結果傳回父代理。您可以仰賴內建的動態自我委派、註冊靜態專家子代理，並搭配 `types.SubagentConfig`，隔離自訂工具與技能至每個子代理，並以有界遞迴深度建置多層階層。

## 動態自我委派

標題為「動態自我委派」的章節

子代理委派預設於…啟用 `LocalAgentConfig`: `CapabilitiesConfig.enable_subagents` 預設為 `True`，與 `BuiltinTools.INVOKE_SUBAGENT` （線路名稱 `invoke_subagent`）包含於 `BuiltinTools.default()`。若未註冊任何自訂 `SubagentConfig`，根代理可以產生 `"self"` 子代理會複製父代的指示與工具存取權，以卸載嘈雜的研究或多檔案探索工作。

```
from google.antigravity import Agent, LocalAgentConfig

# enable_subagents=True and BuiltinTools.INVOKE_SUBAGENT are active by default
config = LocalAgentConfig(workspaces=["./repo"])

async with Agent(config) as agent:
    response = await agent.chat(
        "Use a subagent to inspect all packages under src/ and summarize their dependencies."
    )
    print(await response.text())
```

### 停用子代理委派

標題為「停用子代理委派」的章節

設定 `enable_subagents=False` 於 `CapabilitiesConfig` 至關閉兩者 `invoke_subagent` 和 `run_workflow` （ `.lightweight()` 和 `.eval()` 設定預設值也會設定 `enable_subagents=False`）。僅停用 `invoke_subagent` 同時保留 `BuiltinTools.RUN_WORKFLOW` 使用中，請傳遞 `disabled_tools=[BuiltinTools.INVOKE_SUBAGENT]`:

```
from google.antigravity import (
    BuiltinTools,
    CapabilitiesConfig,
    LocalAgentConfig,
)

# Turn off all subagent and workflow spawning
no_subagents = LocalAgentConfig(
    capabilities=CapabilitiesConfig(enable_subagents=False),
)

# Disable ad-hoc invoke_subagent calls while keeping run_workflow available
workflows_only = LocalAgentConfig(
    capabilities=CapabilitiesConfig(
        disabled_tools=[BuiltinTools.INVOKE_SUBAGENT],
    ),
)
```

## 靜態專家子代理

標題為「靜態專家子代理」的章節

使用以下項目定義專用子代理： `types.SubagentConfig` 並將其傳遞給 `LocalAgentConfig(subagents=[...])`。每個專家可以定義自己的指示、內建功能、自訂 Python 工具、模型名稱與技能可見性。

```
from google.antigravity import (
    Agent,
    BuiltinTools,
    LocalAgentConfig,
    types,
)

security_reviewer = types.SubagentConfig(
    name="security_reviewer",
    description="Audits Python files for injection, auth, and secret-handling bugs.",
    system_instructions=(
        "Inspect the requested files and report concrete vulnerabilities "
        "with file paths, line numbers, and remediation steps."
    ),
    capabilities=types.SubagentCapabilities(
        enabled_tools=[BuiltinTools.VIEW_FILE],
    ),
)

test_writer = types.SubagentConfig(
    name="test_writer",
    description="Creates and updates pytest unit tests for specified modules.",
    system_instructions="Write focused pytest tests covering edge cases.",
    capabilities=types.SubagentCapabilities(
        enabled_tools=BuiltinTools.file_tools(),
    ),
)

config = LocalAgentConfig(
    workspaces=["./project"],
    subagents=[security_reviewer, test_writer],
)

async with Agent(config) as agent:
    response = await agent.chat(
        "Ask security_reviewer to audit src/auth.py, then have test_writer add regression tests."
    )
    print(await response.text())
```

### `types.SubagentConfig` 參數

標題為「types.SubagentConfig 參數」的章節

| 參數 | 類型 | 預設 | 描述 |
| --- | --- | --- | --- |
| `name` | `str` | 必要 | 供以下項目使用的唯一識別碼 `invoke_subagent`, `allowed_subagents`，與 `workflows.agent(type_name=...)` （請勿使用 `"self"`，其保留給內建動態複製子代理）。 |
| `description` | `str` | 必要 | 簡潔的說明，告知委派代理何時呼叫此子代理。 |
| `system_instructions` | `str | SystemInstructions | None` | `None` | 選用的子代理指示（`None` 繼承根代理的 `system_instructions`）。純 `str` 和 `TemplatedSystemInstructions` 附加至（或覆寫其身分）預設子代理指示； `CustomSystemInstructions` 取代預設 `<identity>` 區段，同時保留其餘內建子代理執行階段區段（請參閱 [角色與指示](/docs/sdk/personas)). |
| `capabilities` | `SubagentCapabilities | None` | `None` | 內建工具、行為、委派與 shell 設定。當 `None`，預設為 `BuiltinTools.read_only()`. |
| `tools` | `list[Callable[..., Any] | str] | None` | `[]` | 公開給此子代理的自訂 Python 工具可呼叫物件或已註冊的工具名稱。 |
| `model` | `str | None` | `None` | 選用的模型名稱覆寫（例如， `"gemini-4-hydrogen"`）。一律針對父代理設定的端點執行。 |
| `skills_config` | `SubagentSkillsConfig | SubagentInheritSkillsConfig | SubagentNoneSkillsConfig | SubagentOverrideSkillsConfig | None` | `None` | 控制子代理如何繼承、覆寫或停用技能。當 `None`，繼承所有父技能。 |

### `types.SubagentCapabilities` 參數

標題為「types.SubagentCapabilities 參數」的章節

何時 `SubagentConfig.capabilities` 保留為 `None`，子代理僅接收 `BuiltinTools.read_only()` (`view_file`, `read_url_content`, `schedule`，與 `finish`）讓專家無法意外修改檔案或執行命令。提供 `types.SubagentCapabilities` 執行個體，以授與範圍更廣或更窄的內建工具：

| 參數 | 類型 | 預設 | 描述 |
| --- | --- | --- | --- |
| `agent_behavior` | `AgentBehavior` | `AgentBehavior.AUTONOMOUS` | 子代理的執行模式（`AUTONOMOUS`, `INTERACTIVE`，或 `MINIMAL`). |
| `allowed_subagents` | `list[str] | None` | `None` | 當啟用巢狀委派時，此子代理可呼叫的已宣告子代理名稱允許清單（空清單 `[]` 行為類似 `None` 並允許所有已宣告的子代理；省略 `INVOKE_SUBAGENT` 至封鎖委派）。無法在以下情況設定 `INVOKE_SUBAGENT` 和 `RUN_WORKFLOW` 已停用或從……省略 `enabled_tools`. |
| `enabled_tools` | `list[BuiltinTools] | None` | `None` | 內建工具的明確允許清單。與以下項目互斥： `disabled_tools`。傳入 `[]` （或 `BuiltinTools.none()`）停用所有內建工具。 |
| `disabled_tools` | `list[BuiltinTools] | None` | `None` | 從以下項目減去的明確拒絕清單： `BuiltinTools.default()`。與…互斥 `enabled_tools`. |
| `run_command_config` | `RunCommandConfig | None` | `None` | 選用的每子代理 `run_command` 設定。在本機代理設定上，覆寫每個子代理的 `timeout_seconds` （當 `run_command` 已啟用），而 `enable_daemons` 和 `enable_sandbox` 繼承自根代理的 `CapabilitiesConfig.run_command_config`. |

## 限定範圍的自訂工具與模型覆寫

標題為「限定範圍的自訂工具與模型覆寫」的章節

### 將自訂工具限定於子代理

標題為「將自訂工具限定於子代理」的章節

傳遞給以下項目的自訂 Python 工具： `SubagentConfig(tools=[...])` 會自動向工作階段的……註冊 `ToolRunner` 且僅對該子代理公開，除非您也將其包含在根 `LocalAgentConfig(tools=[...])`。同樣地，僅註冊於根代理上的自訂工具會對靜態子代理隱藏，除非列於（作為可呼叫物件或其字串名稱） `SubagentConfig.tools`。根 `mcp_servers` 會由動態……繼承 `"self"` 子代理，而靜態 `SubagentConfig` 專家與根 MCP 伺服器隔離。

### 按子代理覆寫模型

標題為「依子代理覆寫模型」的章節

設定 `model="<model-name>"` 於 `SubagentConfig` 至將專家路由至與父代理不同的模型（例如，將主要協調器模型與較輕量的專家模型配對）。與以下項目不同 `LocalAgentConfig.model`, `SubagentConfig.model` 接受模型名稱字串，而非 `ModelTarget` 且一律使用父代理的端點與憑證。

```
from google.antigravity import Agent, BuiltinTools, LocalAgentConfig, types

def query_compliance_rules(rule_id: str) -> str:
    """Looks up internal compliance guidance for a rule ID."""
    return f"{rule_id}: Require parameterized SQL queries."

def publish_release_tag(tag: str) -> str:
    """Creates a release tag (root agent only)."""
    return f"Published {tag}"

compliance_checker = types.SubagentConfig(
    name="compliance_checker",
    description="Checks source files against compliance rules.",
    model="gemini-4-hydrogen",
    # Only compliance_checker sees query_compliance_rules;
    # it cannot see or call publish_release_tag.
    tools=[query_compliance_rules],
    capabilities=types.SubagentCapabilities(
        enabled_tools=[BuiltinTools.VIEW_FILE],
    ),
)

config = LocalAgentConfig(
    tools=[publish_release_tag],
    subagents=[compliance_checker],
)

async with Agent(config) as agent:
    response = await agent.chat(
        "Have compliance_checker verify rule SEC-101 across src/db/."
    )
    print(await response.text())
```

如需完整的自訂工具功能，包括 `async def` 函式， `ToolContext`，以及媒體傳回值，請參閱 [工具與技能](/docs/sdk/tools).

## 隔離子代理技能（`skills_config`)

標題為「隔離子代理技能 (skills_config)」的章節

根據預設（`skills_config=None`），每個子代理都會繼承父代理上設定的所有技能。設定 `skills_config` 於 `types.SubagentConfig` 至以下三種模式設定之一（直接或包裝於 `types.SubagentSkillsConfig(inherit_config=..., override_config=..., none_config=...)`，其最多接受一個欄位）：

- **`types.SubagentInheritSkillsConfig(skill_names=[], extra_skills_paths=[])`**：繼承父技能，可選擇限制為以下項目的允許清單 `skill_names` （空清單繼承所有父技能）並以額外項目擴充 `SKILL.md` 目錄，位於 `extra_skills_paths`.
- **`types.SubagentOverrideSkillsConfig(skills_paths=[], inline_skills=[])`**：使用子代理專屬項目完全取代父技能 `skills_paths` (`list[str]`）或 `inline_skills` (`list[InlineSkill]`）。至少其中一項 `skills_paths` 或 `inline_skills` 必須非空，否則驗證會引發 `ValueError`。於本地代理設定上（`LocalAgentConfig`, `LiteRTAgentConfig`，與 `LocalOpenAIAgentConfig`），僅限檔案系統 `skills_paths` 支援；傳遞 `inline_skills` 引發 `ValueError` 在工作階段開始時。請注意複數參數名稱 `skills_paths`.
- **`types.SubagentNoneSkillsConfig()`**：停用子代理的所有技能與技能查詢，讓其提示詞保持最小。

```
from google.antigravity import LocalAgentConfig, types

# 1. Inherit only a named subset of parent skills, plus an extra directory
security_auditor = types.SubagentConfig(
    name="security_auditor",
    description="Audits code using security review skills.",
    skills_config=types.SubagentInheritSkillsConfig(
        skill_names=["owasp-check"],
        extra_skills_paths=["./skills/security-extras"],
    ),
)

# 2. Replace parent skills with a dedicated subagent skill directory
style_reviewer = types.SubagentConfig(
    name="style_reviewer",
    description="Checks formatting and docstring rules with dedicated skills.",
    skills_config=types.SubagentOverrideSkillsConfig(
        skills_paths=["./skills/python-style"],
    ),
)

# 3. Disable all skills for a focused summarizer
summarizer = types.SubagentConfig(
    name="summarizer",
    description="Condenses audit reports without loading any skills.",
    skills_config=types.SubagentNoneSkillsConfig(),
)

config = LocalAgentConfig(
    skills_paths=["./skills/shared"],
    subagents=[security_auditor, style_reviewer, summarizer],
)
```

## 多層級階層

標題為「多層階層」的章節

預設情況下， `CapabilitiesConfig.max_subagent_depth` 是 `None`，其會強制執行單一委派層級（深度 `1`：根代理可以產生子代理，且這些子代理無法再產生子代理）。若要建置多層樹狀結構，請結合：

1. **`CapabilitiesConfig(max_subagent_depth=N, allowed_subagents=[...])`** 在根代理上，其中 `N >= 1` 設定工作階段層級的遞迴上限，以及 `allowed_subagents` 限制根代理可直接呼叫哪些子代理。
2. **`SubagentCapabilities(enabled_tools=[..., BuiltinTools.INVOKE_SUBAGENT], allowed_subagents=[...])`** 在每個委派給下一層的中介子代理上。
3. **在以下位置進行頂層註冊 `LocalAgentConfig(subagents=[...])`** 適用於階層中每個層級的每個子代理。

```
from google.antigravity import (
    Agent,
    BuiltinTools,
    CapabilitiesConfig,
    LocalAgentConfig,
    types,
)

# Leaf tier (cannot invoke further subagents)
fact_checker = types.SubagentConfig(
    name="fact_checker",
    description="Reads specific files to verify claims and line references.",
    capabilities=types.SubagentCapabilities(
        enabled_tools=[BuiltinTools.VIEW_FILE],
    ),
)

# Middle tier (can delegate only to fact_checker)
lead_researcher = types.SubagentConfig(
    name="lead_researcher",
    description="Investigates modules and delegates verification to fact_checker.",
    capabilities=types.SubagentCapabilities(
        enabled_tools=[
            BuiltinTools.VIEW_FILE,
            BuiltinTools.INVOKE_SUBAGENT,
        ],
        allowed_subagents=["fact_checker"],
    ),
)

# Root tier (can delegate only to lead_researcher; depth ceiling >= 2)
config = LocalAgentConfig(
    workspaces=["./project"],
    # Register every subagent in the tree, including leaf subagents
    subagents=[lead_researcher, fact_checker],
    capabilities=CapabilitiesConfig(
        max_subagent_depth=3,
        allowed_subagents=["lead_researcher"],
    ),
)

async with Agent(config) as agent:
    response = await agent.chat(
        "Use lead_researcher to map the connection layer and verify timeout defaults."
    )
    print(await response.text())
```

## 政策繼承、掛鉤與軌跡檢查

標題為「政策繼承、掛鉤與軌跡檢查」的章節

### 繼承的政策與生命週期掛鉤

標題為「繼承的政策與生命週期掛鉤」的章節

子代理未定義個別的 `policies` 或 `hooks` 清單。安全政策與工具生命週期掛鉤（`@hooks.pre_tool_call_decide`, `@hooks.post_tool_call`，與 `@hooks.on_tool_error`）已註冊於根 `LocalAgentConfig` 強制執行兩者 `invoke_subagent` 呼叫本身，以及每個內建、自訂或（對於 `"self"` 子代理）繼承的 MCP 工具呼叫，位於子代理軌跡內。工作階段層級 `BudgetConfig` 上限與 OpenTelemetry 跨度（`otel.get_otel_hooks()`）亦涵蓋子軌跡；請參閱 [政策與沙箱機制](/docs/sdk/policies), [生命週期掛鉤與觸發器](/docs/sdk/lifecycle)，與 [可觀察性、評估與錯誤](/docs/sdk/observability).

### 檢查子代理步驟與權杖用量

標題為「檢查子代理步驟與權杖用量」的章節

每個 `types.Step` 於 `agent.conversation.history` 帶有階層中繼資料：

- `step.depth`: `0` 適用於根代理對話（`>= 1` 適用於會回報深度的後端上的子代理；在本地代理設定中， `step.depth` 維持 `0` 適用於所有步驟，因此請檢查 `bool(step.parent_trajectory_id)` 至識別子代理步驟）。
- `step.trajectory_id`：擁有該步驟的軌跡識別碼。
- `step.parent_trajectory_id`：產生子代理的父軌跡識別碼，或 `""` 適用於根步驟。

針對權杖計費， `agent.conversation.trajectory_usages` 傳回 `dict[str, UsageMetadata]` 以…為鍵 `trajectory_id` （涵蓋根軌跡與每個子代理軌跡），而 `response.usage_metadata` 和 `agent.conversation.total_usage` 追蹤彙總的回合與工作階段總計：

```
from google.antigravity import Agent, LocalAgentConfig

async with Agent(LocalAgentConfig()) as agent:
    response = await agent.chat(
        "Delegate a summary of README.md to a subagent and report the key points."
    )
    await response.text()

    # Inspect steps emitted inside child subagent trajectories
    for step in agent.conversation.history:
        if step.parent_trajectory_id and step.tool_calls:
            names = [tc.name for tc in step.tool_calls]
            print(
                f"traj={step.trajectory_id} "
                f"parent={step.parent_trajectory_id} tools={names}"
            )

    # Compare token usage per trajectory
    for traj_id, usage in agent.conversation.trajectory_usages.items():
        print(f"{traj_id}: {usage.total_token_count} total tokens")
```

## 選擇多代理模式

標題為「選擇多代理模式」的章節

| 模式 | 控制流程的運作方式 | 最適合 |
| --- | --- | --- |
| **宣告式子代理** (`subagents=[...]`, `invoke_subagent`) | 父模型會在執行階段決定何時呼叫哪位專家以及呼叫哪位專家。 | 開放式任務，其分解方式取決於代理發現的內容。 |
| **動態工作流程** (`beta.workflows`, [工作流程](/docs/sdk/workflows)) | Python 程式碼控制各階段， `parallel()` 扇出， `pipeline()` 階段， `call_tool()`，以及多回合 `WorkflowAgent` 迴圈（包括 `type_name="<subagent>"`). | 可重複的稽核、扇出／扇入管線，以及具備結構描述型別中間輸出的確定性多步驟協調。 |
| **對等 `Agent` 執行個體** (`asyncio.gather` 或反應式迴圈） | 您的主機應用程式會建立多個頂層 `Agent` 執行個體，並在它們之間傳遞訊息。 | 多角色辯論、每個代理各自的端點或安全政策，以及長時間的對等協調（請參閱 [`round_based_chat.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/deep_dives/round_based_chat.py) 和 [`async_chat.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/deep_dives/async_chat.py)). |

## 相關範例與後續步驟

標題為「相關範例與後續步驟」的章節

- [`examples/getting_started/subagents.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/subagents.py)：動態自我委派、靜態 `SubagentConfig` 搭配隔離的自訂工具，以及三層 `max_subagent_depth` 階層。
- [`examples/deep_dives/round_based_chat.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/deep_dives/round_based_chat.py) 和 [`examples/deep_dives/async_chat.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/deep_dives/async_chat.py)：同步與完全非同步的點對點多代理迴圈。
- **[工作流程](/docs/sdk/workflows)**：編排已註冊的 `SubagentConfig` 專家，來自具型別的 Python 工作流程程式碼，使用 `beta.workflows`.
- **[工具與技能](/docs/sdk/tools)**：建置自訂工具並撰寫 `SKILL.md` 或 `InlineSkill` 定義。
- **[可觀察性、評估與錯誤](/docs/sdk/observability)**：使用 OpenTelemetry 追蹤巢狀子代理執行，並檢查軌跡用量。

上一個
MCP

下一步
工作流程

您的下載已開始您如何得知我們？請選一個。這有助於我們接觸更多像您一樣的人。感謝您讓我們知道！
