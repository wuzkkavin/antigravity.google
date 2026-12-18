從 Claude Code 遷移
2-0
Antigravity 應用程式
開始使用
從 Claude Code 遷移 Antigravity App 開始使用
Antigravity 應用程式
Antigravity CLI
適用於：
Antigravity 應用程式
Antigravity CLI
# 從 Claude Code 遷移

標題為「Migrate from Claude Code」的章節

匯入您的 Claude Code MCP 伺服器、技能、斜線指令、自訂子代理，以及 `CLAUDE.md` 直接在以下位置內撰寫指示 **Antigravity 應用程式**，無需 CLI 指令。如果您也在以下位置安裝了 Claude Code 外掛程式 `~/.claude/plugins/`，您可以選擇使用單一 CLI 指令匯入這些項目。

## 在 Antigravity 應用程式中匯入

標題為「Import in the Antigravity App」的章節

最快的遷移方式是直接在 **Antigravity 應用程式**，無需終端機指令或手動複製檔案。

1. **開始匯入** 開啟 **Antigravity 應用程式** 並以下列三種方式之一觸發內建遷移：   **從首頁**：若您選擇 **軟體工程** 期間 [新手上路](/docs/getting-started)，按一下 **從其他代理式開發者工具匯入我的設定** 位於撰寫器上方。   **內建技能**：輸入 `/migrate-agent-settings` 在任何對話中執行內建遷移 [技能](/docs/skills).   **自然語言**：直接詢問代理： `Import my setup from Claude Code into Antigravity.`
2. **確認要匯入的內容** 代理會掃描您的 Claude Code 路徑（以及您開啟的工作區的 `.mcp.json`，若工作區已開啟），並呈現依類別分組的摘要，以及將略過的任何項目與原因。它絕不會印出密鑰值，例如 API 金鑰、權杖或 `Authorization` 標頭，位於對話中。 寫入任何檔案前，請確認：  是否匯入所有內容，或排除特定項目（例如僅限工作區的 MCP 伺服器，否則會在新外掛程式內套用至全域）。 新外掛程式的名稱（預設為 `migrated-settings`).
3. **完成並設定 MCP 變數** Antigravity 會建立 `~/.gemini/config/plugins/<plugin-name>/` 與 `plugin.json`, `mcp_config.json`, `skills/`, `agents/`，與 `rules/`，驗證 JSON 檔案，並提供可直接前往以下位置此外掛程式的連結 **自訂項目**.  如果沒有 MCP 伺服器宣告 `variables`，外掛程式會自動載入，其技能、規則、代理與 MCP 伺服器會在您的下一個回合就緒。 如果任何伺服器宣告 `${VAR}` 預留位置，位於其 `variables` 清單，外掛程式會啟動 **已停用**。開啟外掛程式頁面，填入要求的值，並開啟外掛程式。

---

## 會自動遷移的內容

標題為「What migrates automatically」的章節

The **Antigravity 應用程式**的內建 `migrate-agent-settings` [技能](/docs/skills) 會將以下所有內容匯入 `~/.gemini/config/plugins/<name>/` （已安裝的除外 `~/.claude/plugins/`，使用 CLI）：

| Claude Code 來源 | 外掛程式中的目的地 | 匯入方式 |
| --- | --- | --- |
| `~/.claude.json` (`mcpServers`) | `mcp_config.json` | **Antigravity 應用程式** （內建技能） |
| `<workspace>/.mcp.json` | `mcp_config.json` | **Antigravity 應用程式** （內建技能） |
| `~/.claude/skills/*/SKILL.md` | `skills/<skill>/SKILL.md` | **Antigravity 應用程式** （內建技能） |
| `~/.claude/commands/*.md` | `skills/<cmd>/SKILL.md` | **Antigravity 應用程式** （內建技能） |
| `~/.claude/agents/*.md` | `agents/<agent>.md` | **Antigravity 應用程式** （內建技能） |
| `~/.claude/CLAUDE.md` | `rules/claude.md` | **Antigravity 應用程式** （內建技能） |
| `~/.claude/plugins/` *（選用）* | `~/.gemini/config/plugins/<plugin-name>/` | **Antigravity CLI** (`agy plugin import claude`) |

### Claude Code 檔案如何轉換

標題為「How Claude Code files are converted」的章節

