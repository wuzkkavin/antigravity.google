範例 - Antigravity SDK
sdk
Antigravity SDK
Antigravity SDK
範例 - Antigravity SDK Antigravity SDK Antigravity SDK
Antigravity SDK
# 範例

標題為「範例」的章節

官方 [`google-antigravity/antigravity-sdk-python` 範例目錄](https://github.com/google-antigravity/antigravity-sdk-python/tree/main/examples) 隨附 38 個自成一體、可執行的 Python 指令碼：28 個聚焦於單一功能的指令碼，位於 `examples/getting_started/` 以及 10 個多功能應用程式，位於 `examples/deep_dives/`.

## 前置需求與設定

標題為「前置需求與設定」的章節

建立 Python 3.10+ 虛擬環境、安裝 `google-antigravity` 從 PyPI 安裝、匯出您的 Gemini API 金鑰，並複製存放區以執行範例腳本：

```
python3 -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate

# Install the PyPI platform wheel (includes the compiled runtime binary)
pip install google-antigravity
export GEMINI_API_KEY="your_api_key_here"

# Clone the repository and run an example
git clone https://github.com/google-antigravity/antigravity-sdk-python.git
cd antigravity-sdk-python
python3 examples/getting_started/hello_world.py
```

在 Windows PowerShell 上，執行 `$env:GEMINI_API_KEY = "your_api_key_here"`.

幾個使用選用套件或憑證的範例：

- **OpenTelemetry 追蹤（`observability_otel.py`)**: `pip install "google-antigravity[otel]"`
- **本機裝置端模型（`local_models.py`)**: `pip install litert-lm` 以及一個匯入的 `.litertlm` 檢查點（或執行中的 Ollama 或 LM Studio 伺服器；沒有 `GEMINI_API_KEY` 必要）
- **Gemini Enterprise（`vertex.py`)**：任一 `VERTEX_API_KEY` （Express 模式）或 `GOOGLE_CLOUD_PROJECT` 加上 `gcloud auth application-default login` （標準模式）
- **檔案系統變更觸發器（`triggers.on_file_change`)**: `pip install watchfiles` 當擴充時 `triggers.py` 搭配作業系統檔案監看（`triggers.py` 本身僅使用核心相依性執行）

## 為 AI 編碼代理安裝 SDK 技能

標題為「為 AI 程式撰寫代理安裝 SDK 技能」的章節

