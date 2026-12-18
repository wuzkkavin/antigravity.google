從 Cursor 遷移
2-0
Antigravity 應用程式
開始使用
從 Cursor 遷移 Antigravity App 開始使用
Antigravity 應用程式
# 從 Cursor 遷移

標題為「Migrate from Cursor」的章節

匯入您的 Cursor MCP 伺服器，以及 `.cursor/rules/*.mdc` 直接在以下位置內撰寫專案規則 **Antigravity 應用程式**，無需 CLI 指令，或者在 Cursor 內安裝 Antigravity 擴充功能，即可保留您目前的編輯器。

## 在 Antigravity 應用程式中匯入

標題為「Import in the Antigravity App」的章節

1. **開始匯入** 開啟 **Antigravity 應用程式** （若您也想匯入，請保持專案工作區開啟 `.cursor/mcp.json` 或 `.cursor/rules/*.mdc`），並以下列三種方式之一啟動內建遷移：   **從首頁**：若您選擇 **軟體工程** 期間 [新手上路](/docs/getting-started)，按一下 **從其他代理式開發者工具匯入我的設定** 位於撰寫器上方。   **內建技能**：輸入 `/migrate-agent-settings` 在任何對話中執行內建遷移 [技能](/docs/skills).   **自然語言**：直接詢問代理： `Import my setup from Cursor into Antigravity.`
2. **確認要匯入的內容** 代理會列出 MCP 伺服器，以及 `.mdc` 它發現的規則，且不會在對話中印出機密值。如果工作區層級 `.cursor/mcp.json` 或 `.cursor/rules/` 檔案，代理會說明將其放入全域外掛程式會套用到每個工作區，讓您可以選擇將其排除，或將其保留為工作區範圍，位於 `.agents/rules/`. 確認要匯入的內容，並選擇外掛程式名稱（預設為 `migrated-settings`).
3. **完成並設定 MCP 變數** Antigravity 會建立 `~/.gemini/config/plugins/<plugin-name>/`，驗證 `plugin.json` 和 `mcp_config.json`，並提供可直接前往以下位置此外掛程式的連結 **自訂項目**.  游標 `${env:VAR}` 預留位置，位於 `headers`, `url`, `args`，或 `env` 會轉換為 `${VAR}` 搭配相符的 `variables` 項目（多餘的直通項目，例如 `"TOKEN": "${env:TOKEN}"` 會被捨棄，讓 stdio 伺服器繼承您的環境變數）。 如果沒有伺服器宣告 `variables`，外掛程式會自動載入，並在您的下一個回合就緒。否則，它會啟動 **已停用** 直到您在外掛程式頁面填寫這些值並將其開啟為止。

---

## 會自動遷移的內容

標題為「What migrates automatically」的章節

The **Antigravity 應用程式**的內建 `migrate-agent-settings` [技能](/docs/skills) 會將以下所有內容匯入 `~/.gemini/config/plugins/<name>/`:

| Cursor 來源 | 外掛程式中的目的地 | 轉換詳細資訊 |
| --- | --- | --- |
| `~/.cursor/mcp.json` | `mcp_config.json` | 轉換 stdio 與遠端 `url` 伺服器；改寫 `${env:VAR}` 預留位置至外掛程式 `variables` |
| `<workspace>/.cursor/mcp.json` | `mcp_config.json` | 在工作區開啟時發現（代理會警告匯入後將套用至全域） |
| `<workspace>/.cursor/rules/*.mdc` | `rules/<rule>.md` | 地圖 `alwaysApply`, `globs`，與 `description` frontmatter 對應至 Antigravity 規則觸發條件 |

---

## Cursor 如何 `.mdc` 規則對應至 Antigravity 規則

標題為「How Cursor .mdc rules map to Antigravity rules」的章節

Antigravity 會轉換每個 `.cursor/rules/<name>.mdc` 檔案至 `rules/<name>.md` 並將其觸發條件 frontmatter 對應如下：

| 游標 `.mdc` frontmatter | Antigravity 規則觸發條件 | 備註 |
| --- | --- | --- |
| `alwaysApply: true` | `trigger: always_on` | 在每次對話中載入 |
| 非空白 `globs` | `trigger: glob` | YAML 清單會被攤平成以逗號分隔的字串，大括號 glob（`**/*.{ts,tsx}`）會展開，相對路徑會加上前置詞 `**/` |
| 非空白 `description` (no `globs`) | `trigger: model_decision` | 與任務相關時自動載入 |
| 皆非 `alwaysApply`, `globs`，亦不 `description` | `trigger: manual` | 僅在明確參照時呼叫 |

