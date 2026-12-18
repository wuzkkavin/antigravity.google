管理對話 - Antigravity CLI
cli
Antigravity CLI
功能
管理對話 - Antigravity CLI Antigravity CLI 功能
Antigravity CLI
適用於：
Antigravity CLI
# 管理對話

「管理對話」章節

從命令列繼續先前的開發對話串、將進行中的歷程限定於本機工作區、分支或壓縮工作階段，以及列出、清理或壓縮已儲存的對話。

## 工作區範圍界定

「工作區範圍設定」章節

為維持內容衛生，Antigravity CLI 會將對話歷程記錄範圍直接限定於目前的工作目錄。當您啟動 `agy` 從特定目錄執行時，代理僅顯示並繼續與該特定本機儲存庫或子目錄關聯的工作階段。

這可防止上下文污染，確保代理的語意記憶與權杖限制只聚焦於相關的程式碼庫。

## 恢復工作階段

「恢復工作階段」章節

您可以隨時回到先前的對話，繼續實作、精煉解決方案，或從中斷的工作階段復原。

Antigravity CLI 支援互動式 **工作階段選擇器** TUI 覆蓋層 （`/resume`，或別名 `/switch` 和 `/conversation`），依 ID 直接繼續 （`/resume <conversation-id>` 使用完整 ID 或唯一前綴），以及指令列 旗標（`agy -c` / `agy --continue`）以根據您的使用中 工作區繼續執行緒。在選擇器中，按下 Ctrl + F 以在 平面清單與 workspace 分組檢視之間切換（或設定 `pickerGrouping` 於 `/config`).

如需互動式選取器、工作區分組、鍵盤快速鍵，以及目錄範圍工作階段快取運作方式的完整導覽，請參閱專屬 **[恢復指令指南](/docs/cli/commands/resume)**.

## 使用以下項目分支 `/fork`

「使用 /fork 分支」章節

在開發複雜功能時，您可能想探索多種設計替代方案，同時不遺失進度。 `/fork` 指令可在目前工作區或跨專案中，安全地 進行平行實驗。

執行 `/fork` 不帶引數，以在目前專案中建立分支，或傳入 已設定的 `project_id` 以分叉至另一個專案：

```
/fork
/fork <project_id>
```

*（別名： `/branch`)*

The `/fork` 指令會將截至目前輪次的完整對話記錄 複製到新的獨立工作階段，並印出 `/resume <conversation-id>` 指令，以便隨時跳回原始討論串。如需涵蓋 Antigravity App 與 Antigravity CLI 兩者的完整 導覽，請參閱 [分叉對話](/docs/fork?tab=cli).

### 分叉工作流程

「分支出工作流程」章節

若要將使用中的對話分支為新分支，請依照下列步驟操作：

1. 類型 `/fork` （或 `/fork <project_id>` 以指定另一個已設定的專案） 在提示詞面板內並按下 Enter.
2. CLI 會配置新的唯一工作階段 ID，並複製截至該時間點的對話歷程與上下文，同時保留現有的工作區。當您指定 `<project_id>`，CLI 會載入 `~/.gemini/config/projects/<project_id>.json`，將分叉的 對話附加至該專案，並將其本機資源目錄同步至 您的使用中工作階段（請參閱 [專案](/docs/projects?tab=cli) ，如需專案 設定詳細資訊）。
3. 您使用中的終端機會立即切換到新分支並印出 `/resume <conversation-id>` 指令，適用於您的原始對話串。
4. 如果實驗失敗，請執行印出的 `/resume <conversation-id>` 指令 或開啟 `/resume` 還原你原本穩定的對話分支。

## 使用以下方式倒轉對話： `/rewind`

標題為「Rewinding a conversation with /rewind」的章節

如需原地復原錯誤的回合，而非分支為第二個對話，請執行 `/rewind` （別名 `/undo`）以將對話記錄還原至 較早的訊息：

```
/rewind
```

使用 ↑/↓ 以在倒轉面板中選擇訊息並按下 Enter。CLI 會將對話倒回至 該訊息之前的位置，移除該訊息及其之後的所有內容，並將 訊息文字放回提示詞中，讓您可以編輯並重新傳送。

## 以逐字稿模式瀏覽與倒回

標題為「使用逐字稿模式瀏覽與倒回」的章節

在 Antigravity CLI 中 `v1.5.19` 及之後，按下 Esc 在代理閒置時，於空提示詞上按兩次 以回顧對話，或在不觸及檔案的情況下倒回對話。第一次 Esc 在提示詞下方顯示提示，第二次則會開啟檢視：