儲存庫還包含可重複使用的 [`google-antigravity-sdk` 技能](https://github.com/google-antigravity/antigravity-sdk-python/tree/main/skills/google-antigravity-sdk) 包含參考指南與入門模式，讓 AI 程式設計代理（包括 Antigravity App、Antigravity CLI 及其他 `SKILL.md`—相容工具）可以準確地搭建與偵錯 SDK 程式碼。

使用以下項目安裝： `skills` CLI：

```
# List available skills in the repository
npx skills add Google-Antigravity/antigravity-sdk-python --list

# Install the google-antigravity-sdk skill globally
npx skills add Google-Antigravity/antigravity-sdk-python --skill google-antigravity-sdk --global
```

或使用 Context7 CLI 安裝：

```
npx ctx7 skills install /Google-Antigravity/antigravity-sdk-python google-antigravity-sdk
```

您也可以載入本機複本 `skills/google-antigravity-sdk` 直接加入 SDK 代理，搭配 `LocalAgentConfig(skills_paths=[...])`，如所示 `agent_skills.py`.

## 入門範例（`examples/getting_started/`)

標題為「入門範例 (examples/getting_started/)」的章節

每個指令碼都會隔離單一 SDK 功能，並可直接使用以下方式執行： `python3 examples/getting_started/<script>.py`.

### 核心基礎、驗證與模型

標題為「核心基礎、驗證與模型」的章節

| 指令碼 | 示範 | 指南 | 需求 |
| --- | --- | --- | --- |
| [`hello_world.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/hello_world.py) | 最小 `Agent` 和 `LocalAgentConfig` 生命週期、單輪 `chat()`，以及選用的模型覆寫。 | [快速入門](/docs/sdk/quickstart) | `GEMINI_API_KEY` |
| [`vertex.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/vertex.py) | Gemini Enterprise（舊稱 Vertex AI）在 Express Mode 中的驗證（`vertex=True, api_key=...`）與標準模式（`project`, `location`，ADC）。 | [驗證](/docs/sdk/authentication) | `VERTEX_API_KEY` 或 `GOOGLE_CLOUD_PROJECT` ＋ ADC |
| [`prioritized_inference.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/prioritized_inference.py) | 設定 `GeminiModelOptions(service_tier=ServiceTier.PRIORITY)` 於 `ModelTarget` 並檢查 `usage_metadata.service_tier` 適用於備援。 | [模型與設定](/docs/sdk/models) | `GEMINI_API_KEY` |
| [`local_models.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/local_models.py) | 使用…離線執行 `LiteRTAgentConfig` （Gemma 4 26B，自動輕量）與 `LocalOpenAIAgentConfig(...).lightweight()` （Ollama、LM Studio），包括 `--dry_run`. | [本機模型](/docs/sdk/local-models) | `litert-lm` + `.litertlm` 模型，或本機 OpenAI 相容伺服器（無 API 金鑰） |
| [`persona_config.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/persona_config.py) | 使用以下項目自訂身分與提示詞區段： `TemplatedSystemInstructions` 與完整提示詞取代相比 `CustomSystemInstructions`. | [角色與指示](/docs/sdk/personas) | `GEMINI_API_KEY` （使用 `skills/google-antigravity-sdk`) |
| [`slash_commands.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/slash_commands.py) | 正在傳送 `/plan` 命令，以程式方式搭配 `types.SlashCommand(name=types.BuiltinSlashCommandName.PLAN)` 在互動模式中產生計畫產出物。 | [角色與指示](/docs/sdk/personas) | `GEMINI_API_KEY` |

### 串流、多模態、結構化輸出與工作階段

標題為「串流、多模態、結構化輸出與工作階段」的章節

| 指令碼 | 示範 | 指南 | 需求 |
| --- | --- | --- | --- |
| [`streaming.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/streaming.py) | 即時回應權杖串流（`async for token in response`）以及推理增量串流（`response.thoughts`). | [串流與多模態](/docs/sdk/streaming) | `GEMINI_API_KEY` |
| [`multimodal.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/multimodal.py) | 通過中 `Image`, `Document`，與 `Audio` 附件，使用……產生圖片 `BuiltinTools.GENERATE_IMAGE`，並傳回 `Image` 來自自訂工具的媒體。 | [串流與多模態](/docs/sdk/streaming) | `GEMINI_API_KEY` （使用 `examples/resources/`) |
| [`structured_output.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/structured_output.py) | 使用以下項目強制執行 Pydantic V2 輸出結構描述： `response_schema` 並使用……讀取已解析的承載 `await response.structured_output()`. | [結構化輸出](/docs/sdk/structured-output) | `GEMINI_API_KEY` |
| [`persistence.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/persistence.py) | 使用…儲存工作階段軌跡 `save_dir`，讀取 `agent.conversation_id`，以及於新的環境中繼續上下文 `Agent` 執行個體。 | [工作階段與內容](/docs/sdk/sessions) | `GEMINI_API_KEY` |
| [`app_data_dir_override.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/app_data_dir_override.py) | 將產生的產出物、暫存檔與媒體儲存重新導向至自訂絕對 `app_data_dir`. | [工作階段與內容](/docs/sdk/sessions) | `GEMINI_API_KEY` |
| [`compaction.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/compaction.py) | 使用以下項目設定滑動視窗軌跡壓縮閾值： `CompactionConfig(token_threshold=...)`. | [工作階段與內容](/docs/sdk/sessions) | `GEMINI_API_KEY` |
| [`budget_limits.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/budget_limits.py) | 上限 `max_model_calls`, `max_tool_calls`, `max_input_tokens`, `max_output_tokens`，與 `max_total_tokens`，檢查 `StopReason`，以及以以下項目繼續 `BudgetScope.FORWARD_LOOKING`. | [工作階段與內容](/docs/sdk/sessions) | `GEMINI_API_KEY` |
| [`cancellation.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/cancellation.py) | 使用以下項目中止回合 `await response.cancel()` vs. `task.cancel()`，並攔截 `types.AntigravityCancelledError` 之前 `asyncio.CancelledError`. | [工作階段與內容](/docs/sdk/sessions) | `GEMINI_API_KEY` |

### 工具、技能、MCP、子代理與工作流程

標題為「工具、技能、MCP、子代理與工作流程」的章節

