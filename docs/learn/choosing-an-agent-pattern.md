選擇代理模式
全部
全部
學習
選擇代理模式 學習
全部
Antigravity 應用程式
Antigravity CLI
Antigravity IDE
IDE 擴充功能
Antigravity SDK
# 選擇代理模式

標題為“選擇代理模式”的章節

在以下位置學習基礎知識後 [AI 代理如何運作](/docs/learn/how-agents-work)， 讓 Antigravity 的設定符合你眼前的任務：

- **小型、有界任務：** 停留在一個 **單一執行緒** (一則一般聊天)。
- **跨多個檔案的連動變更：** 選擇 **Orchestrator**.
- **一個棘手、糾結的問題：** 執行 **`/boost`**.
- **需要幫手協調的獨立部分：** 執行 **`/swarm`**.
- **跨多個項目的可重複檢查或分階段步驟：** 執行 **`/run-workflow`**.

---

## 五種模式

標題為“五種模式”的章節

### 單一執行緒（一個代理、一個模型）

標題為“單一串流（一個代理、一個模型）”的章節

![單一執行緒圖，顯示一個助理與一個模型在一次對話中逐步從提示詞經讀取、規劃、編輯與檢查到完成](/assets/image/docs/learn/agent-pattern-single-v2.svg)

一位助理在一個聊天中逐步處理你的任務。這是最快的 選項、使用的配額最少（你方案的用量額度），也最容易 引導或復原。

在加入額外代理之前，先試著調高 **推理深度** (讓 助理在行動前花額外時間思考)。請參閱 [選擇模型](/docs/models) 和 [`/effort`](/docs/cli/commands/effort) 用於 選項。

### Orchestrator（兩個模型、一個聊天）

標題為“Orchestrator（兩個模型、一個聊天）”的章節

![Orchestrator 圖表：在一個對話中將規劃模型與更快的模型配對，交接步驟並在棘手問題上回頭處理](/assets/image/docs/learn/agent-pattern-orchestrator-v2.svg)

**[Orchestrator](/docs/models#orchestrator)** 停留在同一個聊天中，在同一個回覆內 於較強的規劃者與較快的執行者（處理 例行編輯與檢查的較快模型）之間切換。簡單問題會留在 規劃者處。

- **與一個頂級模型相比：** 保持強大的規劃能力，同時執行更快並使用 更少配額。
- **與一個快速模型相比：** 當事情變得棘手 或失敗兩次時，交還給規劃者。
- **Vs. `/boost`, `/swarm`，或 `/run-workflow`:** 無需額外幫手來 協調或等待。

檢查 [選擇模型](/docs/models#orchestrator) 用於你方案的模型，或 在以下位置變更它們 **設定** > **模型** > **Orchestrator 設定** 或 `/model` (固定配對於 [Gemini 企業版](/docs/enterprise#supported-models-in-gemini-enterprise)).

![Antigravity App 中的 Orchestrator 設定，顯示規劃模型與執行模型選單](/assets/image/docs/models/orchestrator-settings-v3.png)

### Boost（`/boost`，專注於單一問題的深度）

標題為“Boost (/boost，深入處理一個問題)”的章節

![Boost 圖表，顯示專家檢查與改進回合：建立修復、提出挑戰、重新測試，最後進行抽查](/assets/image/docs/learn/agent-pattern-boost-v2.svg)

使用 **[`/boost`](/docs/boost)** 當一個問題是深而非廣時，例如 一個棘手的 bug。專家幫手會輪流嘗試修復、挑出漏洞， 並重新執行檢查，直到它站得住腳。

### 群體（`/swarm`，跨各部分的廣度）

標題為“Swarm (/swarm，跨部分擴展廣度)”的章節

![Swarm 圖，顯示一位協調者、一個共用任務看板、三個處理不同區段的平行助手，以及一位檢閱結果的檢查者](/assets/image/docs/learn/agent-pattern-swarm-v2.svg)

使用 **[`/swarm`](/docs/swarm)** 當工作可清楚劃分為仍需拼合的個別部分時。 你的聊天會擔任協調者，指派 各自從頭開始的幫手（避免 [擁擠的聊天記憶體](/docs/learn/context-and-tokens)) 並透過以下方式在一個 共用看板上發布更新 `@mentions`.

它通常會加入一個 `@verifier` 檢查工作，且你可以要求個別的 檔案副本以進行平行編輯，或為每個幫手選擇不同的模型。

### 動態工作流程（`/run-workflow`，可重複的多步驟指令碼）

標題為“動態工作流程 (/run-workflow，可重複的多步驟指令碼)”的章節

![動態工作流程圖表：展示你的提示詞產生一個 Python 指令碼，在沒有共用看板的情況下平行或分階段執行代理，然後將一致的輸出收集成一個合併結果](/assets/image/docs/learn/agent-pattern-workflow.svg)

使用 **[動態工作流程（`/run-workflow`)](/docs/dynamic-workflows)** 當你 有可重複的多步驟工作時，例如以相同檢查清單檢查資料夾中的每個檔案、 依序執行分階段步驟，或檢查並重試 修復。

