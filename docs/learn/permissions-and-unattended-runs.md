權限與無人值守執行
全部
全部
學習
權限與無人值守執行 學習
全部
Antigravity 應用程式
Antigravity CLI
Antigravity IDE
IDE 擴充功能
Antigravity SDK
# 權限與無人值守執行

標題為“權限與無人值守執行”的章節

[驗證與防護機制](/docs/learn/verification-and-guardrails) 涵蓋 日常安全習慣。一旦你選擇了 [介面](/docs/learn/choosing-a-surface) 與一個 [代理模式](/docs/learn/choosing-an-agent-pattern)，兩個問題即可設定你的 舒適程度：

1. **Antigravity 在不詢問的情況下能做多少？**
2. **它執行時你會看著嗎？**

---

## Antigravity 在不詢問的情況下能做多少？

標題為“Antigravity 不經詢問能做多少？”的章節

三種控制方式由最廣泛到最嚴格層層疊加：

1. **起始預設或模式：** 設定 Antigravity 是自行編輯檔案、執行 指令或使用工具，還是先詢問。
2. **[沙箱](/docs/sandbox) (供指令使用的圍欄空間)：** 讓 終端機指令（你電腦上的文字指令）保留在你的專案 資料夾內，且無未經核准的網路存取。
3. **規則與 [掛鉤](/docs/hooks) (自動覆寫與檢查)：** 自訂 規則永遠優先（**拒絕** > **詢問** > **允許**)，而掛鉤會在動作前後 自動執行額外檢查。

### 挑選起始層級

標題為“挑選起始層級”的章節

比較桌面版中的權限等級 **Antigravity 應用程式** 與終端機 **Antigravity CLI** (命令列介面)：

