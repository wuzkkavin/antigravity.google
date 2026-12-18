Antigravity SDK 總覽
sdk
Antigravity SDK
Antigravity SDK
Antigravity SDK 總覽 Antigravity SDK Antigravity SDK
Antigravity SDK
# Antigravity SDK 總覽

標題為「Antigravity SDK 總覽」的章節

Google Antigravity SDK（`google-antigravity`）是開源 Python 程式庫，可將 Antigravity 代理迴圈直接嵌入您的應用程式、 開發人員工具與評估管線。它將非同步 Python API 與有狀態的執行階段框架配對，後者 會管理工具執行、工作區存取、上下文壓縮、 安全性政策與跨 Gemini 與本地模型的 多代理委派。

| 套件 | 執行階段 | 授權 | 發佈狀態 |
| --- | --- | --- | --- |
| [`google-antigravity` 在 PyPI 上](https://pypi.org/project/google-antigravity/) (`v0.1.24`) | Python 3.10 以上版本（macOS、Linux、Windows wheel） | [Apache-2.0](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/LICENSE) | Alpha（`0.1.x`) |

## 執行您的第一個代理

標題為「執行您的第一個代理」的章節

從 PyPI 安裝 wheel（其中綁定了已編譯的 `localharness` 執行階段）， 匯出 Gemini API 金鑰，並啟動 `Agent` 工作階段：

```
pip install google-antigravity
export GEMINI_API_KEY="your_api_key_here"
```

在 Windows PowerShell 上，執行 `$env:GEMINI_API_KEY = "your_api_key_here"`.

```
import asyncio
from google.antigravity import Agent, LocalAgentConfig

async def main() -> None:
    async with Agent(LocalAgentConfig()) as agent:
        response = await agent.chat("Summarize README.md in three bullets.")
        print(await response.text())

asyncio.run(main())
```

依照 [快速入門](/docs/sdk/quickstart) 至設定串流、多回合 對話、工作區權限與互動式終端機迴圈，或直接前往 [驗證](/docs/sdk/authentication) 至連線至 Gemini Enterprise Agent Platform（前身為 Vertex AI）或 [本機模型](/docs/sdk/local-models).

---

## 三層式架構

標題為「三層架構」的章節

SDK 將其公開介面組織為三層，讓您可以從單一 內容管理員開始，只有在需要自訂工作階段或 傳輸控制時才深入：

```
Your Python app (tools, hooks, policies, triggers)
  |
  v
Layer 1: Agent               Async lifecycle, runner wiring, safety defaults
  |
  v
Layer 2: Conversation        ChatResponse streams, Step history, usage, runners
  |
  v
Layer 3: Connection          ConnectionStrategy <-> localharness (Go binary)
                             over local WebSocket (JSON-serialized protobuf)
```

| 圖層 | 角色 | 主要類別 |
| --- | --- | --- |
| **第 1 層：簡化版** | 高階進入點，可驗證安全政策、連接自訂工具、掛鉤與觸發器，並擁有非同步工作階段生命週期。 | `Agent` |
| **第 2 層：工作階段** | 會追蹤…的有狀態對話介面 `Step` 軌跡、權杖使用量、壓縮事件與獨立串流游標。 | `Conversation`, `ChatResponse`, `Step`, `ToolCall`, `ToolResult`, `AgentConfig`, `HookRunner`, `ToolRunner`, `TriggerRunner` |
| **第 3 層：轉接器** | 會啟動隨附 Go 的傳輸與後端抽象層 `localharness` 二進位檔，透過本機 WebSocket 交換以 JSON 序列化的 protobuf 事件，並將模型推論導向 Gemini、裝置端 LiteRT 或本機 OpenAI 相容伺服器。 | `Connection`, `ConnectionStrategy`, `LocalConnection`, `LocalConnectionStrategy` |

所有設定子類別（`LocalAgentConfig`, `LiteRTAgentConfig`，與 `LocalOpenAIAgentConfig`）使用相同的 `Agent` 類別，並自動 選取相符的 `ConnectionStrategy` 當工作階段開始時。

---

## 為編碼代理安裝 SDK 技能

標題為「為程式撰寫代理安裝 SDK 技能」的章節

SDK 儲存庫隨附官方 `google-antigravity-sdk` 技能（請參閱 [`skills/README.md`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/skills/README.md)） 附 API 參考資料與可執行模式，讓 AI 程式撰寫代理（包括 Antigravity 應用程式與 Antigravity CLI）可在協助您撰寫 SDK 程式碼時載入：

```
# Install with the skills CLI
npx skills add Google-Antigravity/antigravity-sdk-python --skill google-antigravity-sdk --global

# Or install with the Context7 skills CLI
npx ctx7 skills install /Google-Antigravity/antigravity-sdk-python google-antigravity-sdk
```

---

## 探索 SDK 文件

標題為「探索 SDK 文件」的章節

### 由此開始

標題為「從這裡開始」的章節

安裝 SDK、針對雲端或裝置端後端進行驗證，並設定模型、推理工作量與預設。

設定快速入門安裝 google-antigravity、執行多回合與串流聊天、設定工作區，並啟動互動式 REPL。

驗證驗證使用 Gemini API 金鑰、Gemini Enterprise Express 或 Standard ADC、自訂閘道，或離線本機模型進行驗證。

設定模型與設定設定 ModelTarget 路由、ThinkingLevel、ServiceTier、重試、.lightweight() 與 .eval() 預設，以及 LocalAgentConfig。

裝置端本機模型使用 Gemma 4 與 LiteRT（包括裝置端視覺與 KV 前置快取）或 Ollama、LM Studio 與 vLLM，離線執行代理。

### 與代理合作

標題為「使用代理」的章節

形塑代理行為、串流即時輸出與多模態內容、驗證 結構化回應，並持續保存長時間執行的工作階段。

行為角色與指示使用範本化或替代提示詞自訂系統指示、選擇 AgentBehavior 模式，並呼叫斜線指令。

I/O串流與多模態串流權杖、想法、工具呼叫與區塊，附加圖片、文件、音訊與影片，並取消進行中的回合。

結構描述結構化輸出透過 response_schema 使用 Pydantic 模型或 JSON Schema 限制最終回應，並擷取已驗證的承載。

狀態工作階段與內容檢查對話軌跡、保存並恢復工作階段、調整 CompactionConfig 閾值，並強制執行 BudgetConfig 上限。

### 延伸

標題為「擴充」的章節

連接內建與自訂 Python 工具、可重複使用的技能、MCP 伺服器、專門子代理、多代理工作流程，以及事件驅動掛鉤。

工具工具與技能選取 BuiltinTools 群組、使用 ToolContext 註冊同步或非同步 Python 工具，並載入 SKILL.md 或 InlineSkill 定義。

通訊協定MCP附加 stdio 與 Streamable HTTP 模型情境協定伺服器，支援工具篩選、積極或延遲載入，以及範圍限定的政策。

代理子代理透過動態自我複製或靜態 SubagentConfig 定義委派子任務，搭配隔離的工具、模型與技能。

Beta 版工作流程使用 beta.workflows 編排確定性多代理管線、平行展開與程式化工具呼叫。

事件生命週期掛鉤與觸發器攔截工作階段、輪次、工具、互動、壓縮與停止事件，並從背景觸發器推送主動訊息。

### 安全性與營運

標題為「安全性與營運」的章節

強制執行確定性執行階段邊界、使用 OpenTelemetry 追蹤代理執行、執行可重現的評估，並處理錯誤。

安全性政策與沙箱機制使用 allow、deny、ask_user、workspace_only 與 auto 政策，加上 OS 層級指令沙箱，控制工具執行。

營運可觀察性、評估與錯誤追蹤 UsageMetadata、匯出 OpenTelemetry Span、以 .eval() 標準化基準，並處理 SDK 例外狀況。

### 參考

標題為「參考」的章節

查詢公開匯出、簽名與可執行的端對端範例指令碼。

參考API 參考資料頂層與子模組匯出、類別、函式、列舉、例外與環境變數的整合索引。

範例範例官方 Python SDK 存放區中可執行的入門指令碼與深入探討應用程式目錄。

---

## 其他資源

「其他資源」章節

- **[GitHub 存放區](https://github.com/google-antigravity/antigravity-sdk-python)**： 瀏覽 `google-antigravity` 原始碼、可執行的範例、代理技能 與問題追蹤器。
- **[PyPI 套件](https://pypi.org/project/google-antigravity/)**： 檢視已發佈的版本、支援的平台 wheel 與相依性中繼資料。
- **[更新日誌](/docs/changelog)**：追蹤新功能、模型預設值與 跨 Antigravity SDK 版本的重大變更（亦可於以下項目取得 [`CHANGELOG.md`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/google/antigravity/CHANGELOG.md)).
- **[Gemini API Antigravity Agent](https://ai.google.dev/gemini-api/docs/antigravity-agent)**： 請使用受管雲端 REST 與 gRPC Antigravity Agent API，而非本地 Python SDK 執行階段。

上一個
互動式季度檢討 hub

下一步
快速入門

您的下載已開始您如何得知我們？請選一個。這有助於我們接觸更多像您一樣的人。感謝您讓我們知道！
