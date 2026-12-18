選擇介面
全部
全部
學習
選擇介面 學習
全部
Antigravity 應用程式
Antigravity CLI
Antigravity IDE
IDE 擴充功能
Antigravity SDK
# 選擇介面

標題為“選擇介面”的章節

Antigravity 在你既有的工作地點與你相遇：桌面 App、終端機、你的 程式碼編輯器，或 Python 程式碼。你不必永遠只選一個，因為 Antigravity App、Antigravity CLI（終端機中的命令列介面）與 IDE 擴充功能（供 VS Code 等程式碼編輯器使用）共用同一個助理與 登入。

如需可篩選的功能矩陣，請參閱 [選擇您的 Antigravity](/docs/overview).

---

## 從這裡開始：你該選哪一個？

標題為“從這裡開始：你應該挑選哪一個？”的章節

| 如果你想… | 從以下開始 | 為什麼它適合 |
| --- | --- | --- |
| 以視覺化方式建置程式碼、檢閱草稿、PDF 或網頁，多工處理或排程工作 | **Antigravity 應用程式** | 桌面工作區，無需命令列，外加一個 **知識工作** 個人 Google 帳戶上的版面配置。 |
| 在終端機中工作、使用遠端伺服器，或在指令碼中自動化步驟 | **Antigravity CLI** (`agy`) | 適合鍵盤操作，且易於以單一指令執行。 |
| 在編輯與除錯時留在目前的程式碼編輯器中 | **IDE 擴充功能** | 在你的檔案旁加入聊天面板與就地編輯預覽。 |
| 讓你的軟體呼叫 Antigravity，或在本地模型上離線執行 | **Python SDK** (開發者程式庫， `google-antigravity`) | 以自訂函式或離線模型從程式碼執行助理。 |

---

## 各介面如何搭配運作

標題為“各介面如何搭配”的章節

The **Antigravity 應用程式**, **Antigravity CLI**，與 **IDE 擴充功能** 是三個 通往以下內容的前門 **相同的助理** 在你的電腦上。對於程式編寫，當你想委派多檔案建置並以視覺化方式檢閱計畫或變更預覽時，請使用 App ，跨平行聊天進行；當你要在游標旁親手編輯與 偵錯時，請使用 IDE 擴充功能。你也可以在同一個 專案中混用：在 App 中啟動草稿、在編輯器中調整細節，並從終端機執行 可重複的檢查。

The **Python SDK** 將其翻轉過來： *你自己的程式* 在幕後呼叫助理，而不是由你直接聊天。

### Antigravity 應用程式

「Antigravity App」章節

獨立的桌面視窗讓你有空間以視覺方式引導任務，並同時執行 多個聊天，側邊面板中有檔案、網頁、PDF、筆記本與變更 預覽。僅供 App 的額外功能包括排程的 **自動化**, [MCP Apps](/docs/mcp-apps) (連結至外部 App 的互動式面板)，以及 透過 SSH（安全遠端連線）的遠端 Linux 資料夾。

![Antigravity App，左側顯示對話，右側側邊面板顯示 Implementation Plan 產出物，訊息框中排入就地檢視留言](/assets/image/docs/learn/app-artifact-comment.png)

**最適合：** 你想要一個視覺工作區，用於寫作、研究、編碼或 執行平行任務。深入了解於 [功能概覽](/docs/features).

#### 介面版面配置

標題為“介面版面配置”的章節

在個人 Google 帳戶上，你可以在設定期間或在下列位置切換版面配置 **設定** > **一般** > **介面版面配置**:

- **軟體工程：** 顯示程式碼預覽、終端機與開發者工具。
- **知識工作：** 隱藏程式設計控制項，專注於聊天、文件與 資料夾。

兩者使用相同的助理、模型、技能與權限。Business 與 Gemini Enterprise 帳號一律使用 **軟體工程**之後。如需知識工作工作區的引導式 第 1 天上手，請參見 [Knowledge Work 入門指南](/docs/learn/knowledge-work), 或檢查 [介面版面配置設定](/docs/settings#interface-layout) 以取得完整的面板 明細。

![Antigravity App 中的「設定 > 一般 > 介面版面配置」，Knowledge Work 與 Software Engineering 並列且已醒目提示](/assets/image/docs/learn/interface-layout-knowledge-work.png)

### Antigravity CLI

「Antigravity CLI」章節

CLI（`agy`) 在你的終端機中執行同一個助理。除了 來回聊天之外，其 [無頭模式](/docs/cli/headless) (`agy -p`) 回答一則 提示詞而不開啟聊天視窗，讓你能輕鬆將其放入指令碼中 ([權限與無人值守執行](/docs/learn/permissions-and-unattended-runs)).

![終端機視窗中的 Antigravity CLI，正在摘要檔案並執行斜線指令](/assets/image/docs/fork/fork-cli-video-poster.png)

**最適合：** 你常駐在終端機、透過 SSH 工作，或想要在指令碼中以單一指令 執行。深入了解於 [CLI 設定與技巧](/docs/cli/using) 和 [CLI 指令](/docs/cli/reference).

