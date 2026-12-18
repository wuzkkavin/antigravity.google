Google Workspace 帳號
2-0
Antigravity 應用程式
業務
Google Workspace 帳戶 Antigravity App Business
Antigravity 應用程式
# Google Workspace 帳號

標題為「Google Workspace 帳戶」的區段

使用你的 Google Workspace 使用 Antigravity `@yourcompany.com` 帳戶——無需 Google Cloud 專案。Workspace 管理員可在以下啟用 Antigravity **[Gemini Admin Console](https://gemini.admin.google.com)** 使用 **Gemini Team 方案**, **隨用隨付** 預付點數，或兩者疊加使用 *(標準 Google Workspace 訂閱不會自動綁定 Antigravity 用量）*:

- **[Gemini Team 方案](#gemini-team-plans)**：可預測的每位使用者配額（**Team Standard** 或 **Team Premium**，最多 200 個席位），無論是否使用 Google Workspace。
- **[依用量付費（預付點數）](#onboarding-workflow)**：為符合資格的 Google Workspace 組織提供無席位費或席位上限的共用預付點數。

## Gemini Team 方案

標題為「Gemini Team 方案」的區段

偏好可預測的每席位用量，而非（或疊加）Workspace 依用量付費？直接訂閱並在 Gemini 管理主控台管理席位——無需 Google Cloud 設定：

- **[開始 Team Standard 試用](https://workspace.google.com/solutions/routing?uj=agy&uj=entrypoint-xpaxs-agymarketinggtstandard)** 或 **[購買 Team Premium](https://workspace.google.com/solutions/routing?uj=agy&uj=entrypoint-xpaxs-agymarketinggtpremium)** (5 倍用量；請參閱 [方案與定價](/pricing?tab=business)).
- **共享每位使用者配額**：每個席位都包含 Antigravity 與 Gemini 代理共用的每位使用者配額。
- **條款與隱私**：受以下項目規範 [Antigravity 服務條款](/terms) 和 [Google 隱私權政策](/privacy)；預設情況下，Antigravity 在 Gemini Team 方案中處理的資料不會用於訓練 AI 模型。

請參閱 **[Gemini Team 方案](/docs/teams)** 以了解完整設定步驟、所含模型與合規範圍。

## 依用量付費資格

標題為「依用量付費資格」的區段

當 **Gemini Team 方案** 開放給任何企業，Workspace 隨用隨付預付額度有特定的訂閱要求：

| 狀態 | Google Workspace 訂閱 & 功能 |
| --- | --- |
| **符合資格** | 付費、以卡片付款的 Google Workspace **業務** (Starter、Standard、Plus）與 **企業版** (Starter、Standard、Plus）直接在線上購買的訂閱，位於 [支援的區域](/docs/faq#business-and-workspace-regional-availability)，使用 **無席位上限**. |
| **不符合資格** | 發票計費（離線條款）、經銷商管理、非卡片付款方式（例如 PayPal 或 SEPA）、免費試用，以及 [教育](#google-workspace-for-education), Nonprofit、Frontline 或 Essentials 版本。 |
| **法規遵循邊界** | 不支援 BYOID / Workforce Identity Federation、區域資料駐留（DRZ）、VPC Service Controls、自助式 Cloud Audit Logs（或 Cloud Logging 值區上的 CMEK），或 [Google Cloud 合規方案](https://cloud.google.com/security/compliance) 例如 HIPAA。 |

- **條款與隱私**：受以下項目規範 [Antigravity 服務條款](/terms) 和 [Google 隱私權政策](/privacy)；預設情況下，Antigravity 使用預付點數處理的資料不會用於訓練 AI 模型。

如果你的組織不符合這些要求，請部署 [Gemini Enterprise 方案](/docs/enterprise) 在 Google Cloud 上，或連線 [透過 Gemini API 的 Google Cloud 專案](/docs/gemini-api) 改為。

## 帳戶與支援的用戶端

標題為「帳戶與支援的用戶端」的區段

- **已驗證的工作帳戶**：使用已驗證網域或已驗證電子郵件的以下項目登入 `@yourcompany.com` account. `@gmail.com` 帳戶（包括個人帳戶與 Google Workspace Individual）使用 [個人方案](/docs/plans).
- **支援的用戶端**: **Antigravity 應用程式**, **Antigravity CLI（`agy`)**，與 **[IDE 擴充功能](/docs/ide/extensions)** (VS Code、Visual Studio、Eclipse、JetBrains IDE、Android Studio、Zed 與 Xcode）。 **[遠端控制](/docs/remote-control)** 和 **[遠端代理](/docs/remote-agents)** (`antigravity.google.com/remote`) 在管理員啟用後也可使用。
- **不支援**：獨立的 Antigravity IDE 僅供個人 Google 帳戶使用，且 **Antigravity Web** 不支援 **Gemini 企業版** 帳戶。

## 導入工作流程

標題為「導入工作流程」的區段

選取您的角色以登入或為您的組織設定 Antigravity：

[開發人員專區](#tab-panel-454)[管理員專區](#tab-panel-455)開發人員專區[標題為「適用於開發者」的區段](#sr-tab-1)使用工作帳戶登入[標題為「使用工作帳戶登入」的區段](#sign-in-with-a-work-account)  **安裝支援的用戶端** [下載 Antigravity App、安裝 Antigravity CLI，或新增 IDE 擴充功能](/download).   **使用你的 `@yourcompany.com` 帳戶**  **Antigravity 應用程式**：按一下 **使用 Google 繼續** 並使用您的以下登入 `@yourcompany.com` account. **Antigravity CLI（`agy`)**：執行 `agy`，選取 **使用 Google 繼續**, 並使用您的以下項目登入： `@yourcompany.com` 帳戶。執行 `/logout` 若需要切換帳戶，請先執行。 **IDE 擴充功能**：按一下 **登入** 並使用您的以下完成瀏覽器登入 `@yourcompany.com` account.  ![Antigravity App 的 Welcome to Antigravity 畫面，顯示 Continue with Google 按鈕與 Use enterprise SSO (Workforce Identity Federation) 選項](/assets/image/docs/enterprise/business-account-sign-in.png)   **確認或要求你的方案**   **僅提供單一方案**：Antigravity 會自動選擇您的 Workspace 方案。   **有多種方案可用**: On **選取方案**, 在以下項目下選擇您組織的方案： **你的方案**—列為 **`<Tier name> for <Organization>`** （例如， **適用於 acme.com 的 Google Workspace Business Standard** 或 **適用於 acme.com 的 Google AI Expanded Access**)—並點按 **下一步**. ![Antigravity App 的 Select plan 畫面，顯示 Your plans 下已選取 acme.com 的 Google Workspace Business Standard（Managed by acme.com），旁邊有 Gemini Enterprise Plus - acme-cloud-prod（Location: Global）與 Other plan options](/assets/image/docs/enterprise/select-billing-model-subscription.png)   **找不到方案**：貴組織尚未啟用隨用隨付：  按一下 **透過我的組織取得存取權** （或 **要求存取權**) 以傳送電子郵件給您的 Workspace 超級管理員。 或按一下 **使用 Google Cloud 專案 ID** 連線 [Google Cloud 專案](/docs/gemini-api) 或 [Gemini 企業版授權](/docs/enterprise). 你的管理員啟用隨用隨付並新增預付額度後，重新開啟 Antigravity 或前往 **設定 > 帳戶 > 管理**.  ![Antigravity App 中尚未設定任何方案時的 Select plan 畫面，顯示 No plan found for this account、Get access through my organization 按鈕，以及 Use a Google Cloud project ID](/assets/image/docs/enterprise/workspace-no-plan-found.png)     **接受資料使用通知** 在你首次企業登入時，檢視 **服務條款 & 資料使用** 並按一下 **繼續**。提示詞與回應不會用於訓練模型。  稍後管理你的方案[標題為「稍後管理您的方案」的區段](#manage-your-plan-later) **切換方案或專案**: 開啟 **設定 > 帳號** 在 Antigravity App 中並按一下 **管理** 旁邊 **你的方案**. **點數耗盡時**：請您的 Workspace 管理員新增預付點數或開啟自動加值。 **可用模型**：請參閱 [支援的模型](#supported-models) 下方提供所含 Gemini 4 模型與管理員管理的第三方模型說明。 開始建置[標題為「開始建構」的區段](#start-building)登入後，探索 Antigravity 核心工作流程——或在以下嘗試引導式導覽 [搭配 Antigravity 學習](/docs/learn):[開始你的第一個專案](/docs/getting-started#start-a-project)在 App 中開啟資料夾或隔離的 Git worktree、在你的儲存庫中執行 CLI，或從你的 IDE 聊天。[使用 @ 提及新增上下文](/docs/at-mentions)將檔案、目錄、符號與已連接工具直接附加到你的提示詞。[執行斜線指令](/docs/slash-commands)使用 /plan 在編輯前草擬計畫、使用 /browser 測試網路應用程式，或協調多代理 /swarm 執行。[探索功能、技能與 MCP](/docs/features)瀏覽所有 App 與 CLI 功能、連接 MCP 伺服器，並以技能與規則自訂代理行為。管理員專區[標題為「適用於管理員」的區段](#sr-tab-2)設定隨用隨付[標題為「設定依用量付費」的區段](#set-up-pay-as-you-go)依用量付費預設為關閉。開始前，請在以下位置確認 [Google Admin 主控台](https://admin.google.com) 該 **Google Cloud Platform** (以及 Additional Google services，如適用）已為您的使用者開啟。以 Workspace 超級管理員身分完成以下步驟：  **開啟使用量 & 花費** 登入 **[Gemini Admin Console](https://gemini.admin.google.com)** 並選取 **用量 & 花費** 在左側導覽中（或按一下 **管理** 旁邊 **管理隨用隨付使用量** 於 **首頁** 或 **開發人員工具 > Antigravity**, 如有顯示）。  你也可以從以下位置開始 **開始使用** 於 [方案與定價](/pricing?tab=business) 或使用者存取要求電子郵件中的連結。 看到可用性通知，例如 `"Antigravity is not currently available in your subscription."`？請參閱 [依用量付費無法使用](/docs/business/troubleshooting#pay-as-you-go-isnt-available) 用於替代路徑。    **開啟隨用隨付** 開啟 **依用量付費用量** （或 **隨用隨付** 在入門頁面上）。帳單設定最多可能需要一分鐘。   **購買預付額度** 按一下 **購買額度** 並使用您的 Workspace 付款資料完成購買。 ![Gemini Admin Console 中 Acme Corp 的 Usage & spend 頁面，顯示 Pay-as-you-go 用量已開啟、預付點數餘額 $100.00、自動加值已啟用，以及 Buy credits 動作](/assets/image/docs/enterprise/workspace-gac-paygo.png)  **條款**：用量受以下項目規範 [Antigravity 服務條款](/terms) (公司資料預設不用於訓練 AI 模型）；預付額度購買受以下條款規範： [補充付費點數條款](https://cloud.google.com/terms/supplemental-paid-credit). **帳單實體**：費用來自 [Google Cloud 合約實體](https://cloud.google.com/terms/google-entity) 適用於您的帳單國家/地區，在某些國家/地區，這與您的 Google Workspace 帳單實體不同。 **現有的 Cloud Billing 帳戶**：您無法在此連結現有的 Cloud Billing 帳戶——若要改為向 Google Cloud 專案收費，請參閱 [Gemini API](/docs/gemini-api).    **設定自動加值（選用）** 開啟 **自動重新載入** 並設定 **每月上限** 讓點數在您的預算內自動補充。   **審查 Antigravity 政策（選用）** 開啟 **開發人員工具 > Antigravity** ([`gemini.admin.google.com/antigravity`](https://gemini.admin.google.com/antigravity)) 以設定權限預設值、瀏覽器存取、MCP 伺服器與模型可用性。   **通知你的使用者** 最多允許 **15 分鐘** 等待初始存取權啟用（以及高達 **5 分鐘** 額度加值後）。通知任何曾要求存取權的使用者，讓他們能使用以下登入 **使用 Google 繼續**—存取要求會直接以電子郵件寄給超級管理員，不會建立核准佇列。  設定 Antigravity 設定並監控支出[標題為「設定 Antigravity 設定並監控支出」的區段](#configure-antigravity-settings-and-monitor-spend)Workspace 隨用隨付共享 **[Gemini Admin Console](/docs/business/gemini-admin-console)** (`gemini.admin.google.com/antigravity`）搭配 **Gemini Team** 方案與某些 **Gemini 企業版** 未在 Google Cloud 主控台中管理的方案。請參閱完整指南，了解： **服務存取**：正在開啟 **AI 開發人員工具** 在以下位置開啟或關閉存取 [Google Admin 主控台](https://admin.google.com). **安全性 & 本機政策**: **權限預設** (**要求審查**, **自動**，或 **Turbo**), **瀏覽器** 和 **MCP 伺服器** 允許清單，以及鎖定關閉的遙測。 **遠端功能**: **遠端控制**, **託管遠端代理**，與 **遠端代理權限預設**. **模型可用性**: **允許的模型** 第一方 Gemini 與第三方合作夥伴模型的控制項。 **用量 & 花費**：預付點數餘額， **購買額度**, 自動儲值每月支出上限與額度條款。

## 支援的模型

標題為「支援的模型」的區段

**Gemini Team 方案** 和 **Google Workspace pay-as-you-go** 包含這些模型，但須遵守管理員的 **允許的模型** 設定，位於 **開發人員工具 > Antigravity**:

- **[Gemini 4 Carbon](/blog/gemini-4-carbon-in-google-antigravity)**, **[Gemini 4 Hydrogen](/blog/gemini-4-hydrogen-in-google-antigravity)**，與 **[Gemini 4 Neon](/blog/gemini-4-neon-in-google-antigravity)**
- **[Orchestrator](/docs/models#orchestrator)**：當兩者都符合時，會在 App 與 CLI 中自動提供 **Gemini 4 Carbon（`High`)** 和 **Gemini 4 Hydrogen（`High`)** 皆允許。
- **Claude Sonnet 5.5（thinking）** 和 **Claude Opus 5.5（thinking）**：從貴組織的預付點數餘額扣款。

**Gemini 4 Argon** 和 **Gemini 3.8 Flash** 可在以下使用 [Gemini 企業版](/docs/business/models) 專用。

## Google Workspace for Education

標題為「Google Workspace 教育版」的區段

符合資格 **18+** Google Workspace for Education 使用者可透過三種方式存取 Antigravity：

- **免費層級**：在貴機構允許的情況下，使用您的教育帳戶登入。
- **付費個人方案**：使用個人帳戶登入 `@gmail.com` 要訂閱的帳戶 **Google AI Pro** 或 **Google AI Ultra** （請參閱 [方案](/docs/plans)).
- **大學實驗室與系所**：連接 [Google Cloud 專案或 API 金鑰](/docs/gemini-api) 或部署 [Gemini 企業版](/docs/enterprise) 在 Google Cloud 主控台中。

Gemini Admin Console pay-as-you-go 不適用於 **Google Workspace for Education**, 且 K–12 或未滿 18 歲帳戶不符合使用 Antigravity 的資格。

## 後續規劃

「後續發展」章節

網路與端點

審查 Antigravity 所需的網域與端點指南。
疑難排解登入與存取

解決缺少方案、不支援的訂閱通知、預付餘額用盡與登入訊息。
比較商務與企業路徑

比較 Workspace 隨用隨付與 Google Cloud 專案（ADC、API 金鑰、Python SDK、合作夥伴模型）及 Gemini Enterprise。
方案與定價

審查 Google Workspace 依用量付費、Gemini Enterprise 與 Google Cloud 的企業定價。
上一個
Gemini Team 方案

下一步
Gemini Enterprise 方案

您的下載已開始您如何得知我們？請選一個。這有助於我們接觸更多像您一樣的人。感謝您讓我們知道！
