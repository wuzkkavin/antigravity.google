擴充 Antigravity
全部
全部
學習
擴充 Antigravity 學習
全部
Antigravity 應用程式
Antigravity CLI
Antigravity IDE
IDE 擴充功能
Antigravity SDK
# 擴充 Antigravity

標題為“擴充 Antigravity”的章節

Antigravity 已可直接讀取與編輯檔案、搜尋網路、執行指令，並 瀏覽頁面。

在以下位置挑選工作地點後 [選擇介面](/docs/learn/choosing-a-surface)， 只加入你的任務所需的最簡單額外層級。不熟悉 AI 代理？請參閱 [AI 代理如何運作](/docs/learn/how-agents-work).

---

## 擴充 Antigravity 的方式

標題為“擴充 Antigravity 的方式”的章節

先從頂部附近開始，只有在較簡單的選項不足時才往下移動。

![圖表：展示擴充 Antigravity 的方式：頂部為內建工具，下方為可選的外掛程式套件，其中包含技能、透過 MCP 的外部連線、透過 MCP Apps 的互動式面板，以及透過 sidecar 的本機背景輔助程式；頁尾註明規則、掛鉤與自訂代理也可以打包在外掛程式中](/assets/image/docs/learn/extension-map-v2.svg)

| 擴充方式 | 它以淺白英文說明的功能 | 何時使用它 |
| --- | --- | --- |
| **內建工具** | 讀取檔案、編輯文字、搜尋網路或執行指令（加上 [Python SDK](/docs/sdk/tools) 函式）。 | 日常工作。 |
| **[技能](/docs/skills)** | 已儲存的逐步指示，附選用範本或指令碼。 | 可重複任務。撰寫或擷取快速、僅在需要時載入的純文字檔案。 |
| **[外部連線（MCP）](/docs/mcp)** | 連線外部 App 的標準方式（Model Context Protocol）。 | 即時存取另一個應用程式。 |
| **[互動式面板（MCP Apps）](/docs/mcp-apps)** | 可按一下的畫面，搭配 MCP（僅限 Antigravity App）。 | 純文字還不夠。 |
| **[背景輔助程式 (sidecar)](/docs/sidecars)** | 在 App 旁執行的自訂背景程式碼（啟用前為關閉狀態）。 | 監看事件或自訂排程。 |
| **[外掛程式](/docs/plugins)** | 一個可分享的套件，將自訂項目打包在一起。 | 重複使用或分享設定。 |

三個夥伴也會與此堆疊並行運作：

- **[規則](/docs/rules)** 設定常駐習慣，例如語氣或命名 （[提示與指示](/docs/learn/prompting)).
- **[掛鉤](/docs/hooks)** 在動作前後執行自動檢查，讓 防護機制總是觸發 （[驗證與防護機制](/docs/learn/verification-and-guardrails)).
- **[自訂代理](/docs/subagents)** 是具有自己 指令與允許工具的專家角色 （[選擇代理模式](/docs/learn/choosing-an-agent-pattern)).

---

## 一個工作流程，涵蓋每種擴充功能類型

標題為“一個工作流程，涵蓋每種擴充功能類型”的章節

想像一個團隊撰寫發行說明、在 Google Docs 中審查、 以視覺方式檢查就緒狀態，並在背景啟動自動稽核。