| 指令碼 | 示範 | 指南 | 需求 |
| --- | --- | --- | --- |
| [`custom_tools.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/custom_tools.py) | 將 Python 函式註冊為工具，並透過注入的方式保存跨輪次的工作階段狀態 `ToolContext`. | [工具與技能](/docs/sdk/tools) | `GEMINI_API_KEY` |
| [`web_tools.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/web_tools.py) | 啟用與呼叫 `BuiltinTools.SEARCH_WEB` 和 `BuiltinTools.READ_URL_CONTENT`. | [工具與技能](/docs/sdk/tools) | `GEMINI_API_KEY` |
| [`agent_skills.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/agent_skills.py) | 載入檔案系統 `SKILL.md` 技能至代理，使用 `LocalAgentConfig(skills_paths=[...])`. | [工具與技能](/docs/sdk/tools) | `GEMINI_API_KEY` （使用 `skills/google-antigravity-sdk`) |
| [`mcp_tools.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/mcp_tools.py) | 連接本機 stdio 與 Streamable HTTP MCP 伺服器（`McpStdioServer`, `McpStreamableHttpServer`），使用以下項目篩選工具 `disabled_tools`，以及依工具界定 MCP 安全性政策。 | [MCP](/docs/sdk/mcp) | `GEMINI_API_KEY` （使用 `examples/resources/mcp_server.py`) |
| [`subagents.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/subagents.py) | 動態自我委派、靜態 `SubagentConfig` 搭配隔離的工具，以及使用三層巢狀委派 `max_subagent_depth` 和 `allowed_subagents`. | [子代理](/docs/sdk/subagents) | `GEMINI_API_KEY` （使用 `examples/resources/`) |
| [`workflows.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/workflows.py) | 搭配以下項目的確定性多代理工作流程： `@beta.workflows.define` (`phase`, `call_tool`, `parallel`, `args`，多回合 `WorkflowAgent`, `log`), `.py` `pipeline` 指令碼，以及 `agent.beta.run_workflow()`. | [工作流程](/docs/sdk/workflows) | `GEMINI_API_KEY` |

### 安全性、生命週期掛鉤、觸發條件與可觀測性

標題為「安全性、生命週期掛鉤、觸發器與可觀測性」的章節

