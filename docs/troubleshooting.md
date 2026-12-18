App 疑難排解
2-0
Antigravity 應用程式
開始使用
App 疑難排解 Antigravity App 開始使用
Antigravity 應用程式
# App 疑難排解

標題為「App 疑難排解」的區段

修復啟動 Antigravity App、登入的常見問題，以及您可能在聊天中看到的錯誤。

## 快速參考

「快速參考」章節

| 你看到的內容 | 前往 |
| --- | --- |
| 啟動時視窗空白或變暗 | [App 顯示空白視窗](#app-shows-a-blank-window) |
| App 啟動時逾時或關閉 | [App 未完成啟動](#app-doesnt-finish-starting) |
| 安裝或更新期間下載失敗，或 App 停止更新 | [下載或更新失敗](#download-or-update-fails) |
| 瀏覽器未開啟、登入永遠無法完成，或你的帳戶無法登入 | [登入未完成](#sign-in-doesnt-finish) |
| 在工作網路上登入逾時 | [在 proxy 後方登入逾時](#sign-in-times-out-behind-a-proxy) |
| **模型無法使用，正在重試** | [模型無法使用，正在重試](#model-unavailable-retrying) |
| **代理執行因錯誤而終止** | [代理執行因錯誤而終止](#agent-execution-terminated-due-to-error) |

---

## App 顯示空白視窗

標題為「App 顯示空白視窗」的區段

### 症狀

「症狀」章節

App 開啟後呈現空白或深色視窗，且永遠無法載入。

### 原因

「原因」章節

已知原因之一是防毒或端點安全性軟體在 App 載入時造成干擾。2.0.11 版已修復當時回報的案例。

### 解析度

「解決方式」章節

1. 從以下位置更新至最新版本 [下載頁面](/download).
2. 如果你使用防毒或端點安全軟體，請在其中允許 Antigravity。
3. 完全結束 App 後重新開啟。
4. 如果視窗在最新版本上仍然空白，你將無法存取 App 內意見回饋表單，因此請從以下取得協助 [支援頁面](/support) 改用此方式。macOS 上的 Gemini Enterprise 使用者可在以下位置找到 App 記錄路徑： [收集診斷記錄以供支援](/docs/business/troubleshooting#collect-diagnostic-logs-for-support).

---

## App 未完成啟動

標題為「App 無法完成啟動」的區段

### 症狀

「症狀」章節

App 啟動時逾時，或在開啟後立即關閉。

### 原因

「原因」章節

App 會在你的電腦上執行背景服務。如果安全軟體封鎖該服務，或磁碟已滿，啟動可能會失敗。

### 解析度

「解決方式」章節

1. 完全結束 App 後重新開啟。
2. 如果你使用防毒或端點安全軟體，請確認它沒有封鎖 Antigravity。
3. 釋放磁碟空間。2.39.0 版修復了 App 寫入記錄時磁碟已滿導致的當機，2.40.0 版修復了更多由磁碟已滿造成的問題。
4. 從以下位置更新至最新版本 [下載頁面](/download).

---

## 下載或更新失敗

標題為「下載或更新失敗」的區段

### 症狀

「症狀」章節

安裝或更新 App 因下載錯誤而失敗，或 App 停止更新。

### 原因

「原因」章節

下載中斷，或你網路上的防火牆或 proxy 封鎖了 App 用於檢查與下載更新的主機。當更新主機被封鎖時，App 會停止更新且不顯示錯誤。

### 解析度

「解決方式」章節

- 直接從以下位置下載最新安裝程式： [下載頁面](/download) 並安裝它。
- 在工作網路上，請要求你的管理員允許以下列出的更新與下載主機 [網路允許清單與 mTLS 端點](/docs/business/networking#network-allowlists-and-mtls-endpoints).

---

## 登入未完成

標題為「登入無法完成」的區段

### 症狀

「症狀」章節

點擊登入時瀏覽器未開啟、瀏覽器顯示已登入後 App 仍停留在登入畫面，或 App 表示你的帳戶無法登入。

### 解析度

「解決方式」章節

- **如果瀏覽器沒有開啟，** 選取 **複製登入連結**，將連結貼到瀏覽器中，並在該處完成登入。
- **如果 App 在你登入後持續等待，** 選取 **返回** 在登入畫面上，並再次登入。
- **如果 App 表示你的帳戶無法登入，** 檢查您帳戶類型的帳戶要求：  個人 Google 帳戶： [為什麼我無法使用個人 Google 帳戶登入？](/docs/faq#why-cant-i-sign-in-with-my-personal-google-account) Google Workspace 帳戶： [我可以使用 Google Workspace 帳戶使用 Antigravity 嗎？](/docs/faq#can-i-use-antigravity-with-my-google-workspace-account) Gemini Enterprise：使用以下方式登入 **使用商務帳戶**, 並查看 [常見登入與授權問題](/docs/business/troubleshooting#common-sign-in-and-license-issues).
- **如果登入仍然失敗，** 選擇 **登入遇到問題嗎？** 登入畫面上的連結，並傳送附有記錄的報告。

---

## 在 proxy 後方登入逾時

標題為「登入在 Proxy 後逾時」的區段

### 症狀

「症狀」章節

在採用 proxy 的工作網路上，登入或向 Antigravity 發出的請求逾時。

### 解析度

「解決方式」章節

- **Windows 與 macOS：** 更新至 2.39.0 版或更新版本。App 會使用您的系統 Proxy 設定。
- **Linux：** 設定 `HTTPS_PROXY` 環境變數（以及 `NO_PROXY` 用於應略過 Proxy 的主機），然後從同一個終端機啟動 App，讓它能取得這些設定。
- 如果你的網路仍然封鎖連線，請要求你的管理員允許以下列出的主機 [網路允許清單與 mTLS 端點](/docs/business/networking#network-allowlists-and-mtls-endpoints).

---

## 聊天中的錯誤

標題為「聊天中的錯誤」的區段

### 模型無法使用，正在重試

標題為「模型無法使用，正在重試」的區段

模型暫時忙碌或連線短暫出問題，因此 Antigravity 會自動重試並顯示倒數計時。達到你的方案用量上限時，會改為顯示獨立的上限制訊息。如果重試持續失敗，請選取不同的模型再試一次。

### 代理執行因錯誤而終止

標題為「代理執行因錯誤而終止」的區段

該回合因 Antigravity 無法復原的錯誤而停止，例如連線中斷。請再次傳送你的訊息。如果在同一對話中持續發生，請開始新對話。當你 [傳送意見回饋](#get-help), 包含 **錯誤 ID** 如果訊息旁顯示一個。

---

## 取得協助

標題為「取得協助」的章節

如果這些步驟無法解決問題，請前往 **設定** > **提供意見回饋**，或輸入 `/feedback` 在訊息框中。描述發生了什麼事，並保留 **附上 Antigravity 伺服器記錄** 已開啟。這些記錄可協助團隊找出出錯之處。

如果 App 無法開啟到足以傳送意見回饋的程度，請造訪 [支援頁面](/support).

## 後續步驟

「後續步驟」章節

- **[CLI 疑難排解](/docs/cli/troubleshooting)**：修復 Antigravity CLI 中的 PATH、keyring、剪貼簿與更新問題。
- **[Gemini Enterprise 中的 Antigravity](/docs/enterprise)**：設定企業登入與網路允許清單。
- **[常見問題](/docs/faq)**：檢查哪些帳戶可以登入，以及 Antigravity 可在何處使用。

上一個
常見問題

下一步
總覽

您的下載已開始您如何得知我們？請選一個。這有助於我們接觸更多像您一樣的人。感謝您讓我們知道！
