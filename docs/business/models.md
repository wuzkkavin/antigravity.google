模型與混合執行
2-0
Antigravity 應用程式
業務
模型與混合執行 Antigravity App 企業版
Antigravity 應用程式
# 模型與混合執行

標題為「模型與混合執行」的區段

設定組織中開發者可使用哪些第一方 Gemini 與第三方合作夥伴模型，並了解 Antigravity 如何跨模型協調推理與背景任務。

## 企業與商務方案支援的模型

標題為「企業方案支援的模型」的區段

所有商務方案

**[Gemini Team 方案](/docs/teams)**, **[Workspace 隨用隨付](/docs/workspace)**，與 **[Gemini 企業版](/docs/enterprise)**:

- **第一方 Gemini**: **Gemini 4 Neon**, **Gemini 4 Carbon**, **Gemini 4 Hydrogen**，與 **[Orchestrator](/docs/models#orchestrator)** *(Carbon + Hydrogen)*.
- **第三方模型**: **Claude Sonnet 5.5（thinking）** 和 **Claude Opus 5.5（thinking）** *(透過隨用隨付預付額度，位於 [Gemini Admin Console](/docs/business/gemini-admin-console)，或在 Enterprise 上透過 Google Cloud 主控台選擇加入；請參閱 [常見問題](/docs/faq#how-can-i-access-third-party-models-with-a-work-account))*.

僅限 Gemini Enterprise

專屬於以下項目的額外模型 **[Gemini Enterprise 方案](/docs/enterprise)** *(Gemini Team 方案或 Workspace 隨用隨付無法使用）*:

- **Gemini 4 Argon**
- **Gemini 3.8 Flash**

### Gemini Enterprise 模型清單

標題為「Gemini Enterprise 模型清單」的區段

下表列出所有 **Gemini 企業版** 模型及其 CLI / API 識別碼：

| 模型 | CLI / API 識別碼 | 企業版 |
| --- | --- | --- |
| ![](/assets/image/icons/models/gemini.png)[Gemini 4 Neon](/blog/gemini-4-neon-in-google-antigravity) | `gemini-4-neon` | ✅ |
| ![](/assets/image/icons/models/gemini.png)[Gemini 4 Carbon](/blog/gemini-4-carbon-in-google-antigravity) | `gemini-4-carbon` | ✅ |
| ![](/assets/image/icons/models/gemini.png)[Gemini 4 Hydrogen](/blog/gemini-4-hydrogen-in-google-antigravity) | `gemini-4-hydrogen` | ✅ |
| [Orchestrator](/docs/models#orchestrator) | `gemini-pro-orchestrator` | ✅† |
| ![](/assets/image/icons/models/gemini.png)[Gemini 4 Argon](/blog/gemini-4-argon-in-google-antigravity) | `gemini-4-argon` | ✅ |
| ![](/assets/image/icons/models/gemini.png)[Gemini 3.8 Flash](/blog/gemini-3-8-flash-in-google-antigravity) | `gemini-3.8-flash` | ✅ |
| ![](/assets/image/icons/models/gemini.png)[Gemini 3.7 Flash](/blog/gemini-3-7-flash-in-google-antigravity) | `gemini-3.7-flash` | ✅ |
| ![](/assets/image/icons/models/gemini.png)[Gemini 3.6 Flash](/blog/gemini-3-6-flash-in-google-antigravity) | `gemini-3.6-flash` | ✅ |
| ![](/assets/image/icons/models/gemini.png)[Gemini 3.1 Pro](/blog/gemini-3-1-pro-in-google-antigravity) | `gemini-3.1-pro-preview` | ✅ |
| ![](/assets/image/icons/models/claude.svg)[Claude Sonnet 5.5（thinking）](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/partner-models/claude/sonnet-5-5) | `claude-sonnet-5-5-<level>`* | ✅** |
| ![](/assets/image/icons/models/claude.svg)[Claude Opus 5.5（thinking）](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/partner-models/claude/opus-5-5) | `claude-opus-5-5-<level>`* | ✅** |

* 提供四種思考層級（<層級>）：low、medium（預設值）、high 與 max（例如 claude-opus-5-5-high 或 claude-sonnet-5-5-max）。

** 預設關閉；需要 [管理員選擇加入](https://docs.cloud.google.com/gemini/enterprise/docs/ai-developer-tools-settings#enable-third-party-models) 與隨用隨付帳單。可在以下管理的 Gemini Enterprise 上使用 **Google Cloud 控制台** （包含 **超過配額的依用量付費用量** 先在 Standard 與 Plus 上啟用）、透過 Model Garden 的 Google Cloud 專案隨用隨付，以及在 **Gemini Team 方案** 和 **Google Workspace pay-as-you-go** 透過 Gemini Admin Console 中的預付點數。第一方 Gemini 模型預設啟用；Gemini Team 方案、Workspace 隨用隨付與 Gemini Admin Console 部署包含三個 Gemini 4 模型（Gemini 4 Neon、Gemini 4 Carbon 與 Gemini 4 Hydrogen，外加 Orchestrator），而 Gemini 4 Argon 與 Gemini 3.8 Flash 僅可在 Google Cloud 主控台與 Gemini Platform API 中使用。

† 在 Gemini Enterprise 中，Orchestrator 僅會以 Gemini 4 Carbon（High）作為規劃工具，並搭配 Gemini 4 Hydrogen（High）作為執行工具（需要兩個模型皆可使用）；自訂規劃工具與執行工具的選擇（例如 Gemini 4 Neon 或 Claude 模型）僅適用於 Google AI Pro 與 Google AI Ultra。

## 選取模型與思考層級

「選擇模型與思考層級」章節

你的管理員啟用後，模型會自動出現在你的用戶端中：

[Antigravity 應用程式與 IDE](#tab-panel-242)[Antigravity CLI](#tab-panel-243)[Orchestrator](#tab-panel-244)Antigravity 應用程式與 IDE[標題為「Antigravity App 與 IDE」的區段](#sr-tab-1)開啟 **模型選擇器** 於聊天撰寫器選擇您偏好的模型（第三方模型顯示於 下） **其他模型**).**Anthropic Claude Opus 5.5** 和 **Anthropic Claude Sonnet 5.5** 提供四種思考層級——`Low`, `Medium` （預設值）， `High`，與 `Max`—在選取器中顯示為個別項目（例如， **Claude Opus 5.5（High）**). 較高層級允許對複雜任務進行更深入的推理，並消耗更多權杖。Antigravity CLI[「Antigravity CLI」章節](#sr-tab-2)使用以下方式開始工作階段 `--model` 或在工作階段中途使用以下方式切換： `/model`:`agy --model claude-opus-5-5-medium
agy --model claude-sonnet-5-5-medium`或使用以下指定基礎模型 ID `--effort` （或 `/effort` mid-session, `agy v1.2.11+`) 以設定推理層級（`low`, `medium`, `high`，或 `max` 用於 Claude 5.5； `xhigh` 在 Gemini 4 Neon 與 Gemini 4 Hydrogen 上受支援）：`agy --model claude-opus-5-5 --effort high
agy --model claude-sonnet-5-5 --effort high`Orchestrator[標題為「Orchestrator」的章節](#sr-tab-3)當兩者 **Gemini 4 Carbon** 和 **Gemini 4 Hydrogen** 可供您的帳戶使用（包括透過 [ADC](/docs/business/authentication#application-default-credentials-adc)), **[Orchestrator](/docs/models#orchestrator)** (`gemini-pro-orchestrator`) 會自動出現在模型選擇器中（或執行 `agy --model gemini-pro-orchestrator`).在 Gemini Enterprise 中，Orchestrator 一律配對 **Gemini 4 Carbon（`High`)** 用於與以下進行規劃與審查 **Gemini 4 Hydrogen（`High`)** 用於實作——自訂規劃器／執行器選取， **Orchestrator 設定**，與 `--effort` 無法使用。

## 架構透明度：混合執行

「架構透明化：混合執行」章節

當您選取 **Anthropic Claude Opus 5.5** 或 **Anthropic Claude Sonnet 5.5**，您選擇的第三方模型會執行所有主要推理、規劃、工具協調與程式碼生成回合。

輕量第一方 Gemini 模型持續在背景運行，用於高頻用戶端協調——例如上下文管理與摘要。這些背景模型消耗第一方權杖，可能產生費用。

## 相關頁面

標題為「相關頁面」的章節

選擇模型（所有方案）

比較個人與企業方案之間的模型可用性與能力。
Gemini Enterprise 設定

在 Google Cloud 主控台的 AI 開發人員工具下，啟用第三方合作夥伴模型。
上一個
Google Cloud 控制台

下一步
網路與端點

您的下載已開始您如何得知我們？請選一個。這有助於我們接觸更多像您一樣的人。感謝您讓我們知道！