### IDE 擴充功能（與其他編輯器）

標題為“IDE 擴充功能（與其他編輯器）”的章節

[IDE 擴充功能](/docs/ide/extensions) 將聊天與內嵌編輯預覽加入 Visual Studio Code、Visual Studio、JetBrains IDE、Zed、Xcode、Eclipse 與 Android Studio（Gemini Enterprise 預覽）。其他程式碼編輯器也可以透過開放的 [代理用戶端通訊協定](https://agentclientprotocol.com) (ACP)，編輯器與 AI 助理之間的標準橋樑；請參閱 [其他編輯器](/docs/ide/extensions/acp) 以進行設定。

![Visual Studio Code，左側顯示 src/format.js 中綠色的內嵌編輯預覽，右側是 Google Antigravity 擴充功能側邊面板，正在說明這些變更](/assets/image/docs/learn/vscode-extension-side-panel.png)

**最適合：** 你正在積極編輯或除錯，並希望協助就在 你的程式碼旁邊。深入了解於 [IDE 擴充功能](/docs/ide/extensions).

### Python SDK

標題為“Python SDK”的章節

The [Google Antigravity SDK](/docs/sdk/overview) (`google-antigravity`) 將 助理嵌入你自己的 Python App 中。接上自訂函式、以程式碼為基礎的 核准規則、外部工具，或離線 [本機模型](/docs/sdk/local-models) 如 LiteRT 與 Ollama，無需 API 金鑰（開發者存取金鑰）。若要改用受管理的 雲端 API，請參閱 [Gemini API Antigravity Agent 文件](https://ai.google.dev/gemini-api/docs/antigravity-agent).

```
import asyncio
from google.antigravity import Agent, LocalAgentConfig

async def main() -> None:
    # Uses your GEMINI_API_KEY by default; see Local models for offline use
    async with Agent(LocalAgentConfig()) as agent:
        response = await agent.chat("Summarize README.md in three bullets.")
        print(await response.text())

asyncio.run(main())
```

**最適合：** 你自己的軟體呼叫助理、在程式碼中強制執行核准規則， 或離線執行。深入了解於 [Antigravity SDK 總覽](/docs/sdk/overview).

---

## 切換時會保留什麼

標題為“切換時哪些內容會延續”的章節

![圖表：比較哪些內容會在 Antigravity App、CLI 與 IDE 擴充功能之間自動延續，哪些內容僅限 CLI 或在 Python SDK 程式碼中另外設定](/assets/image/docs/learn/surfaces-shared-vs-separate-v2.svg)

- **共用的內容：** 你的登入會跨 App、CLI 與 IDE 擴充功能延續。三者也會讀取相同的專案指令與 自訂資料夾（`.agents/` 和 `~/.gemini/config/`)，包括技能 與透過 App 安裝的外掛程式。
- **僅留在 CLI 的內容：** 終端機偏好設定、鍵盤快速鍵與額外的 CLI 技能資料夾會留在 CLI 中。
- **Python SDK 的不同之處：** 你的程式碼會設定自己的指令、 工具、權限與 API 金鑰（或本機模型），並可選擇重用 共用技能。

請參閱 [自訂項目探索](/docs/customization-discovery) 用於資料夾路徑 與 [權限與無人值守執行](/docs/learn/permissions-and-unattended-runs) 以了解權限如何跨介面運作。

---

## 最快嘗試一個的方式

標題為“最快試用一個的方式”的章節

- **Antigravity App：** 安裝自 [快速入門](/docs/getting-started) 並登 入。個人帳戶可以在以下位置切換版面配置 **設定** > **一般** > **介面版面配置**.
- **Antigravity CLI：** 追蹤 [CLI 快速入門](/docs/getting-started?tab=cli)， 執行 `agy`，或試試 `agy -p "Summarize this project"`.
- **IDE 擴充功能與其他編輯器：** 在下列位置挑選你的編輯器 [IDE 擴充功能](/docs/ide/extensions)，或遵循 [其他編輯器](/docs/ide/extensions/acp).
- **Python SDK：** 執行 `pip install google-antigravity`，設定 `GEMINI_API_KEY`， 並開啟 [Antigravity SDK 總覽](/docs/sdk/overview)，或參閱 [本機模型](/docs/sdk/local-models) 以離線執行。

如需企業 SSO（單一登入）或 API 金鑰設定，請參閱 [驗證](/docs/install).

---

## 後續步驟

「後續步驟」章節

學習單元下一篇擴充 Antigravity在技能、外部連線（MCP）、互動式面板、背景輔助程式與外掛程式之間選擇。

Antigravity功能概覽比較 App 與 CLI 共用的功能，以及各介面專屬的額外功能。

SDKAntigravity SDK 總覽安裝 Python 程式庫，並在程式碼中執行你的第一個代理。

建置指南建置可遊玩的 3D 瀏覽器世界在 Antigravity App 或 CLI 中端到端試用這些工作流程。

上一個
驗證與防護機制

下一步
擴充 Antigravity

您的下載已開始您如何得知我們？請選一個。這有助於我們接觸更多像您一樣的人。感謝您讓我們知道！
