Visual Studio Code - IDE 擴充功能
ide
IDE 擴充功能
開始使用
Visual Studio Code - IDE 擴充功能 IDE 擴充功能 開始使用
IDE 擴充功能
# Visual Studio Code

「Visual Studio Code」章節

The **適用於 Visual Studio Code 的 Antigravity** 擴充功能將 Google Antigravity 的完整代理能力帶入 VS Code。在專屬側邊面板中與代理對話、審查細緻的內嵌差異、檢查互動式計畫，並執行多步驟工程任務，無需離開編輯器。

1. 下載 VS Code

若尚未安裝，請取得 macOS、Linux 或 Windows 版 Visual Studio Code。
2. 安裝 Antigravity 擴充功能

從 VS Code Marketplace 下載官方 Google Antigravity 擴充功能。
---

## 先決條件

「前置條件」章節

安裝擴充功能前，請確認符合下列必要條件：

- **Visual Studio Code**：macOS、Linux 或 Windows 上的 1.90 版或更新版本。
- **Antigravity 權利**：任何 Antigravity 方案（含免費方案）的 Google 帳戶，或已啟用以下功能的企業帳戶 **Gemini 企業版**.

---

## 安裝與設定

「安裝與設定」章節

完成下列步驟以安裝 VS Code 擴充功能：

1. 開啟 Visual Studio Code。
2. 開啟擴充功能側邊欄（Ctrl + Shift + X 於 Windows 與 Linux， Cmd + Shift + X 於 macOS）至終端機右鍵內容選單，附自動剪貼簿備援。 [Visual Studio Code Marketplace](https://marketplace.visualstudio.com/items?itemName=Google.google-antigravity).
3. 搜尋 **Google Antigravity** （發布者為 **Google**).
4. 按一下 **安裝**.
5. 按一下活動列中的 Antigravity 圖示以登入並開始設定。擴充功能會自動安裝本機 `agy` 首次啟動時的後端服務。

![Visual Studio Code 中的 Antigravity](/assets/image/blog/vscode-extension-marketplace.png)

---

## 驗證與登入

「驗證與登入」章節

