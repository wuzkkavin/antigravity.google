Agent Client Protocol (ACP) - IDE 擴充功能
ide
IDE 擴充功能
開始使用
Agent Client Protocol (ACP) - IDE 擴充功能 IDE 擴充功能 開始使用
IDE 擴充功能
# 代理用戶端通訊協定 (ACP)

標題為「Agent Client Protocol (ACP)」的章節

在任何支援下列通訊協定的編輯器中使用 Antigravity [代理用戶端通訊協定](https://agentclientprotocol.com) （ACP）。Antigravity CLI 內含 ACP 伺服器， `agy acp`，因此任何 ACP 用戶端都可以執行它，並在自己的面板中與代理聊天。JetBrains IDE、Android Studio 與 Zed 原生支援 ACP，並提供從以下位置一鍵安裝 [ACP Registry](https://agentclientprotocol.com/get-started/registry)。其他編輯器也可以手動連線（VS Code 請使用官方的 [VS Code 擴充功能](/docs/ide/extensions/vscode)；Xcode 請使用 [Xcode Intelligence](/docs/ide/extensions/xcode)).

`agy acp` 會啟動一個透過以下方式使用 JSON-RPC 通訊的 ACP 伺服器： `stdin` 和 `stdout`。您的編輯器會將它作為子程序啟動、傳送提示詞，並在其原生 UI 中算繪代理的回覆、工具呼叫、檔案差異和權限要求。代理、其工具和您的設定都來自 Antigravity CLI，因此代理在編輯器中的行為與在終端機中相同。

這支影片示範如何設定自訂本機 `agy acp` Zed 編輯器中的代理：

## 開始之前

「開始之前」章節

若你從 ACP Registry 安裝 Antigravity（JetBrains IDE、Android Studio 或 Zed），請略過本節——你的編輯器會安裝並更新 `agy acp` 自動完成。只有在你設定另一個 ACP 用戶端或覆寫時才完成這些步驟 `agy acp` 搭配本機 Antigravity CLI 安裝的旗標：

- [安裝 Antigravity CLI](/docs/getting-started?tab=cli) 並確認 `agy` 在您的 `PATH`: `agy --version`
- 使用互動式⋯登入一次 `agy` 工作階段（或執行 `agy acp --login` 用於個人 Google 帳戶）。 `agy acp` 會重複使用快取的憑證。若要改從編輯器進行驗證，請參閱 [驗證](#authentication).
- 尋找以下項目的絕對路徑 `agy`。有些編輯器會在沒有您 Shell 的 `PATH`: `which agy`

## 連結您的編輯器

標題為「連線您的編輯器」的章節

JetBrains IDE、Android Studio 與 Zed 提供從以下位置一鍵安裝 [ACP Registry](https://agentclientprotocol.com/get-started/registry)，它會啟動 `agy acp --process-per-session` 自動完成。若你想執行本機，請使用下方的自訂代理設定 `agy` 直接使用二進位檔或自訂 [旗標](#flags)。每個自訂設定都會註冊同一個指令： `agy` 搭配該引數 `acp`.

[VS Code](#tab-panel-312)[Zed](#tab-panel-313)[JetBrains IDEs](#tab-panel-314)[Android Studio](#tab-panel-315)[Xcode](#tab-panel-316)[其他用戶端](#tab-panel-317)VS Code[標題為「VS Code」的章節](#sr-tab-1)VS Code 不原生支援 ACP。請安裝社群 [ACP 用戶端](https://marketplace.visualstudio.com/items?itemName=formulahendry.acp-client) 擴充功能，然後將 Antigravity 新增至您的使用者 `settings.json`:`{
  "acp.agents": {
    "Antigravity": {
      "command": "agy",
      "args": ["acp"]
    }
  }
}`如要開始工作階段： 開啟 **ACP 用戶端** 從活動列檢視。 執行 **ACP：連結至代理** 從命令選擇區中選擇 **Antigravity**. 在以下位置輸入提示詞 **對話** 面板。 ![VS Code 使用者 settings.json，在 acp.agents 下以命令 agy 與引數 acp 註冊 Antigravity](/assets/image/docs/cli/acp-vscode-config.png)Zed[「Zed」章節](#sr-tab-2)如需從 ACP Registry 一鍵安裝，請參閱專門的 [Zed](/docs/ide/extensions/zed) 指南。若要執行本機 `agy` 二進位檔，請在你的 Zed 中將 Antigravity 新增為自訂代理伺服器 `settings.json` (**zed：開啟設定檔**):`{
  "agent_servers": {
    "Antigravity": {
      "type": "custom",
      "command": "agy",
      "args": ["acp"]
    }
  }
}`如要開始工作階段，請開啟代理面板，然後按一下 **+**，然後選擇 **Antigravity** 下方 **外部代理**.![Zed settings.json，在 agent_servers 下以命令 agy 與引數 acp 註冊 Antigravity](/assets/image/docs/cli/acp-zed-config.png)![Zed Agent Panel 的新討論串選單，在「External Agents」下列出 Antigravity](/assets/image/docs/cli/acp-zed-new-thread.png)JetBrains IDEs[標題為「JetBrains IDE」的章節](#sr-tab-3)如需從 ACP Registry 一鍵安裝，請參閱專門的 [IntelliJ 架構 IDE](/docs/ide/extensions/jetbrains) 指南。若要執行本機 `agy` 二進位檔，JetBrains IDE（IntelliJ IDEA、PyCharm、GoLand、WebStorm 等）會在以下位置執行自訂 ACP 代理 **AI 聊天** 工具視窗，隨附 **AI 助理** 外掛程式。如果 AI Chat 要求您安裝此外掛程式，請按一下 **安裝外掛程式**.IDE 會從⋯讀取自訂代理 `~/.jetbrains/acp.json`。從 **AI 聊天** 工具視窗，包含 **新增自訂代理**，或自行建立：`{
  "agent_servers": {
    "Antigravity": {
      "command": "/absolute/path/to/agy",
      "args": ["acp"]
    }
  }
}`使用來自以下位置的絕對路徑 `which agy`。JetBrains IDE 不一定會繼承您 Shell 的 `PATH`.重新開啟 **AI 聊天** 工具視窗，然後選取 **Antigravity** 從提示詞方塊下方的代理選擇器中選取。![IntelliJ IDEA AI 聊天（已將 Antigravity 選為代理），顯示針對 main.py 編輯的權限要求，附有「允許」與「拒絕」按鈕](/assets/image/docs/cli/acp-jetbrains-permission.png)Android Studio[標題為「Android Studio」的章節](#sr-tab-4)在 Android Studio 中，可透過 ACP Registry 取得 Antigravity。如需安裝、設定與權限指引，請參閱專門的 [Android Studio](/docs/ide/extensions/android-studio) 指南。[適用於 Android Studio 的 Antigravity](/docs/ide/extensions/android-studio)從 ACP Registry 在 Android Studio 中安裝並設定 Google Antigravity。Xcode[「Xcode」章節](#sr-tab-5)如需透過 Xcode Intelligence 內建安裝，請參閱專門的 [Xcode](/docs/ide/extensions/xcode) 指南。若要連接本機 `agy` 手動使用二進位檔： 開啟 **Xcode > 設定 > Intelligence**. 在 **代理**，按一下 **新增代理**. 設定 **指令** 至來自以下位置的絕對路徑： `which agy`。Xcode 不會展開 `~` 或讀取您的 Shell 的 `PATH`. 設定 **引數** 至 `acp`，然後按一下 **新增**. 其他用戶端[標題為「其他用戶端」的章節](#sr-tab-6)任何 ACP 用戶端都可以啟動 Antigravity CLI。請設定以專案目錄為工作目錄來執行此指令：`agy acp`若要將每個工作階段隔離在其自己的工作者程序中（與 ACP Registry 設定相符），請傳入 `--process-per-session` (`agy acp --process-per-session`)。伺服器透過以下方式使用 ACP 通訊協定第 1 版 `stdio` 並以以下身分識別自己 `Antigravity ACP Server`.

## 與代理合作

標題為「與代理合作」的章節

連線後，請以與在終端機中相同的方式向代理發出提示詞。編輯器會顯示回合的每個步驟：

- **工具呼叫** 會在執行時顯示，並附上其觸及的命令或檔案。
- **編輯** 以差異形式串流回來，讓您可以在編輯器中審查變更。
- **權限要求** 暫停該回合，直到您允許或拒絕該動作。
- **斜線指令** Antigravity CLI 支援的項目會出現在用戶端的命令選單中。
- **對話標題** 會隨著工作階段進行而自動更新。
- **附件與嵌入資源**：將圖片、音訊、影片、PDF 與工作區檔案貼上或附加為提示詞中的上下文。
- **問題**：當代理提出問題時，支援 ACP 引導式表單的用戶端會顯示原生表單。其他用戶端會在聊天中顯示問題。
- **引導**：在回合進行中傳送提示詞會引導該回合，而非開始新的回合。
- **取消**：取消回合會結束進行中的工具呼叫，並捨棄待處理的權限要求。

![Zed 權限卡片，詢問是否允許或拒絕 Antigravity 要求的 Git 指令](/assets/image/docs/cli/acp-zed-permission.png)

![Antigravity 的行內差異、python3 執行作業與執行輸出，顯示在 Zed 代理面板中已編輯的 main.py 旁邊](/assets/image/docs/cli/acp-zed-result.png)

### 模型、思考層級與模式

標題為“模型、思考層級與模式”的章節

伺服器提供三種工作階段選項，用戶端會將其顯示為選擇器：

| 選項 | ID | 值 |
| --- | --- | --- |
| 模型 | `model` | 您的帳戶可用的模型 |
| 思考層級 | `thought_level` | `None`, `Low`, `Medium`, `High`, `Extra`, `Max` (當目前使用模型提供 effort 變體時顯示) |
| 模式 | `mode` | `Default`, `Accept edits`, `Auto`, `Plan` |

每個 ACP 用戶端都會收到你的帳號可用的模型。該 `Mode` 選項也會透過 `session/set_mode`:

- **預設** (`default`)：依照你的權限設定，在編輯與指令前先詢問。
- **接受編輯** (`accept-edits`)：不詢問即核准工作區中的檔案編輯。
- **自動** (`auto`)：核准編輯與安全指令，並在不可逆動作前先詢問。當你的環境與帳號可使用 Auto 模式與作業系統終端機沙箱時提供。
- **計畫** (`plan`)：在執行任務前仔細規劃。

### 權限

標題為「權限」的章節

代理想要執行命令或變更檔案時，用戶端會顯示包含以下內容的權限請求 **允許** 和 **拒絕** 選項。您的 [CLI 權限規則](/docs/permissions?tab=cli) 仍適用：您的規則已允許或拒絕的動作不會提示。

若要在自訂本機設定中完全略過提示，請新增 `--dangerously-skip-permissions` 至代理的 `args`。僅在 [沙箱化](/docs/sandbox) 或用完即棄的環境。

### 工作階段

標題為「工作階段」的章節

伺服器支援載入、恢復、列出、分支與關閉工作階段。支援這些 ACP 功能的用戶端可以重新開啟先前的 Antigravity 對話，而不必開始新的對話。恢復工作階段會重新開啟對話，但不會重播其歷史記錄。具有多根工作區的編輯器（例如 Zed）也可以傳送額外的工作區資料夾。

分支工作階段(`session/fork`) 從既有對話的副本啟動新的工作階段，讓你探索不同方向而不改變原始對話。新的工作階段可立即接收提示詞，且不會重播複製的歷史紀錄。支援 fork 點的用戶端（例如 JetBrains IDE）也可以從特定的代理訊息進行 fork。

工作階段清單顯示由 Antigravity CLI 儲存的對話，以及來自較早 ACP 擴充功能版本、尚未匯入的對話；當你載入、恢復或分支這些對話時，它們會以相同的工作階段 ID 自動匯入。由其他 Antigravity 介面（例如 Antigravity App 或 Antigravity IDE）儲存的對話不會列出，載入、恢復或分支這類對話會失敗，錯誤碼為 `-32002`。呼叫 `session/load`, `session/fork`, `session/prompt`, `session/set_model`, `session/set_mode`，或 `session/set_config_option` 使用不存在的工作階段 ID 也會傳回 `-32002` 與 `Session not found: <id>`.

### 掛鉤

「掛鉤」章節

`agy acp` 執行 [Antigravity CLI 掛鉤](/docs/hooks?tab=cli) 來自 `.agents/hooks.json` 在你的工作區中並 `~/.gemini/config/hooks.json` 全域。若你正從較早的 ACP 擴充功能版本遷移掛鉤，請注意以下差異：

- **Shell 執行**：指令掛鉤會透過 shell 執行 (`sh -c` 在 macOS 與 Linux 上， `cmd` 在 Windows 上），而非直接拆分引數，因此標準 shell 引號、管線與展開皆適用。
- **工作目錄**：每個掛鉤指令都會從包含其以下項目的目錄開始 `hooks.json` 檔案（例如， `.agents/` 或 `~/.gemini/config/`)。工作區目錄會傳入 `cwd` JSON 承載內容的欄位，位於 `stdin`.
- **`Stop` 掛鉤**: `Stop` 掛鉤會在執行迴圈終止時，於每一輪結束時執行。
- **嚴格的設定驗證**：格式錯誤的 `hooks.json` 檔案會被拒絕，而不是部分載入。

## 驗證

標題為「驗證」的章節

當你的編輯器在沒有快取憑證的情況下啟動 ACP 工作階段時（包括從較早的 ACP 擴充功能版本升級後），請求會回傳 `Authentication required` （程式碼 `-32000`) 用戶端會提示你直接在編輯器中使用下列其中一種方法登入。如果你已在本機透過互動式方式登入 `agy` 工作階段， `agy acp` 會自動重複使用那些快取的憑證。

| 方法 | ID | 備註 |
| --- | --- | --- |
| 使用 Google 繼續 | `oauth-personal` | 為個人 Google 帳戶與下列帳戶開啟統一的瀏覽器登入流程 **Gemini 企業版** (包括 Google Cloud SSO、BYOID / WIF 與授權選取) |
| Gemini API 金鑰 | `gemini-api-key` | 讀取 `GEMINI_API_KEY` 來自代理的環境，或使用用戶端傳入的 API 金鑰，位於 `_meta` |
| Gemini Enterprise Agent Platform | `agent-platform` | 先前為 Vertex AI。使用應用程式預設憑證搭配 `GOOGLE_CLOUD_PROJECT` 和 `GOOGLE_CLOUD_LOCATION`，或 `gcp.project` 和 `gcp.location` 於 `settings.json` |
| 從終端機登入 | `terminal-login` | 透過在終端機貼上代碼，以個人 Google 帳戶登入。可透過 SSH 使用。僅提供給支援 ACP 終端機驗證的用戶端 |

如要透過編輯器傳遞 API 金鑰，請在代理的環境中設定。例如，在 Zed 中：

```
{
  "agent_servers": {
    "Antigravity": {
      "type": "custom",
      "command": "agy",
      "args": ["acp"],
      "env": { "GEMINI_API_KEY": "<your-api-key>" }
    }
  }
}
```

## 旗標

標題為「旗標」的章節

這些旗標適用於使用本機的自訂代理設定 `agy` 安裝。ACP Registry 安裝會執行 `agy acp --process-per-session` 自動完成。在以下之後新增旗標 `acp` 在用戶端的 `args` 清單，例如 `["acp", "--sandbox"]`.

| 旗標 | 預設 | 描述 |
| --- | --- | --- |
| `--add-dir` | — | 將目錄加入工作區。如需加入更多目錄，請重複此步驟。 |
| `--agent` | — | ACP 工作階段要使用的代理（請參閱 `agy agents`) |
| `--sandbox` | `false` | 在啟用終端機沙箱限制的情況下執行 |
| `--dangerously-skip-permissions` | `false` | 自動核准所有工具權限請求 |
| `--process-per-session` | `false` | 從隔離的工作者處理程序提供每個工作階段（ACP Registry 安裝預設使用） |
| `--ide-mcp-port` | — | 將編輯器的 MCP 伺服器移植過來，向代理公開其工具。需要 `nc` 於 `PATH`. |
| `--login` | `false` | 在終端機中貼上代碼，以互動方式使用個人 Google 帳戶登入，然後結束。可透過 SSH 運作。 |
| `--log-file` | — | 將 ACP 伺服器記錄檔寫入此路徑 |
| `--disable-telemetry` | `false` | 停用此伺服器的遙測功能 |

## 疑難排解

「疑難排解」章節

**代理無法啟動。** 對於 ACP Registry 安裝，請在編輯器的 ACP Registry 或代理設定中更新或重新安裝 Antigravity，並檢查 `~/.gemini/antigravity-cli/log/acp-*.log` 以查看啟動錯誤。對於自訂本機 CLI 設定，請執行 `agy acp --help` 在終端機中確認你安裝的版本包含 ACP；若它在終端機中可運作但在編輯器中不行，請取代 `agy` 搭配來自以下位置的絕對路徑： `which agy`.

**要求失敗，錯誤為 `Authentication required`.** 在編輯器的 ACP 面板中開始新的工作階段或重新觸發登入，以開啟驗證提示。對於本機 CLI 設定，你也可以執行 `agy` 以互動方式登入一次，或如所示透過代理的環境傳遞憑證 [驗證](#authentication).

**透過 SSH 或在沒有瀏覽器的情況下登入失敗。** 選擇 `terminal-login` (**從終端機登入**) 在編輯器的登入提示中（如果你的用戶端支援 ACP 終端機驗證）。對於本機 CLI 設定，你也可以執行 `agy acp --login` 在該機器上的終端機中並重試，或使用 Gemini API 金鑰。

**您需要更多詳細資訊。** 伺服器會將記錄檔寫入 `~/.gemini/antigravity-cli/log/acp-*.log`。對於自訂本機設定，請傳入 `--log-file` 選擇不同的路徑。

## 後續步驟

「後續步驟」章節

- **[權限](/docs/permissions?tab=cli)**：設定代理無需詢問即可執行的動作。
- **[掛鉤](/docs/hooks?tab=cli)**：在工具呼叫、模型叫用與回合之前或之後執行自訂指令碼。
- **[MCP](/docs/mcp)**：連結 MCP 伺服器，為代理提供更多工具。
- **[無頭模式](/docs/cli/headless)**：在指令碼和 CI 中以非互動方式執行代理。
- **[參考](/docs/cli/reference)**：完整的指令與旗標參考。

上一個
Xcode

下一步
設定與訣竅

您的下載已開始您如何得知我們？請選一個。這有助於我們接觸更多像您一樣的人。感謝您讓我們知道！
