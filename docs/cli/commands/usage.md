模型配額 (/usage) - Antigravity CLI
cli
Antigravity CLI
指令
模型配額 (/usage) - Antigravity CLI Antigravity CLI 指令
Antigravity CLI
適用於：
Antigravity CLI
# 模型配額 (/usage)

「模型配額（/usage）」章節

檢視使用中模型的配額用量並重新整理您的設定。

## 總覽

「總覽」章節

Antigravity CLI 提供 `/usage` 指令（別名 `/quota`）協助您監控資源消耗量。執行時，此指令會從後端重新整理您的模型設定與配額狀態，並開啟互動式 TUI 面板。

## 檢視您的用量

「檢視您的用量」章節

若要開啟 **模型 & 配額** 面板，請依下列步驟操作：

1. 類型 `/usage` （或 `/quota`）於提示方塊中。
2. 按下 Enter.

```
/usage
```

![模型與配額面板](/assets/image/docs/cli/usage-tui.png)

### 互動面板功能

「互動面板功能」章節

該面板會顯示下列詳細資訊：

- **模型配額**：每個模型群組的剩餘配額，例如 Gemini 模型（Gemini Flash 和 Gemini Pro）以及 Claude 和 GPT 模型。同一個群組中的模型共用每週上限和五小時上限。
- **主動刷新**：當您開啟此面板時，CLI 會自動觸發對磁碟上與後端服務配額的全新檢查。

### 導覽控制項

「導覽控制」章節

使用下列鍵盤快捷鍵導覽面板：

| 金鑰 | 動作 |
| --- | --- |
| ↑ / ↓ （或 J / K) | 以一行向上或向下捲動。 |
| PgUp / PgDn | 以一頁向上或向下捲動。 |
| G / Shift + G | 跳至清單的頂部或底部。 |
| Esc （或 Q) | 關閉面板並返回提示詞。 |

## 從 shell 檢查用量

標題為「從你的 shell 檢查用量」的章節

在 Antigravity CLI 中 `v1.5.22` 及之後，執行 `agy usage` 在不啟動互動式工作階段的情況下查看你的配額。它會為每個配額限制印出一列，顯示模型群組、限制、剩餘量（百分比或數量）以及重置時間：

```
agy usage
```

對於指令碼，加入 `--json` 或 `--output-format` (`text`, `json`，或 `stream-json`):

```
agy usage --json
```

這會產生與以下相同的輸出 `agy -p "/usage"`。該 `agy usage` 使用 Gemini API 金鑰登入時無法使用此指令。請在以下位置查看你的金鑰用量 [Google AI Studio](https://aistudio.google.com/usage) 改為。

## 後續步驟

「後續步驟」章節

探索下列指南以進一步了解 CLI 指令與設定：

- **[CLI 參考資料](/docs/cli/reference)**：檢視所有可用的斜線指令與按鍵綁定。
- **[設定、算繪與按鍵繫結](/docs/settings?tab=cli)**：設定預設模型與點數使用偏好。

上一個
/title

下一步
/voice

您的下載已開始您如何得知我們？請選一個。這有助於我們接觸更多像您一樣的人。感謝您讓我們知道！
