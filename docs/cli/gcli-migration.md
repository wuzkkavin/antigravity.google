遷移 - Antigravity CLI
cli
Antigravity CLI
開始使用
遷移 - Antigravity CLI Antigravity CLI 開始使用
Antigravity CLI
# 從 Gemini CLI 遷移

「從 Gemini CLI 移轉」章節

轉換您的舊版設定、將 Gemini CLI 擴充功能匯入為原生外掛程式、調整自訂技能路徑，並重新格式化 Model Context Protocol 設定。

## Antigravity CLI 如何建構於 Gemini CLI 之上

標題為「Antigravity CLI 如何以 Gemini CLI 為基礎」的區段

Antigravity CLI 保留了與 Gemini CLI 普及的核心開發者體驗建構的向後相容性。它提供自動導入轉換與明確的 CLI 遷移指令，你也可以在 Antigravity App 中匯入 Gemini CLI 設定，透過 `/migrate-agent-settings`.

## 首次啟動入門

「首次啟動導覽」章節

當您執行 `agy` 首次在含有舊版組態的環境中使用時，CLI 會自動偵測您現有的設定檔。互動式核取清單會提示您選擇要移轉的資產：

1. **自動轉換**：選取您要轉換的擴充功能與全域組態。
2. **金鑰圈儲存**：CLI 會將作用中工作階段 Token 安全地遷移至作業系統的原生 keyring 儲存。
3. **設定對齊**：預設視覺參數與算繪緩衝區會自動對應至新的設定設定檔。

## 將擴充功能轉換為外掛程式

「將擴充功能轉換為外掛」章節

自 Gemini CLI 推出以來，業界已將下列術語標準化 **外掛**。您可執行下列指令，手動將舊版 Gemini 擴充功能轉換為原生 Antigravity 外掛程式：

```
agy plugin import gemini
```

這支工具會搜尋您的舊版本地目錄、解析擴充功能資訊清單，並將檔案轉換為原生版面配置區塊。

### 預期的匯入輸出

「預期的匯入輸出」章節

```
[ok]   conductor-tools
       - skills     : skipped (none detected)
       - agents     : skipped (none detected)
       ✔ commands   : 4 legacy commands converted to skills
       - mcpServers : skipped (none detected)
[ok]   google-workspace
       ✔ skills     : 5 skills processed
       - agents     : skipped (none detected)
       ✔ commands   : 2 legacy commands converted to skills
       ✔ mcpServers : 1 server definition migrated to mcp_config.json
```

## 情境檔案與工作區規則

「上下文檔案與工作區規則」章節

兩個 CLI 平台使用相同的工作區情境規則。您現有的規則文件無需修改：

- **工作區本機情境**：代理會繼續解析並強制執行定義於作用中目錄之以下項目內的規則限制 `GEMINI.md` 和 `AGENTS.md` 檔案。
- **全域開發人員內容**：代理會自動諮詢並強制執行位於以下位置的全域限制 `~/.gemini/GEMINI.md`.

## 已更新技能路徑

「更新的技能路徑」章節

雖然全域共用技能仍保留在家目錄中，但本機工作區專屬技能的目標資料夾路徑已更新。

| 設定 | Gemini CLI | Antigravity |
| --- | --- | --- |
| **全域共用路徑** | `~/.gemini/skills/` 或 `~/.agents/skills/` | `~/.gemini/config/skills/` (在 App、CLI 與 IDE 之間共用）； `~/.gemini/skills/` 和 `~/.gemini/antigravity-cli/skills/` 僅能在 CLI 中運作 |
| **工作區專案路徑** | `.gemini/skills/` 或 `.agents/skills/` | `.agents/skills/` |

## MCP 設定格式變更

「MCP 設定格式變更」章節

Antigravity CLI 將 Model Context Protocol 伺服器分離為專屬、輕量的 JSON 設定檔，而非巢狀於您的主要偏好設定中。

### 目錄對應

「目錄對應」章節

下列路徑比較舊版與目前的 MCP 設定檔：

- **舊版 Gemini 設定**：伺服器宣告於以下項目內嵌 `~/.gemini/settings.json`.
- **Antigravity CLI 設定**：伺服器定義於獨立的以下項目內 `mcp_config.json` 設定檔：  **全域伺服器**: `~/.gemini/config/mcp_config.json` **工作區伺服器**: `.agents/mcp_config.json`

### 必要的結構描述更新

「必要的架構更新」章節

手動遷移遠端 HTTP MCP 伺服器時，使用 Streamable HTTP 並搭配 `serverUrl` （或 `url`):

- **舊版 Gemini CLI 金鑰**: `httpUrl` 和 `sseUrl` (不支援舊版 HTTP+SSE 傳輸）
- **Antigravity 金鑰**: `serverUrl` （或 `url`) 指向 Streamable HTTP 端點

```
{
  "mcpServers": {
    "remote-indexer": {
      "serverUrl": "https://mcp.example.com/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_API_TOKEN"
      }
    }
  }
}
```

如果上游伺服器僅公開舊版 `/sse` 端點，將其包裝為 stdio 伺服器，使用 `npx -y mcp-remote <url>` 而不是指向 `serverUrl` 直接在 `/sse`。請參閱 [MCP](/docs/mcp) 以了解完整傳輸與驗證選項。

