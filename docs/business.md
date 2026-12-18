商務總覽
2-0
Antigravity 應用程式
業務
商務總覽 Antigravity App 商務
Antigravity 應用程式
# 適用於商務與企業的 Antigravity

標題為「適用於企業的 Antigravity」的區段

在您的團隊或組織中部署 Google Antigravity，支援 **Antigravity 應用程式**, **Antigravity CLI（`agy`)**, **[IDE 擴充功能](/docs/ide/extensions)**，與 **[Python SDK](/docs/sdk/overview)** 並具備集中式管理員控制功能。

選擇符合你帳戶與帳單設定的存取路徑：

Gemini Team 方案

在 Gemini Admin Console 中為任何團隊部署 Gemini Team Standard 或 Team Premium（最多 200 個席位），無需任何 Google Cloud 設定。
Google Workspace 帳號

設定 Workspace 依用量付費預付點數（$0/席位，無需 Google Cloud 專案）或比較與 Workspace 相容的選項。
Gemini Enterprise 方案

部署 Gemini Enterprise，享有共用配額與無限席位——在 Gemini Admin Console 或 Google Cloud 主控台中。
Gemini API

透過 Gemini Platform API（Google Cloud）或 Gemini API 金鑰（Google AI Studio），依權杖計費，席位費用為 $0。
## 比較商務存取選項

標題為「比較企業存取選項」的區段

