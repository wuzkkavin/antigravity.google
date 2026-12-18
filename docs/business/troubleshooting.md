商務疑難排解
2-0
Antigravity 應用程式
業務
商務疑難排解 Antigravity App 商務
Antigravity 應用程式
# 商務疑難排解

標題為「企業疑難排解」的區段

使用本指南解決跨以下範圍的常見登入、方案選擇、計費、IAM、政策與區域網路問題 **Gemini Team 方案**, **Google Workspace**, **Gemini 企業版**，與 **Google Cloud** deployments.

## 常見登入與授權問題

「常見登入與授權問題」章節

### 登入與方案選擇

標題為「登入與方案選擇」的區段

**找不到方案** （或 *此帳戶找不到方案*) **原因**：Workspace 隨用隨付尚未設定，預付點數為 `$0`, **Google Cloud Platform** 在 Google 管理員主控台中已關閉，或您的 Workspace 訂閱不符合資格。 **解析度**：按一下 **透過我的組織取得存取權** （或 **要求存取權**), 或請 Workspace 超級管理員開啟 **依用量付費用量** 並在以下新增預付額度 [Gemini Admin Console](/docs/business/gemini-admin-console) （請參閱 [設定隨用隨付](/docs/workspace#set-up-pay-as-you-go)). 若要改為連接 Google Cloud 專案，請點按 **使用 Google Cloud 專案 ID** （請參閱 [Gemini API](/docs/gemini-api)).

**登入期間出現多種方案或授權** **原因**：您的帳戶可透過多種路徑存取（例如 Workspace 隨用隨付與 Google Cloud 專案授權）。 **解析度**: On **選取方案**, 在以下項目下選擇您的團隊使用的方案： **你的方案**。Google Workspace 與 Gemini Admin Console 方案顯示為 **`<Tier name> for <Organization>`** （例如 **適用於 acme.com 的 Google Workspace Business Standard** 或 **適用於 acme.com 的 Google AI Expanded Access**), 而 Google Cloud 控制台授權會出現在 **Gemini 企業版 <版本> - <project-id>**.

**使用個人帳戶或個人方案登入，而非企業方案** **原因**：已使用以下方式登入 `@gmail.com` 帳戶，或已在以下選取個人方案 **選取方案**. **解析度**：如果您已使用工作帳戶登入，請開啟 **設定 > 帳號** 並按一下 **管理** 旁邊 **你的方案**。如果您使用以下方式登入 `@gmail.com`，登出（執行 `/logout` 在 CLI 中）並按一下 **使用 Google 繼續** 使用您的工作帳戶。

**BYOID 登入在 Android Studio 中失敗** **原因**：Android Studio 不支援第三方 Workforce Identity Federation 提供者。 **解析度**：使用 VS Code、JetBrains IDE、Antigravity App 或 Antigravity CLI（`agy`).

### 帳單、配額與預付額度

標題為「帳單、配額與預付點數」的區段

