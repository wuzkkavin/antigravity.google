掛鉤
2-0
Antigravity 應用程式
功能
掛鉤 Antigravity 應用程式功能
Antigravity 應用程式
Antigravity CLI
IDE 擴充功能
Antigravity IDE
適用於：
Antigravity 應用程式
Antigravity CLI
IDE 擴充功能
Antigravity IDE
# 掛鉤

「掛鉤」章節

掛鉤可讓您在 Antigravity 執行迴圈的特定位點執行自訂指令碼或 Shell 指令，以強制執行規則、執行程式碼檢查器或擷取診斷資訊。

[Antigravity 應用程式](#tab-panel-309)[Antigravity CLI](#tab-panel-310)[Antigravity IDE](#tab-panel-311)Antigravity 應用程式[「Antigravity App」章節](#sr-tab-1)在 Antigravity 應用程式中管理掛鉤[「在 Antigravity App 中管理掛鉤」章節](#managing-hooks-in-the-antigravity-app)在 Antigravity 應用程式中，掛鉤設定於 `hooks.json` 檔案位於您的 自訂目錄中： **工作區層級**: `.agents/hooks.json` 在您的工作區根目錄。在受限模式（Restricted Mode）下會遭到封鎖，直到您信任專案中的每個資料夾（請參閱 [工作區信任](/docs/workspace-trust)). **全域層級**: `~/.gemini/config/hooks.json`. **外掛程式層級**：封裝於已安裝外掛程式的以下項目內 `hooks.json` 檔案（由以下位置管理 **自訂項目** > **已安裝**). 對於 Antigravity App， `<app_data_dir>` 於掛鉤承載中解析為 `~/.gemini/antigravity`.Antigravity CLI[「Antigravity CLI」章節](#sr-tab-2)在 Antigravity CLI 中管理掛鉤[「在 Antigravity CLI 中管理掛鉤」章節](#managing-hooks-in-antigravity-cli)掛鉤會在代理動作執行前或執行後立即攔截。它們適用於執行自動化的起飛前檢查或產生後格式化工具（例如執行 `prettier` 寫入檔案後）。您可以在以下任何位置定義掛鉤： **工作區層級**: `.agents/hooks.json` 於您的專案根目錄。 **全域層級**: `~/.gemini/config/hooks.json`. 位於以下位置的掛鉤 `~/.gemini/antigravity-cli/settings.json` 不會載入。 **外掛程式層級**：封裝於已安裝外掛程式的以下項目內 `hooks.json` 檔案。 您可以在 TUI 中輸入以下指令，以互動方式檢視所有已載入且啟用中的掛鉤：`/hooks`對於 Antigravity CLI， `<app_data_dir>` 於掛鉤承載中解析為 `~/.gemini/antigravity-cli`。以 ACP 為基礎的 IDE 整合（JetBrains IDE、Android Studio、Zed 與自訂 `agy acp` 用戶端）使用相同的掛鉤位置與執行模型；請參閱 [ACP 掛鉤](/docs/ide/extensions/acp#hooks).Antigravity IDE[「Antigravity IDE」章節](#sr-tab-3)在 Antigravity IDE 中管理掛鉤[「在 Antigravity IDE 中管理掛鉤」章節](#managing-hooks-in-antigravity-ide)在獨立的 Antigravity IDE 中，掛鉤設定於 `hooks.json` 檔案： **工作區層級**: `.agents/hooks.json` 於您開啟的專案。 **全域層級**: `~/.gemini/config/hooks.json`. 您可以從以下位置管理啟用中的掛鉤 **…** > **自訂項目** > **掛鉤** 選單，於代理側邊面板。適用於 Antigravity IDE， `<app_data_dir>` 於掛鉤 承載中解析為 `~/.gemini/antigravity-ide`.

## 結構描述與檔案格式

「架構與檔案格式」章節

The `hooks.json` 檔案將掛鉤名稱對應到其事件設定：

```
{
  "my-linter-hook": {
    "PostToolUse": [
      {
        "matcher": "run_command",
        "hooks": [
          {
            "type": "command",
            "command": "./scripts/lint.sh",
            "timeout": 10
          }
        ]
      }
    ]
  },
  "safety-gate": {
    "enabled": false,
    "PreToolUse": [
      {
        "matcher": "run_command",
        "hooks": [
          {
            "command": "./scripts/safety-check.sh"
          }
        ]
      }
    ]
  },
  "reminder": {
    "PreInvocation": [
      {
        "type": "command",
        "command": "./scripts/reminder.sh"
      }
    ]
  },
  "session-init": {
    "SessionStart": [
      {
        "type": "command",
        "command": "./scripts/init-env.sh"
      }
    ]
  }
}
```

### 掛鉤定義欄位

「掛鉤定義欄位」章節

每個掛鉤定義支援下列欄位：

| 欄位 | 類型 | 描述 |
| --- | --- | --- |
| `enabled` | boolean | 選用。設定為 `false` 停用掛鉤而不移除它。預設為 `true`. |
| `SessionStart` | 陣列 | 新對話工作階段開始、首次模型呼叫前執行一次的處理器。 |
| `PreToolUse` | 陣列 | 工具執行前執行的處理器。 |
| `PostToolUse` | 陣列 | 工具完成後執行的處理器。 |
| `PreInvocation` | 陣列 | Antigravity 呼叫模型前執行的處理器。 |
| `PostInvocation` | 陣列 | 每次模型呼叫完成後立即執行的處理器。 |
| `Stop` | 陣列 | 執行迴圈終止時執行的處理器。 |

## 支援的事件

「支援的事件」章節

Antigravity 支援以下掛鉤事件：

| 事件 | 描述 | 比對器目標 |
| --- | --- | --- |
| `SessionStart` | 在新對話工作階段開始、首次模型呼叫前觸發一次。 | 不適用（忽略比對器） |
| `PreToolUse` | 在工具執行前觸發。 | 工具名稱（例如， `run_command`) |
| `PostToolUse` | 在工具完成後觸發。 | 工具名稱 |
| `PreInvocation` | 在呼叫模型前觸發。 | 不適用（忽略比對器） |
| `PostInvocation` | 每次模型呼叫完成後立即觸發。 | 不適用（忽略比對器） |
| `Stop` | 在執行終止時觸發。 | 不適用（忽略比對器） |