| 詳細資料 | [Gemini Team 方案](/docs/teams) | [Google Workspace pay-as-you-go](/docs/workspace#set-up-pay-as-you-go) | [Gemini Enterprise 方案](/docs/enterprise) | [Gemini API](/docs/gemini-api) |
| --- | --- | --- | --- | --- |
| **席位 & 最適合** | 最多 **200 個席位**
*(任何團隊或小型企業，無論是否使用 Workspace）* | **無席次費，無席次上限**
*(現有的 Google Workspace 組織）* | **無限席位**
*(大型組織）* | **無席次費**
*(開發人員、CI/CD、CLI & SDK)* |
| **管理主控台** | [Gemini Admin Console](/docs/business/gemini-admin-console) | [Gemini Admin Console](/docs/business/gemini-admin-console) | [Gemini Admin Console](/docs/business/gemini-admin-console) *(無需設定 GCP)*
或 Google Cloud 主控台 *(BYOID、DRZ、VPC-SC、Audit Logs、HIPAA)* | Google Cloud 主控台（`Gemini Platform API`)
或 Google AI Studio（`Gemini API`) |
| **包含的使用量** | 每位使用者用量與 Gemini 代理共用（**Team Standard**，或 **Team Premium** 使用量多 5 倍；請參閱 [方案與定價](/pricing?tab=business)) | Consumption-only | 每個 Standard/Plus 席位共用的 7 天配額；依用量付費僅依消耗計算 | Consumption-only |
| **帳單 & 條款** | 每席位訂閱
[Antigravity 條款](/terms) *(公司資料預設不用於訓練）* | 共用 **預付點數** (選用的自動儲值）
[Antigravity 條款](/terms) *(公司資料預設不用於訓練）* | 席位授權 + 選用的依用量付費超額
[Google Cloud 條款](https://cloud.google.com/terms) | 依權杖計費的 Cloud Billing（[Google Cloud 條款](https://cloud.google.com/terms)) 或 Google AI Studio |
| **模型** | • **Gemini 4 Neon**
• **Gemini 4 Carbon**
• **Gemini 4 Hydrogen**
• **[Orchestrator](/docs/models#orchestrator)**
• **Claude Sonnet 5.5（thinking）**
• **Claude Opus 5.5（thinking）**
*(Claude 透過隨用隨付預付額度；請參閱 [常見問題](/docs/faq#how-can-i-access-third-party-models-with-a-work-account))* | • **Gemini 4 Neon**
• **Gemini 4 Carbon**
• **Gemini 4 Hydrogen**
• **[Orchestrator](/docs/models#orchestrator)**
• **Claude Sonnet 5.5（thinking）**
• **Claude Opus 5.5（thinking）**
*(Claude 透過以下方式管理： **允許的模型**)* | • **Gemini 4 Neon**
• **Gemini 4 Carbon**
• **Gemini 4 Hydrogen**
• **[Orchestrator](/docs/models#orchestrator)**
• **Claude Sonnet 5.5（thinking）**
• **Claude Opus 5.5（thinking）**
*(Claude 透過 Google Cloud 控制台 [opt-in](/docs/business/models))* | • **Gemini 4** & 在您的 Google Cloud 專案或 API 金鑰上啟用的合作夥伴模型
• **[Orchestrator](/docs/models#orchestrator)** |

## 企業方案與 Antigravity 其他部分的關係

標題為「企業方案與 Antigravity 其他部分的關係」的區段

商務與企業帳戶使用主要文件中記載的相同核心工作流程，並在上層疊加組織層級政策：

相同的核心代理功能

使用 [專案](/docs/projects), Git worktree、 [提及](/docs/at-mentions), [產出物](/docs/artifacts), [技能](/docs/skills), [規則](/docs/rules), [自訂子代理](/docs/subagents), [外掛程式](/docs/plugins), 以及多代理指令（[`/plan`](/docs/plan), [`/boost`](/docs/boost), [`/teamwork`](/docs/teamwork), [`/swarm`](/docs/swarm)).

支援的介面

運作於 **[Antigravity 應用程式](/docs/overview)**, **[CLI](/docs/cli/using)** (互動式與 [無介面 `agy -p`](/docs/cli/headless)), **[IDE 擴充功能](/docs/ide/extensions)**，與 **[Python SDK](/docs/sdk/overview)**。Gemini Team 方案與 Workspace 隨用隨付也支援 **[遠端控制](/docs/remote-control)** 和 **[遠端代理](/docs/remote-agents)**.

管理員政策

控制 [MCP 允許清單](/docs/mcp), [`/browser` 存取](/docs/browser), [檔案與終端機沙箱化](/docs/permissions)，與 [模型可用性](/docs/business/models) 透過 **[Gemini Admin Console](/docs/business/gemini-admin-console)** 或 Google Cloud 主控台。

條款與資料隱私

提示詞與回應不會用於訓練 AI 模型。用途受以下規範 [Antigravity 服務條款](/terms) (Gemini Team 方案與 Workspace）或 [Google Cloud 服務條款](https://cloud.google.com/terms) (Enterprise 與 Gemini Platform API）。

## 管理、安全性與參考資料

標題為「管理、安全性與參考」的區段

管理 **Gemini Team 方案**, **Workspace 隨用隨付**, 以及某些 **Gemini 企業版** 未在 Google Cloud 主控台中管理的方案，位於 **[Gemini Admin Console](/docs/business/gemini-admin-console)**. 如需 **Google Cloud 管理** 部署，請使用下方的參考指南：

Gemini Admin Console

設定權限預設集、瀏覽器與 MCP 控制項、Remote Control、Hosted 遠端代理、允許的模型與預付額度。
驗證

讓開發人員透過 Google Cloud SSO、Workforce Identity Federation (BYOID)、無頭 ADC 或 API 金鑰登入。
Google Cloud 控制台

設定沙箱、檔案、瀏覽器、MCP 與多代理控制項、提示詞稽核記錄，以及 VPC Service Controls。
模型與混合執行

審查包含的 Gemini 模型、啟用 Anthropic Claude 合作夥伴模型，並設定推理強度。
網路與端點

設定 global、us 與 eu 區域端點、防火牆/mTLS 允許清單，以及 Private Service Connect。
疑難排解

修復缺少的授權、服務代理錯誤、區域 PSC 憑證不相符，並收集支援記錄。
上一個
範例

下一步
Gemini Team 方案

您的下載已開始您如何得知我們？請選一個。這有助於我們接觸更多像您一樣的人。感謝您讓我們知道！