- **技能（`~/.claude/skills/*/SKILL.md`)**：已完整複製，包含 `scripts/` 和 `references/`。由於 Antigravity 需要 `name` 和 `description` 每個檔案的 YAML frontmatter `SKILL.md`，遷移會自動補齊缺少的 frontmatter。
- **斜線指令（`~/.claude/commands/*.md`)**：已轉換為以各檔案命名的技能，讓您仍可使用以下方式呼叫這些技能 `/<name>`。例如以下的預留位置 `$ARGUMENTS` 和 `$1` 會改寫為自然語言指示。
- **子代理（`~/.claude/agents/*.md`)**：保留系統提示詞主體，並設定 `subagent: true` 和 `mainAgent: false`，捨棄 `model` 和 `color`，並將 Claude Code 工具授權對應至 Antigravity 的原生工具： Claude Code 工具Antigravity 工具`Read`, `Glob`, `Grep``read_file``Edit`, `MultiEdit``edit_file``Write``write_file``Bash``run_command`, `manage_task``WebSearch`, `WebFetch``search_web`
- **全域指示（`~/.claude/CLAUDE.md`)**：已轉換為 `rules/claude.md` 與 `trigger: always_on`。僅適用於 Claude Code 的工具專屬行會被移除，並在最終摘要中回報。
- **名稱衝突**：若匯入的 MCP 伺服器或子代理與現有的 Antigravity 伺服器或內建代理衝突（`self`, `browser`, `research`），Antigravity 會為其加上前置詞 `claude-` （例如， `claude-github` 或 `claude-reviewer`).

---

## 透過 CLI 匯入外掛程式（選用）

標題為「Import plugins via CLI (optional)」的章節

只有當您同時在以下位置安裝了 Claude Code 外掛程式時，才需要執行此步驟 `~/.claude/plugins/` （包含在以下位置追蹤的使用者範圍市集安裝） `~/.claude/plugins/installed_plugins.json`）。上述其餘項目已在以下環境內處理 **Antigravity 應用程式**.

```
# Import all enabled user-scope Claude Code plugins
agy plugin import claude

# Verify imported plugins and component counts
agy plugin list
```

以下導覽會匯入 `release-tools` 外掛程式，來自 `~/.claude/plugins/`，使用以下方式驗證其已轉換的技能與 MCP 伺服器 `agy plugin list`，並啟動 `agy` 以叫用已匯入的 `/release-tools:deploy-check` 技能，來自斜線指令選單：

端對端 CLI 導覽：檢查 ~/.claude/plugins/release-tools、使用 agy plugin import claude 匯入、檢查 agy plugin list，並在 agy 內呼叫 /release-tools:deploy-check。

### CLI 匯入選項

標題為「CLI import options」的章節

```
# Import a single local Claude Code plugin directory
agy plugin import /path/to/my-claude-plugin

# Re-import plugins that were already imported earlier
agy plugin import claude --force

# Import from both Claude Code and Gemini CLI in one command
agy plugin import
```

匯入 Claude Code 外掛程式時， `agy plugin import claude` 自動執行：

- 轉換 `.claude-plugin/plugin.json` 轉換為原生 `plugin.json` 資訊清單。
- 複製 `skills/` 以及資訊清單中列出的任何額外技能資料夾 `skills` 欄位。
- 轉換 `commands/*.md` 轉換為 Antigravity 技能。
- 遷移 `.mcp.json` 伺服器定義並解析 `${CLAUDE_PLUGIN_ROOT}` 路徑。
- 將支援的掛鉤事件與工具比對器轉譯為 `hooks.json`.

---

## 不會自動遷移的內容

標題為「What does not migrate automatically」的章節

部分 Claude Code 設定與 Antigravity 的模型差異過大，因此會刻意略過，並在您的遷移摘要中回報：