你以淺白英文描述步驟，Antigravity 會撰寫並執行一支簡短的 Python 指令碼（使用其內建 Python，因此你不需要安裝 Python 或 撰寫程式碼）。該指令碼會平行執行代理，或一次執行一個階段，從每個代理收集 一致的答案（例如每個檔案一行的通過／失敗備註）， 並在你的主聊天中彙總結果。與以下不同 `/swarm`，工作流程代理 遵循固定軌道並向指令碼回報，而不是在共用看板上彼此 交談。除非你的權限已允許，Antigravity 會在指令碼執行前先向你展示以供核准，你也可以儲存指令碼以便日後再次 執行。

### 快速判斷依據

標題為“快速判斷依據”的章節

- **Orchestrator 與 `/boost`:** 選擇 **Orchestrator** 用於在一次聊天中穩定進行多檔案 工作；選擇 **`/boost`** 當一個棘手的 bug 需要 挑戰與重試的回合時。
- **`/boost` vs. `/swarm`:** 深度與廣度。選擇 **`/boost`** 當 一切緊密互動時；選擇 **`/swarm`** 當各個部分可以 並行推進時。
- **`/run-workflow` vs. `/swarm`:** 固定指令碼與同儕協作。選擇 **`/run-workflow`** 用於可重複的步驟，或在許多 項目上執行相同的檢查，而無須代理彼此傳訊；選擇 **`/swarm`** 當幫手需要 共用看板來協調、商定各部分如何拼合，或在進行中調整時。

---

## 一覽比較

標題為“一覽比較”的章節

下方可用性列出桌面版 **應用程式**，終端機 **CLI** (命令列 介面)， **IDE 擴充功能** (供程式碼編輯器使用)， **遠端代理** (雲端 聊天)，以及 **Python SDK** (開發者程式庫)：

| 模式 | 運作方式 | 速度與配額 | 可用性 |
| --- | --- | --- | --- |
| **單一執行緒** | 1 個輔助程式、1 個模型 | 最輕量；隨推理深度擴展 | 所有方案；App、CLI、IDE 擴充功能 |
| **[Orchestrator](/docs/models#orchestrator)** | 規劃模型 + 快速執行模型，1 個聊天 | 比單獨使用頂尖模型更快 | 符合資格的 Pro、Ultra、Enterprise；App、CLI |
| **[`/boost`](/docs/boost)** | 輪流建置、挑戰、確認進度 | 較慢；用量較高 | 付費方案；App、CLI、IDE 擴充功能 |
| **[`/swarm`](/docs/swarm)** | 平行幫手 + 共用看板 | 整體更快；閒置的輔助程式不耗費成本 | 所有方案（預覽版）；App、CLI、Remote Agents |
| **[動態工作流程（`/run-workflow`)](/docs/dynamic-workflows)** | Python 指令碼執行平行或分階段代理；無共用看板 | 快速批次執行；每個步驟可使用較輕量的模型 | 所有方案；App、CLI， [Python SDK](/docs/sdk/workflows) (`agent.beta.run_workflow`) |