**之前**

```
---
description: TypeScript API route conventions
globs:
  - src/api/**/*.{ts,tsx}
alwaysApply: false
---

Always validate request payloads with Zod before calling service handlers.
```

**之後**

```
---
trigger: glob
globs: "**/src/api/**/*.ts, **/src/api/**/*.tsx"
description: TypeScript API route conventions
---

Always validate request payloads with Zod before calling service handlers.
```

---

## 不會自動遷移的內容

標題為「What does not migrate automatically」的章節

- **Cursor 應用程式資料庫中的使用者規則與設定**：僅在 Cursor 的 UI 設定資料庫內設定的全域使用者規則不會儲存在 `.cursor/` 檔案，必須手動複製到 [規則](/docs/rules).
- **Cursor 技能（`.cursor/skills/` 和 `~/.cursor/skills/`)**: `/migrate-agent-settings` 不匯入 `.cursor/skills/`。將工作區技能資料夾複製到 `.agents/skills/<name>/SKILL.md` 與全域技能至 `~/.gemini/config/skills/<name>/SKILL.md` (已位於以下位置的技能： `.agents/skills/` 可在 Cursor 與 Antigravity 中運作，無需任何變更）。
- **Cursor 子代理（`.cursor/agents/*.md`) 與掛鉤（`.cursor/hooks.json`)**：將自訂子代理移至 `.agents/agents/*.md` 或 `~/.gemini/config/agents/*.md` 使用 Antigravity 的 `subagent` 和 `tools` frontmatter（[自訂子代理](/docs/subagents)), 並在以下項目中重新建立生命週期掛鉤： `.agents/hooks.json` 或 `~/.gemini/config/hooks.json` ([掛鉤](/docs/hooks)).
- **舊版 SSE MCP 伺服器**：具有以下項目的伺服器 `"type": "sse"` 或 `/sse` 在探索期間，沒有 Streamable HTTP 的 URL 會被標記。請改用 Streamable HTTP 或使用 stdio 橋接器 `npx -y mcp-remote <url>`.
- **大於 24 KB 的規則檔案**：每個 Antigravity 規則檔案的上限為 24 KB；較大的 `.mdc` 檔案會遭到標記，讓您可以將其拆分。

---

## 給 Cursor 使用者的 Antigravity 工作流程

標題為「適用於 Cursor 使用者的 Antigravity 工作流程」的區段

將你日常的 Cursor 工作流程對應到 Antigravity 內建指令與代理介面：