### 比對器

「比對器」章節

為 `PreToolUse` 和 `PostToolUse`，您可在…中使用規則運算式 `matcher` 欄位，用來指定哪些工具會觸發掛鉤：

- `""` 或 `"*"`：比對所有工具。
- `"run_command"`：精確比對 `run_command`.
- `"run_command|read_file"`：比對任一工具。
- `"call_mcp_tool|mcp_.*"`：同時比對預設延遲載入的 MCP 工具呼叫（`call_mcp_tool`）與急切載入的 MCP 工具（`mcp_<server>_<tool>`).
- `"browser_.*"`：比對以以下開頭的任何工具 `browser_`.

## 支援的工具

「支援的工具」章節

為 `PreToolUse` 和 `PostToolUse` 比對器，您可依類別分組比對標準工具名稱。

### 檔案與目錄作業

「檔案與目錄操作」章節

以下工具會讀取、建立與編輯檔案：

- **`read_file`**：讀取檔案內容。  **引數**: `Path`, `StartLine` （選用）， `EndLine` （選用）， `ByteOffset` （選用）
- **`write_file`**：建立、覆寫或附加至檔案。  **引數**: `Path`, `Content`, `Overwrite` （選用）， `Append` （選用）， `ArtifactMetadata` （選用）
- **`edit_file`**：取代現有檔案中的文字。  **引數**: `Path`, `Target`, `Replacement`, `ArtifactMetadata` （選用）

### 搜尋與研究

「搜尋與研究」章節

以下工具會搜尋網路：

- **`search_web`**：執行一般網路搜尋。  **引數**: `query`, `domain` （選用）

### 系統與執行

「系統與執行」章節

以下工具會執行指令、管理任務並呼叫 MCP 伺服器：

