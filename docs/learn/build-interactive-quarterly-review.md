建置互動式季度回顧中心
2-0
Antigravity 應用程式
學習
建置互動式季度回顧中心 Antigravity App 學習
Antigravity 應用程式
適用於：
Antigravity 應用程式
# 建置互動式季度回顧中心

標題為「建立互動式季度審查中心」的區段

建置可點按的 4 分頁 **季度審查中心** 直接在 Antigravity App 側邊面板中使用以下官方 Google Workspace 外掛程式 [市集](/docs/marketplace), [`/generative_ui`](/docs/commands/generative-ui)， 與 [`/learn`](/docs/commands/learn)。工作流程從 Google Sheets 擷取指標，從 Google Drive 取得上下文（`@drive`), 以及來自 Gmail 的領導階層問題，標記偏離軌道的指標並附上儲存格層級引用，讓隊友即時篩選 客戶引言，並在 Gmail 中準備未寄出的預讀草稿。

互動式季度檢討 Hub 導覽：查看試算表、更新文件與電子郵件串如何流入 4 分頁 Q4 檢討 hub（如果你想先試用，附自動生成的範例檔案），設定 Knowledge Work 版面與 Google Workspace 外掛程式，使用 /generative_ui 執行 @drive，檢視已驗證的來源追蹤並依 ARR 影響篩選 Customer Voice 引言，使用 /learn 儲存格式規則，並準備未寄出的 Gmail 預讀草稿。影片有聲音。

---

## 開始之前

標題為「開始之前」的章節

| 需求 | 詳細資料 |
| --- | --- |
| **格式** | 單一起始提示詞 + `/learn` 格式化規則 + 未傳送的 Gmail 預讀草稿 |
| **Antigravity 介面** | [Antigravity 應用程式](/download) (`v2.39.0+` 建議）。CLI 使用者可改為產生獨立的 HTML 檔案，而非側邊面板小工具。 |
| **本機工具** | 無。不需要終端機指令、本機資料庫或外部圖表程式庫。 |
| **MCP 或外掛程式** | 官方 **Google 雲端硬碟**, **Google 試算表**，與 **Gmail** 外掛程式（一鍵從以下位置安裝： **外掛程式 > Marketplace**), 或讓起始提示詞自動產生逼真的範例檔案。 |

## 您將練習的內容

標題為「您將練習的內容」的章節

- **[提示與指示](/docs/learn/prompting)**：預先指定確切的來源 檔案、閾值規則（以紅色標示超過 5% 的未達標項目）、內嵌 SVG 圖表 限制，以及安全的自動產生範例備援。
- **[情境視窗與權杖](/docs/learn/context-and-tokens)**：透過外掛程式直接讀取 結構化的 Sheet 儲存格、Drive 文件與 Gmail 對話串，並搭配 `@drive` 而不是將原始表格貼到聊天中。
- **[AI 代理如何運作](/docs/learn/how-agents-work)**：將外掛程式工具 呼叫與沙箱化的以下項目配對 `/generative_ui` 輸出，並使用以下方式將一次性意見回饋轉化為 可重複使用的規則： `/learn`.
- **[驗證與防護機制](/docs/learn/verification-and-guardrails)**： 將確切的試算表儲存格參照附加到每個 KPI，並將對外 Gmail 訊息以未寄出草稿形式暫存於 **要求審查**.

---

## 逐步建置

標題為「逐步建置」的章節

若要從全新資料夾建置並自訂你的 Quarterly Review Hub，請遵循 以下步驟：