- **Project-level `.claude/` 目錄（`rules/`, `skills/`, `commands/`, `agents/`) 與工作區 `CLAUDE.md`**: `/migrate-agent-settings` 匯入使用者全域 `~/.claude/` 設定加上 `<workspace>/.mcp.json`。重新命名工作區 `CLAUDE.md` 檔案至 `AGENTS.md` (Antigravity 載入 `AGENTS.md` 和 `GEMINI.md` 原生支援），將工作區技能移至 `.agents/skills/` 與子代理至 `.agents/agents/`, 並轉換 `.claude/rules/*.md` (`paths:` frontmatter）至 `.agents/rules/*.md` (`trigger: glob` 與 `globs:`).
- **自動記憶（`~/.claude/projects/*/memory/MEMORY.md`)**：Claude Code 自動記憶中的動態每專案筆記不會匯入。請將持久的團隊慣例移至 `AGENTS.md` 或 `.agents/rules/`.
- **掛鉤與權限（位於 `~/.claude/settings.json`**：Claude Code 的工具名稱與允許清單語法與 Antigravity 不同。請使用以下方式直接設定這些項目 [生命週期掛鉤](/docs/hooks) 和 [權限](/docs/permissions).
- **舊版 SSE MCP 伺服器**：使用以下項目的伺服器 `"type": "sse"` 或舊版 `/sse` 沒有 Streamable HTTP 的端點會遭到標記，而非逐字複製。請切換至伺服器的 Streamable HTTP URL，或使用 stdio 橋接器將其包裝 `npx -y mcp-remote <url>`.
- **大於 24 KB 的指示檔案**：每個 Antigravity 規則檔案的上限為 24 KB。若您的 `CLAUDE.md` 超過 24 KB，代理會回報此情況，而非默默截斷，讓您可以將其拆分為聚焦的規則或技能。

---

## 給 Claude Code 使用者的 Antigravity 工作流程

標題為「適用於 Claude Code 使用者的 Antigravity 工作流程」的區段

你的設定匯入後，將你日常的 Claude Code 習慣對應到 Antigravity 內建指令與編排功能：

| Claude Code 工作流程 | Antigravity 對應項 | 備註 |
| --- | --- | --- |
| `/loop [interval] [prompt]` | `/schedule` 或 `/automation` | 使用 [`/schedule`](/docs/commands/schedule) 以計時器或 cron 喚醒目前的對話，或 [`/automation`](/docs/commands/automation) 用於獨立的重複背景執行 |
| `/batch` 和 `--worktree` | `/swarm` 或 `/run-workflow` | 將平行工作分配給具名工作者，並使用 [`/swarm`](/docs/swarm) 或 Python 編排指令碼，並使用 [`/run-workflow`](/docs/dynamic-workflows) |
| `/plan` | `/plan` 和 `/grill-me` | 在編輯前草擬可檢閱的計畫，使用 [`/plan`](/docs/plan)，或使用以下方式一次一個問題釐清需求 [`/grill-me`](/docs/commands/grill-me) |
| `/compact` 和 `/context` | `/compact` 和 `/context` | 將對話歷史摘要成檢查點，並使用 [`/compact`](/docs/commands/compact) (App 與 CLI），或透過以下方式檢查上下文用量： `/context` （CLI） |
| `/btw` | `/btw` | 提出旁支問題，而不將其加入主要對話歷史（[`/btw`](/docs/commands/btw)) |
| `/rewind` | `/rewind` （CLI）或 `/fork` | 使用以下方式回復對話記錄與檔案編輯 `/rewind` 於 [CLI 對話](/docs/cli/conversations)，或使用以下方式分支對話串 [`/fork`](/docs/fork) |
| 持續自主迴圈 | `/goal` | 讓代理持續迭代，直到目標驗證完成；不會繞過工具核准提示，這些由以下控制 [權限](/docs/permissions) ([`/goal`](/docs/commands/goal)) |
| 子代理（`~/.claude/agents/`) | 自訂子代理（`agents/*.md`) | 產生具有各自上下文與選用分支工作區的隔離子代理（[子代理](/docs/subagents)) |

### 我使用 `/loop` 在 Claude Code 中。在 Antigravity 中的對應方式是什麼？

標題為「我在 Claude Code 中使用 /loop。在 Antigravity 中的對等功能是什麼？」的區段

選擇符合迴圈需執行時長的指令：

- **工作階段內輪詢或定期檢查**：使用 [`/schedule`](/docs/commands/schedule) 設定一次性計時器或週期性 cron 運算式，喚醒您進行中的對話（例如每 10 分鐘檢查部署狀態或執行測試套件）。
- **獨立的每日或每小時任務**：使用 [`/automation`](/docs/commands/automation) 在 Antigravity App 中註冊由以下管理的背景排程自動化 **自動化** 分頁。
- **執行至完成而不暫停**：如果您使用 `/loop` 讓代理持續迭代直到測試通過，請使用 [`/goal`](/docs/commands/goal) 改為。

