導覽
2-0
Antigravity 應用程式
功能
導覽 Antigravity App 功能
Antigravity 應用程式
IDE 擴充功能
Antigravity IDE
適用於：
Antigravity 應用程式
IDE 擴充功能
Antigravity IDE
# 導覽

「導覽」章節

導覽是 Markdown [產出物](/docs/artifacts) (`walkthrough.md`），由代理在完成並驗證任務後撰寫。它會摘要變更了什麼、檢查了什麼，以及驗證產出了什麼，讓你無需即時跟隨對話的每一步即可檢視結果。

## 導覽包含什麼

標題為「導覽包含什麼」的區段

導覽通常涵蓋四個方面：

- **摘要**：簡要概述任務完成了什麼，以及工作區的結果狀態。
- **所做的變更**：依檔案或功能領域分組的關鍵編輯，附有可點選的連結，連到建立或修改的檔案與行號範圍。
- **測試了什麼**：代理執行過的測試、邊界案例、手動檢查或瀏覽器流程。
- **驗證結果**：代理實際執行的驗證指令及其觀察到的輸出，例如測試通過／失敗摘要、建置輸出，或 UI 變更的內嵌螢幕截圖與錄影。

版面與標題並非固定。代理會依任務調整結構——例如在專注的程式碼變更中，把測試筆記併入修改檔案清單；省略不適用的區段；或將視覺或研究導覽圍繞畫面、圖表與重點說明來組織。

![在 Antigravity App 側邊面板中開啟的導覽，包含 GET /v1/bookmarks/ 端點的「所做的變更」和「驗證結果」區段，包括 5 項測試通過的 npm 測試輸出，顯示在產生它的對話旁邊](/assets/image/docs/artifacts/artifact-walkthrough.png)

## 導覽何時建立或更新

標題為「導覽何時建立或更新」的區段

- **任務完成後**：代理會在 `walkthrough.md` 完成實作與驗證任務後建立它。當你以 [`/plan`](/docs/plan)規劃時，在驗證後產生導覽是工作流程的一部分；你也可以在任何多步驟任務後要求代理撰寫一份。
- **後續工作期間**：當你在同一對話中要求相關的後續編輯或額外檢查時，代理會更新現有的 `walkthrough.md` ，而不是建立第二個導覽檔案。
- **在哪裡開啟**：點選對話中的 **導覽** 卡片，或選取 **導覽** 下方 **產出物** 於 [總覽面板](/docs/side-panel#the-overview-panel) ，在側邊面板分頁中開啟它。在 Antigravity CLI 中，執行 [`/artifact`](/docs/cli/artifacts) （或按下 Ctrl + R）開啟 `walkthrough.md` ，在終端機產出物檢視器中開啟。

## 螢幕截圖與錄影

標題為「螢幕截圖與錄影」的區段

對於瀏覽器與 UI 任務，代理可以直接在導覽中內嵌螢幕截圖——以及可用時的錄影——讓你能將視覺變更與程式碼及測試輸出一起驗證：

- **搭配 `/plan`**：當你以 [`/plan`](/docs/plan)規劃時，代理會被指示在導覽中內嵌螢幕截圖，以及可用時的錄影，以展示 UI 變更與使用者流程。
- **依要求**：在任何對話中，要求代理在瀏覽器中驗證頁面，並將它建置或檢查內容的螢幕截圖內嵌到導覽中。
- **媒體如何內嵌**：代理會將每張圖片或影片錄影儲存或複製到對話的產出物目錄，並在 `walkthrough.md` 中以 Markdown 媒體語法連結它，於 Antigravity App 側邊面板中內嵌呈現。錄影是否可用取決於你的瀏覽器後端，以及瀏覽器子代理是否與頁面互動過；請參閱 [瀏覽器使用](/docs/browser#compare-browser-modes-across-surfaces) 和 [螢幕截圖](/docs/screenshots) 以取得詳細資訊。

![標題為 "Google Antigravity Homepage Walkthrough" 的導覽，在 Antigravity App 中開啟，內嵌 antigravity.google 首頁主圖的瀏覽器螢幕截圖，標題為 "Google Antigravity Homepage Hero"，附上摘要主圖區段的備註，以及「Key Features & Platform Surfaces」區段的開頭](/assets/image/docs/artifacts/artifact-walkthrough-browser-2-29.png)

## 要求更多或不同的證據

標題為「要求更多或不同的證據」的區段

與 [實作計畫](/docs/implementation-plan)不同，導覽是資訊性摘要，而非阻擋式的審查關卡——它的卡片不會以 **繼續** 按鈕暫停執行（且在 Antigravity CLI 的 `/artifact` 選擇器中， `walkthrough.md` 不需要核准或拒絕的決定）。當你想要更強的證明、遺漏的邊界案例或不同的證據時，請在導覽上留下內嵌留言，或以工作區規則設定常駐期望。

### 在導覽上留言

標題為「在導覽上留言」的區段

使用內嵌產出物留言，要求針對導覽中某段文字的特定後續檢查：

1. 開啟 **導覽** ，位於側邊面板中。
2. 反白你想展開的行或區段（例如 **驗證結果** 區塊），然後點選 **留言** （或按下 c).
3. 輸入你想要的額外證據，然後點選 **新增評論**: `Add a test for an expired API key returning 401 and include the updated npm test output here.`
4. 你待送出的留言會以標籤（例如 **1 則留言**）形式出現在訊息框上方。傳送一則後續訊息——例如 `Address the comment and update the walkthrough.`——代理就會執行額外檢查並重新整理 `walkthrough.md`.

如需顯示內嵌產出物留言如何附加到下一則訊息的螢幕截圖，請參閱 [實作計畫](/docs/implementation-plan).

### 以工作區規則要求特定證據

標題為「以工作區規則要求特定證據」的區段

如果你的團隊期望每個任務都有相同的驗證證明，請建立 [工作區規則](/docs/rules) 下方 `.agents/rules/` ，讓代理自動遵循你的檢查清單，無需提醒。

例如，儲存 `.agents/rules/walkthrough-evidence.md` 並附上 YAML 前置內容：

```
---
trigger: model_decision
description: "Apply whenever creating or updating a walkthrough artifact after completing a task."
---

# Walkthrough verification evidence

Whenever you create or update a walkthrough, include:

- The exact test, lint, and build commands you ran along with their pass/fail summary.
- At least one edge-case check covering invalid input or an empty state.
- Desktop and 390px mobile screenshots embedded directly in the walkthrough for any UI change.
- A plain-language summary at the top for reviewers who aren't reading the code diff.
```

使用 `trigger: model_decision` 會在代理建立或更新導覽時依需求載入規則。若要改為將指示注入每一輪，請設定 `trigger: always_on` 或直接將檢查清單新增到 `AGENTS.md`.

## 閱讀導覽

標題為「閱讀導覽」的區段

導覽的設計即使你不寫程式碼也能閱讀——例如，如果你是檢視已完成任務的產品設計師、產品經理或財務經理：

- **從摘要開始**：在查看細節之前，先確認頂部區段描述的是你要求的結果。
- **檢視內嵌視覺內容**：內嵌檢視螢幕截圖、圖表與錄影，以確認版面、文案或數字，無需在本機執行應用程式。
- **掃描驗證結果的通過或失敗**：查看驗證輸出（例如 `tests 5 | pass 5 | fail 0`），了解實際檢查了什麼。你不需要閱讀 **審查** 分頁中的程式碼差異——如果某個情境或數字看起來未經驗證，請反白該區段，並以淺白語言留下內嵌留言，要求代理確認。

## 相關頁面

標題為「相關頁面」的章節

- [產出物](/docs/artifacts)：跨介面的計畫、導覽、差異與媒體產出物總覽。
- [實作計畫](/docs/implementation-plan)：在代理編輯檔案之前，檢視計畫並留言。
- [計畫（`/plan`)](/docs/plan)：使用結構化規劃，在實作前產生計畫，並在之後產生導覽。
- [規則](/docs/rules)：撰寫持續性的工作區與全域指示，使用 `.agents/rules/*.md` 或 `AGENTS.md`.
- [螢幕截圖](/docs/screenshots)：將瀏覽器螢幕截圖儲存為產出物，並留下區域留言。

上一個
實作計畫

下一步
視覺螢幕擷取畫面

您的下載已開始您如何得知我們？請選一個。這有助於我們接觸更多像您一樣的人。感謝您讓我們知道！
