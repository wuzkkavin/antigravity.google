建置即時彈跳球賠率遊戲
2-0
Antigravity 應用程式
學習
建置即時彈跳球賠率遊戲 Antigravity App 學習
Antigravity 應用程式
Antigravity CLI
適用於：
Antigravity 應用程式
Antigravity CLI
# 建置即時彈跳球賠率遊戲

標題為「打造即時彈跳球賠率遊戲」的章節

建置 **BounceOdds**，一款即時彈跳球預測市場遊戲，從空白 資料夾開始，使用 [`/plan`](/docs/plan) 和 [`/browser`](/docs/commands/browser)。 本建置指南以潔淨室方式汲取靈感，源自 `mday404`的 Hacker News 專案 [bouncemarket](https://bouncemarket.minhanhday.com/)。一個 `/plan` 提示詞讓 你能在 Antigravity 撰寫任何程式碼之前，審查並核准伺服器物理、即時賠率串流、對手機器人與 Canvas UI。接著 Antigravity 會建置應用程式 並以單元測試與單一 `/browser` 冒煙測試。

BounceOdds 導覽：在乾淨資料夾輸入 /plan，檢閱涵蓋伺服器物理、即時賠率串流與對手機器人的實作計畫，點擊 Proceed 建置並測試 App，並執行一次 /browser 煙霧檢查，下注 50 股遊戲幣。影片有聲音，部分片段已加速。

---

## 開始之前

標題為「開始之前」的章節

| 需求 | 詳細資料 |
| --- | --- |
| **格式** | 單一 `/plan` 起始提示詞 + 審查 + 目標明確的 `/browser` 冒煙測試 |
| **Antigravity 介面** | [Antigravity 應用程式](/download) (`v2.30.0+` 適用於內建瀏覽器）或 Antigravity CLI（`agy`) |
| **本機工具** | Node.js `20.19+` （針對內建的 `http`, `node --test`，以及 Server-Sent Events，外加 `npx` 適用於 CLI `/browser`）。不需任何外部 npm 套件或 API 金鑰。 |
| **瀏覽器後端** | 個人 App 帳戶上的內建瀏覽器 （`v2.30.0+`）。本機 Google Chrome `v144+` 與 `chrome://inspect/#remote-debugging` 已為 CLI 與企業或企業版帳號開啟。 |
| **MCP 或外掛程式** | 沒有。一切開箱即用，無需外部服務。 |

## 您將練習的內容

標題為「您將練習的內容」的章節

- **[提示與指示](/docs/learn/prompting)**：定義確切的 執行階段限制（零 npm 相依性、 `127.0.0.1` 綁定、虛擬貨幣 結算規則與單一畫面版面）事先說明。
- **[情境視窗與權杖](/docs/learn/context-and-tokens)**：將 伺服器物理、定價運算、機器人邏輯與 Canvas 呈現緊密限定 在一個聚焦計畫內。
- **[AI 代理如何運作](/docs/learn/how-agents-work)**：使用 `/plan` 以在建立任何檔案之前，就多檔案架構與邊界情況達成一致。
- **[驗證與防護機制](/docs/learn/verification-and-guardrails)**： 執行確定性的 `node --test` 先進行斷言，然後花費一次 針對性的 `/browser` 檢查真實使用者點擊與即時 SSE 更新。

---

## 逐步建置

標題為「逐步建置」的章節

若要從零開始建置並驗證 BounceOdds，請執行以下步驟：

1. **建立空的專案資料夾** 名為 `bounce-odds` 並在 Antigravity 中開啟它： [Antigravity 應用程式](#tab-panel-339)[Antigravity CLI](#tab-panel-340)建立空的 `bounce-odds` 使用 Finder、檔案總管或 資料夾選擇器開啟資料夾，然後在以下位置將其開啟為新專案 **Antigravity 應用程式**： 點擊 **新專案** 左側邊欄中的圖示，點擊 **新增資料夾** 以 選取 `bounce-odds`，並按一下 **建立** （請參閱 [專案](/docs/projects)).在終端機中建立資料夾並啟動 `agy` 在其中：`mkdir bounce-odds && cd bounce-odds
agy`
2. **執行起始提示詞。** 請確認 `bounce-odds` 是你的使用中專案 優先。點擊 **在應用程式中開啟** 於下方的卡片，或點選 **複製 提示詞** 並將其貼到您的工作區編輯器中，或 `agy`: `/plan Build a clean-room live bouncing-ball prediction market web game in Node.js and HTML5 Canvas with zero external npm dependencies or API keys. First present a short plan covering: (1) deterministic 2D pegboard physics on a local Node.js server (127.0.0.1, default port 3000 overridable via PORT) with npm start and npm test scripts, streaming live ball positions over Server-Sent Events, (2) dynamic Left vs. Right share pricing starting at $0.50 with three automated bot traders (Momentum, Contrarian, and Late Sniper) reacting on bounces, and (3) a single-screen dark Canvas UI with a glowing ball trail, live odds sparkline chart, buy/sell buttons, play-money balance, and a 5-Slot Arcade board toggle. After I approve the plan, build the app, run unit tests, and run one targeted /browser smoke check to confirm smooth bouncing, shifting odds, working trades, and zero console errors.` 計畫片段核准前要檢查的內容**1. 伺服器物理 & SSE**固定時間步長的 2D 釘板模擬，於 `127.0.0.1` 具備種子化隨機性、釘頂防停滯輕推，以及即時 Server-Sent Events 串流。**2. 即時賠率 & 對手機器人**動態左右定價，起價為 `$0.50` 每股價格、精確的買賣虛擬貨幣結算，以及針對以下項目的不同規則 **動量**, **反方觀點**，與 **Late Sniper** 在每次彈跳時。**3. Canvas UI & 驗證**單一畫面深色釘板，帶有發光球跡、即時賠率走勢圖、交易票券， **5 槽街機** 切換、Node 單元測試與一個 `/browser` 冒煙測試。
3. **審查實作計畫並核准。** Antigravity 會在寫入後 暫停 `implementation_plan.md` 讓你能在寫入任何 原始檔之前檢查設計： [Antigravity 應用程式](#tab-panel-341)[Antigravity CLI](#tab-panel-342)開啟 **實作計畫** 側邊窗格中的產出物。反白任何 步驟以留下行內留言（例如，調整 **5 槽街機** 中間插槽派彩規則或起始虛擬貨幣餘額），然後點擊 **繼續** （或按下 Cmd + Enter 於 macOS 或 Ctrl + Enter 在 Windows 與 Linux 上）以開始建置。![Antigravity App 在 bounce-odds 工作區於 Gemini 4 Hydrogen Medium 上執行 /plan 後暫停，左側對話窗格顯示實作計畫卡片與藍色 Proceed 按鈕，右側實作計畫側邊窗格顯示 Bounce Odds 目標說明，以及 package.json 與 src/server.js 的建議變更](/assets/image/docs/learn/build-live-bouncing-ball-plan-app.webp)執行 `/artifact` （或按下 Ctrl + R）開啟 [產出物選取器](/docs/cli/artifacts) 面板，檢查 `implementation_plan.md` （如有需要可加上行內註解），然後按下 y 以核准。你 也可以在撰寫程式碼之前，直接在提示詞中回覆任何調整。![Antigravity CLI 在 Gemini 4 Hydrogen medium 上以計畫模式暫停，Artifact Picker 開啟並顯示 1 個等待審查的產出物（新的 implementation_plan.md，含 open、approve 與 reject 動作），展開的 Bouncing-Ball Prediction Market 實作計畫行內預覽涵蓋目標說明與 Mermaid 流程圖，連結 127.0.0.1 上的 physics.js、server.js 與 bots.js（Momentum、Contrarian、Late Sniper），下方是鍵盤快速鍵列](/assets/image/docs/learn/build-live-bouncing-ball-plan-cli.webp)
4. **在本機驗證並啟動 BounceOdds：** [Antigravity 應用程式](#tab-panel-343)[Antigravity CLI](#tab-panel-344)Antigravity 已在建置期間執行單元測試，並可直接從對話啟動或 重新啟動本地端伺服器。若 伺服器尚未執行，請 Antigravity 在連接埠 啟動或重新啟動 BounceOdds `3000`.從你的以下位置執行單元測試並啟動本機伺服器 `bounce-odds` 資料夾：`npm test
npm start` 開啟 `http://127.0.0.1:3000` 在你的瀏覽器（或 Antigravity App 中的內建瀏覽器）中玩幾回合：  觀看球穿過交錯釘板落下，同時 **左** 和 **右** 股價在每次彈跳時更新 選擇股份數量（例如 `10`, `25`，或 `50`）並點擊 **買入 左**, **買入右**，或 **販售** 以虛擬貨幣與以下對象交易 **動量**, **反方觀點**，與 **Late Sniper** 切換 **5 槽街機** 在標題列中新增街機彈跳器與五個 底部派彩桶（例如 `L2`, `L1`, `MID`, `R1`, `R2`)
5. **每次編輯遊戲時，執行針對性的瀏覽器冒煙檢查。** 複製並 貼上此提示詞到你的 `bounce-odds` 對話（或點選 **在 App 中開啟** 在該專案處於作用中時）： `/browser Open http://127.0.0.1:3000, confirm the ball bounces smoothly and live odds update over Server-Sent Events, place a 50-share play-money trade, toggle 5-Slot Arcade, and verify zero console errors.`

---

## 原因 `/plan` 和 `/browser` 適合此建置

標題為「為什麼 /plan 與 /browser 適合這個建置」的章節

- **當模組漂移時，即時遊戲會悄悄失敗。** 物理 tick 速率、 Server-Sent Events 酬載、造市者定價、機器人反應與 Canvas 呈現都共用相同的回合生命週期。 `/plan` 在建立任何檔案之前，先在簡短且可審查的產出物中鎖定該合約， 讓每個模組在第一次建置時就能同步完成。
- **快速的單元測試與一次瀏覽器檢查涵蓋這兩層。** `node --test` 在數毫秒內證明確定性物理、標準化賠率與虛擬貨幣帳務。單一 `/browser` 最後的檢查確認即時 SSE 串流、 Canvas 動畫、真實交易點擊且主控台零錯誤，無需在視覺除錯迴圈上花費額外回合。

---

## 為何這個提示詞有效

標題為「為什麼這個提示詞有效」的章節

起始提示詞內建四道可重複使用的護欄，讓建置保持 快速、可預測且易於驗證：

- **零外部 npm 相依性（`Node.js` 內建功能 + HTML5 Canvas）**： 避免套件下載、建置管線與版本漂移，讓伺服器與 用戶端能以 立即啟動 `npm start`.
- **Loopback 伺服器繫結（`127.0.0.1`)**：讓本地端遊戲伺服器 僅限你的電腦存取，同時仍可直接連線供 `npm test` 和 `/browser` 檢查。
- **種子化伺服器端物理模擬**：在伺服器上執行釘板模擬，可 防止用戶端失去同步，並讓 `node --test` 以確定性方式斷言可重現的落點與 派彩數學。
- **一個有針對性的 `/browser` 單元測試後的冒煙測試**：在核心邏輯已驗證通過後，抓出真實 UI、 SSE 與主控台問題。

---

## 打造專屬體驗

標題為「讓它成為您的專屬工具」的章節

BounceOdds 執行後，將下方任何提示詞複製並貼上到你開啟的 `bounce-odds` 對話。您也可以點選 **在應用程式中開啟** 當該 專案處於使用中狀態時：

### 自訂釘子編輯器（快速調整）

標題為「自訂釘子編輯器（快速調整）」的章節

```
Add a Custom Peg Editor mode between rounds so players can click the pegboard to place, move, or remove orange bumper pegs before the ball drops. Add a Reset Board button, keep existing unit tests passing, and verify in /browser that custom pegs deflect the ball and shift live odds with zero console errors.
```

### 彈跳提示音與靜音切換（快速調整）

標題為「彈跳音效與靜音切換（快速調整）」的章節

```
Add subtle Web Audio API bounce chimes that play on each peg ricochet and shift slightly higher in pitch as the ball approaches the payout slots, plus a clean Mute button in the top bar. Verify in /browser that toggling mute works and console errors stay at zero.
```

### 多球混亂模式（中級）

標題為「多球混亂模式（中階）」的章節

```
Add a toggleable 3-Ball Drop mode where three color-coded balls drop at once, live odds reflect the combined trajectories, and round settlement pays out across all three landings. Add Node unit tests for multi-ball settlement and confirm smooth rendering in /browser with zero console errors.
```

---

## 疑難排解

「疑難排解」章節

- **網站核准提示詞，適用於 `127.0.0.1:3000`**：在以下項目下 **預設**, **自動**，或 **要求審查**, `/browser` 詢問 **允許在這個 URL 上執行動作？**。 選擇 **是，允許 `127.0.0.1:3000` 在這個對話中**.
- **連接埠 `3000` 已在使用中**：建置 步驟的驗證伺服器可能仍在執行，或另一個本地端 App 已繫結至 `3000`。開啟 `http://127.0.0.1:3000` 直接操作，請在你的對話中要求 Antigravity 在另一個連接埠重新啟動 BounceOdds，或執行 `PORT=3001 npm start` 從 終端機。
- **CLI 或企業版 `/browser` 無法連線**：開啟本機 Google Chrome （`v144+`） 並前往 `chrome://inspect/#remote-debugging`。開啟 **允許 為此瀏覽器執行個體進行遠端偵錯**，然後按一下 **允許** 在收到提示時 60 秒內。
- **開啟頁面後沒有即時賠率更新**：確認本地端伺服器仍 在聆聽（在 **Antigravity 應用程式**，請 Antigravity 重新啟動 BounceOdds；在 **Antigravity CLI**，檢查正在執行 的終端機 `npm start`），並強制重新整理瀏覽器分頁，讓 EventSource 串流 重新連線至本地端伺服器。

---

## 後續步驟

「後續步驟」章節

功能指南計畫（/plan）查看 /plan 如何草擬可審查的實作計畫，並在編輯程式碼前暫停等待行內回饋。

驗證瀏覽器使用探索內建瀏覽器代理、平行分頁與 Chrome DevTools 檢查。

AI 基礎驗證與防護機制將快速單元測試與針對性瀏覽器檢查及明確的權限規則配對。

上一個
可遊玩的 3D 瀏覽器世界

下一步
3D pop-out 海報工作室

您的下載已開始您如何得知我們？請選一個。這有助於我們接觸更多像您一樣的人。感謝您讓我們知道！
