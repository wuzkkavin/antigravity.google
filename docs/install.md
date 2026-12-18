驗證
2-0
Antigravity 應用程式
開始使用
驗證 Antigravity App 開始使用
Antigravity 應用程式
Antigravity CLI
IDE 擴充功能
適用於：
Antigravity 應用程式
Antigravity CLI
IDE 擴充功能
# 驗證

「驗證身分」章節

Antigravity 在以下範圍使用統一的驗證層 **Antigravity 應用程式**, **Antigravity CLI**，與 **適用於 IDE 的 Antigravity**，因此在一個本地介面上登入會在您的本地環境中共用憑證。該 **Antigravity SDK** 會依應用程式，使用 API 金鑰、Google Cloud 應用程式預設憑證 (ADC) 或本機模型進行驗證。

---

## 依介面登入

「依介面登入」章節

在下方選取您的介面，以驗證帳戶、切換憑證，或設定無頭與企業版環境。

### 個人 Google 帳戶

「個人 Google 帳戶」章節

1. 啟動 **Antigravity 應用程式**.
2. 按一下 **登入** 開啟瀏覽器驗證流程。
3. 使用您的個人 Google 帳戶（Free、Pro 或 Ultra 方案）完成以瀏覽器為基礎的 OAuth 流程。
4. 驗證完成後，瀏覽器會重新導向回 Antigravity App。首次啟動時（`v2.30.0+`)，選取最能描述您工作的項目 (或點選 **略過** 適用於預設 **軟體工程** 設定）並確認 **條款 & 資料使用** 以設定您的初始 [介面版面配置](/docs/settings#interface-layout) 以及入門提示詞，位於 **首頁** （請參閱 [開始使用](/docs/getting-started)).

### 商務、Google Workspace 與 Gemini Enterprise 帳戶

標題為「企業、Google Workspace 與 Gemini Enterprise 帳戶」的區段

Google Antigravity 對企業帳戶使用單一登入（SSO）流程，涵蓋 Google Workspace pay-as-you-go、Gemini Enterprise 與 Google Cloud 專案：

1. 開始 **Antigravity 應用程式** 並選擇您組織的登入方式：  **Google Workspace、Google Cloud 或 Cloud Identity 帳戶**：按一下 **使用 Google 繼續**. **BYOID / Workforce Identity Federation (WIF)**：略過 **使用 Google 繼續** (選擇它可能會將您導向錯誤的租用戶）。點按 **使用企業 SSO (Workforce Identity Federation)**，貼上貴組織的 **Workforce Identity Federation URL**，並按一下 **使用 SSO 登入**.
2. 在瀏覽器中完成驗證。
3. 如果你的帳戶有單一企業方案（例如 Workspace 隨用隨付），Antigravity 會自動選取它。否則，在 **選取方案**, 選擇您的工作階段如何計費並點按 **下一步**:  **你的方案**：選擇您的 Google Workspace 隨用隨付方案、Gemini Admin Console 方案，或 Google Cloud 主控台 Gemini Enterprise 授權。 **使用 Google Cloud 專案 ID**：選擇 **Gemini 企業版** 輸入 Google Cloud Project ID 與位置（`Global`, `United States`，或 `Europe`) 供自指派或專案範圍授權使用，或選擇 **Gemini Platform API** 在您自己的 Google Cloud 專案上依權杖付費（請參閱 [隨用隨付](/docs/gemini-api)).

### Application Default Credentials (ADC)

「應用程式預設憑證（ADC）」章節

對於自動化或無頭工作流程，你可以使用 Google Cloud 以 Antigravity 應用程式進行驗證 [Application Default Credentials](/docs/business/authentication#application-default-credentials-adc):

1. 為你的專案產生本機應用程式預設憑證： `gcloud auth application-default login --project {GCP_PROJECT}`
2. 使用任一選項在 Antigravity 應用程式中啟用 ADC：  從終端機啟動： `export AGY_ADC_AUTH=true` （或 `$env:AGY_ADC_AUTH = "true"` 在 Windows PowerShell 中）。 或啟用 `enableAdc` 使用者設定，位於 `~/.gemini/config/config.json`: `{
  "userSettings": {
    "enableAdc": true
  }
}`

Antigravity CLI（`agy`）使用安全的憑證與權杖設定檔與共用代理框架通訊。

### 本機靜默金鑰圈登入

「本機靜默金鑰圈登入」章節

啟動時 `agy` 於您的本機，CLI 會嘗試存取作業系統的原生安全鑰匙圈（例如 Apple 鑰匙圈、Linux Secret Service/dbus 或 Windows 認證管理員）。若找到有效的字符設定檔，CLI 會靜默驗證您的工作階段，無需開啟瀏覽器。

若找不到已儲存的工作階段：

1. 執行 `agy` (或執行 `/logout` 若需要切換帳戶，請先執行）。
2. 選擇你的登入方式：  **個人、Google Workspace、Google Cloud 或 Cloud Identity 帳戶**：選取 **使用 Google 繼續** 並選取您的個人方案， [Google Workspace pay-as-you-go 方案](/docs/workspace), [Gemini 企業版授權](/docs/business)，或 **其他計費選項** 連線 Google Cloud 專案 *(在較舊的 CLI 版本上，請選擇 **Google OAuth** 用於個人帳戶或 **使用 Google Cloud 專案** → **使用 Google Cloud 繼續** 用於企業帳戶）*. **BYOID / Workforce Identity Federation (WIF)**：略過 **使用 Google 繼續** （選取它可能會將您導向錯誤的租戶）。選取 **使用 Advanced SSO** (**使用進階 SSO 設定** 在較早的 CLI 版本上），在以下位置輸入管理員的提供者路徑或 URL： **SSO 端點：** 提示詞，然後按下 Enter.
3. 在自動開啟的網頁瀏覽器視窗中完成驗證。

### 從 shell 登入與檢查狀態

標題為「從 shell 登入與檢查狀態」的章節

你可以直接從 shell 登入或驗證驗證狀態，無需啟動互動式 TUI：

```
# Open a browser to sign in
agy login

# Print the sign-in URL and paste the authorization code (for headless or SSH environments)
agy login --no-browser

# Check whether you are signed in (exits 0 if signed in, 1 otherwise)
agy login --status
```

`--no-browser` 和 `--status` 不能組合使用。

### 遠端 SSH OAuth 流程

「遠端 SSH OAuth 流程」章節

透過 SSH 執行時，CLI 會偵測遠端連線環境。由於無法啟動本機網頁瀏覽器，CLI 會啟動手動 URL 迴圈：

1. 啟動 `agy` 於您的遠端終端機工作階段。
2. CLI 會偵測 SSH 環境，並列印唯一且安全的授權 URL。
3. 複製此 URL 並貼至本機的網頁瀏覽器。
4. 使用您核准的憑證登入並完成驗證。
5. 瀏覽器會顯示唯一的英數字授權碼。
6. 複製此程式碼，返回遠端 SSH 終端機並貼至提示詞。

### 使用 Gemini API 金鑰

「使用 Gemini API 金鑰」章節

使用您自己的 Gemini API 金鑰執行 Antigravity CLI，而非使用登入的 Google 帳戶。模型要求會直接傳送至 Gemini API，CLI 不會建立帳戶工作階段。這適合無頭與 CI 執行，因為沒有瀏覽器可用來完成登入。在以下位置建立金鑰 [Google AI Studio](https://aistudio.google.com/app/api-keys).

若要使用 Gemini API 金鑰，您必須設定供應商及包含 API 金鑰的環境變數。僅設定 `GEMINI_API_KEY` 環境變數單獨使用時無效。

#### 啟用 Gemini API 金鑰

「啟用 Gemini API 金鑰」章節

1. 設定 `modelProvider` 至 `gemini` 於 `~/.gemini/antigravity-cli/settings.json`: `{
  "modelProvider": "gemini"
}`
2. 將您的金鑰匯出為 `GEMINI_API_KEY`: `export GEMINI_API_KEY="your-api-key"` 這僅適用於目前的殼層。請將同一行加入您的殼層設定檔，例如 `~/.zshrc` 或 `~/.bashrc`，以使其跨工作階段持續存在。 在 Windows PowerShell 上，執行 `$env:GEMINI_API_KEY = "your-api-key"` 改用此方式。若要讓金鑰在新的終端機中持續有效，請執行 `setx GEMINI_API_KEY "your-api-key"`.
3. 啟動 CLI： `agy`

CLI 會略過登入畫面，直接開啟主介面。標頭會顯示 **Gemini API 金鑰** 而非您的帳號電子郵件：

![使用 Gemini API 金鑰驗證的 Antigravity CLI，標頭中顯示 "Gemini API key" 而非帳戶電子郵件](/assets/image/docs/cli/install-gemini-api-key.png)

> **備註：** 當您使用下列項目的驗證時 `GEMINI_API_KEY`, `/logout` 沒有效果，因為沒有已儲存的工作階段可清除。

#### 將 CLI 指向自訂端點

「將 CLI 指向自訂端點」章節

若要將模型請求傳送至不同的 Gemini 相容端點，請設定 `GOOGLE_GEMINI_BASE_URL` 環境變數：

```
export GOOGLE_GEMINI_BASE_URL="https://your-endpoint.example.com"
```

在 Windows PowerShell 上，執行 `$env:GOOGLE_GEMINI_BASE_URL = "https://your-endpoint.example.com"`.

#### 還原為預設驗證

「還原為預設驗證」章節

若您想恢復使用預設的帳戶型驗證：

1. 移除 `modelProvider` 來自 `~/.gemini/antigravity-cli/settings.json`.
2. 重新啟動 CLI 以登入您的帳戶。

> **備註：** 如果您取消設定…，CLI 將無法啟動 `GEMINI_API_KEY` 環境變數，但仍有 `modelProvider` 設為 `gemini`.

#### 疑難排解 API 金鑰驗證

「API 金鑰驗證疑難排解」章節

| 症狀 | 原因 | 解析度 |
| --- | --- | --- |
| CLI 在啟動時退出並回報 `GEMINI_API_KEY` 未設定 | `modelProvider` 是 `gemini` 但環境中缺少該金鑰 | 匯出 `GEMINI_API_KEY`，或移除 `modelProvider` 使用預設驗證 |
| CLI 會正常登入並忽略該設定 | `modelProvider` 保留無法識別的值 | `gemini` 是唯一接受的值。請檢查拼字並重新啟動 CLI |
| 透過以下方式設定的金鑰 `GOOGLE_API_KEY` 或 `.env` 檔案沒有作用 | CLI 只會從…讀取憑證 `GEMINI_API_KEY` 於環境中，且不會載入 `.env` 檔案 | 匯出 `GEMINI_API_KEY` 於您的 shell 或 shell 設定檔 |
| 要求在工作階段中途失敗，並顯示通用模型錯誤 | 金鑰無效、已撤銷，或無權存取所請求的模型 | 在 Google AI Studio 中驗證金鑰。CLI 在啟動時僅檢查金鑰非空，因此無效的金鑰只會在第一次對話時才浮現 |

### Application Default Credentials (ADC)

「應用程式預設憑證（ADC）」章節

對於無頭企業版環境與自動化終端機工作流程，Antigravity CLI 支援 Google Cloud [Application Default Credentials](/docs/business/authentication#application-default-credentials-adc) （ADC）：

1. 為你的專案產生本機 ADC 憑證： `gcloud auth application-default login --project {GCP_PROJECT}`
2. 透過設定 在 CLI 中啟用 ADC `AGY_ADC_AUTH=true` （以及選擇性地 `GOOGLE_CLOUD_QUOTA_PROJECT` 和 `GOOGLE_CLOUD_LOCATION`): `export AGY_ADC_AUTH=true` 在 Windows PowerShell 上，執行 `$env:AGY_ADC_AUTH = "true"`.
3. 若要在 CLI 上登出 ADC，請取消設定環境變數（`unset AGY_ADC_AUTH`，或 `Remove-Item Env:AGY_ADC_AUTH` 在 PowerShell 中）並重新啟動您的終端機工作階段。

### 管理您的工作階段（登出）

「管理工作階段（登出）」章節

終止工作階段會清除有效的認證與本機快取目錄。若要中斷帳戶連線並從作業系統鑰匙圈清除已儲存的驗證設定檔，請執行 `/logout` 在 CLI 提示詞框中，或 `agy logout` 從你的 shell 執行：

```
agy logout
```

### 安裝旗標

「安裝旗標」章節

執行 CLI 安裝指令碼時（請參閱 [快速入門](/docs/getting-started?tab=cli#setup)），您可以附加下列自訂旗標：

- `--skip-aliases`：略過 shell 設定檔別名清除（防止指令碼清除或更新舊版 `agy` 或 `antigravity` 殼層別名）。
- `--skip-path`：略過 shell 設定檔 `PATH` 附加（防止指令碼修改殼層設定檔的動態環境變數）。

在 Windows 上，先下載指令碼，以便你可以傳遞旗標給它。在 PowerShell 中：

```
irm https://antigravity.google/cli/install.ps1 -OutFile install.ps1; powershell -ExecutionPolicy Bypass -File .\install.ps1 --skip-path; del install.ps1
```

在命令提示字元中：

```
curl -fsSL https://antigravity.google/cli/install.cmd -o install.cmd && install.cmd --skip-path && del install.cmd
```

### IDE 擴充功能間的統一登入

「跨 IDE 擴充功能的統一登入」章節

Antigravity 在以下範圍使用統一的驗證系統 [IDE 擴充功能](/docs/ide/extensions) ([Visual Studio Code](/docs/ide/extensions/vscode), [IntelliJ 架構 IDE](/docs/ide/extensions/jetbrains), [Android Studio](/docs/ide/extensions/android-studio), [Visual Studio](/docs/ide/extensions/visual-studio), [Zed](/docs/ide/extensions/zed), [Xcode](/docs/ide/extensions/xcode)，與 [Eclipse](/docs/ide/extensions/eclipse)），Antigravity CLI 與 Antigravity App。

- **個人開發者**：從編輯器的 Antigravity 面板或 AI 代理設定，使用個人 Google 帳號登入，以在預設網頁瀏覽器中完成驗證。
- **商務與企業團隊**：使用以下方式登入 **使用 Google 繼續** 使用您的 [Google Workspace 或 Gemini Team 方案](/docs/workspace#sign-in-with-a-workspace-account) 或 **Gemini 企業版** 帳戶（包括 BYOID / Workforce Identity Federation）。

如需編輯器的逐步登入指示，請參閱 [IDE 擴充功能上的驗證與授權](/docs/ide/extensions#authentication-and-licensing) 和 [企業驗證](/docs/business/authentication).

### 程式化驗證

「程式化驗證」章節

The **Google Antigravity SDK** (`google-antigravity`）支援下列 Python 3.10+ 應用程式驗證方法。如需端點優先順序， `GeminiAPIEndpoint`，與 `VertexEndpoint` 選項，請參閱 [SDK 驗證](/docs/sdk/authentication) 和 [SDK 概覽](/docs/sdk/overview):

1. **Gemini Developer API 金鑰**：匯出 `GEMINI_API_KEY` 在您的環境中（或傳遞 `LocalAgentConfig(api_key="...")`）初始化前 `Agent`: `export GEMINI_API_KEY="your_api_key_here"` 在 Windows PowerShell 上，執行 `$env:GEMINI_API_KEY = "your_api_key_here"`.
2. **Gemini Platform API（Express Mode）**：傳入 `vertex=True` 搭配 `api_key` 於 `LocalAgentConfig` （或設定 `VertexEndpoint(api_key="...")` 內部 `ModelTarget`）無需設定 Google Cloud 專案、位置或應用程式預設憑證即可驗證： `from google.antigravity import Agent, LocalAgentConfig

config = LocalAgentConfig(
    vertex=True,
    api_key="your_api_key_here",
)`
3. **Gemini Platform API（具 ADC 的 Standard Mode）**：傳入 `vertex=True` 搭配您的 Google Cloud `project` 和 `location` 於 `LocalAgentConfig` （或設定 `VertexEndpoint(project="...", location="...")`）將要求路由至使用應用程式預設憑證的區域端點： `from google.antigravity import Agent, LocalAgentConfig

config = LocalAgentConfig(
    vertex=True,
    project="your-gcp-project",
    location="us-central1",
)` 您也可以透過環境變數設定標準模式（明確 `LocalAgentConfig` 引數優先： `# Either GOOGLE_GENAI_USE_VERTEXAI or GOOGLE_GENAI_USE_ENTERPRISE enables Gemini Enterprise.
export GOOGLE_GENAI_USE_VERTEXAI=True
export GOOGLE_CLOUD_PROJECT="your-gcp-project"
export GOOGLE_CLOUD_LOCATION="us-central1"
gcloud auth application-default login` 在 Windows PowerShell 上，使用以下設定每個變數 `$env:NAME = "value"` 而非 `export NAME="value"`.
4. **本機模型（離線，無需 API 金鑰）**：使用以下項目直接在裝置端執行代理 `LiteRTAgentConfig` 或連線至本機 OpenAI 相容伺服器 (`Ollama`, `LM Studio`, `vLLM`）使用 `LocalOpenAIAgentConfig`。請參閱 [本機模型](/docs/sdk/local-models).

---

## 後續步驟

「後續步驟」章節

開始使用快速入門安裝 Antigravity 並完成您的第一個端對端代理工作流程。

模型選擇模型設定 Gemini 4 Neon、Gemini 4 Carbon、Gemini 4 Hydrogen、Claude 與推理強度。

雲端 & APIs與 Google 攜手建置連接 Vertex AI、Cloud Run、Firebase 與 Google Cloud MCP 工具。

上一個
快速入門

下一步
選擇模型

您的下載已開始您如何得知我們？請選一個。這有助於我們接觸更多像您一樣的人。感謝您讓我們知道！