## 給 Gemini CLI 使用者的 Antigravity 工作流程

標題為「適用於 Gemini CLI 使用者的 Antigravity 工作流程」的區段

將你常用的 Gemini CLI 指令與設定檔對應到其 Antigravity 對應項目：

| Gemini CLI 工作流程 | Antigravity 對應項 | 備註 |
| --- | --- | --- |
| `gemini extensions install` | `agy plugin install` 和 `agy plugin import gemini` | 擴充功能轉換為原生 [Antigravity 外掛程式](/docs/plugins) |
| `GEMINI.md` 上下文檔案 | 原生 `GEMINI.md` 和 `AGENTS.md` | 在工作區與全域自動載入（`~/.gemini/GEMINI.md`) 範圍（[規則](/docs/rules)) |
| `settings.json` 掛鉤（`BeforeTool`, `AfterTool`) | `hooks.json` (`PreToolUse`, `PostToolUse`, `SessionStart`, `Stop`) | 獨立 `hooks.json` 搭配 regex 工具比對器與命令處理常式（[生命週期掛鉤](/docs/hooks)) |
| `/compress` | `/compact` | 將對話歷史摘要成壓縮檢查點以釋放上下文（[`/compact`](/docs/commands/compact)) |
| 檢查點與 `/rewind` | `/rewind` （別名 `/undo`）與 `/fork` | 使用以下方式回復記錄與檔案編輯 `/rewind` ([CLI 對話](/docs/cli/conversations)), 或使用以下項目建立分支： [`/fork`](/docs/fork) |
| Non-interactive `-p` 模式 | `agy -p` / `--print` | 支援 `--output-format text|json|stream-json` 和 `--json-schema` ([無頭模式](/docs/cli/headless)) |

### 為什麼我的舊版 SSE MCP 伺服器在遷移後停止運作？

標題為「為什麼我的舊版 SSE MCP 伺服器在遷移後停止運作？」的區段

Antigravity 要求遠端 MCP 伺服器使用 Streamable HTTP，且不支援舊版 HTTP+SSE 端點（`httpUrl`, `sseUrl`，或 `/sse` URL）。將伺服器切換至其 Streamable HTTP URL，或將其設定為透過以下方式橋接的 stdio 伺服器 `npx -y mcp-remote <url>`.

### 我應該把全域技能放在哪裡，才能讓 Antigravity App 與 Antigravity CLI 都找到它們？

標題為「應該把全域技能放在哪裡，才能讓 Antigravity App 與 Antigravity CLI 都找到？」的區段

將共用的全域技能放入 `~/.gemini/config/skills/<skill-name>/SKILL.md`。Antigravity CLI 仍會讀取 `~/.gemini/skills/` 和 `~/.gemini/antigravity-cli/skills/` (在 CLI 中優先順序最高），但 Antigravity App 不會掃描那些僅供 CLI 使用的目錄。

### Gemini CLI 掛鉤在 `settings.json` 對應到 Antigravity 的翻譯是什麼？

標題為「settings.json 中的 Gemini CLI 掛鉤如何轉換為 Antigravity？」的區段

將掛鉤定義移出 `~/.gemini/settings.json` 進入 `hooks.json` 並更新事件名稱： `BeforeTool` 變為 `PreToolUse` 和 `AfterTool` 變為 `PostToolUse`。Antigravity 也支援 `SessionStart`, `PreInvocation`, `PostInvocation`，與 `Stop` 事件。請參閱 [生命週期掛鉤](/docs/hooks) 以了解確切的結構描述與比對器語法。

### 哪些 Antigravity 工作流程超越 Gemini CLI？

標題為「Antigravity 工作流程有哪些超越 Gemini CLI 之處？」的區段

遷移後，你可以使用 [`/plan`](/docs/plan) 在編輯前審查實作計畫， [`/goal`](/docs/commands/goal) 用於不中斷的自主執行， [`/swarm`](/docs/swarm) 用於平行多代理任務， [`/schedule`](/docs/commands/schedule) 用於定時或 cron 喚醒，以及 [`/browser`](/docs/commands/browser) 用於自動化 UI 測試。

## 後續步驟

「後續步驟」章節

開始設定新的視覺參數並排解任何設定異常，或探索其他遷移指南：

- **[從 Claude Code 遷移](/docs/migration/claude-code)**, **[Codex](/docs/migration/codex)**，或 **[游標](/docs/migration/cursor)**：使用內建 `/migrate-agent-settings` 技能，位於 Antigravity App 中，可將 MCP 伺服器、技能、規則與指示匯入單一可還原的外掛程式。
- **[設定、算繪與按鍵繫結](/docs/settings?tab=cli)**：自訂鍵盤快速鍵、主題與螢幕緩衝區。
- **[疑難排解](/docs/cli/troubleshooting)**：了解如何解決驗證鎖定或路徑問題。
- **[CLI 參考資料](/docs/cli/reference)**：存取標準參數清單與斜線指令對應。

上一個
游標

下一步
Jules

您的下載已開始您如何得知我們？請選一個。這有助於我們接觸更多像您一樣的人。感謝您讓我們知道！
