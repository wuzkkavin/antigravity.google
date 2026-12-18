Gemini Team 方案
2-0
Antigravity 應用程式
業務
Gemini Team 方案 Antigravity App Business
Antigravity 應用程式
# Gemini Team 方案

標題為「Gemini Team 方案」的區段

**Gemini Team** 方案為組織提供最高 **200 個席位**，可預測的每位使用者 Antigravity 用量，以及集中式管理員控制，位於 **[Gemini Admin Console](https://gemini.admin.google.com)**—不需要 Google Cloud 專案或現有的 Google Workspace 訂閱。

## 方案與包含的用量

標題為「方案與包含的用量」的區段

任何團隊或企業皆可使用（無論是否使用 Google Workspace），位於 [支援的區域](/docs/faq#business-and-workspace-regional-availability) 高達 **200 個席位** Standard 與 Premium 合併計算（請參閱 [方案與定價](/pricing?tab=business)):

Team Standard

每席位訂閱，附每位使用者配額（與 Gemini 代理共用），適合剛起步的團隊。

[開始 Team Standard 試用 →](https://workspace.google.com/solutions/routing?uj=agy&uj=entrypoint-xpaxs-agymarketinggtstandard)

Team Premium

每席位訂閱，附 **5 倍用量** 每位使用者，適用於高流量工程團隊。

[購買 Team Premium →](https://workspace.google.com/solutions/routing?uj=agy&uj=entrypoint-xpaxs-agymarketinggtpremium)

- **共享每位使用者配額**：每個授權席位都包含 Antigravity 與 Gemini 代理共用的每位使用者配額。 [深入了解](/docs/faq#how-do-i-access-third-party-models-with-a-work-account) 關於 Gemini Team 方案中的模型可用性。
- **免費試用配額**：獨立 **Team Standard** 免費試用（沒有其他有效付費 Google Workspace 訂閱的組織）包括 **入門配額** 在 Antigravity 中，而非完整的 Team Standard 配額。已有有效付費 Google Workspace 訂閱的組織，在 Team Standard 試用期間會獲得完整配額。完整配額會在您升級至付費訂閱後開始（通常在以下時間內更新 **15 分鐘**); 不需要網域驗證，且不會解鎖完整配額。
- **選用的隨用隨付超額**：在 Gemini Admin Console 中新增共用預付點數，以涵蓋每位使用者內含限制以外的用量——或將 Gemini Team 方案與以下項目疊加 [Workspace 隨用隨付](/docs/workspace#set-up-pay-as-you-go)。隨用隨付與第三方合作夥伴模型（例如 Claude）不適用於免費試用期間。

## 設定 Gemini Team 方案

標題為「設定 Gemini Team 方案」的區段

1. **訂閱 Team Standard 或 Team Premium** 選擇 **[開始 Team Standard 試用](https://workspace.google.com/solutions/routing?uj=agy&uj=entrypoint-xpaxs-agymarketinggtstandard)** 或 **[購買 Team Premium](https://workspace.google.com/solutions/routing?uj=agy&uj=entrypoint-xpaxs-agymarketinggtpremium)** 並使用您的以下登入 `@yourcompany.com` 工作電子郵件。不需要現有的 Google Workspace 訂閱或 Google Cloud 專案。
2. **確認 Antigravity 存取已開啟** 開啟或關閉 Antigravity 由以下位置管理 [Google Admin 主控台](https://admin.google.com) 下方 **應用程式 > 其他 Google 服務 > Google Cloud Platform > AI 開發者工具設定**。確認允許存取 **AI 開發人員工具** (預設啟用，除非管理員已將其關閉）。
3. **指派席位並設定政策** 開啟 **[Gemini Admin Console](https://gemini.admin.google.com)** 指派席位（合計最多 200 個）並管理 [Antigravity 安全性、功能與模型政策](/docs/business/gemini-admin-console)—包括允許的模型、權限預設（**要求審查**, **自動**，或 **Turbo**), Remote Control、Hosted remote agents、瀏覽器存取與 MCP 伺服器。
4. **登入 Antigravity** 團隊成員安裝支援的用戶端，並使用以下方式登入 **使用 Google 繼續** 使用其 `@yourcompany.com` 帳戶（見 [登入步驟](/docs/workspace#sign-in-with-a-workspace-account)).

## 模型與支援介面

標題為「模型與支援的介面」的區段

- **包含的 Gemini 模型**：基本方案配額涵蓋 **Gemini 4 Neon**, **Gemini 4 Carbon**, **Gemini 4 Hydrogen**，與 **[Orchestrator](/docs/models#orchestrator)** *(當 Carbon 與 Hydrogen 均允許時）*.
- **第三方模型**: **Claude Sonnet 5.5（thinking）** 和 **Claude Opus 5.5（thinking）** 可透過以下使用 **pay-as-you-go** 在 Gemini 管理主控台中啟用預付額度後即可使用（請參閱 [第三方模型常見問題](/docs/faq#how-can-i-access-third-party-models-with-a-work-account)).
- **僅限企業版的模型**: **Gemini 4 Argon** 和 **Gemini 3.8 Flash** 可在以下使用 [Gemini 企業版](/docs/business/models) 專用。
- **支援的用戶端**: **Antigravity 應用程式**, **Antigravity CLI（`agy`)**, **[IDE 擴充功能](/docs/ide/extensions)** (VS Code、Visual Studio、Eclipse、JetBrains IDE、Android Studio、Zed 與 Xcode），以及 **[遠端控制](/docs/remote-control)** 和 **[遠端代理](/docs/remote-agents)** (`antigravity.google.com/remote`) 在管理員啟用時。獨立的 Antigravity IDE 僅供個人 Google 帳戶使用。

## 條款與合規範圍

標題為「條款與合規範圍」的區段

Team Standard 與 Team Premium 的用量受以下條款規範 [Antigravity 服務條款](/terms) 和 [Google 的隱私權聲明](/privacy)。預設情況下，貴公司的資料不會用於訓練 AI 模型。 **區域資料駐留 (DRZ)**, **Workforce Identity Federation (BYOID)**, **VPC Service Controls**，自助式 **Cloud Audit Logs** (以及 Cloud Logging 儲存桶上的 CMEK），並 [Google Cloud 合規方案](https://cloud.google.com/security/compliance) 例如 **HIPAA** 在 Gemini Team 方案上不受支援。

## 相關指南

標題為「相關指南」的區段

Google Workspace 帳號

設定 Workspace 隨用隨付預付點數、檢查版本資格，並管理 Gemini Admin Console 設定。
Gemini Enterprise 方案

部署 Gemini Enterprise，享有無限席位、共用配額與 Google Cloud 合規控制。
上一個
總覽

下一步
Google Workspace 帳號

您的下載已開始您如何得知我們？請選一個。這有助於我們接觸更多像您一樣的人。感謝您讓我們知道！