管理員設定管理 `/swarm` 在工作帳戶上；請檢查 [選擇模型](/docs/models#orchestrator) 用於計畫規則，或 [選擇介面](/docs/learn/choosing-a-surface) 用於 IDE 擴充功能。

對於單一專注的旁支任務（例如快速研究、瀏覽或自訂角色 在 [擴充 Antigravity](/docs/learn/extending-antigravity)), [子代理](/docs/subagents) 在背景處理工作並直接回報。對於多日專案、大型遷移，或需要事前範圍訪談與里程碑審查關卡的深度研究，請參閱 [Teamwork（`/teamwork`)](/docs/teamwork) *(付費方案；App、CLI、IDE 擴充功能)*.

---

## 依任務挑選

標題為“依任務挑選”的章節

| 工作 | 從以下開始 | 原因 |
| --- | --- | --- |
| 編輯文件或修正小錯字 | **單一執行緒** | 範圍明確；無需交接。 |
| 跨連結檔案加入功能 | **Orchestrator** | 規劃模型引導方向；執行模型快速行動。 |
| 追查一個罕見、棘手的錯誤 | **`/boost`** | 需要有測試佐證的挑戰回合。 |
| 打造一個功能的三個互動部分 | **`/swarm`** | 輔助程式在共用看板上協調，並 `@verifier` 檢查結果。 |
| 檢查啟動緩慢的三個原因 | **`/swarm`** (唯讀) | 調查人員在看板上分享線索，以免追逐同一條死路。 |
| 用同一份檢查清單審查資料夾中的每個檔案 | **`/run-workflow`** | 指令碼平行執行代理，並為每個檔案收集一致的通過／失敗註記。 |

---

## 加入更多代理前先規劃

標題為“加入更多代理前先規劃”的章節

加入額外代理前，先在一個聊天中解決未決問題。執行 **[`/grill-me`](/docs/commands/grill-me)** 和 **[`/plan`](/docs/plan)** 作為 獨立步驟。從以下開始 `/grill-me` 讓 Antigravity 一次 問一個問題：

```
/grill-me Add a monthly spending summary to our budget tracker, and pause before editing so we can review a plan.
```

答案確定後，要求一份可審查的 [方案](/docs/implementation-plan):

```
/plan Turn our agreed decisions into a short plan with files to edit and checks to run.
```

對於明確、較長且不應提早停止的工作，請加入 **[`/goal`](/docs/commands/goal)** （請參閱 [權限與無人值守執行](/docs/learn/permissions-and-unattended-runs)).

---

## 如何開始

標題為“如何開始”的章節

### 執行 Orchestrator

標題為“執行 Orchestrator”的章節

