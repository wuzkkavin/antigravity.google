Gemini API
2-0
Antigravity 應用程式
業務
Gemini API Antigravity App Business
Antigravity 應用程式
# Gemini API

標題為「Gemini API」的區段

僅為您消耗的權杖付費——透過 **$0 席位費用** 且無需 Gemini Enterprise 授權——與以下相符 **[方案與定價頁面上的 API 金鑰分頁](/pricing?tab=api)**。選擇符合您帳單設定的路徑：

Gemini Platform API（Google Cloud）

在以下位置連接 Google Cloud 專案或 Cloud API 金鑰 [Google Cloud 服務條款](https://cloud.google.com/terms).

- **介面**：Antigravity App、CLI、 [IDE 擴充功能](/docs/ide/extensions)，與 [Python SDK](/docs/sdk/overview) (ADC 或 Cloud API 金鑰）。
- **帳單**：透過以下方式向您的 Cloud Billing 帳戶收費 `aiplatform.googleapis.com`.
- **適用於**：需要區域端點的團隊（`global`, `us`, `eu`), 遙測關閉，以及 Model Garden 合作夥伴模型（Claude）。

[連接 Google Cloud 專案 →](#option-1-connect-a-google-cloud-project)

Gemini API（Google AI Studio）

透過 Google AI Studio 使用個人 Gemini API 金鑰，依 Gemini API 費率按權杖計費。

- **介面**：Antigravity App（本機對話）、CLI，以及 [Python SDK](/docs/sdk/overview).
- **帳單**：Google AI Studio 中的隨用隨付權杖費率——無需 Google Cloud 專案。
- **適用於**：個人開發人員、快速原型設計、CI/CD 管線，以及無頭 CLI 或 SDK 指令碼。

[建立並使用 API 金鑰 →](#option-2-create-and-use-an-api-key)

---

## 選項 1：連接 Google Cloud 專案

標題為「選項 1：連接 Google Cloud 專案」的區段

使用 Google Cloud 專案時，Antigravity 直接將請求路由至 **Gemini Platform API** (`aiplatform.googleapis.com`) 在您的專案中。遙測已關閉，您的提示詞與程式碼不會用於訓練模型，合作夥伴模型（Anthropic Claude）在 Model Garden 中啟用後會自動出現。

### 設定您的 Google Cloud 專案

標題為「設定你的 Google Cloud 專案」的區段

專案擁有者或管理員在以下位置一次性完成這些步驟 [Google Cloud 控制台](https://console.cloud.google.com):

1. **選取或建立專案**：選擇現有專案或 [建立新的](https://console.cloud.google.com/projectselector2).
2. **驗證 Cloud Billing**：將專案連結至使用中的 [Cloud Billing 帳戶](https://console.cloud.google.com/billing) 並選擇性地設定 [預算支出警示](https://docs.cloud.google.com/billing/docs/how-to/budgets-spend-caps).
3. **啟用 API**：啟用 [Gemini Platform API（`aiplatform.googleapis.com`)](https://console.cloud.google.com/apis/library/aiplatform.googleapis.com) 在專案上。
4. **授予 IAM 存取權**：授予每位開發人員 **Agent Platform User** (`roles/aiplatform.user`) 專案上的角色（或任何包含以下項目的自訂角色： `aiplatform.endpoints.predict`).
5. **啟用合作夥伴模型（選用）**：如要使用 Anthropic Claude 模型， [在 Model Garden 中啟用](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/partner-models/use-partner-models) 適用於您的專案。

### 使用您的專案登入

標題為「使用你的專案登入」的區段

需要 Antigravity App `v2.31.0+`, Antigravity CLI `v1.4.11+`，或目前的 [IDE 擴充功能](/docs/ide/extensions).

[Antigravity 應用程式](#tab-panel-293)[Antigravity CLI](#tab-panel-294)[無頭（ADC） & SDK](#tab-panel-295)Antigravity 應用程式[「Antigravity App」章節](#sr-tab-1)  **登入 Antigravity App** 按一下 **使用 Google 繼續** 並在瀏覽器中驗證身分。  已經登入了嗎？開啟 **設定 > 帳號** 並按一下 **管理** 旁邊 **你的方案**.    **開啟 Google Cloud 專案計費** 開啟 **選取方案**，按一下 **使用 Google Cloud 專案 ID** 並選取 **Gemini Platform API**.   **選取您的專案與多區域**  **提供 Google Cloud 專案**：選擇或輸入您的 **專案 ID** (不是專案顯示名稱）。 **選擇區域**：挑選 **全域**, **美國**，或 **歐洲** (單一可用區 GCP 區域，例如 `us-central1` 在此未使用）。 按一下 **下一步**.  ![Antigravity App 的 Use a Google Cloud project ID 畫面，已選取 Gemini platform API，顯示 Provide Google Cloud Project 設為 acme-cloud-prod，以及 Global、United States 與 Europe 的 Choose Region 選項](/assets/image/docs/enterprise/select-billing-model-paygo.png)  Antigravity CLI[「Antigravity CLI」章節](#sr-tab-2)  **開始新的登入** 執行 `agy` (如果您已登入，請執行 `/logout` first).   **選擇隨用隨付**  選取 **使用 Google 繼續** 並在瀏覽器中完成登入。 選取 **其他計費選項** → **隨用隨付**. *(在較舊的 CLI 版本上，請選擇 **使用 Google Cloud 專案** → **使用 Google Cloud 繼續** → **隨用隨付**.)*    **輸入您的專案與區域** 輸入您的 **Google Cloud 專案 ID** 並選擇 `global`, `us`，或 `eu`.  無頭（ADC） & SDK[標題為「無頭 (ADC)」的區段 & SDK”](#sr-tab-3)對於自動化伺服器、容器或 Python SDK，請使用以下方式驗證： [Application Default Credentials](/docs/business/authentication#application-default-credentials-adc):`gcloud auth application-default login --project YOUR_PROJECT_ID
export AGY_ADC_AUTH=true
agy`在 **[Antigravity Python SDK](/docs/sdk/overview)**, 傳遞 `vertex=True` 搭配您的專案與位置：`from google.antigravity import Agent, LocalAgentConfig

config = LocalAgentConfig(
    vertex=True,
    project="your-google-cloud-project",
    location="global",  # or "us" / "eu" (or a regional endpoint)
)`

若要稍後切換到不同專案或區域，請開啟 **設定 > 帳戶 > 管理** 在 Antigravity App 中（或執行 `/logout` 並在 Antigravity CLI 中再次登入）。

---

## 選項 2：建立並使用 API 金鑰

標題為「選項 2：建立並使用 API 金鑰」的區段

當你希望以金鑰驗證、無需瀏覽器 OAuth 或本機 `gcloud` 憑證，為您的目標介面建立 API 金鑰：

[Agent Platform API 金鑰（Python SDK）](#tab-panel-296)[Gemini API 金鑰（CLI & Python SDK)](#tab-panel-297)Agent Platform API 金鑰（Python SDK）[標題為「Agent Platform API 金鑰 (Python SDK)」的區段](#sr-tab-4)直接從以下位置使用 Gemini Platform API 的 Google Cloud API 金鑰 **[Antigravity Python SDK](/docs/sdk/overview)**: **建立 Agent Platform API 金鑰**：遵循 [取得 Google Cloud API 金鑰](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/start/api-keys?usertype=expressmode) 在 Google Cloud 文件中：  **個人 `@gmail.com` 帳戶**：您可以建立 **Express Mode** 無需設定專案即可快速導入的 API 金鑰。 **Google Workspace 或現有的 Google Cloud 帳戶**：選取 **我是現有 Google Cloud 使用者，擁有計費帳戶** 在該頁面上建立綁定至您專案的標準 Google Cloud API 金鑰。   **將金鑰傳遞至 `LocalAgentConfig` 與 `vertex=True`**: `from google.antigravity import Agent, LocalAgentConfig

config = LocalAgentConfig(
    vertex=True,
    api_key="YOUR_AGENT_PLATFORM_API_KEY",
)

async with Agent(config) as agent:
    response = await agent.chat("Summarize the architecture of this repo.")
    print(await response.text())`  Gemini API 金鑰（CLI & Python SDK)[標題為「Gemini API 金鑰 (CLI」的區段 & Python SDK)”](#sr-tab-5)The **Antigravity CLI（`agy`)** 和 **Python SDK** 也可直接對以下執行 **Gemini API 金鑰** (或自訂的 Gemini 相容閘道）： **建立 Gemini API 金鑰**：在以下位置產生金鑰 [Google AI Studio](https://aistudio.google.com/app/api-keys). **設定 Antigravity CLI（`agy`)**:  在以下選擇加入直接 Gemini API 後端 `~/.gemini/antigravity-cli/settings.json` *(匯出 `GEMINI_API_KEY` 單獨使用而無 `modelProvider` 讓預設帳戶登入保持啟用）*: `{
  "modelProvider": "gemini"
}`  匯出 `GEMINI_API_KEY` (CLI 讀取 `GEMINI_API_KEY`，不是 `GOOGLE_API_KEY`) 並啟動 `agy`: `export GEMINI_API_KEY="YOUR_GEMINI_API_KEY"
agy`  *（選用）* 若要透過自訂 Gemini 相容端點或企業 LLM proxy 路由請求，也請匯出 `GOOGLE_GEMINI_BASE_URL="https://your-endpoint.example.com"`.   **或在 Python SDK 中使用**：匯出 `GEMINI_API_KEY` 並初始化 `LocalAgentConfig()` 使用預設設定。 如需完整的 CLI 疑難排解（例如還原為帳戶登入），請參閱 [驗證 — 使用 Gemini API 金鑰](/docs/install?tab=cli#using-a-gemini-api-key).

---

## 疑難排解

「疑難排解」章節

- **權限 `aiplatform.endpoints.predict` 拒絕**：請專案管理員授予您的帳戶 **Agent Platform User** (`roles/aiplatform.user`) 專案上的 IAM 角色，並確認 Cloud Billing 與 `aiplatform.googleapis.com` 皆已啟用。
- **所選模型在所選地區不受支援**：某些預覽版模型與圖片生成僅可在以下位置使用 `global`。登出後使用以下方式重新登入 `global`，或選擇其他模型。請參閱 [區域端點](/docs/business/networking#regional-endpoints).
- **Anthropic Claude 模型未出現**：Antigravity 只會顯示已為您的專案啟用的合作夥伴模型。請在以下位置啟用它們 [Model Garden](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/partner-models/use-partner-models).

## 相關頁面

標題為「相關頁面」的章節

Google Workspace 帳號

在 Gemini Admin Console 中啟用具共用預付額度的 Workspace pay-as-you-go——無需 Google Cloud 專案。
Gemini Team 方案

訂閱 Gemini Team Standard 或 Team Premium（最多 200 個席位），每位使用者用量與 Gemini 代理共享。
Gemini Enterprise 方案

新增團隊共用配額、集中式管理員控制與 Google Cloud 合規治理。
上一個
Gemini Enterprise 方案

下一步
Gemini 管理員主控台

您的下載已開始您如何得知我們？請選一個。這有助於我們接觸更多像您一樣的人。感謝您讓我們知道！