- **`run_command`**：執行 Shell 指令。  **引數**: `CommandLine`, `WaitMsBeforeAsync`, `IsDaemon` （選用）， `BypassSandbox` （選用）， `NotificationTimeoutSeconds` （選用）， `toolSummary`
- **`manage_task`**：與背景任務互動。  **引數**: `Action` (`'list'`, `'kill'`, `'status'`, `'send_input'`), `TaskId` （選用）， `Input` （選用）
- **`schedule`**：設定計時器或循環 cron 工作。  **引數**: `DurationSeconds` （選用）， `CronExpression` （選用）， `MaxIterations` （選用）， `TimerCondition` （選用）， `Prompt`, `IsDaemon` （選用）， `ExactTiming` （選用）
- **`call_mcp_tool`**：呼叫預設延遲載入的 MCP 工具（設定為以下方式的 MCP 工具 `"eager": true` 叫用 `mcp_<server>_<tool>` 直接改用此方式）。  **引數**: `ServerName`, `ToolName`, `Arguments`
- **`list_resources`**：列出 MCP 伺服器提供的可用資源。  **引數**: `ServerName`
- **`read_resource`**：從 MCP 伺服器讀取資源。  **引數**: `ServerName`, `Uri`

### 代理協作

「代理協作」章節

下列工具協調子代理：

- **`invoke_subagent`**：產生專門的子代理。  **引數**: `Subagents` （規格陣列，包含 `Prompt`, `Role`, `TypeName`, `Workspace` （選用））
- **`define_subagent`**：建立自訂子代理。  **引數**: `name`, `description`, `system_prompt`, `enable_mcp_tools` （選用）， `enable_write_tools` （選用）， `enable_subagent_tools` （選用）
- **`send_message`**：與其他代理通訊。  **引數**: `Recipient`, `Message`
- **`manage_subagents`**：列出或終止作用中的子代理。  **引數**: `Action` (`'list'`, `'kill'`, `'kill_all'`), `ConversationIds` （選用）

### 互動與媒體

「互動與媒體」章節

下列工具處理使用者互動與媒體生成：

- **`ask_question`**：提出選擇題。  **引數**: `questions` （問題陣列，包含 `question`, `options`, `is_multi_select`)
- **`generate_image`**：建立或編輯圖片。  **引數**: `Prompt`, `ImageName`, `ImagePaths` （選用）

## 掛鉤處理器設定

「掛鉤處理常式設定」章節

每個項目，位於 `hooks` 陣列支援以下欄位：

| 欄位 | 類型 | 描述 |
| --- | --- | --- |
| `type` | 字串 | 選用。目前僅 `"command"` 支援。預設為 `"command"`. |
| `command` | 字串 | 必填。要執行的 shell 指令。Antigravity 透過以下方式執行它 `sh` 在 macOS 與 Linux 上，並透過 `cmd.exe` 在 Windows 上。 |
| `timeout` | 整數 | 選用。逾時秒數。預設為 `30`. |

## 逾時與失敗行為

標題為「逾時與失敗行為」的章節

每個掛鉤處理程式都受其 `timeout` （預設 `30` 秒）限制。Antigravity 會以不同方式處理政策決策與執行失敗：

- **政策決策（exit `0`)**：若要在 `PreToolUse`中封鎖工具呼叫、在 `PreInvocation` 或 `PostInvocation`中停止一個回合，或在 `Stop`中讓迴圈持續執行，你的掛鉤必須以代碼 `0` 結束，並將有效的 JSON 決策寫入 `stdout`.
- **執行失敗（fail open）**：對於使用者與工作區 `hooks.json` 掛鉤，跨所有事件類型（包括 `PreToolUse`），執行失敗會被記錄並忽略，讓代理如同掛鉤未產生輸出般繼續。執行失敗包括二進位檔缺失或不可執行、非零結束代碼、逾時、無效的 JSON 輸出，或無法辨識的 `decision` 字串，位於 `PreToolUse`.

## 輸入與輸出合約

「輸入與輸出契約」章節

掛鉤透過以下方式接收輸入 **stdin** 以 JSON 格式並透過以下方式傳回輸出 **stdout** 以 JSON 格式。欄位名稱使用駝峰式命名。

### 常見輸入欄位

「常用輸入欄位」章節

所有掛鉤在其輸入承載中都會收到以下系統中繼資料欄位，位於 `stdin`:

| 欄位 | 類型 | 描述 |
| --- | --- | --- |
| `conversationId` | 字串 | 使用中代理對話的唯一 UUID。 |
| `workspacePaths` | 字串陣列 | 代表您已掛載工作區的絕對目錄路徑。 |
| `transcriptPath` | 字串 | 持久…的絕對路徑 `transcript.jsonl` 對話記錄。 
**備註**：此檔案位於 `<app_data_dir>/brain/<conversationId>/.system_generated/logs/transcript.jsonl` 其中 `<app_data_dir>` 是：`~/.gemini/antigravity` 適用於 Antigravity 應用程式`~/.gemini/antigravity-cli` 適用於 Antigravity CLI`~/.gemini/antigravity-ide` 適用於 Antigravity IDE |
| `artifactDirectoryPath` | 字串 | 包含所有對話產出物與螢幕截圖的目錄之絕對路徑。 |
| `modelName` | 字串 | 處理呼叫的模型名稱或識別碼（例如， `gemini-3.6-flash-medium`). |
| `lastUserInput` | 字串 | 對話中最近一則使用者提示詞。 |
| `hookEventName` | 字串 | 正在執行的掛鉤事件，如 `hooks.json` （例如， `"PreToolUse"`). |
| `cwd` | 字串 | 代理執行指令的預設工作目錄（非掛鉤處理程序的工作目錄）。當對話沒有工作區時為空。 |
| `rootConversationId` | 字串 | 頂層對話的 ID。在子代理中，這是它所屬頂層對話的 ID，因此你可以將一個對話及其所有子代理視為一個單位。等於 `conversationId` 在頂層對話中。由 Antigravity App 傳送 `v2.38.0` 及更新版本與 Antigravity CLI `v1.5.22` 及更新版本。 |

---

### `SessionStart`

「SessionStart」章節

在新對話工作階段開始、首次模型呼叫前觸發一次。

**輸入欄位 (stdin)**:

| 欄位 | 類型 | 描述 |
| --- | --- | --- |
| *（常用欄位）* |  | 包含 `conversationId`, `workspacePaths`, `transcriptPath`, `artifactDirectoryPath`, `modelName`, `lastUserInput`, `hookEventName`, `cwd`，與 `rootConversationId` （App `v2.38.0+`，CLI `v1.5.22+`). |

**輸出欄位 (stdout)**:

| 欄位 | 類型 | 描述 |
| --- | --- | --- |
| `injectSteps` | 物件陣列 | **選用。** 要在工作階段開始時注入對話軌跡的步驟清單（結構描述與以下相同： `PreInvocation` 注入步驟）。 |

**範例**:

- **輸入 (stdin)**:

```
{
  "hookEventName": "SessionStart",
  "cwd": "/workspace/project",
  "conversationId": "ec33ebf9-0cba-4100-8142-c61503f6c587",
  "workspacePaths": ["/workspace/project"],
  "transcriptPath": "~/.gemini/antigravity/brain/ec33ebf9-0cba-4100-8142-c61503f6c587/.system_generated/logs/transcript.jsonl",
  "artifactDirectoryPath": "~/.gemini/antigravity/brain/ec33ebf9-0cba-4100-8142-c61503f6c587",
  "modelName": "gemini-3.6-flash-medium"
}
```

- **輸出 (stdout)**:

```
{
  "injectSteps": [
    {
      "systemMessage": {
        "systemMessage": "Environment initialized for workspace /workspace/project"
      }
    }
  ]
}
```

---

### `PreToolUse`

「PreToolUse」章節

在工具執行前觸發。

**輸入欄位 (stdin)**:

| 欄位 | 類型 | 描述 |
| --- | --- | --- |
| `toolCall` | 物件 | 提議的工具呼叫詳細資料。 |
| `toolCall.id` | 字串 | 工具呼叫 ID，與以下相符： `id` 傳送至 `PostToolUse` ，適用於同一呼叫。 |
| `toolCall.name` | 字串 | 正在執行的工具名稱（例如， `run_command`). |
| `toolCall.args` | 物件 | 傳遞至工具呼叫的引數。 |
| `stepIdx` | 整數 | 軌跡中目前步驟的 0 起始索引。 |
| *（常用欄位）* |  | 包含 `conversationId`, `workspacePaths`, `transcriptPath`, `artifactDirectoryPath`, `modelName`, `lastUserInput`, `hookEventName`, `cwd`，與 `rootConversationId` （App `v2.38.0+`，CLI `v1.5.22+`). |

**輸出欄位 (stdout)**:

| 欄位 | 類型 | 描述 |
| --- | --- | --- |
| `decision` | 字串 | **選用。** 預設為 `"allow"` 省略時（例如 `{}` 或只設定 `overwrite` 或 `reason`的酬載）。控制工具呼叫如何把關：
- `"allow"`：允許工具呼叫繼續進行，委由其餘掛鉤與一般權限檢查處理。
- `"auto_approve"`：當預設政策原本會提示時，自動核准工具呼叫，同時遵守明確的使用者設定規則。
- `"deny"`：立即硬性封鎖執行。
- `"ask"`：提示您核准，但遵守「Always Allow」設定。
- `"force_ask"`：一律提示您核准，忽略快取的權限。
- `"deny_unless_prior_grant"`：除非資源先前已在授權中核准，否則拒絕執行。 |
| `reason` | 字串 | **選用。** 顯示給代理或您的決策說明。 |
| `overwrite` | 物件 | **選用。** 取代參數合併（淺層頂層合併）至 `toolCall.args` 執行前。當引數被修改時，工具結果前會加上指明變更鍵的通知。 |
| `permissionOverrides` | 字串陣列 | **選用。** 資源字串清單（例如 `["read_file(/path)", "command(args)"]`）以覆寫預設工具權限。 |

**範例**:

- **輸入 (stdin)**:

```
{
  "toolCall": {
    "id": "toolu_01",
    "name": "run_command",
    "args": {
      "CommandLine": "npm test",
      "WaitMsBeforeAsync": 5000
    }
  },
  "stepIdx": 19,
  "hookEventName": "PreToolUse",
  "cwd": "/workspace/project",
  "conversationId": "ec33ebf9-0cba-4100-8142-c61503f6c587",
  "workspacePaths": ["/workspace/project"],
  "transcriptPath": "~/.gemini/antigravity/brain/ec33ebf9-0cba-4100-8142-c61503f6c587/.system_generated/logs/transcript.jsonl",
  "artifactDirectoryPath": "~/.gemini/antigravity/brain/ec33ebf9-0cba-4100-8142-c61503f6c587",
  "modelName": "gemini-3.6-flash-medium"
}
```

- **輸出 (stdout)**:

```
{
  "decision": "ask",
  "reason": "Requires confirmation for test execution.",
  "permissionOverrides": ["command(npm test)"]
}
```

---

### `PostToolUse`

「PostToolUse」章節

在工具完成後觸發。

**輸入欄位 (stdin)**:

| 欄位 | 類型 | 描述 |
| --- | --- | --- |
| `toolCall` | 物件 | 已執行的工具呼叫詳細資料（`id`, `name`，與 `args`). |
| `stepIdx` | 整數 | 已完成步驟的 0 起始索引。 |
| `result` | 字串 | 工具呼叫的文字輸出，或對於不回傳文字的工具則為空。若先前的 `PostToolUse` 掛鉤已取代輸出，這就是取代後的文字。由 Antigravity App 傳送 `v2.38.0` 及更新版本與 Antigravity CLI `v1.5.22` 及更新版本。 |
| `error` | 字串 | 選用。工具呼叫失敗時的詳細執行階段錯誤訊息；成功時為空。 |
| *（常用欄位）* |  | 包含 `conversationId`, `workspacePaths`, `transcriptPath`, `artifactDirectoryPath`, `modelName`, `lastUserInput`, `hookEventName`, `cwd`，與 `rootConversationId` （App `v2.38.0+`，CLI `v1.5.22+`). |

**輸出欄位 (stdout)**：回傳空的 JSON 物件 `{}` 讓工具輸出保持不變。

| 欄位 | 類型 | 描述 |
| --- | --- | --- |
| `overwriteResult` | 字串 | **選用。** 在代理看到工具輸出之前將它取代，例如遮蔽機密。將它設為 `""` 以完全移除輸出。若多個 `PostToolUse` 掛鉤符合同一個工具呼叫，每個都會收到目前的輸出，而最後一個設定此欄位的掛鉤獲勝。支援於 Antigravity App `v2.38.0` 及更新版本與 Antigravity CLI `v1.5.21` 及更新版本。 |

**範例**:

- **輸入 (stdin)**:

```
{
  "toolCall": {
    "id": "toolu_01",
    "name": "run_command",
    "args": {
      "CommandLine": "printenv API_TOKEN",
      "WaitMsBeforeAsync": 5000
    }
  },
  "stepIdx": 5,
  "result": "Command exited with code 0.\n\nCommand output:\nexample-token-123\n",
  "error": "",
  "hookEventName": "PostToolUse",
  "cwd": "/workspace/project",
  "conversationId": "ec33ebf9-0cba-4100-8142-c61503f6c587",
  "rootConversationId": "ec33ebf9-0cba-4100-8142-c61503f6c587",
  "workspacePaths": ["/workspace/project"],
  "transcriptPath": "~/.gemini/antigravity/brain/ec33ebf9-0cba-4100-8142-c61503f6c587/.system_generated/logs/transcript.jsonl",
  "artifactDirectoryPath": "~/.gemini/antigravity/brain/ec33ebf9-0cba-4100-8142-c61503f6c587",
  "modelName": "gemini-3.6-flash-medium"
}
```

- **輸出 (stdout)**: `{}` 讓輸出保持原樣，或將它取代：

```
{
  "overwriteResult": "[API token redacted by hook]"
}
```

---

### `PreInvocation`

「PreInvocation」章節

在呼叫模型前觸發。

**輸入欄位 (stdin)**:

| 欄位 | 類型 | 描述 |
| --- | --- | --- |
| `invocationNum` | 整數 | 目前模型呼叫的 0 起始序號（第一次呼叫為 0）。 |
| `initialNumSteps` | 整數 | 軌跡中目前的步驟數。 |
| *（常用欄位）* |  | 包含 `conversationId`, `workspacePaths`, `transcriptPath`, `artifactDirectoryPath`, `modelName`, `lastUserInput`, `hookEventName`, `cwd`，與 `rootConversationId` （App `v2.38.0+`，CLI `v1.5.22+`). |

**輸出欄位 (stdout)**:

| 欄位 | 類型 | 描述 |
| --- | --- | --- |
| `injectSteps` | 物件陣列 | **選用。** 要在呼叫模型前注入對話軌跡的步驟清單。 |
| `terminationBehavior` | 字串 | **選用。** 在呼叫模型之前控制執行流程：
- `"terminate"`：在呼叫模型前立即停止執行（搭配注入的 `errorMessage` 顯示封鎖訊息）。
- `""` （或省略）：繼續呼叫模型（預設）。 |

每個物件，位於 `injectSteps` 陣列可包含以下任一欄位：

- **`systemMessage`** （物件）：給代理的頻外系統指示。此值為一個物件，本身帶有 `systemMessage` 字串與選用的 `metadata` （例如， `{"systemMessage": {"systemMessage": "Remember to lint", "metadata": {"source": "policy"}}}`).
- **`userMessage`** （字串）：來自您的訊息。
- **`ephemeralMessage`** （字串）： **已棄用。** 使用 `systemMessage` 改為。
- **`errorMessage`** （物件）：顯示錯誤訊息，但不傳送給模型（例如， `{"userMessage": "Prompt blocked by policy."}`）。在非互動式 `-p` 模式，且不會自行停止執行，除非搭配 `"terminationBehavior": "terminate"`.

**範例**:

- **輸入 (stdin)**:

```
{
  "invocationNum": 3,
  "initialNumSteps": 10,
  "hookEventName": "PreInvocation",
  "cwd": "/workspace/project",
  "conversationId": "ec33ebf9-0cba-4100-8142-c61503f6c587",
  "workspacePaths": ["/workspace/project"],
  "transcriptPath": "~/.gemini/antigravity/brain/ec33ebf9-0cba-4100-8142-c61503f6c587/.system_generated/logs/transcript.jsonl",
  "artifactDirectoryPath": "~/.gemini/antigravity/brain/ec33ebf9-0cba-4100-8142-c61503f6c587",
  "modelName": "gemini-3.6-flash-medium",
  "lastUserInput": "Fix the failing unit test"
}
```

- **輸出 (stdout)** （為代理注入提醒）：

```
{
  "injectSteps": [
    {
      "systemMessage": {
        "systemMessage": "Remember to lint"
      }
    }
  ]
}
```

- **輸出 (stdout)** （在呼叫模型前攔截提示詞）：

