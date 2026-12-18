Gemini 管理員主控台
2-0
Antigravity 應用程式
業務
Gemini 管理員主控台 Antigravity App Business
Antigravity 應用程式
# Gemini 管理員主控台

標題為「Gemini 管理主控台」的區段

The **[Gemini Admin Console（`gemini.admin.google.com`)](https://gemini.admin.google.com)** 是共用的管理介面，用於跨 Gemini Team 方案、Google Workspace 隨用隨付，以及某些未在 Google Cloud 主控台中管理的 Gemini Enterprise 方案管理 Antigravity。請注意，它也可用於管理 Gemini for business 的日常管理工作。對於 Workspace 帳戶層級工作（新增使用者、群組、Workspace 管理員角色，以及啟用 Google Cloud Platform 或其他 Google 服務），請繼續使用 [Google Admin 主控台（`admin.google.com`)](https://admin.google.com) (請參閱 [Gemini Team 管理員指南](https://docs.cloud.google.com/gemini-enterprise/client/team/admin) 和 [關於 Gemini Admin Console](https://knowledge.workspace.google.com/admin/generative-ai/gemini-for-business/about-the-gemini-admin-console)).

開啟 **開發人員工具 > Antigravity** （或 **Antigravity** 直接位於左側導覽中，適用於僅使用 Antigravity 的組織），位於 [`gemini.admin.google.com/antigravity`](https://gemini.admin.google.com/antigravity).

## 服務存取

標題為「服務存取」的區段

- **Gemini Team 方案與 Workspace pay-as-you-go**：服務存取在以下位置管理 [Google Admin 主控台](https://admin.google.com) (不是 Gemini Admin Console），位於 **應用程式 > 其他 Google 服務 > Google Cloud Platform > AI 開發者工具設定**。允許存取 **AI 開發人員工具** 為您的組織啟用 Antigravity（預設啟用，除非管理員已將其關閉）。個人使用者接受 [Antigravity 服務條款](/terms) 首次登入時在應用程式內。
- **Gemini Enterprise（Gemini Admin Console）**：對於在 Gemini Admin Console 中管理的 Gemini Enterprise 方案，Antigravity 一律啟用。
- **政策**：三種方案的安全性、功能與模型政策仍保留在下方的 Gemini Admin Console 中。
- **Workspace 超級管理員**：請勿停用 **Gemini 企業版** 服務，位於 [Google Admin 主控台](https://admin.google.com) 僅用於關閉 Antigravity。

## 安全性與本機用戶端政策

標題為「安全性與本機用戶端政策」的區段

### 權限預設集

「權限預設集」章節

設定最寬鬆的 **權限預設** 開發人員可選取：

| 預設集 | 沙箱 | 行為 |
| --- | --- | --- |
| **要求審查** | 開啟 | 未沙箱化的指令與工作區外檔案存取需要核准。 |
| **自動** *（預設）* | 開啟 | 未使用沙箱指令的背景安全檢查；存取工作區以外檔案需要核准。 |
| **Turbo** | 關閉 | 終端機指令、工作區外檔案存取，以及允許的 MCP 與瀏覽器動作會自動執行。 |

Antigravity App 中的開發人員（`v2.37.0+`) 可選擇所選預設值或更嚴格的預設值（萬用字元允許規則會在以下項目下方被移除： **Turbo**). 在 Antigravity CLI 中， `auto` 模式尚不適用於組織管理的帳戶，因此 **要求審查** 和 **自動** 強制執行沙箱化執行，並在沙箱與工作區外顯示提示詞。

### 瀏覽器與 MCP

標題為「瀏覽器與 MCP」的區段

- **瀏覽器存取**：開啟 **瀏覽器** 開啟或關閉，設定 **瀏覽器 JavaScript** (**已停用**, **要求審查**，或 **允許** [default]），並以以下方式限制導覽 **允許的 URL**.
- **MCP 伺服器**：開啟 **MCP 伺服器** 開啟或關閉，並可選擇 **允許的伺服器設定** JSON 允許清單。

## 遠端功能

標題為「遠端功能」的區段

適用於 **Gemini Team** 方案與 **Google Workspace pay-as-you-go** 當管理員啟用時（Antigravity Web 不支援 **Gemini 企業版** 帳戶）：

- **[遠端控制](/docs/remote-control)**：允許或封鎖以瀏覽器為基礎控制本機 Antigravity 工作階段（`antigravity.google.com`). 關閉時，反向通道與遠端交接選項會停用。
- **[託管遠端代理](/docs/remote-agents)**：允許或封鎖雲端託管的遠端代理對話（`antigravity.google.com/remote`）。需要 **Google Cloud Platform** 和 **額外的 Google 服務** (無個別控制）須在 Google Admin 控制台中開啟。
- **遠端代理權限預設**：獨立限制雲端託管遠端代理允許的最寬鬆預設集（**要求審查**, **自動**，或 **Turbo**).

## 模型可用性

標題為「模型可用性」的區段

在 **允許的模型**, 選擇開發人員可存取的模型：

| 設定 | 包含的模型 |
| --- | --- |
| **所有 Gemini 模型** *（預設）* | 第一方 Gemini 模型（**Gemini 4 Carbon**, **Gemini 4 Neon**，與 **Gemini 4 Hydrogen**). *(**Gemini 4 Argon** 僅可在 Google Cloud 主控台與 Gemini Platform API 中使用。）* |
| **所有模型，包括第三方模型** | 第一方 Gemini 4 模型加上 **Claude Sonnet 5.5（thinking）** 和 **Claude Opus 5.5（thinking）** 於 **Gemini Team 方案** 和 **Google Workspace pay-as-you-go** (預設關閉；透過預付額度隨用隨付，位於 [Antigravity 服務條款](/terms)，無需另行點擊接受 Anthropic 條款）。第三方模型不適用於免費試用期，或在 Gemini Admin Console 中管理的 Gemini Enterprise 方案——請使用 [Google Cloud 控制台](/docs/enterprise) Enterprise 第三方模型的路徑。 |
| **僅選取的模型** | 允許特定模型與思考等級；不允許的模型會從模型選擇器中移除。 |

**[Orchestrator](/docs/models#orchestrator)** 每當兩者皆為以下時，就會自動出現在 App 與 CLI 中 **Gemini 4 Carbon（`High`)** 和 **Gemini 4 Hydrogen（`High`)** 皆允許。

## 用量、支出與預付點數

標題為「用量、支出與預付點數」的區段

在以下位置追蹤貴組織的點數餘額與支出 **用量 & 花費** 和 **帳單** 於 [Gemini Admin Console](https://gemini.admin.google.com):

![Gemini Admin Console 中 Acme Corp 的 Usage & spend 頁面，顯示 Pay-as-you-go 用量已開啟、預付點數餘額 $100.00、自動加值已啟用，以及 Buy credits 動作](/assets/image/docs/enterprise/workspace-gac-paygo.png)

- **平衡 & 購買**：查看剩餘點數與組織層級支出總額（不提供每位使用者與每項產品的明細），並按一下 **購買額度** 儲值。
- **額度條款**：預付點數到期 **1 年** 購買後，概不退款（以下允許的情形除外） [補充付費點數條款](https://cloud.google.com/terms/supplemental-paid-credit)), 並與 Google Workspace 分開計費（請參閱 [管理預付額度](https://docs.cloud.google.com/gemini/enterprise/docs/manage-prepaid-credits)). 由於用量以非同步方式扣除，可能會短暫出現負餘額，必須先清償才能恢復使用。
- **每月支出上限**：設定自動加值的每月上限，以限制補充金額。Workspace 預付點數不提供每專案與每位使用者支出上限。
- **組織使用量上限**：新導入組織的限制一開始較保守，並會隨帳單歷史增長而自動提高。

## 相關指南

標題為「相關指南」的區段

Gemini Team 方案

設定 Gemini Team Standard 或 Team Premium（最多 200 個席位），每位使用者用量與 Gemini 代理共用。
Google Workspace 帳號

啟用 Workspace pay-as-you-go 預付額度、檢查版本資格，並讓開發人員完成導入。
Gemini Enterprise 方案

比較 Gemini Enterprise 的 Gemini Admin Console 與 Google Cloud 主控台部署。
Google Cloud 控制台

設定 Google Cloud 主控台 AI 開發者工具政策、VPC Service Controls 與 Cloud Audit Logs。
上一個
Gemini API

下一步
驗證

您的下載已開始您如何得知我們？請選一個。這有助於我們接觸更多像您一樣的人。感謝您讓我們知道！
