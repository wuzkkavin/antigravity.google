快速入門 - Antigravity SDK
sdk
Antigravity SDK
Antigravity SDK
快速入門 - Antigravity SDK Antigravity SDK Antigravity SDK
Antigravity SDK
# 快速入門

「快速入門」章節

安裝 `google-antigravity` 並在幾分鐘內建置出可運作的 Python 代理。 閱讀完本指南後，您可以執行單輪與多輪對話、 串流權杖與模型思考內容、將代理限定於專案工作區，以及 啟動互動式終端機工作階段。

## 先決條件

「前置條件」章節

- **Python 3.10 或更新版本** （3.10 至 3.13 版分類器已發佈於 PyPI）。請使用專用的虛擬環境。
- **一個模型後端**:  A [Gemini API 金鑰](https://aistudio.google.com/app/api-keys) 來自 Google AI Studio（用於以下步驟）。 使用 API 金鑰或應用程式預設憑證的 Gemini Enterprise Agent Platform（舊稱 Vertex AI）。請參閱 [驗證](/docs/sdk/authentication). 具備 LiteRT 的本地模型檢查點，或本地 OpenAI 相容伺服器 （無需 API 金鑰）。請參閱 [本機模型](/docs/sdk/local-models).

## 安裝 SDK

標題為「安裝 SDK」的章節

安裝 `google-antigravity` 套件，來自 [PyPI](https://pypi.org/project/google-antigravity/) 使用您偏好的 Python 套件管理員：

[pip](#tab-panel-412)[uv](#tab-panel-413)[poetry](#tab-panel-414)pip[標題為「pip」的章節](#sr-tab-1)`python3 -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
pip install google-antigravity`uv[標題為「uv」的章節](#sr-tab-2)`uv add google-antigravity`poetry[標題為「poetry」的章節](#sr-tab-3)`poetry add google-antigravity`

### 選用套件

標題為「選用套件」的章節

僅在您使用相應功能時，才安裝額外的套件：

| 套件 | 安裝指令 | 當您需要時 |
| --- | --- | --- |
| `google-antigravity[otel]` | `pip install "google-antigravity[otel]"` | 匯出 OpenTelemetry span（`opentelemetry-api` 和 `opentelemetry-sdk`）搭配 `google.antigravity.utils.otel.get_otel_hooks()`。請參閱 [可觀察性、評估與錯誤](/docs/sdk/observability). |
| `litert-lm` | `pip install litert-lm` | 執行 `.litertlm` 裝置端檢查點，搭配 `LiteRTAgentConfig` （使用 `litert-lm >= 0.19.1` 適用於裝置端視覺）。請參閱 [本機模型](/docs/sdk/local-models). |
| `watchfiles` | `pip install watchfiles` | 使用以下方式監看檔案系統路徑 `triggers.on_file_change()`。請參閱 [生命週期掛鉤與觸發器](/docs/sdk/lifecycle). |

## 設定驗證

標題為「設定驗證」的章節

匯出您的 Gemini API 金鑰，以便 `LocalAgentConfig` 會自動採用：

```
export GEMINI_API_KEY="your_api_key_here"
```

在 Windows PowerShell 上，執行 `$env:GEMINI_API_KEY = "your_api_key_here"`。如需 Gemini Enterprise Agent Platform（Express 模式與使用 ADC 的標準模式）、 自訂端點或離線執行，請參閱 [驗證](/docs/sdk/authentication).

## 執行您的第一個代理

標題為「執行您的第一個代理」的章節

將以下指令碼另存為 `hello_agent.py` 並使用……執行它 `python hello_agent.py`. `Agent` 作為非同步內容管理員，會啟動 `localharness`，針對預設模型執行您的回合 （`gemini-4-hydrogen`），並於結束時乾淨地關閉工作階段：

```
import asyncio
from google.antigravity import Agent, LocalAgentConfig

async def main() -> None:
    config = LocalAgentConfig(
        system_instructions="You are a concise codebase assistant.",
    )
    async with Agent(config) as agent:
        response = await agent.chat("Summarize README.md in three bullets.")
        print(await response.text())

if __name__ == "__main__":
    asyncio.run(main())
```

請參閱 [`hello_world.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/hello_world.py) 在 SDK 存放區中取得標準入門腳本。

## 進行多回合對話

標題為「進行多回合對話」的章節

每個 `agent.chat()` 在同一個……內呼叫 `async with Agent(config)` 區塊 共用有狀態的 `Conversation`，保留先前的提示詞、工具輸出與 模型回應，跨回合：

```
import asyncio
from google.antigravity import Agent, LocalAgentConfig

async def main() -> None:
    async with Agent(LocalAgentConfig()) as agent:
        first = await agent.chat("Read hello_agent.py and explain how it works.")
        print("Turn 1:", await first.text())

        second = await agent.chat("Suggest one error-handling improvement for it.")
        print("Turn 2:", await second.text())

        print(f"Completed {agent.conversation.turn_count} turns.")

if __name__ == "__main__":
    asyncio.run(main())
```

若要將對話儲存到磁碟，並在稍後的處理程序中使用以下方式繼續 `save_dir` 和 `conversation_id`，請參閱 [工作階段與內容](/docs/sdk/sessions).

## 串流權杖與想法

標題為「串流權杖與想法」的章節

`await agent.chat(...)` 傳回延遲 `ChatResponse` 立即執行，無須 等待產生完成。逐一處理 `response` 至串流文字權杖 隨其到達，並逐一查看 `response.thoughts` 至檢查模型推理 增量。每個游標會獨立緩衝，因此您可以依序或 同時使用它們 `asyncio.gather()`:

```
import asyncio
import sys
from google.antigravity import Agent, LocalAgentConfig

async def main() -> None:
    async with Agent(LocalAgentConfig()) as agent:
        response = await agent.chat(
            "Compare asyncio.TaskGroup and asyncio.gather in three bullets."
        )

        async def print_thoughts() -> None:
            header_printed = False
            async for thought in response.thoughts:
                if not header_printed:
                    print("[thought] ", end="", file=sys.stderr, flush=True)
                    header_printed = True
                print(thought, end="", file=sys.stderr, flush=True)
            if header_printed:
                print(file=sys.stderr, flush=True)

        async def print_text() -> None:
            async for token in response:
                print(token, end="", flush=True)

        await asyncio.gather(print_thoughts(), print_text())
        print()

if __name__ == "__main__":
    asyncio.run(main())
```

若要同時串流 `response.tool_calls`，低階 `response.chunks`，或多模態 附件，請參閱 [串流與多模態](/docs/sdk/streaming).

## 設定工作區、環境與預設安全性

標題為「設定工作區、環境與預設安全性」的章節

預設情況下， `LocalAgentConfig` 設定 `workspaces` 至 `[os.getcwd()]`，啟用 標準內建工具、限制工作區路徑操作（檔案與目錄 工具， `run_command` 工作目錄與工作流程指令碼）至 已設定的工作區目錄（連同 `app_data_dir`，已設定 `skills_paths`，以及 OS 暫存目錄），並套用 `policy.confirm_run_command()`。若無確認處理常式， `policy.confirm_run_command()` 允許工作區檔案操作及其他 內建工具，同時拒絕殼層執行（`run_command`).

傳遞明確的… `workspaces` （相對路徑與 `~` 會自動解析） 以及選用的 `env` 覆寫（合併至 `os.environ` 供 `localharness` 和 `run_command`）界定代理執行的位置與方式：

```
import asyncio
from google.antigravity import Agent, LocalAgentConfig, policy

async def main() -> None:
    config = LocalAgentConfig(
        workspaces=["~/projects/my-service"],
        env={"APP_ENV": "development"},
        # Explicit equivalent of the LocalAgentConfig default:
        policies=policy.confirm_run_command(),
    )
    async with Agent(config) as agent:
        response = await agent.chat(
            "Inspect pyproject.toml and summarize the runtime dependencies."
        )
        print(await response.text())

if __name__ == "__main__":
    asyncio.run(main())
```

## 執行互動式終端機工作階段

標題為「執行互動式終端機工作階段」的章節

SDK 不會安裝獨立的 CLI 二進位檔，但包含 `run_interactive_loop()` 於 `google.antigravity.utils.interactive` 適用於本機 開發與偵錯。輔助函式會設定 `AgentBehavior.INTERACTIVE`， 註冊 `AskQuestionHook`，並自動將無條件項目升級 `run_command` 拒絕規則（包括預設的 `policy.confirm_run_command()`） 且無處理常式 `policy.auto()` 提示…的規則 `y/n` 確認訊息，顯示於您的 終端機：

```
import asyncio
from google.antigravity import (
    AgentBehavior,
    BuiltinTools,
    CapabilitiesConfig,
    LocalAgentConfig,
)
from google.antigravity.utils.interactive import run_interactive_loop

async def main() -> None:
    config = LocalAgentConfig(
        workspaces=["."],
        capabilities=CapabilitiesConfig(
            agent_behavior=AgentBehavior.INTERACTIVE,
            # Opt into ask_question so the agent can ask clarifying questions
            enabled_tools=[*BuiltinTools.default(), BuiltinTools.ASK_QUESTION],
        ),
    )
    await run_interactive_loop(config)

if __name__ == "__main__":
    asyncio.run(main())
```

類型 `exit` 或 `quit` （或按下 Ctrl + C）結束 工作階段。

## 後續步驟

「後續步驟」章節

- **[驗證](/docs/sdk/authentication)**：設定 Gemini API 金鑰、 Gemini Enterprise Agent Platform（Express 模式與標準 ADC）、自訂 閘道與 SDK 環境變數。
- **[模型與設定](/docs/sdk/models)**：使用以下項目選取模型 `ModelTarget`，調整 `ThinkingLevel` 和 `ServiceTier`，套用 `.lightweight()` 或 `.eval()`，並審查每個 `LocalAgentConfig` 欄位。
- **[本機模型](/docs/sdk/local-models)**：使用 Gemma 4 於 LiteRT 或本地 OpenAI 相容伺服器上執行離線代理。
- **[工具與技能](/docs/sdk/tools)**：註冊自訂 Python 函式並 載入 `SKILL.md` 或內嵌技能。
- **[政策與沙箱機制](/docs/sdk/policies)**：定義宣告式工具 政策、條件述詞與 OS 命令沙箱。
- **[API 參考資料](/docs/sdk/reference)**：瀏覽所有匯出的類別、 裝飾器、列舉與錯誤型別。

上一個
總覽

下一步
驗證

您的下載已開始您如何得知我們？請選一個。這有助於我們接觸更多像您一樣的人。感謝您讓我們知道！
