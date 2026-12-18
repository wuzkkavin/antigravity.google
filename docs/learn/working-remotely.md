遠端工作
2-0
Antigravity 應用程式
學習
遠端工作 Antigravity App Learn
Antigravity 應用程式
Antigravity CLI
網頁
適用於：
Antigravity 應用程式
Antigravity CLI
網頁
# 遠端工作

標題為“遠端工作”的章節

Antigravity 有三種名稱相似的跨電腦選項。忽略「remote」 這個詞，改問兩個問題： **你在哪裡輸入？** 和 **Antigravity 應該在 哪裡進行工作？**

先為自己的電腦挑選應用程式嗎？請參閱 [選擇介面](/docs/learn/choosing-a-surface).

![圖表：依你在哪裡輸入、Antigravity 在哪裡工作，以及電腦進入睡眠時會發生什麼事，比較 Connect over SSH、Remote Control 與 Remote Agents](/assets/image/docs/learn/remote-modes-map-v2.svg)

---

## 你該選哪一個？

標題為“你應該挑選哪一個？”的章節

- **[透過 SSH 連線](/docs/ssh)** (SSH 是連往另一台電腦的安全連線)： 你的檔案位於遠端 Linux 伺服器上，而你想從筆記型電腦上的 App 開啟它們。
- **[遠端控制](/docs/remote-control):** 你的檔案與工具位於你 自己的電腦上，且你希望從手機或 另一個瀏覽器查看或核准步驟。
- **[遠端代理](/docs/remote-agents):** 你希望 Antigravity 在 Google 的雲端中執行，使用 GitHub、Google Drive 或上傳的檔案，讓你的筆記型電腦 可以保持關閉。

兩者皆是 **遠端控制** 和 **遠端代理** 開啟於 [antigravity.google.com](https://antigravity.google.com)。 使用切換器選單在雲端聊天與你已連線的電腦之間跳轉， 並將網站加入手機主畫面，以便在 Antigravity 完成或需要輸入時收到提醒。

---

## 要檢查的關鍵限制

標題為“需檢查的關鍵限制”的章節

| 要檢查什麼 | [透過 SSH 連線](/docs/ssh) | [遠端控制](/docs/remote-control) | [遠端代理](/docs/remote-agents) |
| --- | --- | --- | --- |
| **誰可以使用它** | 個人與商業方案；需要 64 位元 Linux 伺服器。 | 兩台裝置使用相同 Google 帳戶（受方案與組織政策約束）。 | 個人 **Google AI Pro** 或 **Ultra** (逐步推出中)；不含 Free、Plus 或商用版。 |
| **如果你的電腦進入睡眠** | 持續在伺服器上執行並自動重新連線。 | 手機或檢視器可以睡眠；你的主電腦必須保持喚醒。 | 在你離線時持續在雲端執行。 |
| **檔案與本機工具** | 遠端伺服器的資料夾、工具與 [自訂](/docs/learn/extending-antigravity). | 你電腦的檔案、未儲存的編輯與本機工具。 | GitHub 存放庫、Google Drive 或上傳檔案，以及存放庫或上傳的規則與技能。沒有僅限本機的資料夾或工具。 |
| **內建瀏覽器** | 未內建（連結在本機開啟； `/browser` 可以附加至伺服器上的 Chrome）。 | 使用你電腦的瀏覽器設定。 | 在雲端環境內執行（桌面網頁即時檢視）。 |

查看上方每個連結指南，了解完整的作業系統需求、最低 版本、語音支援，以及不支援的 CLI（終端機應用程式）指令。

---

## 最快的開始方式

標題為“最快的開始方式”的章節

### 透過 SSH 連線

標題為「透過 SSH 連線」的章節

[Antigravity 應用程式](#tab-panel-365)[Antigravity CLI](#tab-panel-366)Antigravity 應用程式[「Antigravity App」章節](#sr-tab-1)在側邊欄中（需要 **軟體工程** 版面配置），點擊 **建立新 專案** > **SSH 主機…**，輸入你的伺服器詳細資料並登入。請參閱 [透過 SSH 連線](/docs/ssh) 以取得設定協助。Antigravity CLI[「Antigravity CLI」章節](#sr-tab-2)遠端 App 視窗僅供 App 使用。從終端機（命令列視窗）， 在伺服器上安裝 CLI，並以以下方式連接 `ssh`，並執行 `agy`:`ssh user@host
agy`請參閱 [透過 SSH 登入](/docs/install?tab=cli#remote-ssh-oauth-flow) 和 [透過 SSH 進行語音聽寫](/docs/cli/commands/voice) 以取得登入與麥克風提示。

### 遠端控制

「遠端控制」章節

[Antigravity 應用程式](#tab-panel-367)[Antigravity CLI](#tab-panel-368)Antigravity 應用程式[「Antigravity App」章節](#sr-tab-3)開啟 **設定** > **應用程式**，開啟 **啟用遠端控制**，並在以下位置挑選 你的電腦 [antigravity.google.com](https://antigravity.google.com)。 請參閱 [遠端控制](/docs/remote-control) 以進行疑難排解。Antigravity CLI[「Antigravity CLI」章節](#sr-tab-4)執行 `/remote-control` 在即時的 `agy` 聊天並在你的 瀏覽器中開啟列印的連結（`/remote-control off` 中斷連接）。若要使用常開的電腦，請執行 `agy remote-control start`。請參閱 [遠端控制](/docs/remote-control?tab=cli).在 Antigravity CLI 中開啟 Remote Control，並在瀏覽器中繼續。

### 遠端代理

標題為「遠端代理」的章節

[Antigravity 應用程式](#tab-panel-369)[Antigravity CLI](#tab-panel-370)Antigravity 應用程式[「Antigravity App」章節](#sr-tab-5)在訊息框專案選單中，點擊 **新專案** > **遠端**，附加 GitHub 儲存庫、Google Drive 檔案或上傳檔案，並開始聊天（或開啟 [antigravity.google.com](https://antigravity.google.com) 無需安裝）。請參閱 [遠端代理](/docs/remote-agents) 用於限制與 外掛程式。![Antigravity App 中的「建立專案」對話框，已選取 Remote 分頁並顯示 Add Resource 按鈕](/assets/image/docs/remote-agents/app-create-remote-project.png)Antigravity CLI[「Antigravity CLI」章節](#sr-tab-6)執行 `agy --remote-agent` 以開始雲端聊天， `/projects` 以附加檔案，並 `agy --remote-agent -c` 以繼續你上次的聊天。請參閱 [遠端代理](/docs/remote-agents?tab=cli) 以了解版本與不支援的 指令。![Antigravity CLI Projects 連線選單，顯示 Google Drive、GitHub 與 Upload Files](/assets/image/docs/remote-agents/cli-projects-connections.png)

離開工作（或一個 [多代理執行](/docs/learn/choosing-an-agent-pattern)) 在你離開時持續進行？接著，在以下位置設定安全界限 [權限與無人值守執行](/docs/learn/permissions-and-unattended-runs).

---

## 後續步驟

「後續步驟」章節

學習單元下一篇權限與無人值守執行設定 Antigravity 在你進行下列操作時能做什麼'在外時。

功能透過 SSH 連線在 Antigravity App 中開啟 Linux 伺服器。

功能遠端控制從任何瀏覽器檢視你已喚醒的電腦。

功能遠端代理以 GitHub、Drive 或上傳檔案執行雲端聊天。

上一個
選擇代理模式

下一步
權限與無人值守執行

您的下載已開始您如何得知我們？請選一個。這有助於我們接觸更多像您一樣的人。感謝您讓我們知道！