| 情境 | Antigravity 應用程式 | Antigravity CLI | 預期內容 |
| --- | --- | --- | --- |
| **敏感檔案** | **要求審查** | `default` | 在敏感動作前詢問；加入 `Deny` 禁止項目的規則。 |
| **日常工作** | **要求審查** *(App 預設值)* | `default` + `--sandbox` *（或 `accept-edits`)* | App 會在可用時自動執行沙箱化指令，超出沙箱範圍時則會詢問；CLI 會將指令限制在沙箱內，但執行前仍會詢問，除非 `toolPermission` 設為 `proceed-in-sandbox` (`default` 也會在檔案編輯前詢問）。 |
| **更快的受監督工作** *(個人帳號)* | **自動** | `auto` *(可用時為 CLI 預設值)* | 安全動作會自動執行；有風險的動作會暫停詢問。 |
| **僅限受信任的隔離空間** | **Turbo** | `--dangerously-skip-permissions` | 關閉沙箱並略過大多數核准提示；明確的 `Deny` 規則與敏感的瀏覽器提示仍適用。 |

### 快速變更權限等級

標題為“快速變更權限層級”的章節

[Antigravity 應用程式](#tab-panel-355)[Antigravity CLI](#tab-panel-356)Antigravity 應用程式[「Antigravity App」章節](#sr-tab-1)在下列位置挑選全域預設 **設定** > **一般** > **全域權限** > **權限預設**，在以下位置依專案覆寫 **設定** > **專案**，或 從訊息框的權限選單切換。請參閱 [權限](/docs/permissions).![在 Antigravity App 訊息框上方開啟的本地權限選擇器，顯示 Request Review 已勾選，旁邊有 Default、Auto 與 Turbo](/assets/image/docs/learn/permissions-picker-learn.png)*顯示於下列項目之前 `v2.39.0`；較新的版本會合併沙箱化的 **預設** 預設值至 **要求審查**.*Antigravity CLI[「Antigravity CLI」章節](#sr-tab-2)按下 Shift + Tab 以循環切換 `default`, `accept-edits` (自動核准檔案編輯)， `auto`，與 `plan` (在編輯前 概述計畫)。你也可以傳入 `--mode` 或 `--sandbox` 用於一次執行，或以以下方式編輯 規則 [`/permissions`](/docs/cli/commands/permissions)。請參閱 [選擇執行模式](/docs/cli/modes).![自動模式下的 Antigravity CLI，顯示 auto 狀態列標籤與 Shift+Tab 模式提示](/assets/image/docs/learn/cli-modes-auto-learn.png)

需要 allow/deny 以外的自動化護欄嗎？請參閱 [擴充 Antigravity](/docs/learn/extending-antigravity) 和 [掛鉤](/docs/hooks).

---

## 它執行時你會看著嗎？

標題為“執行時你會在旁觀看嗎？”的章節

若要從另一台裝置查看即時聊天，請使用 [遠端工作](/docs/learn/working-remotely)。否則，請讓執行模式 符合你的排程：

| 執行模式 | 持續多久 | 介面 | 未核准的動作 | 適用於 |
| --- | --- | --- | --- | --- |
| **一般聊天** | 在你聊天時 | App、CLI、IDE 擴充功能（程式碼編輯器） | 暫停並詢問 | 日常寫作、程式設計、問題解答。 |
| **[`/goal`](/docs/commands/goal)** | 直到 Antigravity 驗證目標完成 | App、CLI、IDE 擴充功能 | 暫停並詢問 | 有明確終點的較大任務。 |
| **[`/schedule`](/docs/commands/schedule)** | 聊天保持開啟時的一次性計時器或重複排程 | App、CLI、IDE 擴充功能 | 目前的聊天規則 | 當天提醒與簽到確認。 |
| **[`/automation`](/docs/commands/automation)** | 在 App 重新啟動後仍保留；每次執行都是全新聊天 | 應用程式 | 自動封鎖 | 每日摘要與每週報告。 |
| **[`agy -p`](/docs/cli/headless)** | 一次性終端機執行（無互動聊天）；執行一次後結束 | CLI | 自動封鎖 | 指令碼與自動化檢查。 |

皆非 `/automation` 亦不 `agy -p` 停滯等待點擊；任何 未核准的內容都會自動被封鎖（`agy -p` 將被封鎖的動作記錄到錯誤 輸出，並仍正常結束，結束碼為 `0`，因此指令碼應檢查其輸出）。 要在 Python 中嵌入 Antigravity？請使用 [Python SDK（開發者程式庫）政策](/docs/sdk/policies).

### 快速範例

標題為“快速範例”的章節

#### 聊天中確認進度(`/schedule`)

標題為“聊天內簽到確認 (/schedule)”的章節

[Antigravity 應用程式](#tab-panel-357)[Antigravity CLI](#tab-panel-358)Antigravity 應用程式[「Antigravity App」章節](#sr-tab-3)`/schedule every weekday at 9am, check meeting-notes for new files and list open action items with owners`隨時請 Antigravity 列出或取消它。在 Antigravity App 中設定平日上午 9 點的 /schedule 計時器，同時訊息框保持就緒。Antigravity CLI[「Antigravity CLI」章節](#sr-tab-4)在互動式的 `agy` 終端機工作階段， `/schedule` 使用相同指令， 並在該終端機工作階段保持開啟期間保持作用中：`/schedule every weekday at 9am, check meeting-notes for new files and list open action items with owners`使用中的排程會顯示在畫面底部的任務計數與以下位置 `/tasks`，你可以在該處按下 Enter 以了解詳細資訊或 k 以 停止一個（或請 Antigravity 取消它）。在 Antigravity CLI 中設定平日上午 9 點的 /schedule 計時器，並在 /tasks 中檢視。

#### 背景任務 (`/automation`)

標題為“背景任務 (/automation)”的章節

[Antigravity 應用程式](#tab-panel-359)[Antigravity CLI](#tab-panel-360)Antigravity 應用程式[「Antigravity App」章節](#sr-tab-5)`/automation every Monday at 9am Pacific time, check my open pull requests and list any with failing checks`挑選執行頻率、你的時區，以及選用的測試執行。新工作會以 **已暫停** 於 **自動化** 分頁，讓你可以先檢閱已儲存的權限。在 Antigravity App 的 Automations 分頁中設定並開啟重複工作。Antigravity CLI[「Antigravity CLI」章節](#sr-tab-6)`/automation` 僅限 App。在 CLI 中，請使用 [`/schedule`](/docs/commands/schedule) 在開啟的聊天期間，或觸發 [`agy -p`](/docs/cli/headless) 從你的系統 排程器。

#### 一次性終端機執行（`agy -p`)

標題為“一次性終端機執行 (agy -p)”的章節

[Antigravity 應用程式](#tab-panel-361)[Antigravity CLI](#tab-panel-362)Antigravity 應用程式[「Antigravity App」章節](#sr-tab-7)一次性 `-p` 模式僅限 CLI。在 App 中，請使用 [`/schedule`](/docs/commands/schedule) 或 [`/automation`](/docs/commands/automation).Antigravity CLI[「Antigravity CLI」章節](#sr-tab-8)將你的提示詞緊接在下列項目之後 `-p`:`agy -p "Check README.md for broken relative file links and list any mismatches." \
  --sandbox \
  --output-format json \
  --print-timeout 10m`請參閱 [無頭模式](/docs/cli/headless) 用於輸出格式與指令碼撰寫 選項。執行沙箱化的一次性 agy -p 指令，為指令碼印出機器可讀結果並乾淨結束。

---

## 確保無人值守執行安全

標題為“確保無人值守執行安全”的章節

- 保持沙箱開啟，使指令留在你的專案資料夾內，且無 未經核准的網際網路存取。
- 只核准任務所需的特定動作，並在啟用已暫停的 自動化之前，檢視其權限。
- 通過 `--print-timeout` (加上特定模式與模型）於 `agy -p` 指令碼， 因為沒有預設逾時。
- 以互動方式登入一次，使用 `agy` 在撰寫指令碼之前，並檢查錯誤輸出 以查看被封鎖的動作（`agy -p` 仍會結束 `0` 當動作被封鎖時）。
- 儲存 **Turbo** 和 `--dangerously-skip-permissions` (CLI 中與 Turbo 對應的選項)，僅供隔離且受信任的空間使用。兩者都會關閉沙箱，不過明確的 `Deny` 規則與敏感的瀏覽器步驟（如檔案上傳）仍 適用。

---

## 後續步驟

「後續步驟」章節

學習單元下一篇Knowledge Work 入門指南設定知識工作版面、連接本機資料夾與 Google Workspace，並安全審查草稿。

參考權限完整的允許/詢問/拒絕規則、優先順序，以及 App 與 CLI 設定。

排程自動化指令（/automation）具備限定範圍權限的持續性背景工作。

CLI 自動化無頭模式agy -p 的選項、輸出格式與指令碼模式。

上一個
遠端工作

下一步
Knowledge Work 入門指南

您的下載已開始您如何得知我們？請選一個。這有助於我們接觸更多像您一樣的人。感謝您讓我們知道！
