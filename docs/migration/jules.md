從 Jules 遷移
2-0
Antigravity 應用程式
開始使用
從 Jules 遷移 Antigravity App 開始使用
Antigravity 應用程式
Antigravity CLI
網頁
適用於：
Antigravity 應用程式
Antigravity CLI
網頁
# 從 Jules 遷移

標題為「從 Jules 遷移」的區段

將你的儲存庫、設定指令碼、儲存庫記憶、環境變數與排程任務從 Jules 移至 Google Antigravity。Jules 在 2026 年 11 月 11 日之後為唯讀，並於 2026 年 12 月 31 日結束服務。

你的程式碼，已提交 `AGENTS.md` 檔案、已推送的分支與提取要求已存在於 GitHub。在 2026 年 12 月 31 日前匯出您僅在 Jules 中的狀態，然後在 Antigravity 中設定您的專案。

## 選擇你的 Antigravity 介面

標題為「選擇您的 Antigravity 介面」的區段

Jules 在 Google 託管的雲端 VM 中執行每個任務。Antigravity 透過以下為你提供雲端執行 **遠端代理** 加上本機、CLI、IDE 與 API 介面，讓您選擇適合每個專案的執行階段：

| 介面 | 它在哪裡執行 | 最接近的 Jules 對應項 |
| --- | --- | --- |
| **[遠端代理](/docs/remote-agents)** (`antigravity.google.com`, App **遠端**, `agy --remote-agent`) | 隔離的 Google 管理雲端環境（筆電關閉時持續運行） | Jules 網頁應用程式、行動裝置交接與雲端排程任務的最接近替代方案 |
| **[Antigravity 應用程式](/docs/getting-started)** 和 **[遠端控制](/docs/remote-control)** | 你的本機電腦（或透過以下方式的 SSH Linux 主機 [透過 SSH 連線](/docs/ssh)) | 最適合本機工具鏈、Git worktree 或免費方案使用。Remote Control 讓你在電腦保持開機時從手機查看進度 |
| **[Antigravity CLI](/docs/overview?tab=cli)** (`agy`) | 本機終端機、無頭 CI（`agy -p`), 或雲端（`agy --remote-agent`) | 取代 `@google/jules` 用於互動式與指令碼化終端機工作 |
| **[IDE 擴充功能](/docs/ide/extensions)** | 在 VS Code、Visual Studio、Eclipse、JetBrains IDE、Android Studio、Zed 或 Xcode 內 | 將代理直接帶入你的編輯器 |
| **[Gemini API Antigravity 代理](https://ai.google.dev/gemini-api/docs/antigravity-agent)** *（預覽）* 和 **[Python SDK](/docs/sdk/overview)** | 透過 Interactions API 使用託管的 Linux 沙箱，或在 Python 中使用本機 harness | 若你曾使用，最接近的程式化選項 `jules.googleapis.com/v1alpha` 或 `@google/jules-sdk` |

## 在 2026 年 12 月 31 日前匯出您的 Jules 資料

標題為「在 2026 年 12 月 31 日前匯出您的 Jules 資料」的區段

遵循以下位置的官方匯出指示： [Jules Turndown 更新日誌](https://jules.google/docs/changelog/2026-10-29/) 將您的設定、環境變數、排程工作、已連線存放庫、記憶、設定指令碼、測試指令與工作階段修補程式下載到本機 `jules-export` 資料夾。

為確保匯出順利，請在執行指令碼前後遵循這些檢查：

1. **在匯出完成前保持 GitHub App 連線**：請勿解除安裝 `google-labs-jules` GitHub App 直到您的 `jules-export` 資料夾已儲存並驗證。
2. **從任何 Git 存放庫之外的私人目錄執行**：指令碼會寫入 `./jules-export` 到您目前的工作目錄。在 Git 簽出目錄外執行，可避免意外提交匯出的檔案或密鑰。
3. **使用 Python 3.9 或更新版本並重新登入**：執行 `jules login` 在開始匯出前夕，讓您的工作階段權杖在整個下載期間保持有效。
4. **驗證匯出摘要**：指令碼完成後，檢查列印至終端機輸出的 JSON 摘要（或由您的代理回報的內容），並確認 `"error_count": 0`。檢查 `"errors"` 清單（若計數非零）。
5. **保護 `env-variables.json`**：匯出內容會以純文字寫入環境變數。請限制您機器上的檔案權限，並刪除 `env-variables.json` 在您將密鑰移入 Antigravity 之後。

如果你在 2026 年 12 月 31 日之後遷移，請略過此步驟。你的 GitHub 儲存庫、分支、提取要求，以及任何 `AGENTS.md` 提交至 Git 的檔案保持完整，您可以直接從以下開始 [在 Remote Agents 中設定你的專案](#set-up-your-project-in-remote-agents).

## 將你匯出的 Jules 檔案對應到 Antigravity

標題為「將您匯出的 Jules 檔案對應至 Antigravity」的區段

中的每個檔案 `jules-export/` 對應到 Antigravity 中的特定位置：

| 匯出的檔案（`jules-export/`) | Antigravity 目的地 | 備註 |
| --- | --- | --- |
| `sources.json` | **專案設定** > **資源** > **GitHub** (或本機複本） | 使用 GitHub OAuth 重新連接存放庫。一個 Remote Agents 專案中的所有私人存放庫必須共用同一個 GitHub 使用者或組織擁有者。 |
| `repos/<repo>/setup.sh` | `.agents/environment.json` (`install` 欄位）或 **專案設定** > **環境** > **設定指令碼** | 取代任何 `/home/jules` 路徑，並使用 `/home/antigravity`。您也可以執行 `/env-setup` 在遠端聊天中自動產生設定。 |
| `repos/<repo>/test-command.txt` | 根目錄 `AGENTS.md`, `.agents/rules/`，或 `.agents/skills/` | Remote Agents 沒有獨立的測試指令欄位。請在以下位置記錄測試指令 `AGENTS.md` 讓代理一致地執行。 |
| `repos/<repo>/memories.md` 和 `memories.json` | 根目錄 `AGENTS.md`, `GEMINI.md`, `.agents/rules/*.md`，或 `.agents/skills/` | 先審查並修剪過時備註。每個規則檔案有 24 KB 上限，且提交 `AGENTS.md` 讓所有具備存放庫存取權的人都能看到這些筆記。 |
| `env-variables.json` | **專案設定** > **環境** (**網路機密** 或 **環境變數**), or `/credentials` 於 `agy --remote-agent` | 將 API 金鑰與權杖放入 **網路機密** (僅在允許的主機上透過 Proxy 注入）以及非機密設定，位於 **環境變數**. |
| `scheduled-tasks.json` | 雲端 `/automation` 於 [antigravity.google.com](https://antigravity.google.com)，或本機 `/automation` 在 Antigravity App 中 | 雲端自動化在你的電腦離線時執行，並啟動 **已暫停** 讓您先手動測試。 |
| `user-settings.json` | **設定** (權限預設值、模型） | Remote Agents 預設為 **Turbo** (`always-proceed (turbo)` 在 CLI 中 `/config`). 切換至 **要求審查** 在 App 或 Web 中（或 `proceed-in-sandbox` 在 CLI 中 `/config`) 如果您希望在敏感指令前確認。 |
| `sessions/<id>/patch-1.diff` 和 `summary.md` | 本機 Git 簽出（`git apply`) 或參考資料上傳 | 過去的 Jules 工作階段是唯讀封存，不會匯入為可繼續的聊天。套用任何未推送的 `patch-*.diff` 若仍需要那些編輯，請在本機處理檔案。 |

### 選用：讓 Antigravity 準備你的儲存庫檔案

標題為「選用：讓 Antigravity 準備您的存放庫檔案」的區段

如果你的儲存庫在本機 Antigravity App 或 Antigravity CLI 中與你的 `jules-export` 資料夾，移動 `env-variables.json` 的 `jules-export` 先執行，讓純文字密鑰遠離代理的上下文視窗。在本機檢查您的變數名稱（例如使用本機編輯器或 `jq`), 然後直接在以下項目中輸入密鑰： **專案設定** > **環境** (或執行 `/credentials` 在一個 `agy --remote-agent` CLI 工作階段）。

之後 `env-variables.json` 從資料夾移出，請代理盤點剩餘的匯出檔案。代理會起草 `.agents/environment.json`, `AGENTS.md` 更新，以及 `/automation` 提示詞，在您核准前不寫入任何檔案：

```
Inspect my Jules export at YOUR_JULES_EXPORT_PATH for this repository. Do not open or read env-variables.json.

1. Summarize what you found in the export, including any sessions with unpushed patch-*.diff files.
2. Draft a .agents/environment.json file from setup.sh, replacing any /home/jules paths and keeping secrets out.
3. Propose updates to merge durable rules from memories.md and test-command.txt into AGENTS.md without overwriting existing instructions or exceeding 24 KB.
4. Convert entries in scheduled-tasks.json into ready-to-use /automation prompts.

Wait for my approval before writing any files.
```

取代以下內容：

- `YOUR_JULES_EXPORT_PATH`：您的本機路徑 `jules-export` 目錄。

## 在 Remote Agents 中設定你的專案

標題為「在 Remote Agents 中設定您的專案」的區段

1. **建立遠端專案並連接 GitHub** 開啟 [antigravity.google.com](https://antigravity.google.com) (或切換以下項目中的執行階段選擇器： **Antigravity 應用程式** 來自 **這部電腦** 至 **遠端**). 點按旁邊的新專案按鈕： **專案**，按一下 **＋ 新增資源**, 使用 OAuth 授權 GitHub，並附加您的儲存庫。 從 Antigravity CLI 執行 `agy --remote-agent`，然後執行 `/projects` 並選取 **+ 新增專案…** 附加 GitHub 存放庫與選用的設定指令碼。
2. **設定環境設置** 每個新的遠端對話都會在全新的雲端環境中開始。移動您的 `setup.sh` 將安裝指令放入您的存放庫的 `.agents/environment.json` 檔案，讓協作者共用相同設定： `{
  "install": "npm ci",
  "terminals": [
    {
      "name": "dev",
      "command": "npm run dev"
    }
  ]
}` 對於不屬於 Git 的個人設定指令，請將它們貼在以下位置下方： **專案設定** > **環境** > **設定指令碼** (其執行於 `/home/antigravity/env-setup.sh` 之後 `.agents/environment.json`). 您也可以執行 `/env-setup` 在遠端聊天中，讓代理為您產生並驗證設定。
3. **新增密鑰與環境變數** 開啟 **專案設定** > **環境** (或執行 `/credentials` 在一個 `agy --remote-agent` 工作階段）：  按一下 **＋ 新增密鑰** 將 API 權杖與憑證儲存為 **網路機密**，範圍僅限於需要它們的特定對外主機名稱。網路密鑰由 Proxy 注入，永遠不會出現在雲端環境內。 按一下 **＋ 新增變數** 新增非密鑰設定（例如 `NODE_ENV` 或功能旗標）作為 **環境變數**。表單支援貼上 `.env` 區塊。
4. **將持久指示與測試指令移入 `AGENTS.md`** 合併以下中的有用項目 `memories.md` 和 `test-command.txt` 到您存放庫的根目錄 `AGENTS.md` （或 `GEMINI.md`). Remote Agents 載入 `AGENTS.md`, `GEMINI.md`，與 `.agents/skills/` 自動從附加的存放庫。讓每個規則檔案保持在 24 KB 以下，並使用 [代理技能](/docs/skills) 用於更長、可重複使用的工作流程。
5. **將排程任務重新建立為 Automations** 開啟 [antigravity.google.com](https://antigravity.google.com) 並執行 [`/automation`](/docs/commands/automation) （或選取 **使用提示詞建立** 於 **自動化** 分頁），從以下位置重新建立每個項目： `scheduled-tasks.json`。新的自動化會從以下狀態開始 **已暫停** 讓您可在開啟排程前觸發手動測試執行。
6. **以小型試驗任務驗證** 在低風險任務上開始遠端對話（例如執行你的測試套件或修復小型 lint 問題）。確認你的設定指令碼順利完成，檢查 **審查** 窗格，位於 **總覽** 面板以檢查差異，並提交或推送測試分支。

## 給 Jules 使用者的 Antigravity 工作流程

標題為「適用於 Jules 使用者的 Antigravity 工作流程」的區段

儲存庫連接完成後，將你日常使用 Jules 的習慣對應到 Antigravity 的內建功能與斜線指令：

| Jules 工作流程 | Antigravity 對應項 | 備註 |
| --- | --- | --- |
| 非同步雲端編碼任務 | [遠端代理](/docs/remote-agents) | 在 Google 管理的雲端環境中從網頁、App 或以下位置執行 `agy --remote-agent`。即使筆記型電腦蓋上也會持續執行 |
| 排程任務 | 雲端 [`/automation`](/docs/commands/automation) | 依 IANA 時區 cron 排程執行定期提示詞（`CRON_TZ`) 在 Antigravity Web 上，或在本機 Antigravity App 中 |
| 平行執行（`jules remote new --parallel`) | [`/swarm`](/docs/swarm) 或平行的 Remote Agents 聊天 | 使用 `/swarm` 將一項工作拆分給協調的代理加上驗證者，或執行分開的遠端對話 |
| 計畫審查與自動核准 | [`/plan`](/docs/plan) (或 CLI `agy --mode=plan` 和 Shift + Tab）與 **權限預設** | 一般提示詞立即開始運作，並且 `/plan` 在編輯前暫停等待核准。使用 **權限預設** (**Turbo** vs. **要求審查** 在 App 與 Web 中，或 `always-proceed (turbo)` vs. `proceed-in-sandbox` 在 CLI 中 `/config`) 以控制指令確認 |
| 存放庫記憶（Knowledge） | `AGENTS.md`, `GEMINI.md`, [規則](/docs/rules)，與 [`/learn`](/docs/commands/learn) | Antigravity 將持久慣例儲存在你檢閱並納入版本控制的檔案中，而非自動的隱藏記憶 |
| 初始設定與 **執行與快照** | `.agents/environment.json`, `/env-setup`，與 **設定指令碼** | 在每次遠端對話開始時自動執行。此 `terminals` 陣列會啟動背景開發伺服器 |
| CLI（`@google/jules`) | [Antigravity CLI](/docs/overview?tab=cli) (`agy`) | 使用 `agy --remote-agent` 用於雲端對話與 `agy -p` ([無頭模式](/docs/cli/headless)) 供本機 CI 或指令碼使用 |
| REST API (`jules.googleapis.com/v1alpha`) | [Gemini API Antigravity 代理](https://ai.google.dev/gemini-api/docs/antigravity-agent) *（預覽）* 或 [Python SDK](/docs/sdk/overview) | 使用 `v1beta` 具有託管 Linux 沙箱的 Interactions API（`environment="remote"`) 與權杖計費，搭配 `GEMINI_API_KEY` |

### 當我的筆記型電腦闔上時，Antigravity 會在雲端執行工作嗎？

標題為「筆記型電腦關閉時，Antigravity 會在雲端執行任務嗎？」的區段

Yes. [遠端代理](/docs/remote-agents) 在隔離、由 Google 管理的雲端環境中執行。從以下位置開始工作： [antigravity.google.com](https://antigravity.google.com) 在桌面或行動裝置上，從 **Antigravity 應用程式** (**遠端** 執行階段），或從 `agy --remote-agent`。您可以蓋上筆記型電腦，稍後從任何裝置檢查差異或繼續對話。

若要在離開辦公桌時於自己的機器上處理本機 checkout，請使用 [遠端控制](/docs/remote-control) 改用此方式（您的主機保持開機並連線）。

### Jules 排程任務如何對應到 Antigravity？

標題為「Jules 排程任務如何對應至 Antigravity？」的區段

使用 [`/automation`](/docs/commands/automation) 於 [antigravity.google.com](https://antigravity.google.com) 用於在您的電腦離線時於 Remote Agents 中執行的雲端排程。每個雲端自動化都會依其 cron 排程啟動全新對話，並開始 **已暫停** 直到您啟用它。

當您執行 `/automation` 在桌面版 **Antigravity 應用程式**, 它會建立一個本機自動化，儲存於 `~/.gemini/config/sidecars/` 在您的電腦保持喚醒時執行。對於單一進行中對話內的一次性計時器或週期性檢查，請使用 [`/schedule`](/docs/commands/schedule).

### 什麼取代 GitHub issue 標籤、PR 留言回覆、CI Fixer 與 Render 掛鉤？

標題為「什麼取代 GitHub 議題標籤、PR 留言回覆、CI Fixer 與 Render 掛鉤？」的區段

Antigravity 不包含原生 `jules` GitHub issue 標籤觸發器、PR 留言回覆 webhook、CI Fixer、建議工作，或 Render 部署修復整合。若要自動化事件驅動工作流程，請選擇以下模式之一：

- **排程輪詢**：建立雲端 [`/automation`](/docs/commands/automation) 依排程檢查未解決問題或失敗的提取要求。
- **CI 或 GitHub Actions**：執行 [無頭模式的 Antigravity CLI](/docs/cli/headless) (`agy -p`) 在您自己的 CI 執行器內，搭配 `GEMINI_API_KEY` 或 Google Cloud 憑證。請參閱 [權限與無人值守執行](/docs/learn/permissions-and-unattended-runs) 在執行無人值守工作之前。
- **託管 API 觸發條件**：呼叫預覽版 [Gemini API Antigravity 代理](https://ai.google.dev/gemini-api/docs/antigravity-agent) 來自 webhook 處理常式或 cron 觸發器。

### 如何繼續使用 CLI、REST API 或 SDK 進行自動化？

標題為「如何繼續使用 CLI、REST API 或 SDK 進行自動化？」的區段

選擇符合自動化執行位置的工具：

- **互動式雲端 CLI**：執行 `agy --remote-agent` 從終端機管理專案、憑證、外掛程式與遠端對話。 `--remote-agent` 旗標為互動式，不支援 `--print` 或 `GEMINI_API_KEY`.
- **指令碼化本機或 CI CLI**：執行 `agy -p` ([無頭模式](/docs/cli/headless)）搭配 `text`, `json`，或 `stream-json` 輸出。由於 `agy -p` 軟性拒絕未核准的動作，仍傳回結束代碼 `0`, 設定明確的 [權限](/docs/permissions) (`permissions.allow` 規則或 `toolPermission: "proceed-in-sandbox"` 與以下項目搭配： `--sandbox`), 或傳遞 `--dangerously-skip-permissions` 在受信任的臨時 CI 執行器中。
- **託管雲端 API**：使用預覽版 [Gemini API Antigravity 代理](https://ai.google.dev/gemini-api/docs/antigravity-agent) 在 Interactions API 上（請查看連結的指南以取得最新預覽代理 ID），使用 Python、JavaScript（`@google/genai`), Java 或 Go。
- **本機 Python harness**：檢視， [Antigravity Python SDK](/docs/sdk/overview) (`google-antigravity`) 以將代理嵌入 Python 指令碼或 CI 工作。

### Jules 記憶與 `AGENTS.md` 能在 Antigravity 中運作嗎？

標題為「Jules 記憶與 AGENTS.md 在 Antigravity 中如何運作？」的區段

Antigravity 原生讀取 `AGENTS.md` 和 `GEMINI.md` 來自您的存放庫根目錄，無論在本機工作階段或 Remote Agents 中。與 Jules Knowledge 不同，Antigravity 不會在對話之間悄悄儲存記憶。當您希望代理記住本機工作階段中的修正或慣例時，請執行 [`/learn`](/docs/commands/learn) 產生提案並核准對以下內容的確切編輯： `AGENTS.md`, `.agents/rules/`，或 `.agents/skills/`.

### 我在 Jules 中使用的 MCP 伺服器怎麼辦？

標題為「我在 Jules 中使用的 MCP 伺服器怎麼辦？」的區段

Jules Model Context Protocol（MCP）連線不包含在 `jules-export`，因此請在 Antigravity 中重新連接它們：

- **遠端代理**: 開啟 **自訂項目** > **市集** (或執行 `/plugin` 於 `agy --remote-agent`) 以新增支援的雲端外掛程式，例如 Linear、Context7 與 Supabase。請參閱 [市集](/docs/marketplace) 以查看完整目錄。
- **本機 App、CLI 與 IDE 擴充功能**：設定任何 `stdio` 或 Streamable HTTP MCP 伺服器，位於 `~/.gemini/config/mcp_config.json` 或 `<workspace>/.agents/mcp_config.json`。請參閱 [MCP](/docs/mcp) 以了解結構描述細節。

## 遷移後清理 Jules

標題為「遷移後清理 Jules」的區段

匯出內容驗證完成且專案已在 Antigravity 中執行後，移除舊版 Jules 存取權與憑證：

1. **解除安裝 GitHub App**：移除 `google-labs-jules` 來自您的個人與組織 [GitHub App 安裝](https://github.com/apps/google-labs-jules/installations/select_target).
2. **刪除純文字匯出檔**：移除 `jules-export/env-variables.json` 在您的密鑰儲存在 Antigravity 之後，並輪替任何您不想保留在本機備份中的憑證。
3. **撤銷 API 金鑰與 CI 機密**：移除 `JULES_API_KEY` 從您的 CI 密鑰，並撤銷任何為 Jules 建立的第三方金鑰（例如 Render 或 MCP 提供者金鑰）。
4. **移除本機 Jules 套件與過時的 MCP 項目**：解除安裝 `@google/jules`, `@google/jules-sdk`，或 `@google/jules-mcp` 若您不再需要它們。在執行之前 `/migrate-agent-settings` 來自其他工具，移除 `@google/jules-mcp` 或 `gemini-cli-extensions/jules` 從您的設定，以免帶入已退役的項目。

## 相關文件

「相關文件」章節

- **[遠端代理](/docs/remote-agents)**：執行雲端對話、設定 `.agents/environment.json`, 並管理 Network 密鑰。
- **[自動化指令（`/automation`)](/docs/commands/automation)**：排程週期性的雲端與本機背景工作。
- **[規則](/docs/rules)** 和 **[代理技能](/docs/skills)**：組織儲存庫指示與可重複使用的程序。
- **[方案](/docs/plans)**：比較個人、團隊與企業方案選項。
- **[從 Claude Code 遷移](/docs/migration/claude-code)**, **[Codex](/docs/migration/codex)**, **[游標](/docs/migration/cursor)**，或 **[Gemini CLI](/docs/cli/gcli-migration)**：將其他程式設計代理的設定移入 Antigravity。

上一個
Gemini CLI

下一步
Firebase Studio

您的下載已開始您如何得知我們？請選一個。這有助於我們接觸更多像您一樣的人。感謝您讓我們知道！