```
{
  "injectSteps": [
    {
      "errorMessage": {
        "userMessage": "Prompt blocked by policy."
      }
    }
  ],
  "terminationBehavior": "terminate"
}
```

---

### `PostInvocation`

「PostInvocation」章節

每次模型呼叫完成後立即觸發。

**輸入欄位 (stdin)**：與以下相同 `PreInvocation` (`invocationNum`, `initialNumSteps`，以及常見欄位，搭配 `"hookEventName": "PostInvocation"`).

**輸出欄位 (stdout)**:

| 欄位 | 類型 | 描述 |
| --- | --- | --- |
| `injectSteps` | 物件陣列 | **選用。** 要在呼叫完成後注入的步驟清單（結構描述與以下相同： `PreInvocation` 注入步驟）。 |
| `terminationBehavior` | 字串 | **選用。** 控制注入後的執行流程：
- `"force_continue"`：強制循環繼續。
- `"terminate"`：強制循環終止。
- `""` （或省略）：預設行為。 |

**範例**:

- **輸入 (stdin)**：與以下相同 `PreInvocation`，使用 `"hookEventName": "PostInvocation"`.
- **輸出 (stdout)**:

```
{
  "injectSteps": [],
  "terminationBehavior": ""
}
```

---

### `Stop`

「停止」章節

在執行迴圈終止時觸發。

**輸入欄位 (stdin)**:

| 欄位 | 類型 | 描述 |
| --- | --- | --- |
| `executionNum` | 整數 | 執行嘗試的序號。 |
| `terminationReason` | 字串 | 執行迴圈停止的原因： `"NO_TOOL_CALL"`, `"MAX_INVOCATIONS"`, `"MAX_FORCED_INVOCATIONS"`, `"MAX_TOKEN_BUDGET_EXCEEDED"`, `"ERROR"`, `"USER_CANCELED"`, `"TERMINAL_STEP_TYPE"`, `"TERMINAL_CUSTOM_HOOK"`，或 `"INJECTED_RESPONSE"`. |
| `error` | 字串 | 選用。若終止由系統錯誤引起，則為錯誤訊息。 |
| `fullyIdle` | boolean | **必要。** `true` 若代理已完全完成，且所有背景指令或非同步任務皆已完成。 `false` 若背景任務仍在執行。 |
| `continuationActive` | boolean | `true` 當此輪次已是由較早的 `Stop` 掛鉤（`executionNum > 0`）。回傳前請檢查此欄位 `{"decision": "continue"}` 以避免無限迴圈。 |
| *（常用欄位）* |  | 包含 `conversationId`, `workspacePaths`, `transcriptPath`, `artifactDirectoryPath`, `modelName`, `lastUserInput`, `hookEventName`, `cwd`，與 `rootConversationId` （App `v2.38.0+`，CLI `v1.5.22+`). |

**輸出欄位 (stdout)**:

| 欄位 | 類型 | 描述 |
| --- | --- | --- |
| `decision` | 字串 | **必要。** 設為 `"continue"` 防止代理停止並重新進入執行循環。任何其他值都允許停止。 |
| `reason` | 字串 | **選用。** 如果 `decision` 是 `"continue"`，此訊息會以系統訊息注入對話。 |

**範例**:

- **輸入 (stdin)**:

```
{
  "executionNum": 0,
  "terminationReason": "NO_TOOL_CALL",
  "error": "",
  "fullyIdle": true,
  "continuationActive": false,
  "hookEventName": "Stop",
  "cwd": "/workspace/project",
  "conversationId": "ec33ebf9-0cba-4100-8142-c61503f6c587",
  "workspacePaths": ["/workspace/project"],
  "transcriptPath": "~/.gemini/antigravity/brain/ec33ebf9-0cba-4100-8142-c61503f6c587/.system_generated/logs/transcript.jsonl",
  "artifactDirectoryPath": "~/.gemini/antigravity/brain/ec33ebf9-0cba-4100-8142-c61503f6c587",
  "modelName": "gemini-3.6-flash-medium"
}
```

- **輸出 (stdout)**:

```
{
  "decision": "continue",
  "reason": "Not done yet"
}
```

上一個
自訂項目探索

下一步
市集

您的下載已開始您如何得知我們？請選一個。這有助於我們接觸更多像您一樣的人。感謝您讓我們知道！