[Antigravity 應用程式](#tab-panel-345)[Antigravity CLI](#tab-panel-346)Antigravity 應用程式[「Antigravity App」章節](#sr-tab-1)開啟訊息框下方的模型選單並挑選 **Orchestrator** (將預設值 儲存在 **設定** > **模型** > **Orchestrator 設定**).在 Antigravity App 中挑選 Orchestrator，並從模型選單選擇規劃模型。Antigravity CLI[「Antigravity CLI」章節](#sr-tab-2)在你的終端機（命令列視窗）中，執行 `/model` 並選擇 **Orchestrator**。請參閱 [選擇模型](/docs/models#orchestrator) 用於快速鍵 與選項。在 Antigravity CLI 中開啟 /model、選取 Orchestrator，並選擇規劃模型。

### 執行 Boost（`/boost`)

標題為“執行 Boost (/boost)”的章節

[Antigravity 應用程式](#tab-panel-347)[Antigravity CLI](#tab-panel-348)Antigravity 應用程式[「Antigravity App」章節](#sr-tab-3)類型 `/boost <task>` 在訊息方塊中。用 /boost 將棘手的錯誤交給專家輔助程式，並在 Antigravity App 中重新檢查修正。Antigravity CLI[「Antigravity CLI」章節](#sr-tab-4)類型 `/boost <task>` 在提示詞處。請參閱 [`/boost`](/docs/boost) 用於核准 快速鍵。背景專家輔助程式，透過 Antigravity CLI 中的 /boost 修復並驗證棘手的錯誤。

### 執行 Swarm（`/swarm`)

標題為“執行 Swarm (/swarm)”的章節

[Antigravity 應用程式](#tab-panel-349)[Antigravity CLI](#tab-panel-350)Antigravity 應用程式[「Antigravity App」章節](#sr-tab-5)類型 `/swarm <task>` 並按一下 **開啟群體 UI** 以遵循 **看板**, **成員**，與 **圖表**.在 Antigravity App 中追蹤 Board 與 Graph 分頁的 /swarm 更新（加速播放）。Antigravity CLI[「Antigravity CLI」章節](#sr-tab-6)類型 `/swarm <task>`，然後執行 `/swarm board` 以檢視即時看板。請參閱 [`/swarm`](/docs/swarm) 用於快速鍵。在 Antigravity CLI 中啟動 /swarm，並以 /swarm board 瀏覽即時看板（成員、貼文與所選訊息）。

### 執行動態工作流程（`/run-workflow`)

標題為“執行動態工作流程 (/run-workflow)”的章節

[Antigravity 應用程式](#tab-panel-351)[Antigravity CLI](#tab-panel-352)Antigravity 應用程式[「Antigravity App」章節](#sr-tab-7)類型 `/run-workflow <task>` 在訊息框中，若出現提示請核准產生的指令碼， 並展開工作流程步驟以追蹤每個階段與代理卡片。請參閱 [動態工作流程](/docs/dynamic-workflows) 用於模型選項與儲存 可重用指令碼。`/run-workflow Review every file in docs/ for broken links or missing summaries, and return a one-line pass/fail note per file.`在 Antigravity App 中啟動 /run-workflow、核准生成的指令碼，並追蹤 Discover 與 Review 階段（加速播放）。Antigravity CLI[「Antigravity CLI」章節](#sr-tab-8)類型 `/run-workflow <task>` 在提示詞處，如有提示請核准產生的指令碼，並按下 Ctrl + O (或開啟 `/tasks`) 以檢視 階段與代理。請參閱 [動態工作流程](/docs/dynamic-workflows) 用於 快速鍵與儲存指令碼。`/run-workflow Review every file in docs/ for broken links or missing summaries, and return a one-line pass/fail note per file.`在 Antigravity CLI 中啟動 /run-workflow、核准指令碼，並按下 Ctrl+O 展開階段與代理（加速播放）。

---

## 常見陷阱

標題為“常見陷阱”的章節

- 不要瞄準 `/swarm` 在同一檔案中的編輯；請使用 **Orchestrator** 或單一 執行緒，讓幫手不會互相衝突。
- 略過 `/boost` 用於日常寫作或沒有測試可 執行的快速編輯。
- 釐清模糊的需求，透過 `/grill-me` 或 `/plan` 在新增額外 助手之前。
- 給予 `/boost` 和 `@verifier` 一個具體的檢查，例如測試或檢查清單。

---

## 後續步驟

「後續步驟」章節

學習單元下一篇遠端工作當你的檔案或裝置在其他地方時工作。

建置指南建置可遊玩的 3D 瀏覽器世界觀看 /swarm 平行建置即時 3D 網頁應用程式。

模型選擇模型比較模型、推理深度與 Orchestrator 搭配。

上一個
擴充 Antigravity

下一步
遠端工作

您的下載已開始您如何得知我們？請選一個。這有助於我們接觸更多像您一樣的人。感謝您讓我們知道！
