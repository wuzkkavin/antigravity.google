從 Cursor 遷移
2-0
Antigravity 應用程式
開始使用
從 Cursor 遷移 Antigravity 應用程式 開始使用
Antigravity 應用程式
# 從 Cursor 遷移

標題為「Migrate from Cursor」的章節

匯入您的 Cursor MCP 伺服器，以及 `.cursor/rules/*.mdc` 直接在以下位置內撰寫專案規則 **Antigravity 應用程式**—無須 CLI 指令—或在 Cursor 內安裝 Antigravity 擴充功能，以保留您目前的編輯器。

## 在 Antigravity 應用程式中匯入

標題為「Import in the Antigravity App」的章節

1. **開始匯入** 開啟 **Antigravity 應用程式** （若您也想匯入，請保持專案工作區開啟 `.cursor/mcp.json` 或 `.cursor/rules/*.mdc`），並以下列三種方式之一啟動內建遷移：   **從首頁**：若您選擇 **軟體工程** 期間 [onboarding](/docs/getting-started)，按一下 **從其他代理式開發者工具匯入我的設定** 位於撰寫器上方。   **內建技能**：輸入 `/migrate-agent-settings` 在任何對話中執行內建遷移 [技能](/docs/skills).   **自然語言**：直接詢問代理： `Import my setup from Cursor into Antigravity.`
2. **確認要匯入的內容** 代理會列出 MCP 伺服器，以及 `.mdc` 它發現的規則，且不會在對話中印出機密值。如果工作區層級 `.cursor/mcp.json` 或 `.cursor/rules/` 檔案，代理會說明將其放入全域外掛程式會套用到每個工作區，讓您可以選擇將其排除，或將其保留為工作區範圍，位於 `.agents/rules/`. 確認要匯入的內容，並選擇外掛程式名稱（預設為 `migrated-settings`).
3. **完成並設定 MCP 變數** Antigravity 會建立 `~/.gemini/config/plugins/<plugin-name>/`，驗證 `plugin.json` 和 `mcp_config.json`，並提供可直接前往以下位置此外掛程式的連結 **自訂項目**.  Cursor `${env:VAR}` 預留位置，位於 `headers`, `url`, `args`，或 `env` 會轉換為 `${VAR}` 搭配相符的 `variables` 項目（多餘的直通項目，例如 `"TOKEN": "${env:TOKEN}"` 會被捨棄，讓 stdio 伺服器繼承您的環境變數）。 如果沒有伺服器宣告 `variables`，外掛程式會自動載入，並在您的下一個回合就緒。否則，它會啟動 **disabled** 直到您在外掛程式頁面填寫這些值並將其開啟為止。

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

| Cursor `.mdc` frontmatter | Antigravity 規則觸發條件 | 備註 |
| --- | --- | --- |
| `alwaysApply: true` | `trigger: always_on` | 在每次對話中載入 |
| Non-empty `globs` | `trigger: glob` | YAML 清單會被攤平成以逗號分隔的字串，大括號 glob（`**/*.{ts,tsx}`）會展開，相對路徑會加上前置詞 `**/` |
| Non-empty `description` (no `globs`) | `trigger: model_decision` | 與任務相關時自動載入 |
| 皆非 `alwaysApply`, `globs`，亦不 `description` | `trigger: manual` | 僅在明確參照時呼叫 |

**Before**

```
---
description: TypeScript API route conventions
globs:
  - src/api/**/*.{ts,tsx}
alwaysApply: false
---

Always validate request payloads with Zod before calling service handlers.
```

**After**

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
- **舊版 SSE MCP 伺服器**：具有以下項目的伺服器 `"type": "sse"` 或 `/sse` 在探索期間，沒有 Streamable HTTP 的 URL 會被標記。請改用 Streamable HTTP 或使用 stdio 橋接器 `npx -y mcp-remote <url>`.
- **大於 24 KB 的規則檔案**：每個 Antigravity 規則檔案的上限為 24 KB；較大的 `.mdc` 檔案會遭到標記，讓您可以將其拆分。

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
