企業驗證
2-0
Antigravity 應用程式
業務
企業驗證 Antigravity App Business
Antigravity 應用程式
# 企業驗證

標題為「企業驗證」的區段

Antigravity 在其商務支援的 用戶端中使用統一的驗證層：

- **支援**: **[Antigravity 應用程式](/docs/getting-started)**, **[Antigravity CLI（`agy`)](/docs/install?tab=cli)**，與 **[Antigravity IDE 擴充功能](/docs/ide/extensions)** (VS Code、Visual Studio、Eclipse、JetBrains IDE、Android Studio、Zed 與 Xcode）。
- **不支援**：Antigravity Web（不支援 **Gemini 企業版** 帳戶）與獨立的 Antigravity IDE（僅限個人 Google 帳戶）。

## 選擇驗證方法

標題為「選擇驗證方式」的區段

選擇下方符合你組織身分設定的分頁：

[Google Cloud 單一登入](#tab-panel-238)[BYOID 與 WIF](#tab-panel-239)[ADC (Headless)](#tab-panel-240)[API 金鑰](#tab-panel-241)Google Cloud 單一登入[「Google Cloud SSO」章節](#sr-tab-1)使用 Google Cloud SSO 登入[標題為「使用 Google Cloud SSO 登入」的區段](#sign-in-with-google-cloud-sso)使用統一的 Google 登入，適用於 [Google Workspace pay-as-you-go](/docs/workspace), [Gemini Enterprise 授權](/docs/enterprise)，與 [Google Cloud 專案 Pay As You Go](/docs/gemini-api):  **在你的用戶端開始登入**  **Antigravity 應用程式**：按一下 **使用 Google 繼續**. **Antigravity CLI（`agy`)**：執行 `agy` 並選取 **使用 Google 繼續** （執行 `/logout` 若要切換帳戶，請先執行）。在較早的 CLI 版本上，選取 **使用 Google Cloud 專案** → **使用 Google Cloud 繼續**. **IDE 擴充功能**：按一下 **登入** (並選擇 **使用 Gemini Enterprise 登入** 若出現提示）。  ![Antigravity App 的 Welcome to Antigravity 畫面，顯示 Continue with Google 按鈕與 Use enterprise SSO (Workforce Identity Federation) 選項](/assets/image/docs/enterprise/business-account-sign-in.png)   **在瀏覽器中驗證** 使用你的工作或 Google Workspace 帳戶完成登入。   **選擇你的方案或 Google Cloud 專案** 如果你的帳戶只有一個企業方案（例如 [Workspace 隨用隨付](/docs/workspace)), Antigravity 會自動選擇它。 當有多個選項可用時， **選取方案** 開啟，讓您選擇工作階段的計費方式，並按一下 **下一步**:  **你的方案**：從貴組織挑選已指派的方案：  **Google Workspace 或 Gemini Admin Console**：列示為 **`<Tier name> for <Organization>`** （例如， **適用於 acme.com 的 Google Workspace Business Standard**, **適用於 acme.com 的 Gemini Enterprise Standard**，或 **適用於 acme.com 的 Google AI Expanded Access**). **Google Cloud 控制台**：列示為 **Gemini 企業版 <版本> - <project-id>** 與 **位置：Global**, **美國**，或 **歐洲**.   **使用 Google Cloud 專案 ID** (**其他計費選項** 在 CLI 中）：直接連結 Google Cloud 專案：  **Gemini 企業版**：輸入您的 **Google Cloud 專案 ID** 與位置（**全域**, **美國**，或 **歐洲**—`global`, `us`，或 `eu` 在 CLI 中）以在該專案上探索或自我指派授權。 **Gemini Platform API** (**隨用隨付** 在 CLI 中）：輸入您的 **Google Cloud 專案 ID** 並選擇多區域（**全域**, **美國**，或 **歐洲**) 以在沒有 Gemini Enterprise 授權的情況下按權杖付費。    ![Antigravity App 的 Select plan 畫面，顯示 Your plans 下已選取 acme.com 的 Google Workspace Business Standard（Managed by acme.com），旁邊有 Gemini Enterprise Plus - acme-cloud-prod（Location: Global）與 Other plan options](/assets/image/docs/enterprise/select-billing-model-subscription.png)  BYOID 與 WIF[「BYOID 與 WIF」章節](#sr-tab-2)使用 Bring Your Own Identity (Workforce Identity Federation) 登入[標題為「使用 Bring Your Own Identity 登入 (Workforce Identity Federation)」的區段](#sign-in-with-bring-your-own-identity-workforce-identity-federation)當貴組織透過 Okta、Microsoft Entra ID 或 Ping Identity 等外部身分提供者進行驗證時，使用 Workforce Identity Federation (WIF)：  **開啟企業 SSO 選項**  **Antigravity 應用程式**：按一下 **使用企業 SSO (Workforce Identity Federation)** 在歡迎畫面上。 **Antigravity CLI（`agy`)**：選取 **使用 Advanced SSO**.    **輸入您的 Workforce Identity Federation URL** 將管理員提供的登入 URL 或提供者路徑貼到 **Workforce Identity Federation URL** (**SSO 端點** 在 CLI 中）：  完整 URL： `https://auth.cloud.google/signin/locations/global/workforcePools/POOL_ID/providers/PROVIDER_ID` 提供者路徑： `locations/global/workforcePools/POOL_ID/providers/PROVIDER_ID`  按一下 **使用 SSO 登入** （或按下 Enter 於 CLI）。 ![Antigravity App 的 Welcome to Antigravity 畫面，Use enterprise SSO (Workforce Identity Federation) 已展開，顯示 Sign in with SSO 按鈕上方已輸入 Workforce Identity Federation URL](/assets/image/docs/enterprise/business-account-wif-sso.png)   **使用你的身分提供者驗證** 在瀏覽器中完成聯邦登入。   **確認你的方案** 開啟 **選取方案**, 在以下項目下選擇您已指派的授權： **你的方案**—或選取 **使用 Google Cloud 專案 ID** 連線 **Gemini 企業版** 或 **Gemini Platform API** 專案（**全域**, **美國**，或 **歐洲**)—並點按 **下一步**.  ADC (Headless)[「ADC（Headless）」章節](#sr-tab-3)使用 Application Default Credentials (ADC) 驗證[標題為「使用 Application Default Credentials (ADC) 驗證」的區段](#authenticate-with-application-default-credentials-adc)對於遠端伺服器、容器與無頭工作流程，請使用 Google\nCloud 進行驗證 [Application Default Credentials](https://docs.cloud.google.com/docs/authentication/application-default-credentials):  **為您的專案產生本機憑證** `gcloud auth application-default login --project YOUR_PROJECT_ID`   **驗證你的憑證檔案** 在 Linux 與 macOS 上，確認 `~/.config/gcloud/application_default_credentials.json` exists.   **在您的用戶端啟用 ADC**  **Antigravity CLI（`agy`)**：匯出 `AGY_ADC_AUTH=true` 執行前 `agy` （執行 `unset AGY_ADC_AUTH` 結束 ADC 模式）： `export AGY_ADC_AUTH=true
export GOOGLE_CLOUD_LOCATION="global" # or "us" / "eu"
agy`  **Antigravity 應用程式**：使用以下方式啟動 `AGY_ADC_AUTH=true` 或設定 `"enableAdc": true` 於 `~/.gemini/config/config.json`: `{
  "userSettings": {
    "enableAdc": true
  }
}`    **ADC 如何解析專案與位置：** **專案 ID**：依序從 (1) 讀取 `quota_project_id` 在 ADC JSON 檔案中，(2) `GOOGLE_CLOUD_QUOTA_PROJECT` (CLI），或 (3) GCE/Cloud Run 中繼資料伺服器（供服務帳戶使用）。 **位置**：從以下位置讀取 `GOOGLE_CLOUD_LOCATION` （CLI）或 `"location"` 於 `application_default_credentials.json` (Antigravity App，例如 `"location": "us"`), 預設為 `global`. API 金鑰[標題為「API 金鑰」的區段](#sr-tab-4)使用 API 金鑰驗證（Python SDK 與 CLI）[標題為「使用 API 金鑰驗證 (Python SDK 與 CLI)」的區段](#authenticate-with-an-api-key-python-sdk-and-cli)適用於沒有瀏覽器登入的 CI/CD 管線、指令碼與 SDK 應用程式： **Agent Platform API 金鑰（[Python SDK](/docs/sdk/overview))**：使用以下方式建立金鑰 [取得 Google Cloud API 金鑰](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/start/api-keys?usertype=expressmode) (Workspace 帳戶：請選擇 **我是現有 Google Cloud 使用者，擁有計費帳戶**) 並傳遞 `vertex=True` 與 `api_key`: `from google.antigravity import Agent, LocalAgentConfig

config = LocalAgentConfig(
    vertex=True,
    api_key="YOUR_AGENT_PLATFORM_API_KEY",
)`  **Gemini API 金鑰（Antigravity CLI & Python SDK)**：設定 `"modelProvider": "gemini"` 於 `~/.gemini/antigravity-cli/settings.json` 並匯出 `GEMINI_API_KEY` (加上選用的 `GOOGLE_GEMINI_BASE_URL` 用於自訂端點）： `export GEMINI_API_KEY="YOUR_GEMINI_API_KEY"
agy`  請參閱 [隨用隨付與 API 金鑰](/docs/gemini-api#option-2-create-and-use-an-api-key) 和 [驗證](/docs/install?tab=cli#using-a-gemini-api-key) 以取得完整詳細資料。

## 後續步驟

「後續步驟」章節

管理員控制與安全性

設定檔案存取、沙箱、MCP、瀏覽器使用與多代理指令的集中式 Gemini Enterprise 政策。
疑難排解

解決缺少授權、服務代理錯誤與區域 PSC TLS 問題。
上一個
Gemini 管理員主控台

下一步
Google Cloud 控制台

您的下載已開始您如何得知我們？請選一個。這有助於我們接觸更多像您一樣的人。感謝您讓我們知道！