- **全螢幕（alt-screen）模式**：開啟逐字稿模式，你可以 捲動、搜尋並倒回對話。
- **內嵌模式**：開啟僅限聊天的倒回選擇器。運作方式類似 `/rewind` 但會保留你的檔案原樣，且只有在對話中有 可倒回的提示詞時才會開啟。

在逐字稿模式中，使用這些按鍵：

| 金鑰 | 動作 |
| --- | --- |
| / | 搜尋對話。按下 n 或 Shift + N 前往下一個或上一個相符項目。 |
| [ / ] | 跳至你傳送的上一個或下一個提示詞。 |
| r | 將對話倒回至某個提示詞。 |
| j / k | 向下或向上捲動。 |
| g / Shift + G | 跳至對話的頂端或底端。 |
| Esc | 清除搜尋。若沒有搜尋，則關閉逐字稿模式。 |
| q | 關閉逐字稿模式。 |

若要倒回，請按下 r 一次以醒目提示要倒回的提示詞（ 最新的提示詞，或若你已向上捲動，則為檢視頂部或其上方最接近的提示詞），然後 按下 r 再次。如果你已用以下方式挑選提示詞 [ 或 ]，一個 r 會立即倒回。CLI 會將該提示詞 放回輸入方塊，讓你可以編輯並重新傳送，而你的工作區檔案 會保持原樣。

## 使用以下方式壓縮長時間工作階段 `/compact`

標題為「使用 /compact 壓縮長時間工作階段」的章節

當長時間工作階段累積大量搜尋輸出或已完成的里程碑時，請執行 [`/compact`](/docs/commands/compact) 將目前為止的對話摘要為檢查點，而不需重新開始：

```
/compact
```

您也可以在以下項目後方傳遞指示 `/compact` （例如， `/compact Now add unit tests for the new handler`）先壓縮，再立即於壓縮後的脈絡中繼續工作。執行 [`/context`](/docs/cli/commands/context) 之後檢視更新後的權杖明細。

## 列出、清理與壓縮已儲存的對話

標題為「Listing, cleaning, and compacting saved conversations」的章節

使用 `agy conversations` 子指令，來自您的 Shell，可檢查已儲存對話佔用的磁碟空間、安全地移除舊有或過大的工作階段，或縮減大型閒置對話資料庫，而無須啟動互動式 TUI。

```
agy conversations <subcommand> [flags] [args]
```

執行 `agy conversations --help` （或 `agy conversations <subcommand> --help`）以列印可用的子指令（`list`, `clean`, `compact`）與旗標。

### 列出已儲存的對話

標題為「Listing saved conversations」的章節

執行 `agy conversations list` 以檢查您已儲存的對話、其磁碟佔用空間，以及是否有任何對話目前在另一個工作階段中開啟：

```
# List the 20 largest saved conversations (default)
agy conversations list

# Sort by oldest first and show up to 50 rows
agy conversations list --sort age --limit 50

# Show all saved conversations without truncation
agy conversations list --limit 0
```

| 旗標 | 預設 | 描述 |
| --- | --- | --- |
| **`--sort`** | `size` | 排序方式： `size` （由大到小排序，同大小時以最近修改者優先）或 `age` （由舊到新）。 |
| **`--limit`** | `20` | 要顯示的對話數量上限。請傳入 `0` 以顯示所有已儲存的對話。 |

輸出範例：

```
Saved conversations: 3 (total 117.1 MB)

ID                                    SIZE     MODIFIED          STATUS  TITLE
3c587aa5-f234-4b1e-9d04-3a1f8c2b9e41  81.3 MB  2026-11-20 14:30  idle    (untitled)
0f6f107f-c720-4c9a-8e12-7d4b1f9a2c08  21.6 MB  2026-11-20 14:32  idle    API cleanup
9b2a4c11-e081-4f3d-a516-2e8c4b7d1a93  14.2 MB  2026-11-27 09:15  active  Fix cache miss
```