Antigravity 在所有介面使用統一登入。 **Antigravity** 狀態列項目顯示你的登入狀態，並開啟登入面板或分組的 **Antigravity：顯示選單** (`antigravity.statusMenu`）指令選單。要從任何視窗登出，請執行 **Antigravity：登出** (`antigravity.signOut`）從命令選擇區或狀態列選單執行；登入與登出狀態會自動在開啟的 VS Code 視窗間同步。

深入了解驗證與權利：

Gemini 企業版驗證

了解企業開發人員與管理員如何使用 Google Cloud 憑證與 IAM 政策設定登入。
Antigravity 應用程式總覽

了解登入與帳戶權益在 Antigravity 應用程式與開發者介面之間的運作方式。
### 遠端與雲端環境

標題為「遠端與雲端環境」的章節

- **Google Cloud Workstations 與 Google Cloud Shell**：當 Cloud Developer Environments 配套擴充功能（`google.cloud-developer-environments-auth`）已安裝時，Antigravity 會自動偵測環境憑證並啟動，無需手動登入步驟。如果環境憑證無法使用，擴充功能會退回到 VS Code 終端機中的互動式登入流程。當預先安裝的 `/usr/bin/agy` 二進位檔存在於 Cloud Workstations 或 Cloud Shell 中時，擴充功能會直接使用它，而不是將後端二進位檔下載到 `~/.gemini/bin/agy`，允許在沒有網際網路出口的受限 VPC 環境中啟動。
- **Remote-SSH、WSL、Dev Containers 與通道**：在瀏覽器登入期間，Antigravity 會自動透過 Remote-SSH、WSL 和 Dev Containers 轉送 localhost 回呼連接埠。當 loopback 連接埠轉送無法使用時（例如在雲端通道或 Codespaces 中），Antigravity 會退回到授權碼登入。

---

## 對話與脈絡

標題為「聊天與脈絡」的章節

點選活動列中的 Antigravity 圖示以開啟 Antigravity 聊天，或按下 Cmd + L （macOS）或 Ctrl + L （Windows 與 Linux）在預設 **VS Code Default** 按鍵配置方案中：

| 動作 | 如何觸發 | 快速鍵 |
| --- | --- | --- |
| 附加程式碼選取範圍 | 選取程式碼，或按右鍵並選擇 **Antigravity** > **將選取範圍新增到聊天** | Cmd + L （macOS）／ Ctrl + L （Windows 與 Linux） |
| 附加目前檔案 | 在編輯器中沒有選取範圍時，或按右鍵檔案、資料夾或分頁並選擇 **Antigravity：新增至 Antigravity Chat** (`antigravity.addFileToChat`) | Cmd + L （macOS）／ Ctrl + L （Windows 與 Linux） |
| 拖放檔案或圖片 | 保留 Shift 將本機或遠端檔案、資料夾或圖片拖曳到聊天輸入框時 | — |
| 傳送訊息或新增一行 | 在 Antigravity 中自訂 **設定** > **一般** > **輸入方塊** > **傳送訊息** 以交換 Enter 與 Cmd + Enter / Ctrl + Enter | Enter （傳送）／ Shift + Enter （新行） |
| 開啟快速存取選單 | 按一下 **Antigravity** 在狀態列中，執行 **Antigravity：顯示選單**，在編輯器內按右鍵開啟 **Antigravity** 子選單，或使用 **新對話** 和 **更多動作…** 在面板標題列中 | — |

### 附加終端機輸出（`@terminal`)

標題為「附加終端機輸出（@terminal）」的章節

類型 `@terminal` 在聊天提示詞中，將您開啟的其中一個 VS Code 終端機附加至提示詞。每個提及都會包含該終端機的工作 目錄、上一條指令與結束代碼，以及約最後 8,000 個字元 的輸出內容，讓代理無需您複製輸出，即可診斷失敗的建置或測試執行。 此功能依賴 VS Code 的 [終端機殼層整合](https://code.visualstudio.com/docs/terminal/shell-integration).

若要附加終端機本身的輸出，請在終端機中按一下滑鼠右鍵，然後 選擇 **將螢幕截圖加入 對話** (或執行 **Antigravity：將 終端機選取範圍或輸出新增到聊天** 從命令選擇區執行）。終端機 取得焦點時，你也可以使用這些快速鍵：

| 平台 | 選取的終端機文字 | 最近的終端機輸出（無選取範圍） |
| --- | --- | --- |
| **macOS** | Cmd + L (Cmd + I 於 **Antigravity 樣式**) | Cmd + L (Cmd + I 於 **Antigravity 樣式**) |
| **Windows 與 Linux** | Ctrl + L (Ctrl + I 於 **Antigravity 樣式**) | Ctrl + Alt + L |

按一下聊天編輯器中附加的終端機內容標籤，會將焦點移到 來源終端機。

### 為代理在程式碼上留言

標題為「為代理在程式碼上留言」的章節

直接在本機檔案、遠端檔案、Git 檢視和 diff 檢視中留下行範圍留言，為你的下一個提示詞排入意見回饋（預設透過 `antigravity.enableComments`):

1. 按一下 **+** 按鈕在任何一行的編輯器裝訂邊上，或選取行並 按下 Cmd + Option + M （macOS）或 Ctrl + Alt + M （Windows 與 Linux）。你也可以 按右鍵選取範圍並選擇 **Antigravity** > **為 Antigravity 留言**，或執行 **Antigravity：為 Antigravity 留言** (`antigravity.commentForSelection`）從命令選擇區執行。
2. 輸入你的指示並按一下 **將留言加入聊天**.

你可以就地編輯或刪除排入的草稿留言。送出下一則聊天訊息時，所有排入的留言會 自動清除。

### 語音聽寫

標題為「語音聽寫」的章節

在本機桌面 VS Code（macOS、Linux 與 Windows）上使用個人 Google 帳戶時，你可以直接將提示詞聽寫到聊天輸入框中。按一下聊天輸入框中的 麥克風按鈕開始和停止錄音。

語音聽寫無法在遠端工作區（例如 Remote-SSH、Dev Containers、WSL、Cloud Workstations 與 Cloud Shell）、VS Code Web，或 Gemini Enterprise 與 Google Workspace 帳戶中使用。

---

## 審查代理變更

標題為「審查代理變更」的章節

當代理編輯檔案時，其變更會以內嵌差異的形式顯示在編輯器中：

| 動作 | 選單或按鈕 | macOS | Windows 與 Linux |
| --- | --- | --- | --- |
| 接受取得焦點的變更 | **接受** CodeLens 或 **Antigravity：接受取得焦點的變更** | Option + Enter | Alt + Enter |
| 拒絕取得焦點的變更 | **拒絕** CodeLens 或 **Antigravity：拒絕取得焦點的變更** | Option + Shift + Enter | Alt + Shift + Enter |
| 解決目前檔案 | **接受目前檔案中的變更** / **拒絕目前檔案中的變更** 在編輯器標題列或操作選單中 | — | — |
| 解決所有待處理檔案 | **接受所有檔案中的變更** / **拒絕所有檔案中的變更** | — | — |
| 復原檢視決策 | 復原個別或檔案層級的 **接受** 或 **拒絕** | Cmd + Z | Ctrl + Z |
| 重做檢視決策 | 重做已復原的 **接受** 或 **拒絕** | Cmd + Shift + Z | Ctrl + Y / Ctrl + Shift + Z |

若要改在並排差異分頁中檢閱變更，請關閉 `antigravity.enableInlineDiff`。若要允許以下位置上的每個通訊埠 **接受 目前檔案中的變更** 和 **拒絕目前檔案中的變更** 按鈕。

預設情況下，傳送新的或排入的聊天訊息會接受背景 檔案中的待處理變更，並保持目前檔案的內嵌 diff 開啟以供檢視。要在 多輪之間保持每項待處理檢視開啟，並將同一 檔案的後續編輯合併成一個累積 diff，請關閉 `antigravity.autoAcceptOnChat`.

---

## 鍵盤快速鍵

「鍵盤快速鍵」章節

下載或列印適用於 macOS 或 Windows 與 Linux 的一頁 VS Code 快速鍵卡片。它會遵循網站的深色或淺色主題：

Antigravity for VS Code 速查表

Visual Studio Code 中的鍵盤快速鍵、內嵌 diff 檢視與聊天指令

macOSWindows / Linux

聊天與導覽

預設方案
切換聊天／新增選取範圍Cmd + LCtrl + L附加終端機輸出Cmd + LCtrl + Alt + L開始新的對話Cmd + Shift + LCtrl + Shift + L搜尋對話Cmd + Shift + ACtrl + Shift + A開啟 Antigravity 設定Cmd + Shift + ,Ctrl + Shift + ,開啟模型挑選器Cmd + /Ctrl + /上一個／下一個對話Option + ↑ / ↓Alt + ↑ / ↓在對話中尋找Cmd + FCtrl + F取消生成Esc

檢視與 App 樣式

Diffs + App
為選取的程式碼留言Cmd + Option + MCtrl + Alt + M接受取得焦點的變更Option + EnterAlt + Enter拒絕取得焦點的變更Option + Shift + EnterAlt + Shift + Enter復原 diff 決策Cmd + ZCtrl + Z重做 diff 決策Cmd + Shift + ZCtrl + Y切換聊天（App 樣式）Cmd + ICtrl + I新增聊天（App 樣式）Cmd + Shift + OCtrl + Shift + O搜尋聊天（App 樣式）Cmd + KCtrl + K設定（App 樣式）Cmd + ,Ctrl + ,聊天記錄（App 樣式）Cmd + [ / ]Ctrl + [ / ]VS Code 設定（AGY）Cmd + Option + ,Ctrl + Alt + ,

斜線指令

對話
`/plan`研究 & 先撰寫計畫`/grill-me`就邊界情況訪談你`/goal`工作至驗證完成`/browser`將網頁任務委派給瀏覽器`/schedule`稍後或重複執行任務`/learn`把修正轉化為規則或技能`/boost`多代理深度推理`/btw`在執行中途提出側邊問題`/plugin`管理外掛程式與 Marketplace`@terminal`附加目前終端機輸出

完整參考：
antigravity.google/docs/ide/extensions/vscode

### 按鍵配置方案

標題為「按鍵配置方案」的章節

在 Antigravity 中選擇兩種內建按鍵配置方案之一 **設定** > **快速鍵** （或透過設定 `antigravity.keybindingScheme`):

- **VS Code Default** (`"vscode"`，預設）：保持 VS Code 內建快速鍵 完整，並為 Antigravity 使用不衝突的快速鍵。
- **Antigravity 樣式** (`"agy"`）：使用與獨立 Antigravity App 相同的鍵盤快速鍵， 用於聊天、設定與對話記錄。

當你選擇 **Antigravity 樣式**時，這些快速鍵會取代預設值：

| 動作 | macOS | Windows 與 Linux |
| --- | --- | --- |
| 將焦點移到聊天或附加程式碼 | Cmd + I | Ctrl + I |
| 開始新的對話 | Cmd + Shift + O | Ctrl + Shift + O |
| 在聊天中挑選對話 | Cmd + K | Ctrl + K |
| 開啟 Antigravity 設定 | Cmd + , | Ctrl + , |
| 記錄中的上一個或下一個對話 | Cmd + [ / Cmd + ] | Ctrl + [ / Ctrl + ] |
| 開啟 VS Code 設定（已重新綁定） | Cmd + Option + , | Ctrl + Alt + , |

### 預設快速鍵

標題為「預設快速鍵」的章節

下表列出預設 **VS Code Default** 方案的快速鍵：

| 動作 | macOS | Windows 與 Linux |
| --- | --- | --- |
| 切換聊天焦點，或將編輯器選取範圍或目前檔案新增到聊天 | Cmd + L | Ctrl + L |
| 將終端機選取範圍或輸出加入對話（終端機已聚焦） | Cmd + L | Ctrl + L （選取範圍）／ Ctrl + Alt + L |
| 開始新的對話 | Cmd + Shift + L | Ctrl + Shift + L |
| 搜尋或挑選對話 | Cmd + Shift + A | Ctrl + Shift + A |
| 開啟 Antigravity 設定 | Cmd + Shift + , | Ctrl + Shift + , |
| 切換模型選取器（面板取得焦點時） | Cmd + / | Ctrl + / |
| 選取上一個或下一個對話（面板取得焦點時） | Option + ↑ / Option + ↓ | Alt + ↑ / Alt + ↓ |
| 在對話中尋找（面板取得焦點時） | Cmd + F | Ctrl + F |
| 為選取的程式碼為 Antigravity 留言 | Cmd + Option + M | Ctrl + Alt + M |
| 接受取得焦點的內嵌 diff 變更或並排 diff | Option + Enter | Alt + Enter |
| 拒絕取得焦點的內嵌 diff 變更或並排 diff | Option + Shift + Enter | Alt + Shift + Enter |
| 復原內嵌差異決策 | Cmd + Z | Ctrl + Z |
| 重新執行行內差異決策 | Cmd + Shift + Z | Ctrl + Y / Ctrl + Shift + Z |
| 取消或停止生成（面板取得焦點時） | Esc | Esc |

若要變更快速鍵，請開啟 **偏好設定：開啟鍵盤快速鍵** 並搜尋 其指令 ID：

- **對話與脈絡**: `antigravity.toggleChatFocus`, `antigravity.insertSnippet`, `antigravity.addFileToChat`, `antigravity.insertTerminalSnippet`, `antigravity.insertTerminalOutput`, `antigravity.startNewConversation`, `antigravity.commentForSelection`
- **導覽與面板控制項**: `antigravity.searchConversations`, `antigravity.openSettings`, `antigravity.dynamic.toggleModelSelector`, `antigravity.dynamic.conversation.selectPrevious`, `antigravity.dynamic.conversation.selectNext`, `antigravity.dynamic.conversationView.findInConversation`
- **接受**: `antigravity.inlineDiff.acceptFocusedHunk`, `antigravity.inlineDiff.acceptAll`, `antigravity.acceptAllChanges`, `antigravity.sideBySide.acceptAll`
- **拒絕**: `antigravity.inlineDiff.rejectFocusedHunk`, `antigravity.inlineDiff.rejectAll`, `antigravity.rejectAllChanges`, `antigravity.sideBySide.rejectAll`
- **復原與重做**: `antigravity.inlineDiff.undo`, `antigravity.inlineDiff.redo`
- **取消生成**: `antigravity.dynamic.interruptAgent`

---

## 擴充功能設定

標題為「擴充功能設定」的章節

在 VS Code 的 中設定擴充功能 **設定** 編輯器（搜尋 `antigravity`) 或在您的 `settings.json` 檔案：

| 設定 | 類型 | 預設 | 描述 |
| --- | --- | --- | --- |
| `antigravity.keybindingScheme` | 字串 | `"vscode"` | VS Code 中 Antigravity 快速鍵的按鍵配置方案： `"vscode"` (**VS Code Default**）或 `"agy"` (**Antigravity 樣式**）。應用程式範圍。 |
| `antigravity.enableInlineDiff` | 布林值 | `true` | 將代理變更顯示為行內差異，並附帶 **接受** 和 **拒絕** CodeLens 動作。當 `false`，變更會在並排差異分頁中開啟，並顯示 **接受目前檔案中的變更** 和 **拒絕目前檔案中的變更** 分頁標題列中的按鈕。 |
| `antigravity.autoAcceptOnChat` | 布林值 | `true` | 當你傳送新的或排入的聊天訊息時，接受背景檔案中的待處理變更，同時保持目前檔案的內嵌 diff 開啟。當 `false`時，待處理檢視會跨輪累積，同一檔案的後續編輯會合併成一個累積 diff。 |
| `antigravity.autoOpenFiles` | 布林值 | `false` | 當代理提出編輯建議時，自動在編輯器中開啟檔案。 |
| `antigravity.enableComments` | 布林值 | `true` | 啟用使用裝訂邊 **+** 按鈕、編輯器操作選單或鍵盤快速鍵，在編輯器與 Git diff 檢視中為代理留下留言。 |
| `antigravity.serverPort` | 數字 | `0` | Antigravity 背景伺服器的連接埠。保持為 `0` （建議）以自動配置暫時連接埠。每個 VS Code 視窗都會產生自己的背景伺服器，因此建議在工作區設定而非使用者設定中設定固定連接埠；如果設定的連接埠已在使用中，Antigravity 會自動退回到可用的暫時連接埠。 |
| `antigravity.serverStartupTimeoutMs` | 數字 | `60000` | 等待背景伺服器啟動並通過健康檢查的時間（毫秒）。 |
| `antigravity.heartbeatIntervalMs` | 數字 | `15000` | 背景伺服器 `/healthz` 存活探測之間的間隔（毫秒）（最少 `1000`；當 Antigravity 檢視隱藏或未取得焦點時慢 4 倍）。連續 3 次探測未回應後，Antigravity 會自動重新啟動伺服器。設定為 `0` 以停用心跳探測。 |
| `antigravity.caCertificates` | 字串 | `""` | PEM 編碼 CA 憑證檔案的路徑（例如企業 TLS 檢查根 CA），擴充功能與背景伺服器會與系統根憑證一併信任它。機器範圍；變更後重新載入視窗。 |
| `antigravity.enableTelemetry` | 布林值 | `true` | **已棄用。** 使用 **啟用遙測** Antigravity 中的切換開關 **設定** > **帳戶** 或者執行 **Antigravity：管理資料分享 & 遙測**. |

---

## 企業網路

標題為「企業網路」的章節

如果你的組織透過 Proxy 路由流量或檢查 TLS 流量， 請在啟動 VS Code 之前設定以下項目。

### Proxy 伺服器

標題為「Proxy 伺服器」的章節

此擴充功能及其背景伺服器使用標準的 `HTTP_PROXY`, `HTTPS_PROXY`，與 `NO_PROXY` 環境變數。如果未設定 這些變數，擴充功能會複製 VS Code 的 `http.proxy` 和 `http.noProxy` 設定 寫入其中；環境變數一律優先。擴充功能會保留 `localhost` 和 `127.0.0.1` 在 Proxy 略過清單中，以便它一律能夠連接至 本機 `agy` 背景伺服器。

### 自訂根 CA 憑證

標題為「自訂根 CA 憑證」的章節

如果 TLS 檢查 Proxy（例如 Zscaler）以你的 組織根憑證重新簽署流量，請使用系統信任存放區以及 `antigravity.caCertificates` 設定或 `NODE_EXTRA_CA_CERTS`:

1. **作業系統信任存放區**：將根憑證安裝到你的 系統信任存放區（macOS 上的「鑰匙圈存取」、Windows 憑證 存放區，或 Linux 上發行版的 CA 套件）。
2. **`antigravity.caCertificates` 設定（建議）**：匯出你的 組織根 CA 為 PEM 檔案，設定 `"antigravity.caCertificates"` 在 VS Code 使用者或遠端設定中（例如， `"/etc/ssl/certs/corp-root-ca.pem"` 或 `"~/certs/corporate-root-ca.pem"`）， 並執行 **開發人員：重新載入視窗**。擴充功能主機與 背景伺服器都會與系統根憑證一併信任此憑證。
3. **`NODE_EXTRA_CA_CERTS` 備援**：如果你是透過 環境變數而非 VS Code 設定來管理憑證，請將 `NODE_EXTRA_CA_CERTS` 指向你的 PEM 檔案，再啟動 VS Code。Antigravity 會在擴充功能登入、二進位檔下載與 Proxy 連線時，將它作為備援使用。 在 macOS 與 Linux 上： `export NODE_EXTRA_CA_CERTS="$HOME/certs/corporate-root-ca.pem"
code .` 在 Windows 上，透過 PowerShell 或命令提示字元永久設定，然後重新啟動 VS Code： `setx NODE_EXTRA_CA_CERTS "C:\certs\corporate-root-ca.pem"`

---

## 疑難排解與診斷

「疑難排解與診斷」章節

### 自動伺服器復原

標題為「伺服器自動復原」的章節

如果本機背景伺服器當機，或連續 3 次未回應 `/healthz` 存活探測，Antigravity 會自動重新啟動它（10 分鐘內 最多重新啟動 3 次），並重新連接聊天側邊欄與已開啟的 **設定**, **產出物**，與 **終端機** 分頁。若要調整存活探測間隔或 關閉心跳探測，請設定 `antigravity.heartbeatIntervalMs`.

### 下載記錄檔以取得支援

標題為「下載記錄以供支援」的章節

若要收集診斷資訊以進行疑難排解或提出支援要求，請執行 **Antigravity：下載記錄檔以供支援** (`antigravity.downloadLogs`），可從 命令選擇區、Antigravity 面板 **更多動作…** 選單，或狀態 列選單（**Antigravity：顯示選單**):

1. 查看隱私權聲明，然後點選 **繼續**.
2. 選擇封存檔的儲存位置（預設檔名： `antigravity-logs-YYYYMMDD-HHmmss.zip`).

The `.zip` 封存檔包含診斷摘要（`summary.txt`）、擴充功能與 安裝記錄、目前視窗的後端工作階段記錄，以及已開啟聊天面板的近期主控台 記錄。常見的機密資訊與個人資料會盡力遮蔽；分享前請先檢查封存檔。在遠端工作區中， 封存檔會儲存在遠端主機上——在檔案總管檢視中對它按右鍵，然後選取 **下載…** 即可將它複製到你的本機電腦。

上一個
總覽

下一步
Visual Studio

您的下載已開始您如何得知我們？請選一個。這有助於我們接觸更多像您一樣的人。感謝您讓我們知道！
