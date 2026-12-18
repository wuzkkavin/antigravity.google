建立 3D 立體彈出海報工作室
2-0
Antigravity 應用程式
學習
建立 3D 立體彈出海報工作室 Antigravity App 學習
Antigravity 應用程式
Antigravity CLI
適用於：
Antigravity 應用程式
Antigravity CLI
# 建立 3D 立體彈出海報工作室

標題為“建置 3D 立體彈出海報工作室”的章節

建立一個 **3D Pop-Out Poster Studio** 從空資料夾使用 [`/rewind`](/docs/cli/conversations#rewinding-a-conversation-with-rewind) （或 **復原** 在 Antigravity App 中）， [`/btw`](/docs/commands/btw)，與 [`/copy`](/docs/cli/reference)。由以下項目提供支援 [Nano Banana 3](/blog/nano-banana-3) ([Google DeepMind 發表](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/) 和 [Gemini API 圖片生成指南](https://ai.google.dev/gemini-api/docs/image-generation))， 工作室會將平面海報拆成四個浮動的 3D 圖層，你可以傾斜、 重新打光、一次編輯一個圖層，並儲存為獨立的 3D 網頁卡片。

3D Pop-Out Poster Studio 導覽：從一張平面京都海報開始，展開為四個可編輯的 3D 圖層，以單一提示詞建置並測試工作室，測試霓虹 CRT 故障濾鏡，並以 /rewind 將檔案與聊天都快速還原至乾淨的 Iteration 1，以 /btw 與 /copy btw 草擬 Layer 2 柴犬替換提示詞，切換至 Moonlit Mist，並儲存可分享的 3D 網頁卡片。影片有聲音。

---

## 開始之前

標題為「開始之前」的章節

| 需求 | 詳細資料 |
| --- | --- |
| **格式** | 單一起始提示詞 + `/rewind` 視覺實驗 + `/btw` 和 `/copy btw` 圖層編輯 |
| **Antigravity 介面** | [Antigravity 應用程式](/download) 或 Antigravity CLI（`agy`) |
| **本機工具** | Node.js `22+` （針對內建的 `http`, `fetch`，與 `node --test`)。無需外部 npm 套件。 |
| **API 金鑰（選填）** | A `GEMINI_API_KEY` 來自 Google AI Studio（已啟用 API 計費），若你想要即時的 `gemini-nano-banana-3` 在你自己的海報上進行圖層拆分與圖層編輯。隨附的 Kyoto 範例無需 API 金鑰即可運作。 |
| **MCP 或外掛程式** | 無。開箱即可使用，不需要額外的 MCP 設定。 |

## 您將練習的內容

標題為「您將練習的內容」的章節

- **[提示與指示](/docs/learn/prompting)**：指定確切的 API 承載內容限制 (`v1beta/interactions`，不透明背景 Layer 0、 透明鏤空 Layer 1 至 3）、loopback 繫結，以及內建範例 備援方案，皆事先備妥。
- **[情境視窗與權杖](/docs/learn/context-and-tokens)**：透過以下方式，讓 創意死路不占用目前使用的上下文 `/rewind` （或 **復原**) 並 將側邊提示詞卸載至 `/btw`.
- **[AI 代理如何運作](/docs/learn/how-agents-work)**：將快速的創意 實驗與乾淨的檔案及聊天還原結合，而不是在已拒絕的 視覺編輯上打補丁。
- **[驗證與防護機制](/docs/learn/verification-and-guardrails)**： 使用零相依性的以下項目，檢查請求承載內容、圖層擷取、HTML 跳脫處理的網頁卡片匯出與 CSP 標頭 `node --test` 在花費 API 呼叫之前提高覆蓋率。

---

## 逐步建置

標題為「逐步建置」的章節

若要從零開始建置與自訂 3D Pop-Out Poster Studio，請執行 以下步驟：

