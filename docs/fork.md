分叉對話
2-0
Antigravity 應用程式
功能
分叉對話 Antigravity App 功能
Antigravity 應用程式
Antigravity CLI
適用於：
Antigravity 應用程式
Antigravity CLI
# 分叉對話

標題為「分叉對話」的章節

將現有對話分支為新的獨立對話，讓你 測試替代做法、並排比較兩種實作，或 倒回較早回合，而不修改原始討論串。

[Antigravity 應用程式](#tab-panel-289)[Antigravity CLI](#tab-panel-290)Antigravity 應用程式[「Antigravity App」章節](#sr-tab-1)在 Antigravity App 中，在已完成的回合開啟「分叉對話」選單，選擇「在新的 Git Worktree 中分叉」以在隔離的工作副本中建立分支，傳送後續提示詞，並點擊「分叉自」橫幅並排比較兩個討論串。對話分支適用於 Antigravity App 2.36.0 版及 後續版本。Antigravity CLI[「Antigravity CLI」章節](#sr-tab-2)在 Antigravity CLI 中，執行 /fork 將目前工作階段分支為新對話，嘗試替代變更，並執行 /resume 搭配原對話 ID 切換回來。

## 總覽

「總覽」章節

分叉可讓你將一個對話拆分為共用相同 起始上下文的平行分支：

- **從最新回覆或較早回合建立分支**：在 Antigravity App 中，可從任何已完成的代理回合、對話標頭選單，或左側邊欄的任何 對話建立分支。在 Antigravity CLI 中，執行 `/fork` （或 `/branch`）在提示詞處，從目前位置建立分支。
- **在 Git worktree 中隔離程式碼變更**：當 Antigravity App 中的專案資料夾是 Git 儲存庫時，你可以在目前資料夾建立分支，或 建立新 Git worktree，讓兩個分支獨立編輯檔案。
- **比較或切換討論串**：在 Antigravity App 中，點擊 **分叉自** 分叉對話頂部的橫幅，並排檢視 原始與分叉對話，或點擊父標題以 開啟原始對話。在 Antigravity CLI 中，使用以下方式在對話串之間切換 [`/resume`](/docs/cli/commands/resume).
- **將旁支問題轉為完整對話**：在 Antigravity App 中， 延續任何已完成的 [`/btw` 側邊問題](/docs/commands/btw) 作為 頂層對話，當快速查詢發展為實際操作工作時。

## 分岔對話

標題為「分叉對話」的章節

[Antigravity 應用程式](#tab-panel-291)[Antigravity CLI](#tab-panel-292)Antigravity 應用程式[「Antigravity App」章節](#sr-tab-3)你可以從任何已完成代理回合的動作工具列、 對話標題，或左側邊欄的對話清單分叉對話。 從以下三個位置之一開啟分叉選單：  **任何已完成回合**：在你要 建立分支的代理回覆底部，點擊 **分叉對話** （旁邊的分支圖示 **複製** 與回饋按鈕）。從較早回合分叉只會保留 該回合之前的對話記錄。 **對話標頭**：在對話右上方，點擊 **更多動作** (**⋮**）並指向 **分叉**。這會從 最新步驟建立分支，包括回合執行期間（任何進行中的步驟都會 在新分支中取消）。 **左側欄**：將滑鼠停在側邊欄的對話上，點擊 **更多選項** (**⋮**）或在該列上按右鍵，並指向 **分叉** 從其最新步驟分支該對話。   選擇分支對話應在哪裡工作：  **在目前資料夾中分叉**：在同一專案資料夾中持續工作， 不複製或倒回檔案。 **在新的 Git Worktree 中分叉**：適用於 Git 儲存庫。從目前 commit 在同一專案中建立新的 Git worktree，並將未提交（已暫存、未暫存與未追蹤）的變更複製進去，不 修改原始資料夾。   在新對話中傳送你的下一個提示詞。Antigravity 會以以下內容開啟分叉 **分叉自** 頂部的橫幅與可摺疊的 **對話已建立分支** 分支點處的通知。 選擇資料夾或 worktree 目的地[標題為「選擇資料夾或 worktree 目的地」的章節](#choose-a-folder-or-worktree-destination)分叉選單中的目的地取決於你的專案資料夾與你作用中的 [介面版面配置](/docs/settings#interface-layout): 選單選項當它出現時最新回合分叉較早回合分叉**在目前資料夾中分叉**所有資料夾（Git 儲存庫與一般資料夾）。顯示為 **在這個資料夾中分叉對話** 在 Knowledge Work 版面中。在同一資料夾與專案中分支對話。不複製或變更任何檔案。僅倒回對話記錄。資料夾中的檔案維持原狀。**在新的 Git Worktree 中分叉**預設 Software Engineering 版面配置中的 Git 儲存庫。在同一專案中從目前的 commit 建立新的 Git worktree，並將你未提交的變更（已暫存、未暫存與未追蹤）複製進去，原資料夾保持不變。從目前的 commit 建立新的 Git worktree，並複製你目前未提交的變更，而不是倒回檔案，因此 worktree 可能包含分叉回合之後的編輯。在父對話與分叉對話之間導覽[標題為「在父對話與分叉對話之間導覽」的章節](#navigate-between-parent-and-forked-conversations)每個分叉對話都會顯示一個 **分叉自** 下方的橫幅 對話標題： **開啟並排分割檢視**：點擊 **分叉自** 橫幅列，檢視 左側的原始對話與右側的分叉對話 。 **返回原始對話**：點擊 內的父對話標題 **分叉自** 橫幅即可直接開啟原始對話。 若原始對話已刪除，橫幅會顯示 *已刪除的對話*. **檢查分叉通知**：展開 **對話已建立分支** 在對話中的分支 點，檢視父對話 ID、分叉的 產出物目錄，以及任何資料夾或 worktree 附註。 延續 `/btw` 將側邊問題作為對話[標題為「將 /btw 旁支問題延續為對話」的章節](#continue-a-btw-side-question-as-a-conversation)當 [`/btw` 側邊問題](/docs/commands/btw) 在以下位置完成 [側邊面板](/docs/side-panel) 且你想將它轉為完整對話， 請點擊 **延續為新對話** 在分頁標題列中。若你的專案是 Git 存放庫，請選擇 **在目前工作區延續** 或 **在共用 工作區延續**。Antigravity 會從側邊 問題的歷史記錄建立新的頂層對話，帶入任何未傳送草稿或附件，並關閉 側邊問題分頁。Antigravity CLI[「Antigravity CLI」章節](#sr-tab-4)在互動式 CLI 工作階段中，執行 `/fork` （或其別名 `/branch`）將 使用中的對話分支為新的對話 ID：`# Branch the current conversation in the same project and folder
/fork

# Branch using the /branch alias
/branch

# Branch the current conversation into another configured project
/fork <project_id>`  類型 `/fork` （或 `/fork <project_id>`）在提示詞框中，然後按下 Enter.   CLI 會建立新的對話 ID，複製你的對話 記錄、模型選擇、作用中的自訂代理與工作區目錄，並 將你的終端機工作階段切換到新分支： `Forked conversation.
To go back, use: /resume a7c85357-8648-4cf4-b0d1-54d32f828f1c`   在分叉對話中傳送你的下一個提示詞。你的原始對話 維持不變。  分叉到另一個專案[標題為「分叉至另一個專案」的章節](#fork-into-another-project)傳遞一個 `<project_id>` 將你的對話分支副本移至另一個 已設定的 [專案](/docs/projects?tab=cli):`/fork billing-service`CLI 載入 `~/.gemini/config/projects/<project_id>.json`，將 分支對話與該專案建立關聯，把專案的本地端資料夾加入 使用中工作階段，並列印 `/resume` 原始對話的指令：`Forked conversation into project "billing-service".
To go back, use: /resume a7c85357-8648-4cf4-b0d1-54d32f828f1c`如果 `<project_id>` 與有效的專案設定檔不相符， `/fork` 回報錯誤並讓你留在目前對話中。切換分支或從較早的回合分叉[標題為「切換分支或從較早的回合分叉」的章節](#switch-between-branches-or-fork-from-an-earlier-turn) **直接跳至原對話**：執行 `/resume <conversation_id>` 由以下指令印出的指令 `/fork` （或傳入任何唯一 ID 前綴，例如 `/resume a7c85357`). **以互動方式瀏覽所有分支**：執行 [`/resume`](/docs/cli/commands/resume) 不帶任何引數（別名 `/switch` 和 `/conversation`）開啟對話選擇器，在 原始討論串與任何分支之間切換。 **從較早訊息建立分支**：在 CLI 中， `/fork` 一律從 最新步驟分支出來。若要改為就地回滾對話，請執行 [`/rewind`](/docs/cli/conversations#rewinding-a-conversation-with-rewind) （別名 `/undo`），並註明 `/rewind` 也會還原在所選訊息之後 所做的工作區檔案編輯。

## 分叉對話繼承的內容

標題為「分叉對話繼承的內容」的章節

分支會複製截至分支點的對話狀態，同時隔離即時 背景程序：

| 項目 | Antigravity 應用程式 | Antigravity CLI |
| --- | --- | --- |
| **對話紀錄** | 複製截至所選回合的所有訊息、推理與工具輸出。 | 複製截至最新步驟的所有訊息、推理與工具輸出。 |
| **模型與代理設定** | 繼承目前的自訂代理、專案上下文與對話標題中繼資料。 | 繼承所選模型、目前的自訂代理（或在從以下位置分叉時切換代理 [`/agents`](/docs/cli/commands/agents)），工作區目錄與專案。 |
| **工作區檔案** | 以下內容維持不變 **在目前資料夾中分叉**；在目前 commit 建立新 Git worktree，並將未提交（已暫存、未暫存與未追蹤）的變更複製進去，供 **在新的 Git Worktree 中分叉** （不修改原始資料夾；若複製失敗，則退回目前 commit 並顯示警告）。 | 維持不變；在目前工作區目錄中繼續（加上由以下載入的任何資料夾 `/fork <project_id>`). |
| **產出物** | 複製 [產出物](/docs/artifacts) （例如計畫與導覽）、暫存檔案，以及來源對話目前狀態的書籤，複製到新對話的產出物資料夾（上限 256 MiB／2,000 個檔案，略過 `scratch/` 若超過上限則先處理），並更新文字產出物中的對話 ID 參照。對於較早回合的分支，複製的產出物反映的是目前狀態，而非較早回合的狀態。 | 將產出物檔案保留在原對話的產出物資料夾中，不重複建立。 |
| **子代理與背景任務** | 仍附加於原始對話，不會複製到分叉中。開始新的 [子代理](/docs/subagents) 在分支中（如有需要）。 | 仍附加於原始對話，不會複製到分叉中。 |

### 限制

標題為「限制」的章節

- **僅限本機工作階段**：App 中的對話分支與 `/fork` 在 CLI 中無法在以下位置使用 [遠端代理](/docs/remote-agents) 對話。在 CLI 中， `/fork` 是互動式 TUI 指令（可搭配 Google 登入與 Gemini API 金鑰使用），且無法在 headless 模式中使用（`-p` 或 `--print`).
- **App 中已完成的回合**：每回合的 **分叉對話** 按鈕 只會出現在已完成的代理回覆上。若要在回合執行中分支，請使用 **更多動作** (**⋮**) > **分叉** 在對話標題列或 **更多選項** (**⋮**) > **分叉** 在側邊欄中。
- **Git worktree 先決條件**: **在新的 Git Worktree 中分叉** 需要 單一資料夾工作區，且其 Git 存放庫至少有一次提交。對於 多資料夾工作區或尚無提交的存放庫，請使用 **在目前資料夾中分叉** （或先建立初始 commit）。
- **自訂可執行代理**：在 App 中，由可執行自訂代理直接驅動的對話無法建立分支。在 CLI 中， `/fork` 啟動全新的 代理程序，不會帶入記憶體中的程序狀態。
- **同時執行的 CLI 工作階段**：若你開啟已在同一台電腦另一個 CLI 視窗中 使用中的對話，CLI 會顯示橫幅 建議 `/fork` 讓兩個終端機不會寫入同一個對話。

## 在分支、之間選擇 `/btw`, `/compact`，並倒回

標題為「在 fork、/btw、/compact 與倒回之間選擇」的章節

| 目標 | 要使用什麼 | 對紀錄的影響 |
| --- | --- | --- |
| 探索替代做法，且不遺失你目前的討論串 | **分叉對話** （App）或 `/fork` （CLI） | 建立一個新對話，起點為你截至該時間點的紀錄副本。 |
| 不打斷代理，快速提問 | [`/btw <question>`](/docs/commands/btw) | 在獨立的唯讀分支中回答，不觸碰你的主要對話。 |
| 在同一工作上釋放上下文視窗空間 | [`/compact`](/docs/commands/compact) | 將先前的回合摘要為檢查點，並在同一對話中繼續。 |
| 就地復原錯誤的轉向 | **復原** 在較早的提示詞上（App）或 [`/rewind`](/docs/cli/conversations#rewinding-a-conversation-with-rewind) （CLI） | 捨棄目前對話中較晚的回合（在 App 中可選擇保留檔案；在 CLI 中會還原檔案）。 |

## 後續步驟

「後續步驟」章節

- **[旁問指令（`/btw`)](/docs/commands/btw)**：在代理工作時詢問唯讀側邊 問題，並在 App 中將其延續為完整對話。
- **[壓縮指令（`/compact`)](/docs/commands/compact)**：將長 對話摘要為檢查點，以回收上下文視窗空間。
- **[恢復指令（`/resume`)](/docs/cli/commands/resume)**：在 CLI 中搜尋、分組 並在原始與分支對話之間切換。
- **[管理對話](/docs/cli/conversations)**：倒回、列出、清理 並壓縮已儲存的 CLI 對話。
- **[專案](/docs/projects)**：整理資料夾、Git worktree 與 CLI 專案設定，供 `/fork <project_id>`.

上一個
專案

下一步
提及與引用

您的下載已開始您如何得知我們？請選一個。這有助於我們接觸更多像您一樣的人。感謝您讓我們知道！