### 如何執行平行任務，例如 `/batch` 或 `--worktree`?

標題為「如何執行 /batch 或 --worktree 等平行任務？」的區段

使用 [`/swarm`](/docs/swarm) 將重構或遷移的各部分指派給具名的平行工作者，外加共用訊息板上的驗證者。對於確定性扇出或多階段管線，請使用 [`/run-workflow`](/docs/dynamic-workflows) 讓代理撰寫並執行 Python 編排指令碼。自訂 [子代理](/docs/subagents) 也支援隔離的分支工作區，讓並行編輯不會在磁碟上衝突。

### Antigravity 會讀取工作區 `CLAUDE.md` 自動處理檔案？

標題為「Antigravity 會自動讀取工作區 CLAUDE.md 檔案嗎？」的區段

否。Antigravity 原生探索 `AGENTS.md` 和 `GEMINI.md` 您工作區根目錄、上層目錄中的檔案，以及 `.agents/` 資料夾，但它會忽略工作區 `CLAUDE.md` 檔案。當 `/migrate-agent-settings` 轉換您的全域 `~/.claude/CLAUDE.md` 進入 `rules/claude.md`，重新命名專案層級的 `CLAUDE.md` 檔案至 `AGENTS.md` 或將它們移入 `.agents/rules/`.

### Claude Code 掛鉤與權限如何對應到 Antigravity？

標題為「Claude Code 掛鉤與權限如何對應至 Antigravity？」的區段

Antigravity 將掛鉤與權限與以下項目分開 `~/.claude/settings.json`。放置生命週期掛鉤（`SessionStart`, `PreInvocation`, `PostInvocation`, `Stop`) 與工具掛鉤（`PreToolUse`, `PostToolUse`) in `hooks.json` ([生命週期掛鉤](/docs/hooks)). 以統一的以下項目定義工具允許清單與拒絕清單： `allow`, `ask`，與 `deny` 規則（`Deny > Ask > Allow` 優先順序）位於 [權限](/docs/permissions)，並搭配作業系統層級的指令隔離，位於 [沙箱](/docs/sandbox).

### 什麼是以下功能的等效功能 `/btw` 用於快速旁支問題？

標題為「/btw 快速附帶問題的對等功能是什麼？」的區段

Antigravity 支援 [`/btw`](/docs/commands/btw) 直接用於不會汙染主討論串的旁支問題。當旁支問題變成獨立的工作線時，請使用 [`/fork`](/docs/fork) （或 **分叉對話** 在 Antigravity App 中）以分支對話歷程。

---

## 停用或還原遷移

標題為「Disable or revert a migration」的章節

由於所有已遷移的項目都位於 `~/.gemini/config/plugins/<plugin-name>/`，還原只需一個動作：

- **Antigravity 應用程式**: 開啟 **自訂項目** > **已安裝**，選取您已遷移的外掛程式（例如 `migrated-settings`），並將其關閉或解除安裝。
- **Antigravity CLI**：執行 `agy plugin disable <plugin-name>` 以暫停它，或 `agy plugin uninstall <plugin-name>` 以將其完全移除。

## 相關文件

「相關文件」章節

- **[從 Codex 遷移](/docs/migration/codex)**：移轉 Codex `config.toml` MCP 伺服器、技能、提示詞，以及 `AGENTS.md`.
- **[從 Cursor 遷移](/docs/migration/cursor)**：轉換 Cursor `.mdc` 規則與 `mcp.json` 設定。
- **[從 Gemini CLI 遷移](/docs/cli/gcli-migration)**：匯入 Gemini CLI 擴充功能、技能與 MCP 伺服器。
- **[外掛程式](/docs/plugins)**：安裝、檢查、啟用、停用與驗證 Antigravity 外掛程式。
- **[代理技能](/docs/skills)**, **[MCP](/docs/mcp)**，與 **[規則](/docs/rules)**：了解 Antigravity 如何探索與載入自訂項目。

上一個
CLI 功能

下一步
Codex

您的下載已開始您如何得知我們？請選一個。這有助於我們接觸更多像您一樣的人。感謝您讓我們知道！
