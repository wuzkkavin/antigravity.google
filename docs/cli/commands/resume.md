恢復指令（/resume）— Antigravity CLI
cli
Antigravity CLI
指令
繼續指令 (/resume) - Antigravity CLI Antigravity CLI 指令
Antigravity CLI
適用於：
Antigravity CLI
# 恢復指令（/resume）

「恢復指令（/resume）」章節

瀏覽、搜尋並接續先前的對話串，或從命令列即時復原您最近的工作階段。

## 總覽

「總覽」章節

Antigravity CLI 讓您可以維持多個進行中的開發執行緒。 `/resume` 指令會開啟互動式對話選擇器 TUI 面板，供您瀏覽並載入歷史紀錄。您也可以使用指令列旗標，直接從主機終端機繼續工作階段。

---

## 互動式對話選擇器

標題為「Interactive conversation picker」的章節

若要在 TUI 內開啟對話選擇器，請依照下列步驟操作：

1. 類型 `/resume` （或別名（複數） `/switch`, `/conversation`）於提示方塊中。
2. 按下 Enter.

```
/resume
```

您也可以直接從提示詞跳到特定對話串，無須開啟 選擇器，只要傳入其對話 ID（或任何唯一前綴，例如 狀態列顯示的短 ID）：

```
/resume a1b2c3d4
```

如果沒有對話符合該 ID，或簡短前綴符合多個對話，CLI 會回報錯誤，而不會開啟選取器。

### 導覽與搜尋對話

「導覽與搜尋對話」章節

對話選擇器會顯示依最近使用排序（最新在前）的過去對話清單。使用下列控制項與清單互動：

- **搜尋**：開始輸入，即可依標題、 第一個提示詞的第一行或對話 ID 即時篩選對話。
- **導覽**：使用 ↑/↓ 以捲動瀏覽篩選後的 清單。
- **頁面**：使用 ←/→ 以向後與向前翻頁瀏覽 較舊的歷史區塊。
- **切換分組**：按下 Ctrl + F 以在 平面時間順序清單（**對話檢視**）以及依 工作區分組的對話（**分組檢視**），直到您關閉選擇器為止。
- **展開或收合群組**: in **分組檢視**，按下 Ctrl + E 以展開或收合游標下方的 workspace 群組。
- **選取**：突顯目標工作階段並按下 Enter 以載入 它。
- **離開**：按下 Esc 清除搜尋。如果搜尋為空白， Esc 關閉選擇器並讓您回到提示詞。

選擇器底部的鍵盤提示顯示可用的按鍵：

![對話選擇器的 CLI 分頁，列出五個過去的對話，每個都顯示其步驟數與上次更新時間。游標停在第二個對話上，鍵盤提示顯示 Navigate、Page、Select、Rename (F2)、Delete (F4)、Switch Tab，以及 Go back 或 Clear search。](/assets/image/docs/cli/resume-navigate.png)

### 依工作區分組對話

標題為「Grouping conversations by workspace」的章節

預設情況下， `/resume` 選擇器會顯示單一平面清單，依從最新 到最舊的順序排列（`none`）。當您的記錄橫跨多個工作區時，您 可以暫時切換檢視，或變更預設版面配置：