1. **建立空的專案資料夾** 名為 `popout-poster-studio` 並在 Antigravity 中開啟它 ： [Antigravity 應用程式](#tab-panel-327)[Antigravity CLI](#tab-panel-328)建立空的 `popout-poster-studio` 使用 Finder、File Explorer 或 資料夾選擇器選擇資料夾，然後在以下位置將其開啟為新專案 **Antigravity 應用程式**： 點擊 **新專案** 左側邊欄中的圖示，點擊 **新增資料夾** 以 選取 `popout-poster-studio`，並按一下 **建立** （請參閱 [專案](/docs/projects)).在終端機中建立並進入資料夾：`mkdir popout-poster-studio && cd popout-poster-studio`然後啟動 `agy` 在其中：`agy`
2. **執行起始提示詞。** 請確認 `popout-poster-studio` 是您作用中的 專案。點選 **在應用程式中開啟** 於下方的卡片，或點選 **複製 提示詞** 並將其貼到您的工作區編輯器中，或 `agy`: `Build a 3D Pop-Out Poster Studio in this folder with zero-dependency Node.js 22+ (ESM) and plain HTML/CSS/JS:
1) src/nanoBananaClient.mjs calling gemini-nano-banana-3 on the v1beta Interactions API (/v1beta/interactions) to split a flat poster into 4 PNG layers (Layer 0 opaque background, Layers 1-3 transparent cutouts) and edit one layer in place using GEMINI_API_KEY;
2) server.mjs on 127.0.0.1:4180 with CSP headers, /api/health, /api/samples, /api/decompose, /api/edit-layer, and /api/export-html;
3) a dark gallery browser UI with mouse-tilted 3D depth, Flat 2D Original, Spread 3D Layers, Edit Any Layer (with an editable swap prompt box, Edit Layer Live button, and bundled zero-key Calico Cat / Shiba Inu Layer 2 sample preview), Warm Lantern / Moonlit Mist / Studio Print lighting, layer toggles, and Save Web Card export;
4) a bundled 4-layer Kyoto sample poster (plus the Shiba Inu Layer 2 variant) for zero-key preview and node:test unit tests.
Run npm test and confirm everything passes.` Studio 模組Antigravity 會建置什麼**`src/nanoBananaClient.mjs`**目標 `gemini-nano-banana-3` 於 `/v1beta/interactions` 而不強迫 `background: "transparent"` 進行圖層拆分，讓 Layer 0 保持為不透明背景，Layer 1 到 3 傳回透明 PNG 去背圖。**`server.mjs` (`127.0.0.1:4180`)**具備嚴格 CSP 標頭的回送靜態與 API 伺服器， `/api/health`, `/api/samples`, `/api/decompose`, `/api/edit-layer`，與 `/api/export-html`.**瀏覽器圖庫 UI & 測試**流暢的 3D 滑鼠傾斜， **平面 2D 原圖**, **展開 3D 圖層**, **編輯任一圖層** (包括內建的 Calico Cat 與 Shiba Inu Layer 2 預覽)、三種照明預設， **儲存 Web Card**，與 `node --test` 覆蓋率。
3. **嘗試大膽的視覺實驗，並乾淨地復原。** 等乾淨的 Iteration 1 執行後，用這則後續提示詞測試醒目的視覺變更： `Add a loud neon CRT scanline glitch filter over the whole poster.` 當 Iteration 2 讓你的海報過於強烈時，直接復原至乾淨的 Iteration 1，讓被拒絕的視覺編輯同時離開你的檔案與作用中的 上下文： [Antigravity 應用程式](#tab-panel-329)[Antigravity CLI](#tab-panel-330)懸停 **故障那一輪** 在對話中，點擊 **復原**，並離開 **還原檔案變更** 勾選以將你的聊天歷史記錄與工作區 檔案都復原至乾淨的 Iteration 1（或取消勾選 **還原檔案變更** 以保留 你的程式碼編輯，並僅倒回對話）。![popout-poster-studio 專案中的 Antigravity App，使用 Gemini 4 Hydrogen Medium，顯示在霓虹 CRT 掃描線故障回合開啟的 Confirm Undo 對話框，已勾選 Revert file changes，列出 studio.test.mjs、app.js 與 index.html 的檔案差異，以及藍色的 Confirm 按鈕](/assets/image/docs/learn/build-3d-pop-out-poster-studio-rewind-app.webp)執行 `/rewind` （別名 `/undo`），選取 **故障提示詞本身** 與 ↑/↓，然後按下 Enter。Antigravity 會將 你的工作區檔案與對話歷史紀錄都還原至該回合 之前的狀態（乾淨的 Iteration 1），然後將故障提示詞預先填入 你的輸入框，讓你可以調整一行（例如從霓虹 掃描線切換為溫暖的藝廊照明）並重新執行。若要保留程式碼編輯、 只倒回對話，請按下 Esc 在空提示詞上按兩次 以開啟僅限聊天的倒回選擇器（↑/↓ 和 Enter；在全螢幕 `altScreenMode: "always"`, Esc 按兩次會開啟逐字稿模式，在那裡你按下 r 按兩次以倒回）。![使用 Gemini 4 Hydrogen medium 的 Antigravity CLI，顯示 Rewind Conversation 選擇器，其中霓虹 CRT 掃描線故障提示詞已醒目提示（6 個檔案變更，+392 -5），位於 7 項通過的 npm test 驗證摘要與鍵盤導覽快速鍵下方](/assets/image/docs/learn/build-3d-pop-out-poster-studio-rewind-cli.webp)
4. **在一旁草擬圖層替換提示詞。** 使用 [`/btw`](/docs/commands/btw) 撰寫針對 Layer 2 的交換提示詞，而不弄亂你的主要程式編寫 執行緒： [Antigravity 應用程式](#tab-panel-331)[Antigravity CLI](#tab-panel-332)執行 `/btw Write a one-line Nano Banana 3 prompt to swap the calico cat on Layer 2 for a smiling Shiba Inu.` 以開啟一個 [旁問](/docs/commands/btw) 分頁，然後複製量身打造的提示詞，讓它可以貼到 studio 的 **編輯圖層提示詞** 方框。在主執行緒之外提出側邊問題，並將原始 Markdown 答案 直接複製到剪貼簿：`/btw Write a one-line Nano Banana 3 prompt to swap the calico cat on Layer 2 for a smiling Shiba Inu.
/copy btw`你量身打造的圖層交換提示詞現在已在你的剪貼簿上，準備好直接貼上 至 studio 的 **編輯圖層提示詞** 方框。
5. **驗證並在本機啟動 studio：** [Antigravity 應用程式](#tab-panel-333)[Antigravity CLI](#tab-panel-334)Antigravity 會在建置期間執行單元測試，並可直接從對話中啟動或重新啟動 本機伺服器。如果工作室尚未 執行，請在對話中要求 Antigravity 啟動或重新啟動 `popout-poster-studio` 在連接埠 `4180` (匯出 `GEMINI_API_KEY` 在啟動前（若你想要即時的 Nano Banana 3 分割與圖層編輯）。從你的以下位置執行單元測試並啟動本機伺服器 `popout-poster-studio` 資料夾：`npm test
node server.mjs` 開啟 `http://127.0.0.1:4180` 在你的瀏覽器中並確認每個控制項：  移動游標可讓 Kyoto Twilight 海報以 3D 平滑傾斜，且主控台零 錯誤 點擊 **展開 3D 圖層** 將全部四個透明海報圖層在 3D 空間中展開，並 **平面 2D 原圖** 翻回平面海報 內部 **編輯任一圖層**，貼上你的 `/copy btw` 提示詞至 **編輯圖層 提示詞** 並按一下 **即時編輯圖層** (或使用內建的免金鑰範例 預覽)，將 Layer 2 上的三花貓換成微笑的柴犬，同時 天空（Layer 0）、鳥居（Layer 1）與 KYOTO 標題（Layer 3）保持 不變 調整 **圖層間距**, **傾斜強度**，與 **3D 角度**，在以下項目之間 切換 **Warm Lantern**, **Moonlit Mist**，與 **Studio Print**，並按一下 **儲存 Web Card** 以匯出獨立的 HTML 檔案 選用的即時拆分與編輯：上傳任何 PNG、JPEG 或 WebP 海報，加上 你的 `GEMINI_API_KEY`，並按一下 **分割即時畫面** 或 **即時編輯圖層** 以 執行 `gemini-nano-banana-3` 在你自己的作品上

---

## 原因 `/rewind` 和 `/copy` 適合此建置

標題為“為什麼 /rewind 與 /copy 適合這個建置”的章節

- **創意應用程式鼓勵大膽的視覺嘗試，而其中一半會失敗。** Neon 故障風格著色器、厚重的光線濾鏡或戲劇化動畫都值得 即時測試。如果你要求代理在 同一串中修補被拒絕的視覺回合，過時的 CSS 與假設會留在你的上下文視窗中，並可能 滲入後續編輯。在下列位置選取故障回合 `/rewind` (或按一下 **復原** 在故障那一輪使用 **還原檔案變更** 在 Antigravity App 中）會將你的工作區檔案與聊天記錄都直接還原到 乾淨的 Iteration 1，並把提示詞放回你的輸入框，讓你可以調整 一個詞組。
- **`/btw` + `/copy btw` 讓側邊提示詞保持乾淨且可直接複製到剪貼簿。** 在換行的終端機行上 拖曳滑鼠會破壞多行提示詞與 Markdown。 詢問 `/btw` 讓你的圖層交換提示詞腦力激盪不進入主要程式編寫 記錄，並 `/copy btw` 會將確切的原始 Markdown 放到你的剪貼簿上，即使 在你關閉 `/btw` 卡片。

---

## 為何這個提示詞有效

標題為「為什麼這個提示詞有效」的章節

起始提示詞中的三道防護欄讓建置從第一回合起就可靠：

- **Layer 0 上不透明背景，搭配透明前景去背圖**：離開 `background: "transparent"` 關閉圖層拆分呼叫，同時設定 `mime_type: "image/png"` 讓 `gemini-nano-banana-3` 在 Layer 0 傳回填滿的不透明 天空，並在 Layer 1 到 3 傳回乾淨的透明去背圖，讓你可以 傾斜圖層或就地編輯單一主體，而不會在背景上打出破洞。
- **零金鑰內建範例與單元測試**：包括內建的四層 京都範例（加上柴犬 Layer 2 變體）與 `node --test` 覆蓋率 讓 Antigravity 在你花費任何 API 呼叫之前，立即驗證 API 請求建置器、圖層擷取、HTML 跳脫的 卡片匯出與本機路由。
- **內建安全的回送預設值**：指定 `127.0.0.1:4180`，嚴格的 CSP 標頭，以及跳脫處理的網頁卡片匯出，會引導 Antigravity 自動接上安全的 DOM 呈現、路徑防護與記憶體內 API 金鑰處理。

---

## 打造專屬體驗

標題為「讓它成為您的專屬工具」的章節

工作室執行後，將下方任一後續提示詞複製貼上到你已開啟的 `popout-poster-studio` 對話，或按一下 **在應用程式中開啟** 當該 專案處於使用中狀態時：

### 漂浮的陰影盒紙劇場（快速調整）

標題為“漂浮的陰影盒紙劇場（快速微調）”的章節

```
Add a Paper Theater toggle that puts a dark wooden shadow-box frame around the poster and casts soft paper-theater shadows from each floating cutout onto the layer behind it as you move the mouse.
```

### 手機傾斜動作模式（快速微調）

標題為“手機傾斜動作模式（快速微調）”的章節

```
Add a Phone Tilt toggle that tilts the 3D pop-out poster automatically using the motion sensors on phones and tablets, plus a Center View button to reset the angle.
```

### 一鍵前後圖層條（中階）

標題為“一鍵前後圖層條（中階）”的章節

```
Add a Save Layer Strip button that draws a clean horizontal breakdown image showing the original flat poster on the left followed by each separated transparent layer on a dark checkerboard card, ready to save as a PNG and share online.
```

---

## 疑難排解

「疑難排解」章節

- **連接埠 `4180` 已在使用中**：建置步驟中的驗證伺服器 可能仍在監聽，或另一個本機 App 已繫結至 `4180`。開啟 `http://127.0.0.1:4180` 直接，在你的對話中要求 Antigravity 在另一個連接埠重新啟動 studio，或執行 `PORT=4181 node server.mjs` 從 終端機。
- **即時海報拆分傳回驗證錯誤**：確認 `GEMINI_API_KEY` 會在同一個 shell 或工作階段中匯出，其中 `server.mjs` 開始（或將它貼到即時拆分面板中，若你的 UI 包含金鑰 輸入欄位）。你可以繼續預覽隨附的 Kyoto Twilight 海報與 Calico Cat 到 Shiba Inu 的交換，無需金鑰。
- **在下列位置選取 Turn 1 `/rewind` 或改用 App 的復原，而非故障那一輪**： 兩者 `/rewind` 和 **復原** 還原到該狀態 *之前* 你選擇的那一輪。 一律選擇 **故障那一輪本身** (Turn 2) 以回到乾淨的 Iteration 1；選取 Turn 1 會倒回至你最初的工作室建置之前。
- **重新啟動伺服器後瀏覽器未更新**：確認本機伺服器 仍在監聽（在 **Antigravity 應用程式**，請 Antigravity 重新啟動 `popout-poster-studio`；在 **Antigravity CLI**，檢查正在執行 的終端機 `node server.mjs`) 並強制重新整理 `http://127.0.0.1:4180`.

---

## 後續步驟

「後續步驟」章節

CLI 指南管理 CLI 對話了解 /rewind、/fork 與 /resume 如何在檔案與聊天記錄之間保持長工作階段整潔。

功能指南旁問指令（/btw）在代理工作時提出唯讀側邊問題，並以 /copy btw 乾淨地複製答案。

部落格Google Antigravity 中的 Nano Banana 3了解 Nano Banana 3 如何支援透明去背圖、參照引導的視覺效果，以及多回合一致性。

上一個
即時彈跳球賠率遊戲

下一步
從雜亂檔案草擬上市簡報

您的下載已開始您如何得知我們？請選一個。這有助於我們接觸更多像您一樣的人。感謝您讓我們知道！