1. **選擇 Knowledge Work 版面配置並新增 Google Workspace 外掛程式：** [Antigravity 應用程式](#tab-panel-335)[Antigravity CLI](#tab-panel-336)開啟 **設定 > 一般 > 介面版面配置** 並選取 **知識工作** (可在個人 Google 帳戶上使用； **軟體工程** 也能運作）。 請確認 **權限預設** 設為 **要求審查** 讓外寄 電子郵件動作仍須經您核准。![Antigravity App 一般設定，顯示介面版面配置設為 Knowledge Work，權限預設集設為 Request Review](/assets/image/docs/learn/interface-layout-knowledge-work.png)接著，開啟 **外掛程式 > Marketplace** (標示為 **自訂項目** 在較早的 2.x 版面配置中），捲動至 **Google Workspace** 架，並新增 [Google 雲端硬碟](/docs/marketplace/?plugin=gdrive#browse-marketplace-plugins), [Google 試算表](/docs/marketplace/?plugin=gsheets#browse-marketplace-plugins)， 與 [Gmail](/docs/marketplace/?plugin=gmail#browse-marketplace-plugins)。 在系統提示時完成瀏覽器 OAuth 登入。從你同步的以下管理相同的 Google Workspace 外掛程式 **已安裝** 分頁 或 Marketplace，位於 `agy`。因為 `/generative_ui` 僅在 Antigravity App 中算繪互動式 側邊面板小工具；只有當您想要獨立的 `.html` 要在瀏覽器中開啟的檔案。
2. **建立一個新的資料夾並執行入門提示詞。** 請先確認新 資料夾是你的使用中專案： [Antigravity 應用程式](#tab-panel-337)[Antigravity CLI](#tab-panel-338)按一下 **新專案** 在左側邊欄中，選擇 **新增資料夾**, 建立一個 空的 `quarterly-review-hub` 資料夾，並按一下 **建立** （請參閱 [專案](/docs/projects)). 不需要終端機。在終端機中建立資料夾並啟動 `agy` 在其中：`mkdir quarterly-review-hub && cd quarterly-review-hub
agy` 按一下 **在應用程式中開啟** 於下方的卡片，或點選 **複製提示詞** 並將其貼上 至訊息方塊。交換 `"Fieldnote Q4 2026 Review"` 和 `"Q4 Review prep"` 用於您自己的資料夾與討論串名稱（按一下 **新增脈絡** (**+**) > **雲端硬碟** 或輸入 `@drive:` 直接選擇您的 Drive 資料夾或檔案，而不是輸入字面上的 `@drive` 文字），或保持 原樣，以在本機產生逼真的虛構 2026 年第四季範例封包 ： `Read my @drive folder "Fieldnote Q4 2026 Review" (KPI Tracker Sheet, Product Updates Doc, and Q1 Draft Priorities Doc) plus my Gmail thread "Q4 Review prep". If those files are not in my Drive or Gmail yet, generate a realistic fictional Q4 2026 sample packet locally first so I can test the workflow right away. Verify every Q4 metric against its exact source cell, flag any metric more than 5% off target in red, cluster customer feedback quotes by theme and ARR impact, and use /generative_ui to build a standalone interactive 4-tab Quarterly Review Hub (Executive Summary with clickable source citations, Metrics Explorer with region filters and inline SVG charts, Customer Voice with clickable theme bars, and Q1 Priorities with a preview of an unsent Gmail pre-read draft).` Hub 分頁Antigravity 會建置什麼**執行摘要**六張 KPI 計分卡，未達標超過 5% 時以紅旗標示，並附可點擊的 **Verified Source Trace** 將每個數字連結至其 Sheet 儲存格、Drive 文件與 Gmail 引文。**Metrics Explorer**區域篩選器與內嵌 SVG 趨勢圖，附虛線目標線，可在沙箱內順暢執行，無需外部圖表指令碼。**客戶心聲**依 ARR 與 pipeline 影響排名的主題長條；點擊任何長條可篩選逐字客戶引言，並附確切的 Sheet 列引用。**Q1 優先事項 & 草稿**可篩選的 Accelerate、Keep 與 Pause 看板，加上可收合的未寄出 Gmail 預讀草稿預覽。
3. **在側邊面板中探索互動式中心。** 點按對話中產生的 產出物卡片以開啟你的 **季度審查中心** 以 完整高度顯示於側邊面板（CLI 使用者：開啟已儲存的 `.html` 瀏覽器中的檔案）。 ![季度審查中心 Executive Summary 分頁，顯示六張 Q4 2026 KPI 卡片，選取 7-Day Self-Serve Onboarding 56.2%，及其 Verified Source Trace，引用 Google Sheets KPI Summary 儲存格 D4、一份 Drive 文件備註與一串 Gmail 準備郵件引言](/assets/image/docs/learn/build-interactive-quarterly-review-summary.webp) 檢查每個互動流程：  點按任何 KPI 計分卡（例如 **7 天自助式導入** 於 `56.2%`) 以檢查其 Sheet 儲存格、Drive 更新附註與 Gmail 回覆，位於 **Verified Source Trace**. 開啟 **Metrics Explorer**，切換指標（例如 **7 天導入 (%)** 對抗 `64.0%` 虛線目標線），並依區域篩選。 開啟 **客戶心聲** 並按一下主題列，例如 **導入 阻力** 篩選相符的逐字引文與 ARR 影響，並附 Sheet 列 引用。  ![季度審查中心 Customer Voice 分頁，選取 Onboarding Friction 主題列，篩選四則客戶原話引言，合計 $184K ARR，附精確的 Customer Feedback Log 列引用](/assets/image/docs/learn/build-interactive-quarterly-review-voice.webp)
4. **使用以下方式儲存團隊的審查風格 `/learn`.** 在同一對話中傳送一項簡短的格式 變更： `Put Net Revenue Retention first, keep executive summaries to 4 bullets max, and always flag misses over 5% in red.` Antigravity 更新 hub 後，使用以下為未來的 對話儲存那些偏好設定 [`/learn`](/docs/commands/learn) 快捷方式：  點按聊天底部的訊息框（**詢問任何事，@ 提及，/ 執行操作**) 並輸入 `/learn`. 選取 **了解** 從彈出的選單中（或按 Enter 以 將它插入訊息框），然後按下 Enter 再次將其像一般訊息一樣 傳送。  ![Knowledge Work 版面配置中的 Antigravity App，顯示在底部訊息框輸入 /learn，送出步驟 4 格式要求後，上方開啟了醒目提示的 learn 快捷列](/assets/image/docs/learn/build-interactive-quarterly-review-learn-menu.webp) Antigravity 建立一個 **學習提案** 先不變更任何設定 。按一下 **學習提案** 在側邊 面板中審查建議的規則，然後按一下 **繼續** 儲存它，讓 Antigravity 下一季使用相同的審查 風格。 ![Antigravity App 顯示已送出的 learn 訊息、附 Proceed 按鈕的 Learning Proposal 卡片，以及右側面板開啟的 Quarterly Review Style 規則提案](/assets/image/docs/learn/build-interactive-quarterly-review-learn-proposal.webp)
5. **暫存一封安全的 Gmail 預讀草稿。** 在同一 對話中要求 Antigravity 儲存未寄出的草稿： `Save a concise pre-read email as a draft in Gmail summarizing the top 3 Q1 decisions from our Q4 hub. Do not send it.` 若在以下項目下收到提示，請核准草稿動作 **要求審查**，然後在 Gmail 中檢查 或編輯訊息 **草稿** 傳送前先處理資料夾。如果 您正在嘗試該指南並使用自動產生的範例封包，且尚未 連結 Gmail 外掛程式，請要求 Antigravity 改為將預讀內容寫成 可直接複製的 Markdown 產出物。
6. **匯出該中心的離線副本。** 若要分享或封存 hub 的獨立 副本，請點擊 **更多動作** (`⋮`) 在產出物 面板頂部並選擇 **匯出產出物** (匯出的 HTML 檔案不包含 Antigravity App 的主題色彩，因此在 瀏覽器中開啟時外觀可能不同）。

---

## 為什麼 Google Workspace 外掛程式， `/generative_ui`，與 `/learn` 適合此建置

標題為「為什麼 Google Workspace 外掛程式、/generative_ui 與 /learn 適合此建構」的區段

- **可稽核的數字，而非過時的複製貼上**：季度檢討混合了 試算表總計、工程更新文件與遲到的電子郵件問題。透過外掛程式讀取 Google Sheets、Drive（`@drive`), 以及直接來自官方外掛程式的 Gmail，讓 每個標題數字都與其原始儲存格或訊息相連。
- **互動式分流勝過一整牆文字**：使用以下方式呈現讀數 `/generative_ui` 在您的 聊天串旁直接開啟支援淺色與深色主題的應用程式。審查者可直接點入偏離軌道的 KPI 或客戶主題， 而不必捲過靜態 Markdown 表格。
- **一次偏好設定跨季度持續有效**：正在執行 `/learn` 在 調整指標順序、紅旗門檻與條列上限後，立即將一次性 編輯轉化為常設團隊規則，而不必在下一季重複相同提示詞 。

---

## 為何這個提示詞有效

標題為「為什麼這個提示詞有效」的章節

起始提示詞中的三個細節讓 hub 在第一回合就保持可靠：

- **小工具沙箱的內嵌 SVG 圖表**：因為 `/generative_ui` 小工具 在隔離環境中執行、不使用外部 JavaScript 圖表 CDN，要求使用內嵌 SVG 圖表可避免空白畫布，並能與您目前的主題完美搭配。
- **自動產生的範例備援**：當 Drive 資料夾或電子郵件對話串遺失時，指示 Antigravity 產生 虛構的 2026 年第四季資料包，可讓 任何人在授予即時檔案存取權之前，執行並測試整個工作流程。
- **未傳送草稿防護欄**：明確要求未寄出的 Gmail 草稿，可與以下項目 搭配 **要求審查** 權限預設，讓利害關係人電子郵件一律 等待人工檢查。

---

## 打造專屬體驗

標題為「讓它成為您的專屬工具」的章節

你的 hub 開啟後，將下方任何後續提示詞貼到同一 對話中，或按一下 **在應用程式中開啟** 當該專案處於作用中時：

### 下一季假設預測滑桿（快速調整）

標題為「假設情境下季預測滑桿（快速調整）」的區段

```
Update the Metrics Explorer tab in my Quarterly Review Hub to add two interactive sliders for next quarter's customer retention rate and new deal volume, and recalculate the projected Q1 revenue bar live as I drag them.
```

### Google Slides 中的六頁領導階層簡報（快速調整）

標題為「Google Slides 中的六頁領導階層簡報（快速調整）」的區段

```
Using the Google Slides plugin, turn this Quarterly Review Hub into a clean 6-slide leadership presentation with speaker notes covering executive summary, off-track KPIs, customer voice themes, and the 3 Q1 decisions.
```

### 每週一 pulse 檢查，使用 /automation（中級）

標題為「使用 /automation 的每週一脈動檢查（中級）」的區段

```
Use /automation every Monday at 9am to check my @drive KPI Tracker Sheet and update a short weekly pulse summary highlighting any metric that drifted more than 5% from target.
```

---

## 疑難排解

「疑難排解」章節

- **互動式小工具未出現在 CLI 中**: `/generative_ui` 僅在 Antigravity App 中算繪 。請 Antigravity CLI 將中樞寫成 獨立的 `q4-quarterly-review-hub.html` 檔案並在瀏覽器中開啟，或 在 Antigravity App 中開啟專案。
- **有人編輯試算表後數字看起來過時**: `/generative_ui` 小工具 是時間點快照。請 Antigravity 在對話中重新讀取 您的 `@drive` Sheet，並在來源資料變更時重新整理小工具。
- **否 `Plugins` 左側邊欄中的標籤**：較早的 2.x 版本將該 項目標示為 **自訂項目**。開啟 **自訂 > Marketplace** 安裝 相同的 Google Workspace 外掛程式。
- **找不到 Google Drive 資料夾或 Gmail 討論串**：確認您已完成三個外掛程式的 瀏覽器 OAuth 提示，並檢查確切的資料夾或 主旨拼寫。若要立即在沒有即時檔案的情況下測試，請讓入門 提示詞自動在本機產生一份逼真的虛構 2026 年第四季範例資料包。
- **希望每週 pulse 在重新啟動後持續存在**：使用 [`/automation`](/docs/commands/automation) (如第三個混搭所示），用於 定期背景執行，而非 `/schedule`，它只會在 使用中的工作階段內執行。

---

## 後續步驟

「後續步驟」章節

功能指南Generative UI（/generative_ui）了解內嵌與側邊面板互動小工具如何運作，包括沙箱、主題與匯出選項。

擴充功能外掛程式市集瀏覽並安裝 Antigravity 中的官方 Google Workspace 與合作夥伴外掛程式。

功能指南Learn 指令（/learn）自動將重複意見與團隊格式偏好轉化為已儲存的 Rules。

工作流程自動化（/automation）執行跨工作階段與 App 重新啟動持續存在的定期背景檢查。

上一個
從雜亂檔案草擬上市簡報

您的下載已開始您如何得知我們？請選一個。這有助於我們接觸更多像您一樣的人。感謝您讓我們知道！