| 指令碼 | 示範 | 指南 | 需求 |
| --- | --- | --- | --- |
| [`policies.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/policies.py) | 預設拒絕規則， `allow`, `deny`, `ask_user`，具型別的 Pydantic `when` 述詞，並封鎖自訂工具。 | [政策與沙箱機制](/docs/sdk/policies) | `GEMINI_API_KEY` |
| [`autonomous_shell.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/autonomous_shell.py) | 選擇加入無人值守 `run_command` 搭配……執行 `policies=[policy.allow_all()]`. | [政策與沙箱機制](/docs/sdk/policies) | `GEMINI_API_KEY` |
| [`sandboxing.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/sandboxing.py) | 限制 `run_command` 在 OS 層級指令沙箱內，搭配 `RunCommandConfig(enable_sandbox=True)` 並驗證遭到封鎖的工作區外寫入。 | [政策與沙箱機制](/docs/sdk/policies) | `GEMINI_API_KEY` （主機上的 OS 沙箱支援以阻擋探測） |
| [`human_in_the_loop.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/human_in_the_loop.py) | 使用以下項目在終端機中處理互動式代理問題： `interactive.AskQuestionHook` 和 `AgentBehavior.INTERACTIVE` （搭配 `BuiltinTools.ASK_QUESTION` 於 `enabled_tools`). | [生命週期掛鉤與觸發器](/docs/sdk/lifecycle) | `GEMINI_API_KEY`，互動式終端機 |
| [`hooks.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/hooks.py) | 連接全部 10 個生命週期掛鉤裝飾器（`on_session_start`, `on_session_end`, `pre_turn`, `post_turn`, `pre_tool_call_decide`, `post_tool_call`, `on_tool_error`, `on_interaction`, `on_compaction`，與 `stop` 繼續）。 | [生命週期掛鉤與觸發器](/docs/sdk/lifecycle) | `GEMINI_API_KEY` |
| [`triggers.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/triggers.py) | 執行定期 `every()` 觸發條件與自訂 `@triggers.trigger` 會推送背景警示的任務，使用 `ctx.send()`. | [生命週期掛鉤與觸發器](/docs/sdk/lifecycle) | `GEMINI_API_KEY` (`watchfiles` 僅在新增時 `on_file_change`) |
| [`observability.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/observability.py) | 啟用 `"google.antigravity"` 偵錯記錄，使用……稽核工具結果 `@hooks.post_tool_call`，並檢查 `UsageMetadata` （包括思考權杖）。 | [可觀察性、評估與錯誤](/docs/sdk/observability) | `GEMINI_API_KEY` |
| [`error_handler.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/error_handler.py) | 使用…形塑工具失敗訊息 `@hooks.on_tool_error` (`ToolExecutionError`）並攔截 `AntigravityValidationError` 和 `AntigravityConnectionError`. | [可觀察性、評估與錯誤](/docs/sdk/observability) | `GEMINI_API_KEY` |

## 深入探討範例（`examples/deep_dives/`)

標題為「深入探討範例（examples/deep_dives/）」的章節

這些多功能範例結合了掛鉤、政策、自訂工具、MCP 伺服器、多模態管線與並行代理，形成完整的工作流程：

| 指令碼 | 示範 | 主要指南 | 需求 |
| --- | --- | --- | --- |
| [`interactive_cli.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/deep_dives/interactive_cli.py) | 端對端互動式終端機代理，搭配自訂工具、本機 stdio MCP 伺服器， `policy.ask_user`, `AskQuestionHook`，串流輸出，以及權杖用量回報。 | [政策與沙箱機制](/docs/sdk/policies), [MCP](/docs/sdk/mcp) | `GEMINI_API_KEY`，互動式終端機（使用 `examples/resources/mcp_server.py`) |
| [`auto_policy_cli.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/deep_dives/auto_policy_cli.py) | 由以下項目驅動的互動式與指令碼化 CLI： `policy.auto(handler=..., model=...)` 會在確認已標記的呼叫前顯示安全評估推理。 | [政策與沙箱機制](/docs/sdk/policies) | `GEMINI_API_KEY` （支援 `--prompt` 和 `--auto_confirm` 旗標） |
| [`agent_middleware.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/deep_dives/agent_middleware.py) | 撰寫 `PreToolCallDecideHook`, `PostToolCallHook`，與 `OnToolErrorHook` 作為速率限制、稽核記錄與錯誤復原的透明中介軟體。 | [生命週期掛鉤與觸發器](/docs/sdk/lifecycle) | `GEMINI_API_KEY` |
| [`host_tool_hooks.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/deep_dives/host_tool_hooks.py) | 以裝飾器為基礎的註冊機制，適用於工作階段、回合、內建／自訂／子代理工具、壓縮與互動掛鉤，並附詳細的步驟與事件承載記錄。 | [生命週期掛鉤與觸發器](/docs/sdk/lifecycle) | `GEMINI_API_KEY` |
| [`observability_otel.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/deep_dives/observability_otel.py) | 設定 OpenTelemetry `TracerProvider` 和 `ConsoleSpanExporter` 與 `otel.get_otel_hooks()` 跨自訂工具呼叫與委派的子代理。 | [可觀察性、評估與錯誤](/docs/sdk/observability) | `GEMINI_API_KEY`, `pip install "google-antigravity[otel]"` |
| [`round_based_chat.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/deep_dives/round_based_chat.py) | 執行平行回合的同步多代理討論室，搭配 `asyncio.gather`，定期 `every()` 觸發條件，以及自訂 `pass_turn()` 選擇退出工具。 | [子代理](/docs/sdk/subagents), [工具與技能](/docs/sdk/tools) | `GEMINI_API_KEY` |
| [`async_chat.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/deep_dives/async_chat.py) | 使用獨立代理迴圈的非同步點對點多代理聊天， `asyncio.Condition` 喚醒、以及沒有固定回合的自訂工具。 | [子代理](/docs/sdk/subagents), [工作階段與內容](/docs/sdk/sessions) | `GEMINI_API_KEY` |
| [`multimodal_pipeline.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/deep_dives/multimodal_pipeline.py) | 雙代理產生器與鑑別器管線，可使用以下方式產生圖片 `generate_image` 並傳遞原始 `Image` 位元組，傳給第二個代理進行盲目視覺檢查。 | [串流與多模態](/docs/sdk/streaming) | `GEMINI_API_KEY` |
| [`doc_maintenance_agent.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/deep_dives/doc_maintenance_agent.py) | 會讀取原始碼檔案並將寫入限制於以下的自主文件維護代理 `.md` 目標目錄中符合條件的檔案 `when` 政策。 | [政策與沙箱機制](/docs/sdk/policies), [工具與技能](/docs/sdk/tools) | `GEMINI_API_KEY` |
| [`docstring_maintenance_agent.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/deep_dives/docstring_maintenance_agent.py) | 會停用功能的自主 Python 文件字串稽核器 `create_file` 和 `run_command` 透過 `CapabilitiesConfig` 並限制 `edit_file` 至 `.py` 檔案。 | [政策與沙箱機制](/docs/sdk/policies), [工具與技能](/docs/sdk/tools) | `GEMINI_API_KEY` |

## 共用範例資產 (`examples/resources/`)

標題為「共用範例資產 (examples/resources/)」的章節

有幾個範例會從…載入測試資料 [`examples/resources/`](https://github.com/google-antigravity/antigravity-sdk-python/tree/main/examples/resources)，包括 `mcp_server.py` （供以下使用的本地範例 MCP 伺服器 `mcp_tools.py`, `subagents.py`，與 `interactive_cli.py`）以及範例輸入（`example_image.png` 和 `sample_audio.wav` 由以下項目使用 `multimodal.py`，加上 `sample_doc.txt` 由以下項目使用 `multimodal.py` 和 `subagents.py`）。請於本機執行範例指令碼時，將此資料夾與範例指令碼放在一起。

上一個
API 參考資料

下一步
總覽

您的下載已開始您如何得知我們？請選一個。這有助於我們接觸更多像您一樣的人。感謝您讓我們知道！
