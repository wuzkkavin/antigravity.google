Google Cloud 控制台
2-0
Antigravity 應用程式
業務
Google Cloud 主控台 Antigravity App Business
Antigravity 應用程式
# Google Cloud 控制台

標題為「Google Cloud 主控台」的區段

在 Google Cloud 管理的 Gemini Enterprise 中，管理員在以下之下集中治理代理權限、外部網路／MCP 存取、多代理功能與合規記錄 **Gemini 企業版 > 設定 > AI 開發人員工具** ([Google Cloud 設定參考](https://docs.cloud.google.com/gemini/enterprise/docs/ai-developer-tools-settings)).

## 集中式 Gemini Enterprise 政策

標題為「集中式 Gemini Enterprise 政策」的區段

中的每個管理員控制項 **設定 > AI 開發人員工具**, 其初始預設值，以及對應的功能指南：

| 政策領域 | Google Cloud 主控台設定 | 預設 | 行為與連結功能指南 |
| --- | --- | --- | --- |
| **Workspace 檔案界限** | **在檔案存取政策之外** | `Deny` | 控制對使用中工作區以外檔案的存取（`Deny`, `Always ask`，或 `Allow`). *切換至 `Always ask` 用於外部路徑的核准提示詞。* 請參閱 [權限](/docs/permissions). |
| **終端機 & 沙箱化** | **終端機自動執行模式** & **沙箱模式** | `Require review` / `Disabled` | 要求核准（`Require review`), 在 OS 容器中隔離指令（`Proceed in sandbox`), 或強制執行 **沙箱模式**。請參閱 [終端機沙箱](/docs/sandbox). |
| **瀏覽器代理** | **瀏覽器存取**, **允許的 URL**，與 **瀏覽器 JavaScript 自動執行模式** | `Disabled` | 啟用 [`/browser`](/docs/browser)，將導覽限制在明確的 URL 允許清單內，並管理 JavaScript 執行（`Disabled`, `Request review`, `Allowed`). |
| **MCP 伺服器** | **MCP 伺服器** 和 **允許的伺服器設定** | `Disabled` | 啟用 [Model Context Protocol (MCP)](/docs/mcp) 並選擇性地強制執行 JSON 允許清單，內容為 `local_servers` 和 `remote_servers`. *(ACP 型 IDE 擴充功能所需，例如 JetBrains IDE 與 Android Studio）。* |
| **外掛程式** | **啟用代理外掛程式** 和 **啟用外掛程式市集** | `Enabled` | 管理 [代理外掛程式](/docs/plugins) 和 [外掛程式市集](/docs/marketplace) （App `v2.36.0+`，CLI `v1.5.16+`，加上 MDM `admin_settings.json`）。請參閱 [設定外掛程式設定](https://docs.cloud.google.com/gemini/enterprise/docs/ai-developer-tools-settings#configure-plugin-settings). |
| **多代理指令** | **`/boost` 指令** 和 **`/teamwork` 指令** | `Enabled` | 管理 [`/boost`](/docs/boost) （App `v2.18.0+`，CLI `v1.2.10+`）與 [`/teamwork`](/docs/teamwork) + [`/swarm`](/docs/swarm) (`/swarm` 需要 App `v2.32.0+`，CLI `v1.5.7+`) 以管理權杖用量。 |
| **稽核與使用記錄** | **提示詞與回應記錄** 和 **中繼資料記錄** | `Disabled` | 在您的 Google Cloud 專案中記錄開發者提示詞／回應與第三方模型權杖中繼資料。Google 絕不使用這些記錄進行模型訓練或人工審查。 |

## Cloud Audit Logs 與 VPC Service Controls

標題為「Cloud Audit Logs 與 VPC Service Controls」的區段

要求與回應稽核記錄

將提示詞、回應與權杖消耗記錄直接儲存在貴組織的 Google Cloud 專案中，以供安全與合規審查。 [設定記錄](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/capabilities/request-response-logging)

VPC Service Controls (VPC-SC)

透過新增 Business AI Code API（，防止資料外洩`businessaicode.googleapis.com`), Discovery Engine API (`discoveryengine.googleapis.com`), 以及 Gemini Platform API (`aiplatform.googleapis.com`）至您的 VPC-SC 邊界。 [設定 VPC-SC](https://docs.cloud.google.com/gemini/enterprise/docs/use-vpc-service-controls)

## 開發人員端的權限與人機協作控制

標題為「開發者端權限與人機協作控制」的區段

在管理員設定的界限內，開發人員可疊加本機 `Deny > Ask > Allow` 規則，跨第一方 Gemini 與（在啟用時）Anthropic Claude 模型。

### 管理員上限如何對應到用戶端設定

標題為「管理員上限如何對應至用戶端設定」的區段

| 管理介面 | 開發人員權限如何運作 |
| --- | --- |
| **Google Cloud 控制台** (`Settings > AI developer tools`) | 開發人員會看到個別檔案存取、終端機自動執行與沙箱控制，皆受管理員限制約束（而非綑綁式的 **權限預設** 或 **自動** 模式）。 |
| **[Gemini Admin Console](/docs/business/gemini-admin-console)** *(Gemini Team 方案、Workspace、Google 代管的 Enterprise）* | 管理員的 **權限預設** (**要求審查**, **自動** [default]，或 **Turbo**) 在 Antigravity App 中作為上限（`v2.37.0+`); 開發人員可選擇該預設值或更嚴格的預設值，萬用字元允許規則會在以下項目下方被移除： **Turbo**。在 Antigravity CLI 中（`agy`), `auto` 模式尚不適用於組織管理的帳戶，因此 **要求審查** 和 **自動** 強制執行沙箱化執行，並在沙箱與工作區外顯示提示詞。 |
| **未受管理 [Google Cloud pay-as-you-go](/docs/gemini-api)** | 開發人員可選取任何預設，包括 **自動**, 在 App 中（`v2.30.0+`) 與 CLI（`v1.5.6+`) 當 [終端機沙箱](/docs/sandbox) 可供使用。 |

### 本機用戶端設定

標題為「本機用戶端設定」的區段

- **Antigravity 應用程式與 IDE 擴充功能**：設定細緻的 `read_file`, `write_file`, `command`, `unsandboxed`, `read_url`, `execute_url`，與 `mcp` 規則，位於 **設定 > 一般 > 全域權限** (或您的擴充功能的權限設定）。
- **Antigravity CLI（`agy`)**：使用以下方式執行 `--sandbox` (`seatbelt` 於 macOS， `bubblewrap` 於 Linux， `AppContainer` 在 Windows 上），先用以下方式檢查方案： [`/plan`](/docs/plan) (`--mode plan`), 並透過以下方式管理規則： `/permissions` 或 `~/.gemini/antigravity-cli/settings.json`.

代理權限

App 與 CLI 中 allow、ask 與 deny 存取清單的完整語法與優先順序規則。
終端機沙箱

作業系統層級沙箱如何隔離 shell 指令、檔案系統路徑與對外網路流量。
工作區信任

受限模式如何在 Antigravity App 中封鎖不受信任的儲存庫自訂項目，同時保持組織管理的自訂項目啟用。
上一個
驗證

下一步
模型與混合執行

您的下載已開始您如何得知我們？請選一個。這有助於我們接觸更多像您一樣的人。感謝您讓我們知道！
