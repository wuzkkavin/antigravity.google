子代理 - Antigravity SDK
sdk
Antigravity SDK
Antigravity SDK
子代理 - Antigravity SDK Antigravity SDK Antigravity SDK
Antigravity SDK
# 多代理子代理委派

「多代理子代理委派」章節

跨越具備隔離工具集與執行內容的專業子代理，協調複雜任務。

子代理可以協助您的主代理處理複雜任務。主代理可以 將任務拆解，並將子任務委派給子代理，每個子代理都有其 獨立的上下文視窗。

根據您的使用案例，您可以運用 [動態自我複製子代理](#dynamic-self-cloning-subagents) 或 [靜態自訂子代理](#static-custom-subagents).

## 動態自我複製子代理

「動態自我複製子代理」章節

您的主代理可以建立繼承其權限與工具集的子代理。

例如，你可以啟用執行期間的動態子代理建立，使 主代理能按需產生子代理：

```
from google.antigravity import Agent, LocalAgentConfig, types

config = LocalAgentConfig(
    capabilities=types.CapabilitiesConfig(enable_subagents=True)
)

async with Agent(config) as agent:
    response = await agent.chat("Decompose and audit this codebase.")
    print(await response.text())
```

## 靜態自訂子代理

「靜態自訂子代理」章節

您可以使用 SDK 定義子代理， 搭配專用工具、模型覆寫、 技能設定，或與主代理不同的特定系統指示。 傳遞給子代理的自訂工具 `tools` 清單會自動 向執行階段註冊，並限定於該子代理的上下文，除非同時 包含在父代理的 `tools` 清單。

例如，你可以設定專精於程式碼審查的子代理：

```
from google.antigravity import Agent, LocalAgentConfig, types

def my_custom_reviewer_tool(file_path: str) -> str:
    """Audits docstrings in a python file."""
    # Add your custom tool logic here
    return f"Verified {file_path}"

reviewer = types.SubagentConfig(
    name="code_reviewer",
    description="Audits source code for style compliance.",
    system_instructions="Check function docstrings in Python files.",
    tools=[my_custom_reviewer_tool],
)

config = LocalAgentConfig(
    subagents=[reviewer],
)

async with Agent(config) as agent:
    response = await agent.chat(
        "Check function docstrings in Python files under src/."
    )
    print(await response.text())
```

### 設定子代理技能（`skills_config`)

標題為「Configuring subagent skills (skills_config)」的章節

預設情況下，子代理會繼承父代理上設定的所有技能。您可 透過設定以下項目，控制每個子代理探索與存取技能的方式 `skills_config` 於 `SubagentConfig` 至三種模式之一（或將其中一種包裝於 `types.SubagentSkillsConfig`):

- **`types.SubagentInheritSkillsConfig`**：繼承父代理技能，可選擇 依允許清單篩選 `skill_names` 並以額外的 檔案系統目錄擴充 `extra_skills_paths`.
- **`types.SubagentOverrideSkillsConfig`**：以 子代理專屬項目完全取代父代理技能 `skills_paths` 或記憶體內 `inline_skills` (`types.InlineSkill`）。至少其中一項 `skills_paths` 或 `inline_skills` 必須 為非空白。
- **`types.SubagentNoneSkillsConfig`**：停用子代理的所有技能， 將其上下文與父代理技能隔離。

```
from google.antigravity import Agent, InlineSkill, LocalAgentConfig, types

# 1. Filter inherited parent skills by name and add an extra directory
security_auditor = types.SubagentConfig(
    name="security_auditor",
    description="Audits code using security skills.",
    skills_config=types.SubagentInheritSkillsConfig(
        skill_names=["owasp-check"],
        extra_skills_paths=["/path/to/security-skills"],
    ),
)

# 2. Override parent skills with subagent-only paths or inline skills
style_reviewer = types.SubagentConfig(
    name="style_reviewer",
    description="Checks formatting rules with dedicated skills.",
    skills_config=types.SubagentOverrideSkillsConfig(
        skills_paths=["/path/to/style-skills"],
        inline_skills=[
            InlineSkill(
                name="docstring-style",
                description="Google Python docstring conventions.",
                content="# Docstrings\nRequire Args and Returns sections.",
            )
        ],
    ),
)

# 3. Disable all skills for a lightweight helper subagent
summarizer = types.SubagentConfig(
    name="summarizer",
    description="Summarizes findings without loading any skills.",
    skills_config=types.SubagentNoneSkillsConfig(),
)

config = LocalAgentConfig(
    skills_paths=["/path/to/parent-skills"],
    subagents=[security_auditor, style_reviewer, summarizer],
)
```

## 範例程式碼

「範例程式碼」章節

關於完整的可運作程式碼範例，請查看 GitHub 儲存庫：

- [`subagents.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/subagents.py)

上一個
政策

下一步
結構化輸出

您的下載已開始您如何得知我們？請選一個。這有助於我們接觸更多像您一樣的人。感謝您讓我們知道！