- **暫時切換檢視**：按下 Ctrl + F 在 選擇器內切換 **分組檢視** 和 **對話檢視** 且不 變更您已儲存的設定。此切換會持續到您關閉 選擇器為止，下一次 `/resume` 會在您的預設檢視中開啟。在 **分組 檢視**，按下 Ctrl + E 在群組標頭或該群組中的任何對話上， 以展開或收合該群組。
- **在設定面板中設定持續性預設值** (`/config`）：執行 `/config` （或 `/settings`），選取 **對話選擇器分組**，然後選擇 `grouped` （依工作區分組）或 `none` （平面清單）。
- **在設定檔中設定持續性預設值** (`settings.json`）：設定 `pickerGrouping` 於 `~/.gemini/antigravity-cli/settings.json` （請參閱 [CLI 設定](/docs/settings?tab=cli) ，適用於所有設定選項）。

以下設定會在您每次開啟時，將工作區分組設為預設值 `/resume`:

```
{
    "pickerGrouping": "grouped"
}
```

### 重新命名對話

「重新命名對話」章節

為維持歷程記錄井然有序，您可直接在選擇器中重新命名對話：

1. 使用 ↑/↓ 反白你想重新命名的對話。
2. 按下 F2. 標題會變成可編輯的欄位，並預先填入目前的標題.
3. 輸入新名稱並按下 Enter 儲存，或 Esc 取消。

在下列範例中，第二個對話的標題被取代為 `Integration test setup`:

![在第二個對話上按下 F2 後的對話選擇器。其標題是一個可編輯欄位，現在顯示「Integration test setup」，文字游標位於末尾。](/assets/image/docs/cli/resume-rename.png)

### 刪除對話

「刪除對話」章節

若要清理過時的執行緒，請依照下列步驟操作：

1. 在清單中反白標示目標對話。
2. 按下 F4. A `[Delete? (y/n)]` 確認提示會出現在標題旁。
3. 按下 Enter （或 Y）以確認刪除，或 Esc （或 N）以取消。

例如，按下 F4 在最舊的對話上會顯示此提示：

![在最後一個對話 API Route Discovery 上按下 F4 後的對話選擇器，其標題旁顯示「Delete? (y/n)」確認提示。](/assets/image/docs/cli/resume-delete.png)

### 從 Antigravity 應用程式匯入

「從 Antigravity App 匯入」章節

您可以匯入並繼續在 Antigravity 應用程式中發起的進行中對話串：

1. 在對話選擇器開啟時，按下 Tab 從…切換 **CLI** 分頁至 **其他** 分頁。
2. 反白標示要匯入的桌面對話。
3. 按下 Enter。確認提示 `[Import this conversation? (y/n)]` 出現。
4. 按下 Enter （或 Y）以確認。CLI 會將歷程記錄、內容與工具軌跡複製到您的終端機工作階段。

The **其他** 分頁會列出您在 Antigravity 應用程式中開始的對話：

![對話選擇器的 Other 分頁，列出兩個在 Antigravity App 中開始的對話。所選的對話 Free Plan API Rate Limit 顯示「Import this conversation? (y/n)」提示。](/assets/image/docs/cli/resume-antigravity.png)

---

## 命令列快速鍵

「命令列快速鍵」章節

啟動時，您可以略過 TUI 選擇器，直接繼續工作階段 `agy` 從您的主機 shell。

### 快速恢復上一個工作階段（`-c` / `--continue`)

「快速恢復上一個工作階段（-c / --continue）」章節

若要立即繼續與目前工作區相關的最新單一對話，請執行下列指令：

```
agy -c
```

*（替代方案： `agy --continue`)*

### 恢復特定工作階段（`--conversation`)

「恢復特定工作階段（--conversation）」章節

若要直接依唯一 ID 載入特定對話，請執行下列指令：

```
agy --conversation <conversation-id>
```

---

## 幕後花絮：工作階段快取

「幕後原理：工作階段快取」章節

當您使用 `-c` / `--continue` 旗標，CLI 會使用本機工作區鍵控快取解析目標工作階段。

### 快取檔

「快取檔案」章節

工作階段快取檔具有下列屬性：

- **位置**: `~/.gemini/antigravity-cli/cache/last_conversations.json`
- **格式**：JSON 對應表，將工作區目錄的絕對路徑與其最近使用的工作階段 ID 關聯： `{
    "/usr/local/google/home/username/Develop/my-project": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    "/usr/local/google/home/username/Develop/another-repo": "f9e8d7c6-b5a4-3210-fedc-ba9876543210"
}`

### 解決工作流程

「解決工作流程」章節

CLI 會依下列順序解析工作階段：

1. **啟動**：您執行 `agy -c` 來自 `/path/to/workspace`.
2. **查閱**：CLI 會讀取 `last_conversations.json` 並查閱該金鑰 `/path/to/workspace`.
3. **驗證**：若找到 ID，CLI 會查詢後端以驗證對話仍存在。
4. **載入**：載入適當的工作階段：  若驗證通過，會載入工作階段。 若對話已刪除或金鑰遺失，會為該工作區啟動全新的工作階段。

---

## 另請參閱

「另請參閱」章節

探索下列指南以進一步了解工作階段與設定管理：

- **[管理對話](/docs/cli/conversations)**：了解工作區範圍設定、使用以下方式建立分支 `/fork`，以及使用以下方式列出、清理或壓縮已儲存的對話 `agy conversations`.
- **[CLI 參考資料](/docs/cli/reference)**：檢視所有可用的斜線指令與預設按鍵綁定。
- **[設定、算繪與按鍵繫結](/docs/settings?tab=cli)**：設定算繪模式並自訂鍵盤快速鍵。

上一個
/permissions

下一步
/statusline

您的下載已開始您如何得知我們？請選一個。這有助於我們接觸更多像您一樣的人。感謝您讓我們知道！
