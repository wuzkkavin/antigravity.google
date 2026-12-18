遠端代理
2-0
Antigravity 應用程式
功能
遠端代理 Antigravity 應用程式功能
Antigravity 應用程式
Antigravity CLI
網頁
適用於：
Antigravity 應用程式
Antigravity CLI
網頁
# 遠端代理

標題為「遠端代理」的章節

Antigravity Remote Agents 會在隔離的 Google 代管雲端環境中執行您的代理工作階段與工具，而非在本機上執行。

由於執行是在雲端進行，即使您關閉瀏覽器、讓筆電進入睡眠，或在桌機與行動裝置之間切換，Remote Agents 仍會繼續處理長時間執行的任務。

| 目標 | 區段 |
| --- | --- |
| **開始遠端工作階段** | **[開始使用](#getting-started)** — 從網頁、Antigravity App 或 Antigravity CLI 啟動。 |
| **連接存放區與檔案** | **[專案與資源](#projects-and-resources)** — 附加 GitHub 存放庫、Google Drive 檔案與本機上傳檔案。 |
| **自動設定並儲存密鑰** | **[環境與憑證](#environment-and-credentials)** — 設定安裝指令碼， `/env-setup`，網路密鑰與環境變數。 |
| **載入規則、技能與外掛程式** | **[規則與技能](#rules-and-skills)** 和 **[外掛程式](#plugins)** — 使用 `AGENTS.md`，儲存庫或已上傳的技能，以及 Marketplace 整合。 |
| **審查程式碼、執行終端機指令、預覽與瀏覽** | **[原始碼控管、終端機、預覽與瀏覽器](#source-control-terminal-previews-and-browser)** — 提交 Git 變更、開啟互動式終端機、預覽網頁應用程式，以及執行瀏覽器自動化。 |
| **排程任務並執行代理群組** | **[自動化與 Swarm](#automations-and-swarm)** — 執行定期排程自動化與平行 `/swarm` 在背景中的團隊。 |

## 遠端代理與遠端控制

標題為「遠端代理與遠端控制」的章節

Antigravity 會依據您的程式碼與工具所在位置，提供多種遠端使用代理的方式：

| 功能 | 遠端代理 | [遠端控制](/docs/remote-control) |
| --- | --- | --- |
| **執行環境** | 隔離的 Google 代管雲端環境 | 您自己的桌上型工作站或伺服器 |
| **主機需求** | 獨立執行；無需讓本機保持開機 | 需要主機保持開機並連線 |
| **工作區與檔案** | 已附加 **資源** （GitHub 存放區、Google Drive 檔案和已上傳的檔案） | 本機檔案系統資料夾、本機工具鏈與 Git 工作樹 |
| **適用於** | 存放區工作、行動工作流程，以及離開時的背景執行 | 需要本機硬體、本機開發伺服器或未提交的本機簽出內容的工作 |

如要透過 OpenSSH 將 Antigravity App 直接連線至您自己的遠端 Linux 電腦，請參閱 [透過 SSH 連線](/docs/ssh).

---

## 開始使用

標題為「開始使用」的章節

從任何桌機或行動 瀏覽器開始並繼續 Remote Agents 對話，網址為 [antigravity.google.com](https://antigravity.google.com)， **Antigravity 應用程式**，或 **Antigravity CLI**.

### 在網頁上開始

標題為「在網頁上開始」的章節

無需安裝本機應用程式即可使用遠端代理：

1. 開啟 [antigravity.google.com](https://antigravity.google.com) 並使用符合資格方案（Google AI Pro 或 Google AI Ultra）的個人 Google 帳戶，或符合資格的以下登入 `@yourcompany.com` 工作帳戶，位於 [Gemini Team 方案](/docs/teams) 或 [Google Workspace pay-as-you-go](/docs/workspace).
2. 在訊息方塊中輸入提示詞，即可開始快速遠端對話（無須專案），或按一下旁邊的新增專案按鈕： **專案** 於 左側側邊欄中，以使用 GitHub 存放區、Google Drive 檔案或上傳的檔案建立專案。

如果您也使用 [遠端控制](/docs/remote-control) 至連線至本機 機器，請使用以下位置的執行個體切換器 [antigravity.google.com](https://antigravity.google.com) （下方 **設定** 於 桌面側邊欄中，或在行動裝置上的頂端列中）以切換 **遠端 對話** 以及您已連線的主機。

### 在應用程式或 CLI 中開始

標題為「在應用程式或 CLI 中開始」的章節

[Antigravity 應用程式](#tab-panel-397)[Antigravity CLI](#tab-panel-398)Antigravity 應用程式[「Antigravity App」章節](#sr-tab-1)將訊息方塊中的執行階段選取器從…切換 **這部電腦** 至 **遠端** 至在雲端環境中執行對話：![顯示執行階段切換器開啟狀態的 Antigravity App 撰寫器，包含「這台電腦」與「遠端」選項](/assets/image/docs/remote-agents/app-runtime-switcher.png)若要建立附帶儲存庫或檔案的遠端專案： 開啟訊息方塊中的專案選擇器，然後按一下 **新專案** （或 按一下旁邊的新專案按鈕 **專案** 在左側側邊欄中），接著 選取 **遠端**. *（選用）* 按一下 **＋ 新增資源** 至附加 GitHub 存放區、Google 雲端硬碟檔案或上傳的檔案，然後按一下 **下一步** （或 **略過** 至稍後新增 資源）。 在以下位置輸入名稱 **設定專案名稱** 若出現提示，請按一下 **建立**. 選取您的專案，並在訊息方塊中傳送提示詞。 ![已選取「遠端」分頁並顯示「新增資源」按鈕的 Antigravity App 建立專案對話方塊](/assets/image/docs/remote-agents/app-create-remote-project.png)**GitHub 快速入門**：開啟訊息方塊中的專案選取器，選取 **遠端** > **GitHub 存放區** （若出現提示，以 OAuth 連接 GitHub）， 並選擇儲存庫以選取或自動建立專案。若要在電腦與 Remote Agents 之間複製 GitHub 支援的專案設定，請選擇 **從這台電腦複製** （於 **遠端**）或 **從遠端複製** （於 **這部電腦**).Antigravity CLI[「Antigravity CLI」章節](#sr-tab-2)  確認您正在執行 Antigravity CLI `1.4.12` 或更新版本（`agy update` 安裝最新版本）。   使用符合資格的個人 Google 帳戶（Google AI Pro 或 Google AI Ultra）登入，或 `@yourcompany.com` 工作帳戶，位於 [Gemini Team 方案](/docs/teams) 或 [Google Workspace pay-as-you-go](/docs/workspace) (在啟動時或透過以下方式檢查您已登入的 帳戶與方案： `/help`).   使用…啟動 CLI `--remote-agent`: `agy --remote-agent`   輸入提示詞以開始遠端對話。狀態列會顯示 `remote` 以及使用中的專案名稱，之後您可以從 CLI、Antigravity App 或網頁繼續同一段 對話。  第一次執行 `--remote-agent` 在機器上，CLI 會建立名為…的預設 專案 `CLI Project (<hostname>)` 並在該機器上重複使用。 工作指令**開啟特定專案** （依名稱或 ID）`agy --remote-agent --project="My project"`**建立以目前資料夾命名的專案**`agy --remote-agent --new-project`**在工作階段中途切換專案**執行 `/projects`，選取專案，按下 Enter，然後選擇 **切換到專案****繼續您最近的遠端對話**`agy --remote-agent -c`**搜尋或繼續遠端對話**執行 `/resume` ，在工作階段中搜尋並切換（自動預熱遠端環境），或傳入 `agy --remote-agent --conversation=<conversation_id>`**在提示詞中參照另一段遠端對話**類型 `@conversation:` ，在提示詞框中搜尋並附加過去的遠端對話

---

## 專案與資源

標題為「專案與資源」的章節

在本機 [專案](/docs/projects) 從工作站掛載資料夾， Remote Agents 中的專案會在…下附加外部內容 **資源**:

- **GitHub**：使用 OAuth 授權 GitHub 並選取一或多個儲存庫以 附加。對話會自動將您連接的儲存庫複製並掛載至 雲端工作區。同一專案內 的所有私人儲存庫必須屬於同一 GitHub 使用者或組織擁有者；若要 使用來自多個擁有者的私人儲存庫，請為 每個擁有者建立個別專案。
- **Google 雲端硬碟**：從 Google 雲端硬碟附加檔案或資料夾（例如 Google 文件、試算表、簡報、PDF 或資料夾）。代理會於對話期間 按需讀取附加的雲端硬碟檔案。
- **已上傳的檔案**：從您的裝置上傳本機檔案（每個檔案最多 8 MiB、 每個專案 50 個檔案和 100 MiB，帳戶總計 2 GiB）， 包括原始碼、文字和資料檔案、圖片、PDF，以及 `.zip` 封存檔。 上傳的檔案會在專案中的對話之間保留，並可供 代理在……使用 `/home/antigravity/upload`。直接附加到 遠端對話提示詞的內嵌檔案與圖片，每個檔案也限制為 8 MiB （上傳前檢查；語音錄音除外）。

[Antigravity 應用程式](#tab-panel-399)[Antigravity CLI](#tab-panel-400)Antigravity 應用程式[「Antigravity App」章節](#sr-tab-3)在 Antigravity App 或網頁上建立專案時，或隨時在以下位置附加或移除資源： **專案設定** > **資源** 按一下 **新增資源**.若要在 Antigravity App 中重新整理現有的遠端對話，請開啟 對話的選單並選取 **移至專案**——或在 側邊欄中拖放對話——將它移至另一個遠端專案、建立 專案（**新增專案…**），或將它還原為獨立對話（**從 專案中移除**).Antigravity CLI[「Antigravity CLI」章節](#sr-tab-4)若要從 CLI 建立附有資源與選用設定指令碼的專案： 執行 `/projects` 並選取 **+ 新增專案…** 位於清單頂部。 輸入專案名稱，然後按下 → 至附加 **GitHub** 存放區， **Google 雲端硬碟** 連結，或 **上傳檔案** 來自您的電腦。 *（選用）* 按下 → 再次開啟 **設定指令碼** 步驟， 在那裡你可以預覽指令碼、在你設定的編輯器中開啟 `setup.sh` ， 或清除它。 按下 Ctrl + S 建立專案。 ![顯示 Google Drive、GitHub 與上傳檔案資源選項的 Antigravity CLI 新增專案連線畫面](/assets/image/docs/remote-agents/cli-projects-connections.png)若要更新現有專案的資源或設定指令碼，請執行 `/projects`， 選取專案，按 Enter，然後選擇 **編輯**.

---

## 環境與憑證

標題為「環境與憑證」的章節

### 設定指令碼與 `/env-setup`

標題為「設定指令碼與 /env-setup」的章節

每個新的遠端對話都會在全新的環境中開始。若要在每個新對話中自動安裝專案的套件、執行階段與建置工具，請以下列兩種方式之一設定安裝指令碼：

- **存放區設定（`.agents/environment.json`)**：建議用於與協作者共用的 GitHub 儲存庫。定義 `install` 命令 （`{"install": "<command>"}`）—以及選用的 `terminals` 陣列 （`[{"name": "<tab>", "command": "<command>"}]`）適用於應於安裝後在背景終端機中自動啟動的開發伺服器或監看程式 —於 `<repo>/.agents/environment.json`.
- **專案設定指令碼**：儲存至專案的 bash 指令碼，位於 **專案設定** > **環境** > **設定指令碼** （或在 **設定指令碼** 步驟下，當你以 `/projects` 建立或編輯專案時，位於 Antigravity CLI 中）。它會在 `/home/antigravity/env-setup.sh` 執行，於任何 儲存庫 `.agents/environment.json` 指令。

執行 `/env-setup` 在任何遠端對話中，讓代理檢查您附加的 存放區、上傳的檔案或 Google Drive 檔案、驗證安裝 指令，並儲存其中任一 `.agents/environment.json` （開啟提取要求）或 以互動方式執行您的專案設定指令碼。

### 網路機密與環境變數

標題為「網路密鑰與環境變數」的章節

全域儲存認證（套用於所有遠端專案）或依專案儲存 （繼承全域項目，同時允許你為特定 專案覆寫它們）：

- **網路機密**：絕不會在你的遠端環境內公開。代理 只會在傳送至你指定允許主機的外傳 HTTP 請求上注入密鑰 （使用 Bearer 權杖、自訂標頭、Basic auth、cookie 或查詢 參數）。只要可能，請將網路密鑰用於 API 金鑰與權杖。
- **環境變數**：可直接在你的遠端環境中取得， 作為 shell 環境變數（`KEY=VALUE`）。在環境中執行的程式碼與指令 可以讀取這些值。

[Antigravity 應用程式](#tab-panel-393)[Antigravity CLI](#tab-panel-394)Antigravity 應用程式[「Antigravity App」章節](#sr-tab-5)在 **設定** > **環境** 下設定全域認證，或在 **專案設定** > **環境** 下設定依專案 認證，位於 Antigravity App 中或在 [antigravity.google.com](https://antigravity.google.com). 按一下 **+ 新增 密鑰** 以新增網路密鑰，或 **＋ 新增變數** 以新增環境 變數（支援 `.env` 貼上）。![顯示網路密鑰（附「新增密鑰」按鈕）與環境變數（附「新增變數」按鈕）的環境設定畫面](/assets/image/docs/remote-agents/environment-settings.png)Antigravity CLI[「Antigravity CLI」章節](#sr-tab-6)在 `--remote-agent` 工作階段，執行 `/credentials` （別名 `/creds`）開啟 遮罩的互動式認證面板——在面板中輸入的密鑰不會儲存 到提示詞歷史或對話逐字稿： 選取頂列並按 Enter 以新增主機範圍的網路 密鑰或環境變數（全域或限定於目前專案）。 選取現有認證並按 Enter 檢視詳細資料、 r 輪替其密鑰值，或 d 將它刪除。 執行 `/credentials list` 列印已儲存的認證，或 `/credentials delete <credential-id>` 直接移除其中一項。 當遠端代理在對話中途要求認證時，CLI 會 在聊天中內嵌呈現認證提示詞。

---

## 規則與技能

標題為「規則與技能」的章節

遠端代理會自動載入遠端 環境內的自訂檔案：

- **規則**: `AGENTS.md` 和 `GEMINI.md` 已附加存放區與您 持久……中的檔案 `~/.gemini` 目錄會自動載入每個遠端 對話。
- **存放區技能**：提交於以下項目下的技能 `.agents/skills` 在附加的 存放區中可在遠端對話中使用。
- **個人技能**：上傳您自己的技能資料夾（每個資料夾包含 `SKILL.md` 檔案，最多 2 MiB 與 100 個檔案）來自 **自訂項目** > **技能** 使用 **+** (**新增技能**）按鈕。已上傳的個人技能 會隨您的帳戶儲存，並可於您的遠端對話中使用。

---

## 原始碼控管、終端機、預覽與瀏覽器

標題為「原始碼控管、終端機、預覽與瀏覽器」的章節

在 Antigravity App 與桌機瀏覽器上的以下位置： [antigravity.google.com](https://antigravity.google.com)，使用 **總覽** 右側面板（以及 [側邊面板](/docs/side-panel)）開啟 **審查**, **檔案**, **終端機**，與 **外掛程式**，預覽應用程式，並觀看遠端 瀏覽器。

### Git 原始碼控制

標題為「Git 原始碼控管」的章節

在連接至 GitHub 存放區的專案中，直接從以下位置檢查 Git 狀態與差異、暫存或取消暫存檔案、捨棄變更、提交並推送： [檢視變更](/docs/review-changes) 窗格（**審查** 於 **總覽** 面板），位於 Antigravity App 與 [antigravity.google.com](https://antigravity.google.com).

### 互動式終端機

標題為「互動式終端機」的章節

遠端對話的環境開始執行後，按一下 **終端機** 於 **總覽** 右側面板（或按一下 **+** > **終端機** ，側邊 面板開啟後）在 Antigravity App 中，或在 [antigravity.google.com](https://antigravity.google.com) 啟動 雲端環境內的互動式 shell。你可以執行指令、檢視 檔案，或與 `.agents/environment.json` `terminals` 直接在代理旁邊。

在 Antigravity CLI 中 `--remote-agent` 工作階段啟動的背景開發伺服器互動，按 ! ，在空白 提示詞上進入 bash 模式，並在新的遠端終端機中執行 shell 指令，附有 串流輸出與取消功能（先傳送一則訊息，讓遠端 環境啟動）。

### 預覽

標題為「預覽」的章節

- **即時應用程式預覽** *（桌面網頁）*：當代理於 雲端環境內的 localhost 連接埠上啟動網頁伺服器時， 直接於桌面瀏覽器中預覽執行中的網頁應用程式，網址為 [antigravity.google.com](https://antigravity.google.com).
- **互動式 HTML 預覽** *（應用程式與網頁）*：Remote Agents 會直接於對話 與產出物窗格中 呈現互動式 HTML 產出物與視覺預覽。

### 瀏覽器使用

標題為「瀏覽器使用方式」的章節

Remote Agents 包含內建的瀏覽器代理，在雲端 環境內執行，讓代理可以開啟網頁、與執行中的應用程式互動、檢視 主控台與網路活動，並將視覺變更驗證作為任務的一部分。在 Antigravity App 以及桌面瀏覽器的 [antigravity.google.com](https://antigravity.google.com)上，你可以在代理瀏覽與測試頁面時，即時觀看 遠端瀏覽器。請參閱 [瀏覽器使用](/docs/browser) 適用於一般瀏覽器代理功能。

*（原始碼控制 UI、互動式終端機分頁、預覽與即時瀏覽器檢視 不會顯示在 Antigravity CLI 中；請使用 ! bash 模式，從 CLI 在遠端環境中執行 shell 指令。）*

---

## 外掛程式

「外掛」章節

當專案 **資源** 將特定存放庫與檔案附加至您的 工作區， [外掛](/docs/plugins) 讓代理直接與 外部服務互動，例如建立 GitHub pull request、搜尋 Drive，或 連線至合作夥伴工具。

[Antigravity 應用程式](#tab-panel-401)[Antigravity CLI](#tab-panel-402)Antigravity 應用程式[「Antigravity App」章節](#sr-tab-7)在 Antigravity App 或 [antigravity.google.com](https://antigravity.google.com): 開啟 **自訂項目** 在左側邊欄中，然後選取 **市集** 分頁。已新增的外掛程式會顯示在以下位置 **已安裝**. 瀏覽支援的 Marketplace 外掛程式，包括 **GitHub**, **Google Workspace** 應用程式（例如 Drive、Docs 和 Gmail）與合作夥伴整合。 如需可用外掛程式的總覽，請參閱 [市集](/docs/marketplace) 指南。 按一下 **`+`** (**新增**）位於外掛程式旁邊。OAuth 外掛程式會 自動開啟登入；技能、免金鑰與 API 金鑰外掛程式可直接安裝。 Antigravity CLI[「Antigravity CLI」章節](#sr-tab-8)在 `--remote-agent` 工作階段，執行 `/plugin` 開啟雲端外掛程式面板： **探索**：瀏覽支援的遠端外掛程式，並在 瀏覽器中連接 OAuth 外掛程式，或以內嵌遮罩 表單設定需要認證的外掛程式。 **已安裝**：檢視已連接的 OAuth 外掛程式、無金鑰外掛程式與已設定的 需要認證的外掛程式，檢視詳細資料，或中斷帳號連接。 **子指令**：執行 `/plugin list` 列出雲端外掛程式及其狀態，或 `/plugin disconnect <plugin-id>` 中斷其中一個的連接。本機磁碟子指令 （`install`, `uninstall`, `enable`，與 `disable`）不會用於遠端 工作階段。

新加入的外掛程式會在新的對話中生效。您的 OAuth 憑證 會加密儲存，並在代理向授權服務發出請求時安全地提供。

---

## 自動化與 Swarm

標題為「自動化與 Swarm」的章節

- **排程自動化**：於遠端 環境中依排程執行重複提示詞—即使您的本地電腦處於睡眠或離線狀態。從以下項目管理 排程 **自動化**，或執行 [`/automation`](/docs/commands/automation) ，在聊天中讓代理為你設定排程與提示詞。在 Antigravity App 中，你可以直接從應用程式授權雲端自動化， 使用在系統瀏覽器中開啟的 Google 登入提示詞。
- **群體（`/swarm`)**：執行 [`/swarm`](/docs/swarm) ，在遠端對話中 將任務拆分給雲端環境內共用訊息 板上的協調平行代理團隊。在 Antigravity App 與網頁上， 在 **群組** 面板中監控 swarm（或點選 **開啟群體 UI** ，位於 swarm 回覆下方）。在 Antigravity CLI `--remote-agent` 工作階段中，以 `/swarm board` 開啟即時 看板，或在活動項目 swarm 匣中追蹤進度 （背景輪詢會增量讀取更新，不會喚醒已停止的雲端 環境）。

---

## 權限與設定

標題為「權限與設定」的章節

遠端代理的權限設定與您的本機 電腦分開。除非您變更設定，否則遠端代理的預設權限預設值 為 **一律繼續（Turbo）**，其會於隔離的雲端 環境內執行命令，無需請求核准。

可用的權限預設：

- **要求審查** (*「在沙箱中執行指令；在敏感操作前詢問。」*）：在雲端沙箱中執行指令，並在敏感操作前要求確認。
- **一律繼續（Turbo）** (*「不受限制地執行所有指令。」*）：不經詢問執行所有指令。

[Antigravity 應用程式](#tab-panel-395)[Antigravity CLI](#tab-panel-396)Antigravity 應用程式[「Antigravity App」章節](#sr-tab-9) **全域遠端權限**: 開啟 **設定** > **一般** > **權限** 至設定 **遠端** 權限，與…分開 **這台 電腦** (on [antigravity.google.com](https://antigravity.google.com), 開啟 **設定** > **權限**). **每則對話的預設值**：從對話撰寫器覆寫個別 遠端對話的權限預設值，而不變更您的 全域預設值。 ![Antigravity App 設定中「權限」區段，顯示分開的「這台電腦」與「遠端」權限預設集](/assets/image/docs/remote-agents/app-permissions-remote.png)Antigravity CLI[「Antigravity CLI」章節](#sr-tab-10)遠端代理 CLI 工作階段使用您的本機 [CLI 設定](/docs/settings?tab=cli) 來自 `settings.json` （例如色彩配置、詳細程度與編輯器模式），除了 權限與執行模式來自您的遠端設定。在 `--remote-agent` 工作階段， `/config` 將設定分割為兩個分頁（按下 Tab 至切換）： **TUI**：您的本地 CLI 介面設定（隱藏 **代理模式**, **工具 權限**, **產出物審查**, **沙箱模式**，與 **非 Workspace 存取**，其由您的遠端設定管理）。 **遠端代理**:  **代理模式**：選擇 `default`, `accept-edits`，或 `plan` （CLI 中提供 `1.5.14+`；您也可以使用以下項目切換 Shift + Tab 或 `--mode`). **權限預設集**: `proceed-in-sandbox` （在遠端 沙箱中執行指令，並在敏感操作前詢問）或 `always-proceed (turbo)` （在 CLI 中執行所有指令，不受限制） `1.5.24+`。較早的 CLI 版本曾列出 `default`, `request review`，與 `always-proceed (turbo)`. **計畫審查政策**：控制代理是否要求您審查 文件，例如實作計畫（`always ask` 或 `always proceed`).   ![已選取「遠端代理」分頁的 Antigravity CLI /config 面板，顯示代理模式、權限預設集與計畫審查政策](/assets/image/docs/remote-agents/cli-config-remote-agent.png)*螢幕截圖顯示 `/config` CLI 之前的面板 `1.5.24`，在 之前 **權限預設集** 已整合為 `proceed-in-sandbox` 和 `always-proceed (turbo)`.*執行 `/permissions` 在一個 `--remote-agent` 工作階段，以管理您的遠端允許、 拒絕與詢問規則。

---

## 目前的限制

標題為「目前的限制」的章節

- **自動權限預設**：The **自動** 權限預設集（以及 `auto` 在 CLI 中的執行模式）尚未在遠端代理上提供。

### Antigravity CLI

「Antigravity CLI」章節

以下 CLI 功能不適用於 `--remote-agent` 工作階段：

- 列印模式（`--print`）與 `--conversation-path`
- `GEMINI_API_KEY` 驗證（需要登入 Google 帳號）
- `/diff`, `/fork`, `/rewind`，與 `/btw`
- 即時語音模式（`/voice live`）；以 `/voice`, `/voice dictate`，與 `/record` 進行語音聽寫受支援
- 使用⋯向子代理傳送訊息 `@` （參照雲端 環境中的檔案，搭配 `@` 與過去的遠端對話，以 `@conversation:` 進行 受支援）
- 僅安裝於本機電腦上的 MCP 伺服器、外掛程式與代理技能 （存放庫 `AGENTS.md`, `GEMINI.md`, `.agents/skills`，並支援已上傳的個人 技能）

如果您執行不受支援的斜線指令，CLI 會回報該指令在遠端代理工作階段中無法使用。

---

## 疑難排解

「疑難排解」章節

- **遠端代理選項遺失或對話無法啟動**：確認您已 使用符合資格的個人 Google 帳戶（Google AI Pro 或 Google AI Ultra）或符合資格的以下項目登入 `@yourcompany.com` 工作帳戶，位於 [Gemini Team 方案](/docs/teams) 或 [Google Workspace pay-as-you-go](/docs/workspace) 與 **託管遠端代理** 已由您的管理員啟用。在 CLI 中，執行 `/help` 至檢查您登入的帳戶。如果 您使用舊版登入，請登出（`/logout` 在 CLI 中），並重新 登入以重新整理您的帳戶權限（CLI `1.5.4+` 會自動警告 需要重新整理時）。
- **`Project Not Found` 警告（CLI）**：沒有專案符合 傳遞給以下項目的名稱或 ID `--project`，因此 CLI 會退回此電腦的預設 CLI 專案。執行 `/projects` 至列出您的專案。
- **`is a local conversation` 警告（CLI）**：傳遞給以下項目的 ID `--conversation` 屬於本機對話。啟動 `agy` 無 `--remote-agent` 至 繼續它。
- **`@` 建議先傳送訊息（CLI）**：遠端環境會隨第一則訊息啟動。 傳送一則訊息後， `@` 建議來自 雲端環境的檔案。
- **`Not available in remote agent sessions.` （CLI）**：此命令於以下項目中不 支援 `--remote-agent` 工作階段。請參閱 [目前的限制](#current-limitations).

---

## 後續步驟

「後續步驟」章節

探索相關文件與指南：

- [透過 SSH 連線](/docs/ssh)：透過 OpenSSH，直接在 Antigravity App 視窗中開啟遠端 Linux 機器。
- [遠端控制](/docs/remote-control)：連線並控制在您自己的電腦上執行的本機 Antigravity App 和 CLI 工作階段。
- [專案](/docs/projects)：了解專案如何組織工作區、範圍 設定和對話。
- [外掛程式](/docs/plugins)：設定各個 Antigravity 介面上的外掛程式和外部整合。
- [權限與安全性](/docs/permissions)：設定權限預設值 和精細的工具存取規則。

上一個
透過 SSH 連線

下一步
自訂子代理

您的下載已開始您如何得知我們？請選一個。這有助於我們接觸更多像您一樣的人。感謝您讓我們知道！