**Antigravity 在 Team Standard 免費試用中顯示「Starter Quota」** **症狀**：採用以下方案的使用者 **Team Standard** 免費試用可登入 Antigravity，但 App 顯示 **入門配額** 而非完整的 Team Standard 配額。 **原因**：這對於獨立的以下項目而言是預期行為 **Team Standard** 免費試用（沒有其他有效付費 Google Workspace 訂閱的組織）。已有有效付費 Google Workspace 訂閱的組織，在 Team Standard 試用期間會獲得完整配額。驗證您的網域不會改變試用配額。 **解析度**：當您的試用轉換為付費訂閱時，完整配額會自動解鎖。若要立即解鎖完整配額，請管理員提早結束免費試用，並在以下位置開始付費服務 [Google Admin 主控台](https://admin.google.com) 下方 **帳單 > 訂閱** (點選 **開始付費服務**，然後 **立即開始付費服務**). 提前結束免費試用會按比例計算當月費用，且無法復原。配額通常會在以下時間內更新： **15 分鐘**。請參閱 [Gemini Team 方案](/docs/teams) 以取得詳細資訊。

**依用量付費無法使用** (訂閱、免費試用或區域錯誤） **錯誤訊息**: `"Antigravity is not currently available in your subscription."`, `"Pay-as-you-go isn't available for this account yet"`, `"Pay-as-you-go usage isn't available during your free trial."`，或 `"Pay-as-you-go isn't available in your region"`. **原因**：您的 Google Workspace 訂閱由以下單位開立帳單 **發票（離線條款）**, 透過以下項目管理： **經銷商（轉售）**，使用 **非信用卡付款方式** (例如 PayPal 或 SEPA），位於 **免費試用**, 位於 **不支援的國家／地區**，或屬於不符合資格的版本（[教育](/docs/workspace#google-workspace-for-education), Nonprofit、Frontline 或 Essentials）。 **解析度**：Gemini Admin Console 隨用隨付需要付費、直接線上、刷卡付款的 Business 或 Enterprise 訂閱（或 **Google AI Expanded Access** 附加元件）在 [支援的區域](/docs/faq#business-and-workspace-regional-availability)。在以下位置結束您的免費試用 [admin.google.com](https://admin.google.com) 切換至付費訂閱，或部署 [Gemini Enterprise 方案](/docs/enterprise) (透過 Google Cloud 控制台、Google Cloud 業務部門或授權經銷商）或連接 [Google Cloud 專案或 API 金鑰](/docs/gemini-api).

**付款資訊或付款方式需要更新** **錯誤訊息**: `Your payment information needs to be updated.` (**立即修復**）或 `Your payment method needs updating` (**更新付款方式**). **原因**：您的 Workspace 付款方式需要驗證或授權核准，隨用隨付帳單才能啟用。 **解析度**：按一下 **立即修復** （或 **更新付款方式**）於 [Gemini Admin Console](https://gemini.admin.google.com) 更新您的信用卡或核准付款授權。在付款警示解決前，隨用隨付會保持關閉。

**組織的預付額度餘額已耗盡** **錯誤訊息**: `"Your organization's prepaid balance is insufficient. Contact your administrator to add prepaid credits."` **原因**：共用預付點數為 `$0` 或略為負值（因非同步用量扣抵），自動儲值已關閉或已達每月上限，或帳單帳戶處於暫停／已關閉狀態。 **解析度**：請您的 Workspace 超級管理員按一下 **購買額度** (清除任何負餘額）或提高以下項目的自動儲值上限： **用量 & 花費** 於 [Gemini Admin Console](https://gemini.admin.google.com), 並允許最多 **5 分鐘** 等待存取權恢復（或向您的 Cloud Billing 管理員要求自助式 Gemini Enterprise 額度）。如果切換開關已停用並顯示 `...Please make sure your payments info is updated in admin console.` 或 `...Please contact support.`，在以下位置更新付款詳細資料 [admin.google.com](https://admin.google.com) 或聯絡 **Google Workspace 支援**.

**每週共享配額已耗盡** (並顯示重設時間） **原因**：您的 Gemini Enterprise 版本 7 天共用配額池（或單一使用者每週限制）已用完，且隨用隨付超額已關閉。 **解析度**：等待顯示的配額重設時間，或請管理員啟用超出配額的隨用隨付用量。

### Gemini Enterprise 與 Google Cloud IAM

標題為「Gemini Enterprise 與 Google Cloud IAM」的區段

**未找到此專案與位置的 Gemini Enterprise 授權** **錯誤訊息**: `No Gemini Enterprise license was found for this project and location` 或 `No license available for this project and location`. **原因**：缺少席位、區域切換已停用，或帳單帳戶不符合資格。 **解析度**：在 Google Cloud 主控台中確認 (1) 您的專案已連結至採發票或已升級的自助式 Cloud Billing 帳戶 *(從 Google Cloud Free Trial 升級）*, (2) **AI 開發人員工具** 已切換 **開啟** 適用於您的位置（`global`, `us`，或 `eu`), 且 (3) 您的使用者同時具有已指派的席位（Standard/Plus）與 `roles/discoveryengine.agentspaceUser`.

**管理員可以在 Google Cloud 主控台中設定，但無法登入** **原因**：缺少最終使用者 IAM 角色。 **解析度**: `roles/discoveryengine.agentspaceAdmin` 不授予終端使用者存取權。授予管理員 `roles/discoveryengine.agentspaceUser` 亦然。

**服務代理 `SERVICE_AGENT_EMAIL` 找不到** **原因**：專案缺少 Business AI Code 服務身分。 **解析度**: In **Gemini 企業版 > 設定 > AI 開發人員工具**，將 **AI 開發人員工具** 切換 **關閉** 並返回 **開啟** *(您的設定會保留）*，或透過以下方式佈建身分 `gcloud beta services identity create --service=businessaicode.googleapis.com --project=PROJECT_ID` 並繫結 `roles/businessaicode.serviceAgent` ([服務代理疑難排解](https://docs.cloud.google.com/gemini/enterprise/docs/ai-developer-tools-settings#service-agent-not-found)).

### 政策、工具與網路

標題為「政策、工具與網路」的區段

**代理無法讀取工作區資料夾以外的檔案** **原因**：初始安全性政策預設值。 **解析度**:  **Google Cloud 主控台（Gemini Enterprise）**：在以下項目下 **Gemini 企業版 > 設定 > AI 開發人員工具**, **在檔案存取政策之外** 預設為 `Deny` 在首次設定時——將其切換為 `Always ask` 讓開發者核准外部檔案存取。 **Gemini Admin Console（Gemini Team 方案與 Workspace）**：在以下項目下 **開發人員工具 > Antigravity > 安全性**, **權限預設** 預設為 **自動** (工作區外檔案存取需要核准）；開發人員可核准提示詞，管理員可調整預設值（請參閱 [Gemini 管理員主控台](/docs/business/gemini-admin-console)).

**MCP 工具或 `/browser` 無法使用** **原因**：預設在 Google Cloud 主控台中停用，或由管理員關閉。 **解析度**:  **Google Cloud 主控台（Gemini Enterprise）**：啟用 **MCP 伺服器** 或 **瀏覽器存取** 下方 **Gemini 企業版 > 設定 > AI 開發人員工具** (預設停用；請參閱 [管理員控制與安全性](/docs/business/security)). **Gemini Admin Console（Gemini Team 方案與 Workspace）**：檢查 **開發人員工具 > Antigravity > 安全性** 確認 **MCP 伺服器** 和 **瀏覽器** 皆已開啟（預設啟用）。

**`x509` TLS 憑證不相符，位於 `us` 或 `eu` 區域** **原因**：Global Private Google Access / PSC 萬用字元憑證（`*.googleapis.com`) 與多層級不符 `*.<location>.rep.googleapis.com` hostnames. **解析度**: 路由 `businessaicode.<location>.rep.googleapis.com` 和 `aiplatform.<location>.rep.googleapis.com` 透過 **區域性** Private Service Connect 端點，同時保持 `businessaicode.googleapis.com` 和 `cloudcode-pa.googleapis.com` 在您的全域端點上。請參閱 [網路與端點](/docs/business/networking#private-service-connect-psc-for-regional-endpoints).

## 購買授權前的 API 佈建順序

標題為「購買授權前的 API 佈建順序」的區段

## 收集診斷記錄以供支援

標題為「收集診斷記錄以供支援」的區段

- **Google Workspace 管理員**：透過以下方式向 Google Workspace 支援提出 Tech 或 Billing 案件 [Gemini Admin Console](https://gemini.admin.google.com) 或 [Google Admin 主控台](https://admin.google.com) *(您不需要 Google Cloud Support 帳戶）*.
- **Gemini Enterprise 與 Google Cloud 管理員**：向 Google Cloud 支援提出案件。
- **開發人員與終端使用者**：請聯絡貴組織的 IT 管理員並提供以下診斷資訊（或透過以下方式提交應用程式內意見回饋 **設定 > 提供意見** 與 **附上 Antigravity 伺服器記錄** selected).

請附上任何錯誤訊息（以及追蹤 ID，如有顯示）與你最近工作階段的記錄檔：

- **Antigravity CLI**:  **Linux 與 macOS**: `~/.gemini/antigravity-cli/cli.log` *(較早的工作階段記錄位於 `~/.gemini/antigravity-cli/log/`)* **Windows**: `%USERPROFILE%\.gemini\antigravity-cli\cli.log` *(較早的工作階段記錄位於 `%USERPROFILE%\.gemini\antigravity-cli\log\`)*
- **Antigravity 應用程式**:  **macOS**: `~/Library/Logs/Antigravity/language_server.log` *（以及 `main.log`)* **Linux**: `~/.config/Antigravity/logs/language_server.log` *（以及 `main.log`)* **Windows**: `%APPDATA%\Antigravity\logs\language_server.log` *（以及 `main.log`)*

## 相關頁面

標題為「相關頁面」的章節

Gemini 管理員主控台

設定權限預設集、瀏覽器與 MCP 控制項，以及預付額度。
Gemini Enterprise 方案

審查帳單先決條件、IAM 角色與 AI 開發者工具設定。
Gemini API 疑難排解

解決 aiplatform.endpoints.predict IAM 錯誤與 Model Garden 可用性問題。
上一個
網路與端點

您的下載已開始您如何得知我們？請選一個。這有助於我們接觸更多像您一樣的人。感謝您讓我們知道！
