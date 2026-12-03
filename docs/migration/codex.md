從 Codex 遷移
2-0
Antigravity 應用程式
開始使用
從 Codex 遷移 Antigravity 應用程式 開始使用
Antigravity 應用程式
# 從 Codex 遷移

標題為「Migrate from Codex」的章節

匯入您的 Codex `config.toml` MCP 伺服器、技能、自訂提示詞與全域 `AGENTS.md` 直接在以下位置內撰寫指示 **Antigravity 應用程式**—無須 CLI 指令或手動轉換。

## 在 Antigravity 應用程式中匯入

標題為「Import in the Antigravity App」的章節

1. **開始匯入** 開啟 **Antigravity 應用程式** 並以下列三種方式之一啟動內建遷移：   **從首頁**：若您選取 **軟體工程** 期間 [onboarding](/docs/getting-started)，按一下 **從其他代理式開發者工具匯入我的設定** 位於撰寫器上方。   **內建技能**：輸入 `/migrate-agent-settings` 在任何對話中執行內建遷移 [技能](/docs/skills).   **自然語言**：直接詢問代理： `Import my setup from Codex into Antigravity.`
2. **確認要匯入的內容** 代理會檢查 `~/.codex/` 並依數量與名稱列出找到的內容（不會在對話中印出機密值），以及將被跳過的項目。在寫入任何檔案之前，請確認：  是否匯入所有內容，或排除特定項目。 產生的外掛程式名稱（預設為 `migrated-settings`).
3. **完成並設定 MCP 變數** Antigravity 會寫入 `~/.gemini/config/plugins/<plugin-name>/`，驗證 `plugin.json` 和 `mcp_config.json`，並回傳可直接前往以下位置此外掛程式的連結 **自訂項目**.  如果不需要任何變數，外掛程式會自動載入，並在您的下一個回合就緒。 如果任何已遷移的 MCP 伺服器使用 `bearer_token_env_var`, `env_http_headers`，或 `${VAR}` 預留位置，Antigravity 會在以下位置宣告這些項目 `variables` 並啟動此外掛程式 **disabled**。開啟外掛程式頁面，輸入值，並開啟外掛程式。

---

## 會自動遷移的內容

標題為「What migrates automatically」的章節

The **Antigravity 應用程式**的內建 `migrate-agent-settings` [技能](/docs/skills) 會將以下所有內容匯入 `~/.gemini/config/plugins/<name>/`:

| Codex 來源 | 外掛程式中的目的地 | 轉換詳細資訊 |
| --- | --- | --- |
| `~/.codex/config.toml` (`[mcp_servers.<name>]`) | `mcp_config.json` | 地圖 `command`, `args`, `env`, `cwd`, `url`, `http_headers`, `env_http_headers`，與 `bearer_token_env_var` |
| `~/.codex/skills/*/SKILL.md` | `skills/<skill>/SKILL.md` | 完整複製每個技能資料夾，包括 `scripts/` 和 `references/` |
| `~/.codex/prompts/*.md` | `skills/<prompt>/SKILL.md` | 將提示詞轉換為 `/<name>` 技能並改寫 `$ARGUMENTS` / `$1` |
| `~/.codex/AGENTS.md` | `rules/codex.md` | 新增 `trigger: always_on` frontmatter（每個規則檔案最多 24 KB） |

---

## Codex 如何 `config.toml` MCP 伺服器轉換

標題為「How Codex config.toml MCP servers convert」的章節

Antigravity 會轉換 `[mcp_servers.<name>]` 資料表，來自 `~/.codex/config.toml` into `mcp_config.json` 位於您已遷移的外掛程式內：

- **Stdio 伺服器**: `command`, `args`, `env`，與 `cwd` 直接對應。相對路徑或 `~`/`$HOME` `cwd` 路徑會解析為絕對路徑。
- **遠端 HTTP 伺服器**: `url` 對應至 `url`，與 `http_headers` 對應至 `headers`.
- **由環境變數提供的標頭與 Bearer 權杖**：由於外掛程式 MCP 設定會取代 `${VAR}` 值，來自已宣告的 `variables` 而非展開任意 OS 環境變數，Codex `bearer_token_env_var = "API_TOKEN"` 變為 `"Authorization": "Bearer ${API_TOKEN}"` 搭配 `API_TOKEN` 項目，位於 `variables`，且每個 `env_http_headers` 項目 `Header = "X"` 變為 `"Header": "${X}"` 再加上 `X` 項目，位於 `variables`.

**Before**

```
[mcp_servers.github]
url = "https://api.githubcopilot.com/mcp/"
bearer_token_env_var = "GITHUB_MCP_TOKEN"

[mcp_servers.local_db]
command = "npx"
args = ["-y", "@acme/postgres-mcp"]
cwd = "~/projects/api"
```

**After**

```
{
  "mcpServers": {
    "github": {
      "url": "https://api.githubcopilot.com/mcp/",
      "headers": {
        "Authorization": "Bearer ${GITHUB_MCP_TOKEN}"
      },
      "variables": [
        {
          "name": "GITHUB_MCP_TOKEN",
          "title": "GitHub MCP Token",
          "description": "Bearer token for the GitHub MCP server"
        }
      ]
    },
    "local_db": {
      "command": "npx",
      "args": ["-y", "@acme/postgres-mcp"],
      "cwd": "/Users/alex/projects/api"
    }
  }
}
```

---

## 不會自動遷移的內容

標題為「What does not migrate automatically」的章節

- **舊版 SSE MCP 伺服器**：指向舊版的伺服器 `/sse` 沒有 Streamable HTTP 的端點會在探索期間遭到標記。請將其更新為 Streamable HTTP，或透過 `npx -y mcp-remote <url>`.
- **大於 24 KB 的指示檔案**：Antigravity 將每個規則檔案上限設為 24 KB。若 `~/.codex/AGENTS.md` 超過 24 KB，代理會通知您，而非將其截斷，讓您可以將其拆分為較小的規則或技能。
- **名稱衝突**：若 Codex MCP 伺服器與現有的 Antigravity 伺服器同名，遷移後的項目會加上前置詞（例如 `codex-github`).

---

## 停用或還原遷移

標題為「Disable or revert a migration」的章節

建立後，您遷移的外掛程式可同時在 **Antigravity 應用程式** 和 **Antigravity CLI**:

- **Antigravity 應用程式**: 開啟 **自訂項目** > **已安裝** 以檢查、切換、設定 MCP 變數，或解除安裝 `migrated-settings`.
- **Antigravity CLI**：執行 `agy plugin list` 以檢視已暫存的元件， `agy plugin disable migrated-settings` 以暫停它，或 `agy plugin uninstall migrated-settings` 以將其移除。

## 相關文件

「相關文件」章節

- **[從 Claude Code 遷移](/docs/migration/claude-code)**：匯入 Claude Code MCP 伺服器、技能、指令、子代理、 `CLAUDE.md`，以及外掛程式。
- **[從 Cursor 遷移](/docs/migration/cursor)**：轉換 Cursor `.mdc` 規則與 `mcp.json` 設定。
- **[從 Gemini CLI 遷移](/docs/cli/gcli-migration)**：匯入 Gemini CLI 擴充功能、技能與 MCP 伺服器。
- **[外掛程式](/docs/plugins)**, **[代理技能](/docs/skills)**，與 **[MCP](/docs/mcp)**：管理與擴充您的 Antigravity 設定。

上一個
Claude Code

下一步
Cursor

您的下載已開始您如何得知我們？請選一個。這有助於我們接觸更多像您一樣的人。感謝您讓我們知道！