1. **寫作檢查清單（技能）。** 將團隊的大綱、檢查清單與連結 檢查器儲存在一個技能中（請參閱一個 [範例 `SKILL.md`](/docs/skills#manifest-format-skillmd))。請 Antigravity 草擬發行說明，它會載入該技能並 自動遵循那些步驟。
2. **Google Docs 連線（MCP）。** 加入官方的 [**Google Docs 外掛程式**](/docs/marketplace/?plugin=gdocs#browse-marketplace-plugins) 從 Marketplace（數個 [Google Workspace 外掛程式](/docs/marketplace/?shelf=google-workspace#browse-marketplace-plugins)) 以讀取留言並編輯共用草稿，無需複製貼上。
3. **視覺檢閱面板（MCP App）。** 在 Antigravity App 中，在草稿旁開啟一個可點擊的 檢查清單 ([請參閱 MCP App 範例](/docs/mcp-apps#where-mcp-apps-appear))。CLI（命令列介面）或程式碼編輯器中的團隊成員仍會收到純文字。
4. **背景觸發器（自動化或 sidecar）。** 使用內建 `/automation` 在 App 中，用於簡單的週一提醒以稽核過時頁面（請參閱 [`/automation` 範例提示詞](/docs/commands/automation#example-prompts))， 或在你需要自訂背景程式碼時執行 sidecar，它會監看資料夾 或外部事件，並自動啟動新的檢視聊天 ([範例 sidecar 設定](/docs/sidecars#automations)).

內建工具會編輯檔案，一個 [規則](/docs/rules#activation-modes) 保持 措辭一致，一個 [掛鉤](/docs/hooks#schema-and-file-format) 封鎖對 封存資料夾的編輯，以及一個 [自訂代理](/docs/subagents#example-markdown-custom-agent-code-auditormd) 執行 最後的準確性檢查。最後，將這些部分封裝成一個可分享的外掛程式 （[範例外掛程式版面配置](/docs/build-plugins#directory-structure)) 因此作者只要 一個步驟即可安裝。內建工具已隨附，本機外掛程式 也可以包含 sidecar，啟用前保持關閉（sidecar 不會隨附於 Marketplace 套件中散布）。

如需確切的檔案路徑或疑難排解，請參閱 [MCP](/docs/mcp) 和 [自訂項目探索](/docs/customization-discovery#if-a-customization-doesnt-load).

---

## 在相似選項之間選擇

標題為“在相似選項之間選擇”的章節

### 技能與外部連接（MCP）比較

標題為“技能與外部連線 (MCP) 的比較”的章節

試試 **技能** 當你只需要可重複的步驟時先使用。Antigravity 只會 讀取技能的簡短摘要，直到你的提示詞與其相符（或你執行 `/<skill-name>` 直接），因此額外技能不會拖慢速度或使 聊天變得雜亂。

技能是建立於以下基礎的純文字檔案 [開放的 Agent Skills 標準](https://agentskills.io/home) (在以下位置瀏覽真實範例 [Google 在 GitHub 上的 Agent Skills](https://github.com/google/skills/tree/main/plugins/cloud/google-cloud-developer))， 因此容易閱讀與分享。如果你已有登入的命令列 工具，技能可以引導 Antigravity 使用它，無需額外設定 MCP。

挑選一個 **MCP 連線** (常稱為 MCP 伺服器)，當你需要：

- 即時存取沒有好用命令列工具的應用程式（例如 Google Docs、 Notion、Linear 或資料庫）。
- 內建登入提示詞，取代手動登入或 API 金鑰設定。
- 雲端代管 [遠端代理](/docs/remote-agents) 以連接外部服務 （[遠端工作](/docs/learn/working-remotely)).
- 互動式面板 (MCP App)。

它們也很適合搭配：MCP 為應用程式開啟大門（請參閱 [範例 MCP 導覽](/docs/mcp#example-search-google-developer-docs))，而技能會教 Antigravity 你如何使用它。在 [Python SDK](/docs/sdk/overview)，你可以結合自訂 [Python 工具](/docs/sdk/tools) 和 [MCP 連線](/docs/sdk/mcp) 相同 方式。

### 打造會隨時間進步的技能，透過 `/learn`

標題為“以 /learn 建置隨時間改進的技能”的章節

你不需要手動撰寫技能。帶 Antigravity 走過一次任務，或 在過程中修正錯誤，然後執行 [`/learn`](/docs/commands/learn) (可在 Antigravity App、CLI 與 IDE 擴充功能中使用)。Antigravity 會檢視哪些做法 有效、草擬可重複使用的技能（或規則），並向你展示一項提案以供 [檢閱並核准](/docs/commands/learn#review-and-approve-the-proposal) 在儲存任何內容之前。

技能也會在你每次精進時變得更好。下次你發現新的 邊界案例，或想調整工作做法時，執行 `/learn` 再次執行。與其 建立重複檔案， `/learn` 就地更新你現有的技能，讓你的 指令保持最新，並隨著使用變得更精準。

想與隊友分享技能時，將其儲存在專案資料夾中， 或儲存在個人資料夾中以跨介面重複使用（請參閱 [其中 `/learn` 儲存知識](/docs/commands/learn#where-learn-saves-knowledge)).

### 互動式面板（MCP App） vs. 一次性視覺化 vs. 背景輔助程式

標題為“互動面板 (MCP App) 與一次性視覺與背景幫手的比較”的章節

- **[MCP Apps](/docs/mcp-apps)** 在 Antigravity App 內顯示可重複使用的可點擊畫面：在聊天中、在側邊面板中、全頁，或作為檔案檢視器。 其他介面會顯示純文字。
- **[`/generative_ui`](/docs/commands/generative-ui)** 為 Antigravity App 中的單一聊天建置一次性的圖表、 圖解或原型，無須 MCP 連接。
- **[邊車](/docs/sidecars)** 在 App 旁安靜地執行自訂背景程式碼。 與等待你要求才動作的 MCP 不同，sidecar 會依自訂 排程或外部事件喚醒，並可開啟新的聊天。

Antigravity App 內的範例互動式面板：在聊天中就地顯示、在側邊面板中、全頁面，以及作為自訂檔案檢視器。

### 外掛程式：只是出貨盒

標題為“外掛程式：只是出貨盒”的章節

A **[外掛](/docs/plugins)** 不是在你的電腦上執行的新工具。它 只是一個資料夾，將技能、MCP 連接（包括任何 MCP App 面板）、自訂代理、規則與掛鉤一起封裝在單一版本下。本機 外掛程式也可以包含 sidecar，它們會保持關閉，直到你將其開啟。

先從一個專案資料夾開始。當你準備好在 GitHub 或 以下位置分享你的設定時 [市集](/docs/marketplace)，遵循 [建置外掛](/docs/build-plugins) 封裝你自己的外掛程式。在 App 中安裝的外掛程式會自動更新並同步到 CLI。

---

## 最快的開始方式

標題為“最快的開始方式”的章節

- **擷取或精煉一項技能，透過 `/learn`** 就在帶領 Antigravity 完成可重複任務之後。在儲存任何內容之前核准草稿，並執行 `/learn` 每當你發現新的邊界案例時再次執行。
- **瀏覽並探索技能** 於 **自訂項目** (App 或編輯器側邊 面板）或透過 `/skills` 在 CLI 中。探索可安裝的技能，位於 [市集](/docs/marketplace#browse-marketplace-plugins) (App、CLI `/plugin`，或 web），或參閱 [代理技能](/docs/skills) 以儲存你自己的。
- **安裝外掛** 從 App 中的 Marketplace，並以 `/plugin` 在 CLI 中，或透過執行 `agy plugin install <name>`。請參閱 [與 Google 攜手建置](/docs/build-with-google) 用於 Google 維護的精選項目。
- **從其他 AI 工具轉換過來？** 從以下位置匯入現有設定 [Claude Code](/docs/migration/claude-code), [Codex](/docs/migration/codex), [游標](/docs/migration/cursor)，或 [Gemini CLI](/docs/cli/gcli-migration) 而不修改你的原始檔案。

試著在你想重複的任務完成後立即擷取一項技能：

```
/learn Turn our release-notes checklist into a reusable skill.
```

想要引導協助來撰寫你自己的嗎？執行 [`/agy-customizations`](/docs/commands/agy-customizations) 在聊天中，或 [`/mcp-app-development`](/docs/commands/mcp-app-development) 在 App 中建立 互動式面板。

---

## 後續步驟

「後續步驟」章節

學習單元下一篇選擇代理模式在單一聊天與 Orchestrator、/boost、/swarm 或 /run-workflow 之間做決定。

外掛程式市集瀏覽並安裝精選的 Google 與合作夥伴外掛程式。

參考Model Context Protocol (MCP)連線、登入與疑難排解的完整設定詳細資料。

上一個
選擇介面

下一步
選擇代理模式

您的下載已開始您如何得知我們？請選一個。這有助於我們接觸更多像您一樣的人。感謝您讓我們知道！
