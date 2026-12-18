常見問題
2-0
Antigravity 應用程式
開始使用
常見問題 Antigravity App 開始使用
Antigravity 應用程式
# 常見問題

「常見問題」章節

## 為什麼我無法使用個人 Google 帳戶登入？

標題為「Why can’t I sign in with my personal Google Account?」的章節

個人 Google 帳戶（例如 `@gmail.com` 地址）可在任何個人方案（包括免費級別）使用 Google Antigravity *(企業方案 例如 Gemini Team 方案與 Google Workspace 隨用隨付需要工作帳戶）*。 如果登入失敗，請檢查以下項目：

- **位置**: 您的帳戶必須與 Antigravity 提供服務的國家或地區 相關聯。請參閱 [Google Antigravity 的地理可用性為何？](#what-is-google-antigravitys-geographical-availability) 查看您的國家/地區。
- **年齡**: Antigravity 不提供給 18 歲以下的使用者。請參閱 [為何我的年齡尚未驗證？](#why-is-my-age-unverified) 如果您認為這是錯誤。
- **帳戶類型**：由組織管理的工作或學校帳戶，例如 Google Workspace 帳戶，並非個人 Google 帳戶。請參閱 [我可以使用 Google Workspace 帳戶使用 Antigravity 嗎？](#can-i-use-antigravity-with-my-google-workspace-account)

## 我可以使用 Google Workspace 帳戶使用 Antigravity 嗎？

標題為「我可以使用 Google Workspace 帳戶使用 Antigravity 嗎？」的區段

是的。Google Workspace 訂閱不包含 Antigravity 用量、更高的速率 限制或 AI 點數——即使貴組織訂閱了具 Gemini 功能的 Workspace 方案。 取而代之，Workspace 組織可透過兩種方式取得 Antigravity， 無需 Google Cloud 專案：

- **[Gemini Team 方案](/docs/teams)** *(最多 200 個席位，任何團隊或企業無論是否使用 Google Workspace 均可使用）*: **Team Standard** 或 **Team Premium** (5 倍用量），每位使用者的用量與 Gemini 代理共用（請參閱 [方案與定價](/pricing?tab=business)). 該 [Antigravity 服務條款](/terms) 治理用量，且預設情況下，您的公司資料不會用於訓練 AI 模型。
- **[隨用隨付](/docs/workspace#set-up-pay-as-you-go)** *(不需要席位授權、無席位上限；需要 Google Workspace 帳戶）*：Workspace 超級管理員開啟 **pay-as-you-go** 並購買共用的 **預付點數** 於 [Gemini Admin Console](https://gemini.admin.google.com) 讓開發者可使用其 `@yourcompany.com` 以下所屬的帳戶 [Antigravity 服務條款](/terms).

需要超過 200 個席次、區域資料落地（`us` 或 `eu`), API 金鑰，或共用的每席位配額也可連接 [Google Cloud 專案](/docs/gemini-api) 或部署 [Gemini 企業版](/docs/enterprise)。設定與登入 步驟請參閱 [Google Workspace 帳號](/docs/workspace).

## Google Workspace 使用者可在哪裡找到更多資訊？

標題為「Google Workspace 使用者可在哪裡找到其他資訊？」的區段

如需 Workspace 專屬常見問題（包括資格、管理員設定與\n方案管理），請造訪 [Google Workspace 說明中心](https://knowledge.workspace.google.com/admin/generative-ai/gemini-for-business/set-up-antigravity).

## 為什麼我無法使用企業帳戶登入？

標題為「Why can’t I sign in with my enterprise account?」的章節

如果你透過 Gemini Enterprise 訂閱使用 Antigravity，你的 組織管理員必須先授予你的帳戶存取權，你才能登入。如果登入失敗，請檢查下列項目：

- **商務或企業方案**：使用以下方式登入 **使用 Google 繼續** 使用您的工作帳戶（或 **使用企業 SSO (Workforce Identity Federation)**). 您的管理員必須為您指派 **Gemini 企業版** 或 **[Gemini Team 方案](/docs/teams)** 授權（或啟用 [Google Workspace pay-as-you-go](/docs/workspace#set-up-pay-as-you-go) 並使用 預付額度）。若 **找不到方案** 出現在 **選取方案**，選取 **透過我的組織取得存取權** 或聯絡管理員。
- **AI 開發人員工具**: AI 開發者工具在 Gemini Enterprise 中可能預設為 關閉。您的管理員必須為您訂閱佈建所在的區域將其開啟.
- **身分**: 如果您的電子郵件地址存在於多個身分 提供者之下，請使用與您的 Gemini Enterprise 授權相符的身分登入.
- **產品**：企業與商業登入可在 Antigravity App、 Antigravity CLI 與 Antigravity IDE 擴充功能中使用。 **[Gemini Team 方案](/docs/teams)** 也支援 **[遠端控制](/docs/remote-control)** 和 **[遠端代理](/docs/remote-agents)** 在網路上（當管理員啟用時） 。Antigravity Web 不支援 **Gemini 企業版** 帳戶，而獨立的消費者版 Antigravity IDE 僅限個人 Google 帳戶。

如果你的組織使用 Google Workspace 但未使用 Gemini Enterprise，請參閱 [Google Workspace 帳號](/docs/workspace) 改為上述方式。如需 Gemini Enterprise 設定步驟與更多疑難排解資訊，請參閱 [企業疑難排解](/docs/business/troubleshooting#common-sign-in-and-license-issues).

## 如何用工作帳戶存取第三方模型？

標題為「如何使用工作帳戶存取第三方模型？」的區段

為 **工作與商務帳戶** (Google Workspace、Gemini Team 方案、Gemini Enterprise 與 Google Cloud），Claude 等第三方合作夥伴模型不包含在免費層級或 **Gemini Team 方案** 基本配額。您的組織 必須採用 **已啟用隨用隨付的方案**:

- **Google Workspace（無論是否具備 Gemini Team 方案）**：您的管理員開啟 **隨用隨付** 並在以下新增預付額度 [Gemini Admin Console](https://gemini.admin.google.com) (**用量 & 花費**), 然後在以下項目下啟用第三方模型： **開發人員工具 > Antigravity** （請參閱 [Google Workspace 帳號](/docs/workspace#set-up-pay-as-you-go)). 用量直接從您組織的預付額度餘額計費。
- **獨立的 Gemini Team 方案（Team Standard 或 Team Premium）**：基本方案配額僅涵蓋 Google Gemini 模型。若要解鎖第三方模型，您的管理員須 啟用 **隨用隨付** 使用預付額度，位於 [Gemini Admin Console](https://gemini.admin.google.com) （請參閱 [Gemini Team 方案](/docs/teams)). 隨用隨付與第三方模型 在免費試用期間無法使用。
- **Google Cloud 與 Gemini Enterprise**：將 Antigravity 連接到符合資格且已啟用隨用隨付的 Google Cloud 帳單專案（請參閱 [Gemini Enterprise 方案](/docs/enterprise) 或 [Gemini API](/docs/gemini-api)). 對於在 Gemini Admin Console 中管理的 Gemini Enterprise，管理員可啟用第三方模型，並在可用時接受 Google Cloud 第三方模型條款。

## 為何我的年齡尚未驗證？

「為何我的年齡未驗證？」章節

目前，Antigravity 不開放給未滿 18 歲的使用者。若您符合最低年齡要求，您可以 [驗證你的年齡](https://myaccount.google.com/age-verification) 繼續使用 Antigravity。

## Google Antigravity 的地理可用性為何？

「Google Antigravity 的地理可用性為何？」章節

Google Antigravity 目前支援以下國家與地區。若您不在其中任一國家或地區，目前無法使用 Google Antigravity：

美洲（51 個國家與地區） 美屬薩摩亞 安圭拉 安地卡及巴布達 阿根廷 阿魯巴 巴哈馬 巴貝多 貝里斯 百慕達 玻利維亞 巴西 英屬維京群島 加拿大 荷蘭加勒比區 開曼群島 智利 哥倫比亞 哥斯大黎加 古拉索 多米尼克 多明尼加共和國 厄瓜多 薩爾瓦多 福克蘭群島 格陵蘭 格瑞那達 瓜地馬拉 蓋亞那 海地 宏都拉斯 牙買加 墨西哥 蒙哲臘 尼加拉瓜 巴拿馬 巴拉圭 秘魯 波多黎各 聖巴泰勒米 聖克里斯多福及尼維斯 聖露西亞 聖皮耶與密克隆 聖文森及格瑞那丁 南喬治亞島 蘇利南 千里達及托巴哥 特克斯和凱科斯群島 美國 烏拉圭 美屬維京群島 委內瑞拉

歐洲（47 個國家與地區） 阿爾巴尼亞 亞美尼亞 奧地利 亞塞拜然 比利時 波士尼亞與赫塞哥維納 保加利亞 克羅埃西亞 賽普勒斯 捷克 丹麥 愛沙尼亞 法羅群島 芬蘭 法國 喬治亞 德國 直布羅陀 希臘 根西島 匈牙利 冰島 愛爾蘭 曼島 義大利 澤西島 科索沃 拉脫維亞 列支敦斯登 立陶宛 盧森堡 馬爾他 蒙特內哥羅 荷蘭 北馬其頓 挪威 波蘭 葡萄牙 羅馬尼亞 塞爾維亞 斯洛伐克 斯洛維尼亞 西班牙 瑞典 瑞士 烏克蘭（支援的領土） 英國

非洲（56 個國家與地區） 阿爾及利亞 安哥拉 貝南 波札那 布吉納法索 蒲隆地 維德角 喀麥隆 中非共和國 查德 葛摩 象牙海岸 剛果民主共和國 吉布地 埃及 赤道幾內亞 厄利垂亞 史瓦帝尼 衣索比亞 加彭 甘比亞 迦納 幾內亞 幾內亞比索 肯亞 賴索托 賴比瑞亞 利比亞 馬達加斯加 馬拉威 馬利 茅利塔尼亞 模里西斯 摩洛哥 莫三比克 納米比亞 尼日 奈及利亞 剛果共和國 盧安達 聖赫倫那 聖多美普林西比 塞內加爾 塞席爾 獅子山 索馬利亞 南非 南蘇丹 蘇丹 坦尚尼亞 多哥 突尼西亞 烏干達 西撒哈拉 尚比亞 辛巴威

亞洲（44 個國家與地區） 巴林 孟加拉 不丹 英屬印度洋領地 汶萊 柬埔寨 聖誕島 科科斯（基林）群島 香港 印度 印尼 伊拉克 以色列 日本 約旦 哈薩克 科威特 吉爾吉斯 寮國 黎巴嫩 澳門 馬來西亞 馬爾地夫 蒙古 尼泊爾 阿曼 巴基斯坦 巴勒斯坦 菲律賓 卡達 沙烏地阿拉伯 新加坡 南韓 斯里蘭卡 台灣 塔吉克 泰國 東帝汶 土耳其 土庫曼 阿拉伯聯合大公國 烏茲別克 越南 葉門

大洋洲與南極洲（27 個國家與地區） 南極洲 澳洲 庫克群島 斐濟 關島 赫德島 吉里巴斯 馬紹爾群島 密克羅尼西亞 諾魯 新喀里多尼亞 紐西蘭 紐埃 諾福克島 北馬里亞納群島 帛琉 巴布亞紐幾內亞 皮特凱恩群島 薩摩亞 索羅門群島 托克勞 東加 吐瓦魯 美國外島 萬那杜 瓦利斯和富圖納

## 為何我不符合 Google One AI 方案的資格？

「為何我不符合 Google One AI 方案資格？」章節

下列地區目前無法使用 Google One AI 方案：

- 南極洲
- 汶萊
- 荷蘭加勒比區
- 古拉索
- 剛果民主共和國
- 史瓦帝尼
- 福克蘭群島（馬爾維納斯群島）
- 法羅群島
- 格陵蘭
- 根西島
- 赫德島和麥克唐納群島
- 曼島
- 澤西島
- 科索沃
- 蒙特內哥羅
- 新喀里多尼亞
- 皮特凱恩群島
- 剛果共和國
- 聖巴泰勒米
- 聖赫倫那、阿森松與崔斯坦達庫尼亞
- 聖克里斯多福及尼維斯
- 聖文森及格瑞那丁
- 聖多美普林西比
- 南喬治亞島與南桑威奇群島
- 南蘇丹
- 蘇丹
- 甘比亞
- 土耳其
- 美國本土外小島嶼
- 美屬維京群島
- 瓦利斯和富圖納

## Google Antigravity 對資料收集的立場為何？

「Google Antigravity 對資料收集的立場為何？」章節

請參閱 [服務條款](/terms)。您可隨時從…選擇退出資料收集 **設定** 面板。

## 如何使用 Google Cloud 專案登入？

「如何使用 Google Cloud 專案登入？」章節

若要使用自己的 Google Cloud 專案按權杖付費，請參閱 [隨用隨付](/docs/gemini-api)。 如要使用 Gemini Enterprise 授權登入，請依照 [Gemini Enterprise 方案](/docs/enterprise).

## 如何取得支援？

「如何取得支援？」章節

查看我們的社群： [支援頁面](/support).

## 如何提交法律通知或監管詢問？

「如何提交法律通知或法規詢問？」章節

若要提交法律通知、法規查詢，或依據適用地方法律檢舉內容，請使用 Google 的 [法律問題排解員](https://support.google.com/legal/troubleshooter/1114905?hl=en#ts=1115658).

## 模型的速率限制為何？

「模型的速率限制為何？」章節

請參閱 [方案](/docs/plans) 更多詳細資訊的文件。

## 如何升級至付費 Google AI 方案？

「如何升級至付費 Google AI 方案？」章節

付費 **Google AI Pro** 和 **Google AI Ultra** 訂閱適用於個人 `@gmail.com` 僅限消費者帳戶（非 Google Workspace 或企業帳戶——工作帳戶請參閱 [商務方案與定價](/pricing?tab=business)). 它們包含更高的配額權利與額外的前沿模型，這些可能不包含在免費試用中（請參閱 [方案](/docs/plans) 以取得詳細資訊）。若要升級：

- **免費或 Google AI Plus 使用者**：訂閱付費 **Google AI Pro** 或 **Google AI Ultra** 計畫於 [Google One](https://one.google.com/ai).
- **Google AI Pro 試用使用者**: [提交取消試用的請求](https://one.google.com/support) 並切換到付費 **Google AI Pro** 計畫，或直接升級至付費 **Google AI Ultra** 計畫於 [Google One](https://one.google.com/ai)。對於透過第三方合作夥伴、Pixel Pass 或 Google Fi 的會籍， [了解如何管理第三方訂閱](https://support.google.com/googleone/answer/15801606).

## 我可以將第三方軟體（例如 Hermes、OpenClaw、OpenCode 或 Claude Code）與我的 Antigravity 帳號搭配使用嗎？

標題為“我可以將第三方軟體（例如 Hermes、OpenClaw、OpenCode 或 Claude Code）與我的 Antigravity 帳戶搭配使用嗎？”的章節

A **Google AI Ultra** 方案可獨立於你的 Antigravity 登入使用，在參與的第三方 App（如 Hermes、OpenClaw、OpenCode 等）中，於使用 Google 登入時進行 Gemini 推論。若要了解如何操作，請參閱 [在參與的 App 中使用 Google AI Ultra 方案](https://aistudio.google.com/docs/google-ai-plan-in-other-apps)。如果你沒有 Google AI Ultra 方案，你可以在以下位置訂閱 [Google One](https://one.google.com/ai)，或使用以下方式直接連線至 Gemini 模型 [Gemini API 金鑰](https://aistudio.google.com/apikey) 來自 Google AI Studio 或 Gemini Platform API。

根據我們的 [服務條款](/terms)，您不得在官方 Antigravity 執行階段以外的第三方軟體、工具或服務中，直接使用 Antigravity 授權或憑證（例如 OAuth 權杖）。您也不得修改或繞過 Antigravity 執行階段、將 Antigravity 框架改作外部代理迴圈或推論後端的原始模型代理，或跨多名使用者分享、共用或轉售個別授權。

透過支援的介面執行未經修改的 Antigravity 執行環境是允許的，包括使用第三方 UI 包裝（例如透過 [代理用戶端通訊協定](/docs/cli/acp)），從另一個框架將其作為工具或子代理呼叫，或在以下環境中使用 Antigravity CLI [無頭模式](/docs/cli/headless)，或透過支援的自訂與擴充機制進行設定（例如自訂代理、 [MCP 伺服器](/docs/mcp), [技能](/docs/skills), [規則](/docs/rules), [掛鉤](/docs/hooks), [外掛](/docs/plugins)，或支援的提示詞擴充功能）。

違規可能導致你的 Antigravity 存取權被暫停，並有申訴恢復的途徑，且不會影響你更廣泛的 Google 帳戶。

## 我可以從另一個框架使用 Antigravity CLI 無頭模式，或共用帳戶嗎？

標題為「Can I use Antigravity CLI headless mode from another harness or share accounts?」的章節

是的，在以下環境中執行未修改的 Antigravity CLI [無頭模式](/docs/cli/headless) (`agy -p`）—包括從另一個框架將其作為工具或子代理呼叫—均在我們的以下規範下獲得允許 [服務條款](/terms)。不過，將 Antigravity 框架改作外部代理迴圈的原始模型代理，或跨多名使用者分享、共用或轉售個別授權，均不被允許。

## Google Antigravity 支援哪些程式語言與架構？

標題為「Google Antigravity 支援哪些程式語言與架構？」的章節

Google Antigravity 支援 Antigravity App、Antigravity CLI、Antigravity IDE 與 中的任何公開文字型程式語言或框架 [Antigravity IDE 擴充功能](/docs/ide/extensions)。Antigravity IDE 不 包含內建瀏覽器。

- Angular
- C
- C++
- C#
- COBOL
- Dart
- FORTRAN
- Go
- Java
- JavaScript
- Kotlin
- Node
- PHP
- PL/I
- Python
- React
- Ruby
- Rust
- 春季
- SQL 與資料庫程序語言，例如 PL/SQL 與 T-SQL
- Swift / Objective-C
- TypeScript
- Visual Basic / VB.NET

## Google Antigravity 目前支援 worktree 嗎？

「Google Antigravity 目前是否支援工作樹？」章節

是，您可以在 Antigravity 應用程式中使用 worktree。

## 當我的電腦進入睡眠時會發生什麼事？

「當我的電腦進入睡眠時會發生什麼事？」章節

代理執行時，Antigravity 會防止您的電腦進入睡眠。

上一個
CLI AI 點數

下一步
App 疑難排解

您的下載已開始您如何得知我們？請選一個。這有助於我們接觸更多像您一樣的人。感謝您讓我們知道！