每一列會回報完整對話 `ID` （可直接傳遞給 `agy -r <id>` 或 `agy --conversation <id>`），磁碟上總計 `SIZE` （包含資料庫預寫日誌檔案），最後 `MODIFIED` 時間戳記， `STATUS` (`active` 如果已在另一個 Antigravity CLI 或 Antigravity App 處理程序中開啟，否則 `idle`），與 `TITLE` （對話標題、第一個提示詞預覽，或 `(untitled)`）。若存在來自以下時間的壓縮前備份 `agy conversations compact`, `list` 同時會印出備份總數、大小、目錄，以及復原／刪除指令。 `agy conversations list` 嚴格為唯讀，不會修改對話檔案或時間戳記。

### 清理已儲存的對話

標題為「Cleaning saved conversations」的章節

執行 `agy conversations clean` 以依年齡、近期程度、磁碟大小或明確的對話 ID 刪除已儲存的對話：

```
# Preview conversations older than 30 days without modifying disk
agy conversations clean --older-than 30d --dry-run

# Delete conversations older than 30 days while keeping the 10 most recent
agy conversations clean --older-than 30d --keep-recent 10

# Preview conversation trees using at least 100MB on disk
agy conversations clean --min-size 100MB --dry-run

# Delete specific conversations by full ID or unambiguous prefix
agy conversations clean 0f6f107f-c720-4c9a-8e12-7d4b1f9a2c08

# Delete non-interactively in a script
agy conversations clean --older-than 30d --yes
```

至少傳入一個規則篩選器（`--older-than`, `--keep-recent`, `--min-size`）或一或多個對話 ID。您無法在同一指令中同時結合明確的對話 ID 與規則篩選器。

| 旗標／引數 | 預設 | 描述 |
| --- | --- | --- |
| **`--older-than`** `<duration>` | — | 比對早於指定期間的對話（例如， `30d`, `2w`, `24h`）。支援 `d` （天）， `w` （週），以及標準持續時間單位（`h`, `m`, `s`）。依據主要對話及其子代理的最新修改時間進行評估。 |
| **`--keep-recent`** `<N>` | `0` | 務必保留 `<N>` 最近修改的主要對話（及其子代理），即使其符合其他篩選條件。 |
| **`--min-size`** `<size>` | — | 比對磁碟上總大小至少為此大小的對話（例如， `50MB`, `500KB`, `1GB`, `1.5GB`；支援 `B`, `KB`/`KiB`, `MB`/`MiB`, `GB`/`GiB` 以 base-1024 單位計算）。根據主對話及其所有子系子代理的總大小進行評估。 |
| **`[id...]`** | — | 一個或多個完整對話 ID（來自 `agy conversations list`）或明確的 ID 前置詞。若前置詞符合多個對話，請傳入更長的前置詞。無法與規則篩選器併用。 |
| **`--dry-run`** | `false` | 預覽符合的對話與進行中的略過項目，不會刪除或修改磁碟上的任何檔案。 |
| **`--yes`**, **`-y`** | `false` | 略過互動式 `[y/N]` 確認提示。執行非互動式指令時為必要，除非 `--dry-run` 已設定。 |

#### 子代理樹狀預覽

標題為「Subagent tree preview」的章節

規則篩選器（`--older-than`, `--keep-recent`，與 `--min-size`）會將每個主要對話連同其所有子代子代理視為單一子樹進行評估。刪除前，或當您傳入 `--dry-run`—CLI 會印出一棵樹狀結構，顯示每個相符的主要對話及其巢狀子代理：

```
Matched 1 main conversation(s) and 2 subagent(s) to delete (178.8 MB on disk):
  ID                                       SIZE     MODIFIED    ROLE      TITLE
  0f6f107f-c720-4c9a-8e12-7d4b1f9a2c08     21.6 MB  2026-11-08  main      API cleanup (178.8 MB with subagents)
  ├─ 3c587aa5-f234-4b1e-9d04-3a1f8c2b9e41  81.3 MB  2026-11-08  subagent  (untitled)
  └─ 0cdbb2e3-0341-4a7b-9c21-6f5e8d1a4b29  75.9 MB  2026-11-08  subagent  (untitled)

Dry run only; no changes made.
```

每一列會顯示各自的磁碟大小，而 `main` 資料列在子代理存在時，也會顯示合併的子樹總計。子樹會由下而上移除（先移除子代理，再移除其父對話），讓中斷的刪除不會留下孤立的子代理工作階段。

### 壓縮已儲存的對話

標題為「Compacting saved conversations」的章節

執行 `agy conversations compact` 以縮減磁碟上大型閒置對話資料庫，而不刪除您的對話記錄。與 `/compact` （用於摘要即時工作階段中的提示詞上下文）， `agy conversations compact` 會去除重複的中繼資料，並離線回收閒置的資料庫頁面，同時將您的原始檔案保留為可還原的備份。

```
# Preview idle conversations >= 10 MB eligible for compaction
agy conversations compact --dry-run

# Compact eligible idle conversations (keeps originals as backups)
agy conversations compact

# Compact specific conversations by full ID or unambiguous prefix
agy conversations compact 0f6f107f-c720-4c9a-8e12-7d4b1f9a2c08

# Restore a conversation from its pre-compact backup
agy conversations compact --undo 0f6f107f-c720-4c9a-8e12-7d4b1f9a2c08

# Delete all pre-compact backups to permanently free disk space
agy conversations compact --delete-backups

# Delete a specific backup non-interactively
agy conversations compact --delete-backups 0f6f107f-c720-4c9a-8e12-7d4b1f9a2c08 --yes
```

當您執行 `agy conversations compact` 若無對話 ID，它會選取所有至少 **10 MB** 位於磁碟上，且在最近 **10 分鐘**，未在其他處理程序中開啟，且尚未有壓縮前備份。當您傳入明確的 `[id...]` 引數時，系統會忽略 10 MB 大小門檻，但閒置、作用中工作階段與既有備份檢查仍然適用。

| 旗標／引數 | 預設 | 描述 |
| --- | --- | --- |
| **`[id...]`** | — | 選用的完整對話 ID 或明確的前綴。進行壓縮時，僅針對這些對話（忽略 10 MB 門檻）。須與 `--undo`；可選擇搭配 `--delete-backups` （省略即刪除所有備份）。 |
| **`--dry-run`** | `false` | 預覽符合的對話或備份，不會修改磁碟。 |
| **`--undo`** | `false` | 從壓縮前的備份還原指定的對話 ID。與以下互斥： `--delete-backups`. |
| **`--delete-backups`** | `false` | 永久刪除壓縮前的備份（全部備份或僅指定的 ID），以釋出磁碟空間。刪除後，壓縮即無法復原。與以下互斥： `--undo`. |
| **`--yes`**, **`-y`** | `false` | 略過互動式 `[y/N]` 確認提示。執行非互動式指令時為必要，除非 `--dry-run` 已設定。 |

壓縮絕不會就地編輯原始資料庫。它會先寫入經過重複資料刪除與清理的副本，略過壓縮後副本未變小，或來源檔案在執行中途變更的任何對話，保留原始修改時間戳記，換入壓縮後的檔案，並將原始檔案移至 `conversations_precompact/` 位於您的應用程式資料目錄內。壓縮完成後，CLI 會印出壓縮前後的大小，以及復原或刪除備份的指令。

### 安全性保證

標題為「Safety guarantees」的章節

- **使用中與近期工作階段保護**：兩者 `clean` 和 `compact` 跳過目前在另一個 Antigravity CLI 或 Antigravity App 處理程序中開啟的對話（適用於 `clean`，主要／子代理樹中任何位置有使用中成員時，會略過整個子樹）。 `compact` 同時會跳過最近 10 分鐘內修改過的對話，以及任何已有壓縮前備份的對話，確保真正的原始檔永遠不會被覆寫。
- **可還原的壓縮**: `compact` 會將每個原始資料庫保留在 `conversations_precompact/` 直到您驗證對話並執行 `agy conversations compact --delete-backups`。使用以下方式刪除對話 `clean` 同時會移除其壓縮前備份。
- **已保留的產出物**：清理或壓縮對話時，使用者可見的產出物檔案（例如實作計畫與導覽）會保持完整。
- **明確確認**：互動式終端機會提示 `[y/N]` 在刪除、壓縮、還原或移除備份之前。非互動式 Shell（例如管道指令或 CI 工作）除非您傳入 `--yes` (`-y`）或 `--dry-run`.

## 後續步驟

「後續步驟」章節

探索代理如何處理複雜的非同步作業與平行任務：

- **[背景工作與子代理](/docs/subagents?tab=cli)**：監控子代理並處理快速通道核准。
- **[設定、算繪與按鍵繫結](/docs/settings?tab=cli)**：設定算繪緩衝區並覆寫 JSON 偏好設定。
- **[權限與沙箱](/docs/sandbox?tab=cli)**：管理安全設定檔與系統指令清單。
- **[建立 3D 立體彈出海報工作室](/docs/learn/build-3d-pop-out-poster-studio)**：練習 `/rewind`, `/btw`，與 `/copy btw` 在實作建置指南中端到端完成。

上一個
提示與互動

下一步
執行模式

您的下載已開始您如何得知我們？請選一個。這有助於我們接觸更多像您一樣的人。感謝您讓我們知道！
