方案
2-0
Antigravity 應用程式
開始使用
方案 Antigravity App 開始使用
Antigravity 應用程式
# 方案

「計畫」章節

Google Antigravity 開放個人帳戶依以下條款使用 [條款](/terms) 衍生自 Google 服務條款。對於組織， [Antigravity 服務條款](/terms) 治理 **[Gemini Team 方案](/docs/workspace#gemini-team-plans)** (最多 200 個席位， 任何團隊或企業無論是否使用 Google Workspace 均可使用）與 **[Workspace 隨用隨付](/docs/workspace#set-up-pay-as-you-go)** 使用預付 額度。Google 不會使用貴公司的資料來訓練這些方案中的 AI 模型。 [Google Cloud 服務條款](https://cloud.google.com/terms) 治理 您使用以下時的 Antigravity [Google Cloud 專案](/docs/gemini-api) 或 [Gemini 企業版](/docs/enterprise)。深入了解請參閱 [適用於商務與企業的 Antigravity](/docs/business).

本頁方案適用於個人 Google 帳戶。Google Workspace 訂閱不包含 Antigravity 用量或更高的個人速率限制； Workspace 組織可以訂閱 **Gemini Team 方案** (Team Standard 或 Team Premium），在 Gemini Admin Console 中啟用隨用隨付預付額度， 或部署 Gemini Enterprise。請參閱 [Google Workspace 帳號](/docs/workspace) 適用於您的選項。

速率限制與模型可用性會依您的以下項目而異 [Google AI](https://one.google.com/about/google-ai-plans/) 計畫。請參閱 [模型](/docs/models) 查看模型可用性明細。

## 基準配額

「基準配額」章節

所有方案皆包含以下基礎功能：

- 使用 Gemini 模型（包括 Gemini 4 Hydrogen）作為核心代理模型
- 無限制的 Tab 自動完成
- 存取所有產品功能，例如排程任務與 CLI

**Google AI Ultra** 訂閱者可享有以下權益：

- 最高、最慷慨的配額，每五小時更新一次
- 最高的每週速率限制
- 完整使用前沿 Gemini 模型與第三方合作夥伴模型

**付費 Google AI Pro** 訂閱者（以及搭配符合資格高階裝置的試用版）可享有以下權益：

- 高額且充裕的配額，每五小時刷新一次，直到達到每週上限
- 更高的每週速率限制
- 在您的共用 Gemini 配額內存取前沿 Gemini 模型——包括 Gemini 4 Neon、Gemini 4 Carbon 與 Gemini 4 Hydrogen——以及付費層級的第三方模型（請參閱 [模型](/docs/models) 以確認可用性）

**Google AI Pro 試用** 訂閱者（標準免費試用版與促銷試用版）享有的權益與付費 Google AI Pro 方案不同：

- 依可用容量而定，配額額度較低，且模型選擇較付費 Google AI Pro 訂閱更有限（包括 Gemini 4 Hydrogen）
- 試用版與促銷優惠及用量限制可能與付費訂閱有所不同，詳見 [Google One 服務條款](https://one.google.com/terms-of-service)
- 若要立即取得付費 Google AI Pro 額度與完整模型可用性， [提交請求](https://one.google.com/support) 以取消試用版並改用付費方案（請參閱 [如何升級至付費 Google AI 方案？](/docs/faq#how-do-i-upgrade-to-a-paid-google-ai-plan))

**免費版與 Google AI Plus** 使用者（非 Google AI Pro 或 Ultra 方案）可享有以下權益：

- 具意義的配額，每週刷新
- 每週速率限制
- 存取 Gemini 4 Hydrogen

基準速率限制主要由可用容量決定，其存在是為了防止濫用。在底層，速率限制與代理完成的工作量相關，而工作量可能因提示詞而異。因此，當您的任務簡單且代理能快速完成時，您會獲得更多提示詞；較複雜的任務則會消耗更多配額。

本服務的使用限制可能有所調整。這些調整可能是為了管理系統容量及維持服務穩定性所必需。

## 超額用量

「超額使用」章節

訂閱 Google AI Pro 或 Ultra 方案的使用者可使用 [購買的 AI 點數](https://one.google.com/ai/credits) （或任何一次性促銷點數），用於基準配額之外的額外超量使用。AI 點數依標準 Gemini Enterprise 消耗定價扣抵。

用完特定模型的基準配額後，點數用量由以下控制： **啟用 AI 額度超額使用** 開關，位於 **設定** > **模型** 在 Antigravity App 中（或 Antigravity CLI 中的 **使用 AI 點數** 設定，位於 `/config` ）：

- **開啟**：當你的模型配額用完時，Antigravity 會使用你的 AI 額度。它一律優先使用模型配額，並在配額更新後切換回來。
- **關閉**：Antigravity 不會使用 AI 額度。請等到基準配額更新後再進一步使用此模型。

您可以在以下位置查看各模型的基準配額用量 **設定** 頁面。

## 使用你自己的 Gemini API 金鑰

標題為「自備 Gemini API 金鑰」的章節

如果你有個人 Google 帳戶，可以使用你自己的 Gemini API 金鑰，來自 [Google AI Studio](https://aistudio.google.com/apikey) 將本機對話模型用量直接依 Gemini Developer API 定價計費，而非使用你的 Antigravity 方案配額：

- **Antigravity App（桌面版、 `v2.38.0+`)**：在 中加入你的金鑰 **設定** > **模型** > **API 金鑰** 並重新啟動 App。僅適用於本機對話與提交訊息產生（Gemini 模型）；雲端對話與其他功能繼續使用你的 Antigravity 方案。請參閱 [使用你自己的 Gemini API 金鑰](/docs/models#bring-your-own-gemini-api-key) 以了解設定步驟與限制。
- **Antigravity CLI**：設定 `modelProvider: "gemini"` 和 `GEMINI_API_KEY`. 請參閱 [使用 Gemini API 金鑰](/docs/install?tab=cli#using-a-gemini-api-key).

個人 Gemini API 金鑰不支援 Google Workspace， [Gemini 企業版](/docs/business)，或受管理的企業帳號。

## 其他

「其他」章節

個人 Google AI 方案不支援以下選項：

- 企業或 Google Workspace 帳號、第三方模型供應商或雲端對話的自帶金鑰（BYOK） *(若要在 CLI 或 Python SDK 中使用 API 金鑰或 Google Cloud 專案按權杖付費，請參閱 [依用量付費與 API 金鑰](/docs/gemini-api))*
- Antigravity App 中的自帶端點（支援自訂 Gemini 相容端點，位於 [Antigravity CLI](/docs/install?tab=cli#point-the-cli-to-a-custom-endpoint) 僅限）
- 透過自訂合約的組織層級 *(企業與大型企業選項請參閱 [適用於商務與企業的 Antigravity](/docs/business))*

上一個
從工作流程到技能

下一步
CLI AI 點數

您的下載已開始您如何得知我們？請選一個。這有助於我們接觸更多像您一樣的人。感謝您讓我們知道！
