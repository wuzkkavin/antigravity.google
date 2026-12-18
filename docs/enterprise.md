Gemini Enterprise 方案
2-0
Antigravity 應用程式
業務
Gemini Enterprise 方案 Antigravity App Business
Antigravity 應用程式
# Gemini Enterprise 方案

標題為「Gemini Enterprise 方案」的區段

使用以下方式部署 Google Antigravity **Gemini 企業版** 用於無限制席位、共用模型配額（Gemini 與 Antigravity 共用）或依用量計費的隨用隨付帳單，以及以下集中式管理員控制項 [Google Cloud 服務條款](https://cloud.google.com/terms).

在以下管理 Gemini Enterprise **[Gemini Admin Console](https://gemini.admin.google.com)** (不需要 Google Cloud 專案）或在 **[Google Cloud 控制台](https://console.cloud.google.com)** 當您需要 BYOID、區域資料駐留、VPC Service Controls、CMEK、Cloud Audit Logs 或受監管合規時。

## 選擇你的部署模型

標題為「選擇您的部署模型」的區段

比較該 **Gemini Admin Console** (Google 代管、無客戶管理的 GCP 專案）以及 **Google Cloud 控制台** (完整的 GCP 治理），然後再進行設定：

| 功能 | Gemini Admin Console | Google Cloud 控制台 |
| --- | --- | --- |
| **管理主控台與 GCP 設定** | 管理於 `gemini.admin.google.com`—**無需客戶管理的 GCP 專案** | 在 Google Cloud 主控台中管理（需要 GCP 專案、API 啟用與 IAM 角色） |
| **服務條款** | [Google Cloud 服務條款](https://cloud.google.com/terms) | [Google Cloud 服務條款](https://cloud.google.com/terms) |
| **共用配額與計費** | 跨席位共用的 7 天配額（Standard/Plus）或依用量付費；開立發票或升級為自助式 Cloud Billing | 跨席位共用的 7 天配額（Standard/Plus）或依用量付費；開立發票或升級為自助式 Cloud Billing |
| **身分** | Google SSO（Google Workspace 或 Cloud Identity） *(目前不支援 BYOID/WIF)* | Google Cloud 單一登入 **和** Workforce Identity Federation (BYOID) |
| **區域資料駐留 (DRZ)** | **目前不支援** *(僅限全球端點）* | **支援** (`global`, `us`, `eu` 多區域；請參閱 [Gemini Enterprise 位置](https://docs.cloud.google.com/gemini/enterprise/docs/locations)) |
| **VPC Service Controls (VPC-SC)** | **目前不支援** | **支援** |
| **稽核記錄與 CMEK** | **目前無法自助服務** *(提示詞／回應合規記錄可應要求啟用；無 CMEK)* | **支援** (Cloud Audit Logs；CMEK 適用於您專案中的 Cloud Logging 儲存桶，不適用於推論） |
| **受規範的合規性** | **目前不支援** *(無 HIPAA BAA)* | **HIPAA** 在符合資格時涵蓋（請參閱 [Google Cloud 合規性](https://cloud.google.com/security/compliance) 用於目前的認證） |

## 支援的版本

標題為「支援的版本」的區段

Antigravity 已包含在這些 Gemini Enterprise 版本中——無需另行購買 Antigravity 附加授權：

| 版本 | 授權 & 配額 | 帳單帳戶要求 |
| --- | --- | --- |
| **Gemini 企業版 Standard** 或 **Plus** *(每席位訂閱）* | 每席位月訂閱，附 **7 天滾動配額池** 跨席位（僅限第一方 Gemini 模型），外加選用的隨用隨付超額費用 | Gemini Admin Console 計費、開立發票的 Cloud Billing 帳戶（或子帳戶），或已升級的自助式 Cloud Billing 帳戶，具備 [預付點數](https://docs.cloud.google.com/gemini/enterprise/docs/manage-prepaid-credits) |
| **Gemini Enterprise 隨用隨付** | **$0 席位費用** 且不含配額；所有用量皆依權杖消耗量計費，並有集中式的 Gemini Enterprise 管理員控制項 | 發票計費 Cloud Billing 帳戶，或已升級的自助 Cloud Billing 帳戶，附 [預付點數](https://docs.cloud.google.com/gemini/enterprise/docs/manage-prepaid-credits) |

## 管理員設定工作流程

標題為「管理員設定工作流程」的區段

選取您的組織管理 Gemini Enterprise 的位置：

[Gemini Admin Console](#tab-panel-269)[Google Cloud 控制台](#tab-panel-270)Gemini Admin Console[標題為「Gemini 管理主控台」的區段](#sr-tab-1)如果你的組織在以下管理 Gemini Enterprise 授權 **[`gemini.admin.google.com`](https://gemini.admin.google.com)** 無需由客戶管理的 Google Cloud 專案： **預設包含**：每個已指派的 Gemini Enterprise Standard 或 Plus 授權都會自動包含 Antigravity 存取權——無需另行取得 Antigravity 授權，且 Antigravity 預設為開啟。 **共享每週用量池**：Antigravity 與 Gemini 共用每週用量池，且在 Gemini Admin Console 中設定的任何單一使用者限制都適用於兩者。隨用隨付授權會依消耗量為每個請求計費。 **管理員控制**：設定權限預設集（**要求審查**, **自動** [default]，或 **Turbo**), 瀏覽器使用、MCP 伺服器與模型可用性，位於 **開發人員工具 > Antigravity** （請參閱 [Gemini Admin Console](/docs/business/gemini-admin-console)). 合規記錄依客戶要求，透過 Google Cloud Support 或您的帳戶團隊啟用。 **模型**：允許所有第一方 Gemini 模型，或在以下範圍選擇特定的思考層級 `Gemini 4 Carbon`, `Gemini 4 Neon`，與 `Gemini 4 Hydrogen` 上的 `global` 端點。 *(**Gemini 4 Argon** 僅可在 Google Cloud 主控台與 Gemini Platform API 中使用。）* **何時使用 Google Cloud console**: **Gemini 4 Argon**，第三方合作夥伴模型（Anthropic Claude）、區域端點（`us` 或 `eu`；請參閱 [Gemini Enterprise 位置](https://docs.cloud.google.com/gemini/enterprise/docs/locations)), Workforce Identity Federation (BYOID)、VPC Service Controls、自助式 Cloud Audit Logs（Cloud Logging 儲存桶上有 CMEK），以及 [Google Cloud 合規方案](https://cloud.google.com/security/compliance) 例如 HIPAA，需要 **Google Cloud 控制台** path. Google Cloud 控制台[標題為「Google Cloud 主控台」的區段](#sr-tab-2)在以下位置完成這些步驟 [Google Cloud 控制台](https://console.cloud.google.com) 在開發人員登入之前：  **準備您的 Google Cloud 專案與帳單**:  [選取或建立 Google Cloud 專案](https://console.cloud.google.com/projectselector2) 並連結符合資格的 [Cloud Billing 帳戶](https://console.cloud.google.com/billing). 如果你正在購買新訂閱，請啟用 **[Discovery Engine API（`discoveryengine.googleapis.com`)](https://console.cloud.google.com/apis/library/discoveryengine.googleapis.com)** 和 **[Business AI Code API（`businessaicode.googleapis.com`)](https://console.cloud.google.com/apis/library/businessaicode.googleapis.com)** 並等待約 5 分鐘後再購買。至於隨用隨付超額費用或第三方模型，也請啟用 **[Agent Platform API（`aiplatform.googleapis.com`)](https://console.cloud.google.com/apis/library/aiplatform.googleapis.com)** (Gemini Platform API）。    **授予所需的 IAM 角色**:  **管理員**：授予 **Gemini Enterprise 管理員** (`roles/discoveryengine.agentspaceAdmin`) 以設定設定並檢視指標。 **所有 Antigravity 使用者（包括管理員）**：明確授予 **Gemini Enterprise 使用者** (`roles/discoveryengine.agentspaceUser`). 僅 Admin 角色並不授予最終使用者存取權。    **為你的區域開啟 AI 開發人員工具**:  開啟 **Gemini 企業版 > 設定 > AI 開發人員工具** 並選取您訂閱的多區域（`global`, `us`，或 `eu`). 開啟 **AI 開發人員工具** (這會佈建 Google 管理的服務代理並啟用 `discoveryengine.googleapis.com` 和 `businessaicode.googleapis.com` 若尚未啟用）。 *新訂閱在其購買區域預設啟用此功能；現有訂閱或額外區域必須手動開啟。*    **設定安全性、功能與模型政策**:  審查 **在檔案存取政策之外** *（預設為 `Deny`—切換至 `Always ask` 用於核准提示詞）*, **沙箱模式**, **瀏覽器存取**, **MCP 伺服器**，與 **`/boost` / `/teamwork` / `/swarm`** 切換開關（請參閱 [管理員控制與安全性](/docs/business/security)). *（選用）* 設定 [單一使用者每週配額上限](https://docs.cloud.google.com/gemini/enterprise/docs/quotas-and-pay-as-you-go-usage#single-user-quota-limits) 或開啟 **超過配額的依用量付費用量**—Standard 與 Plus 方案在啟用前必須具備 **Anthropic Claude Opus 5.5** 和 **Claude Sonnet 5.5** 下方 [模型可用性](https://docs.cloud.google.com/gemini/enterprise/docs/ai-developer-tools-settings#enable-third-party-models).    **指派授權並導入開發者**:  在以下位置指派 Standard 或 Plus 席位 **管理使用者** 在 Gemini Enterprise 中。 分享 [企業驗證](/docs/business/authentication) 讓開發者可透過 Google Cloud SSO、BYOID/WIF 或 ADC 登入。

## 授權在登入時如何顯示

標題為「授權在登入時如何顯示」的區段

當使用者使用以下方式登入時 **使用 Google 繼續** （請參閱 [企業驗證](/docs/business/authentication)), 如果只有一個企業方案可用，Antigravity 會自動選擇其方案。

當有多個方案可用時， **選取方案** 將它們列在 **你的方案**:

- **Gemini Admin Console 與 Google Workspace**：顯示 **`<Tier name> for <Organization>`** （例如， **適用於 acme.com 的 Google Workspace Business Standard** 或 **適用於 acme.com 的 Gemini Enterprise Standard**).
- **Google Cloud 控制台**：顯示 **Gemini 企業版 <版本> - <project-id>** （例如， **Gemini Enterprise Plus - acme-cloud-prod**）搭配 **位置：Global**, **美國**，或 **歐洲**.
- **自動指派的專案授權**：如果您的授權尚未列出，請按一下 **其他方案** → **Gemini 企業版**, 輸入您的 **Google Cloud 專案 ID** 與位置，並按一下 **下一步**.

![Antigravity App 的 Select plan 畫面，顯示 Your plans 下已選取 acme.com 的 Google Workspace Business Standard（Managed by acme.com），旁邊有 Gemini Enterprise Plus - acme-cloud-prod（Location: Global）與 Other plan options](/assets/image/docs/enterprise/select-billing-model-subscription.png)

你不能在同一工作階段中使用 Gemini Admin Console 授權與 Google Cloud console 授權。

Google Cloud 管理員指南

完整的 Google Cloud 先決條件、自訂 IAM 角色與計費設定。 [設定 Gemini Enterprise](https://docs.cloud.google.com/gemini/enterprise/docs/before-you-begin)

AI 開發人員工具總覽

支援的版本、合規範圍與區域資料駐留詳細資訊。 [閱讀 Google Cloud 總覽](https://docs.cloud.google.com/gemini/enterprise/docs/ai-developer-tools-overview)

## 後續步驟

「後續步驟」章節

驗證（SSO、WIF、ADC、API 金鑰）

讓開發人員在 Antigravity App、CLI 和 IDE 擴充功能中登入。
管理員控制與安全性

設定檔案存取、沙箱、瀏覽器、MCP 允許清單、稽核記錄與 VPC-SC。
上一個
Google Workspace 帳號

下一步
Gemini API

您的下載已開始您如何得知我們？請選一個。這有助於我們接觸更多像您一樣的人。感謝您讓我們知道！