| Cursor 工作流程 | Antigravity 對應項 | 備註 |
| --- | --- | --- |
| `.cursor/rules/*.mdc` 和 `*.md` | `.agents/rules/*.md` | 支援相同的啟用模式（`always_on`, `glob`, `model_decision`, `manual`) 以標準 Markdown（[規則](/docs/rules)) |
| `.cursor/skills/` 和 `.agents/skills/` | `.agents/skills/` 和 `~/.gemini/config/skills/` | 工作區 `.agents/skills/` 在 Cursor 與 Antigravity 中的運作方式完全相同（[代理技能](/docs/skills)) |
| `AGENTS.md` | 原生 `AGENTS.md` | 在 Cursor 與 Antigravity 中自動載入，無需遷移（[規則](/docs/rules)) |
| 計畫模式（Shift + Tab) | `/plan` 和 `/grill-me` | 在編輯檔案前草擬可檢閱的實作計畫（[`/plan`](/docs/plan), [`/grill-me`](/docs/commands/grill-me)) |
| Composer / Agent 模式 | Antigravity App、 `/goal`，與 `/swarm` | 使用以下方式執行自主單代理迴圈 [`/goal`](/docs/commands/goal) 或使用以下方式協調平行工作者： [`/swarm`](/docs/swarm) |
| 背景代理 | Remote Agents 與 `/automation` | 委派雲端託管的工作階段，搭配 [遠端代理](/docs/remote-agents) 或使用以下方式排程週期性本機工作： [`/automation`](/docs/commands/automation) |
| 檢查點與還原 | `/rewind` (CLI）與 Undo（App） | 在 CLI 中使用以下方式回復對話與檔案編輯 `/rewind` ([CLI 對話](/docs/cli/conversations)), 或使用以下項目建立分支： [`/fork`](/docs/fork) |

### 我應該繼續使用 `.cursor/rules/*.mdc` 或切換至 `AGENTS.md`?

標題為「應該繼續使用 .cursor/rules/*.mdc 還是改用 AGENTS.md？」的區段

如果你的團隊同時使用 Cursor 與 Antigravity，請將共用專案指示放在 `AGENTS.md` 位於存放庫根目錄，而共用技能位於 `.agents/skills/` 讓兩個工具都能原生讀取相同檔案。使用 `.agents/rules/*.md` 當您需要在 Antigravity 內使用 glob 範圍、模型決策或手動規則時。

### Cursor plan mode 的 Antigravity 等效功能是什麼？

標題為「Cursor 計畫模式在 Antigravity 中的對等功能是什麼？」的區段

以以下內容作為提示詞的開頭 [`/plan`](/docs/plan) 讓代理檢查您的程式碼庫、提出釐清問題，並在編輯檔案前撰寫可審查的實作計畫。對於開放式設計工作，若您想逐一問題確定取捨，請執行 [`/grill-me`](/docs/commands/grill-me).

### Cursor 背景代理與 Antigravity 遠端代理相比如何？

標題為「Cursor 背景代理與 Antigravity Remote Agents 有何比較？」的區段

[遠端代理](/docs/remote-agents) 在由 Google 管理的雲端環境中執行隔離的代理工作階段，您可從 Antigravity App、CLI 或 Web 啟動。若您想讓週期性排程工作（例如每日文件或相依性檢查）針對本機工作區執行，請使用 [`/automation`](/docs/commands/automation) 在 Antigravity App 中或 [`/schedule`](/docs/commands/schedule) 在對話中。

### 採用 Antigravity 時，我可以繼續使用 Cursor 嗎？

標題為「採用 Antigravity 時可以繼續使用 Cursor 嗎？」的區段

是的。安裝 [Antigravity VS Code 擴充功能](/docs/ide/extensions/vscode) 在 Cursor 內，讓您不必離開編輯器即可執行 Antigravity 代理。此擴充功能會共用您的 `~/.gemini/config/` 外掛程式、規則、技能與 MCP 伺服器，搭配 Antigravity App 與 Antigravity CLI。

---

## 停用或還原遷移

標題為「Disable or revert a migration」的章節

由於所有已遷移的項目都位於 `~/.gemini/config/plugins/<plugin-name>/`，還原只需一個動作：

- **Antigravity 應用程式**: 開啟 **自訂項目** > **已安裝**，選取您已遷移的外掛程式（例如 `migrated-settings`），並將其關閉或解除安裝。
- **Antigravity CLI**：執行 `agy plugin disable <plugin-name>` 以暫停它，或 `agy plugin uninstall <plugin-name>` 以將其完全移除。

---

## 繼續搭配 Antigravity 擴充功能使用 Cursor

標題為「Keep using Cursor with the Antigravity extension」的章節

如果您想在不離開 Cursor 的情況下使用 Antigravity，可以安裝 [Antigravity VS Code 擴充功能](/docs/ide/extensions/vscode) 直接在 Cursor 內部（Cursor 支援 VS Code 擴充功能）。此外掛程式會共用您的 `~/.gemini/config/` 外掛程式、規則、技能與 MCP 伺服器，搭配 Antigravity App 與 Antigravity CLI。

## 相關文件

「相關文件」章節

- **[從 Claude Code 遷移](/docs/migration/claude-code)**：匯入 Claude Code MCP 伺服器、技能、指令、子代理、 `CLAUDE.md`，以及外掛程式。
- **[從 Codex 遷移](/docs/migration/codex)**：移轉 Codex `config.toml` MCP 伺服器、技能、提示詞，以及 `AGENTS.md`.
- **[從 Gemini CLI 遷移](/docs/cli/gcli-migration)**：匯入 Gemini CLI 擴充功能、技能與 MCP 伺服器。
- **[規則](/docs/rules)** 和 **[MCP](/docs/mcp)**：在 Antigravity 中設定工作區與全域規則及 MCP 伺服器。
- **[VS Code 與 Cursor 擴充功能](/docs/ide/extensions/vscode)**：直接在 VS Code 相容編輯器內執行 Antigravity。

上一個
Codex

下一步
Gemini CLI

您的下載已開始您如何得知我們？請選一個。這有助於我們接觸更多像您一樣的人。感謝您讓我們知道！
