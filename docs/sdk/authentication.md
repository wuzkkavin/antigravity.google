驗證 - Antigravity SDK
sdk
Antigravity SDK
Antigravity SDK
驗證 - Antigravity SDK Antigravity SDK Antigravity SDK
Antigravity SDK
# 驗證

標題為「驗證」的章節

Google Antigravity SDK 支援四種驗證路徑：Gemini 開發人員 API、以快速模式 或標準模式執行的 Gemini Enterprise Agent Platform（前身為 Vertex AI），以及無需憑證的離線本機模型推論。 您可以透過環境變數、簡寫引數 在 `LocalAgentConfig`，或明確 `GeminiAPIEndpoint` 和 `VertexEndpoint` 附加至…的物件 `ModelTarget`.

## 比較驗證路徑

標題為「比較驗證路徑」的章節

| 路徑 | 設定或端點 | 必要憑證 | 適用於 |
| --- | --- | --- | --- |
| **[Gemini Developer API](#gemini-developer-api)** （預設） | `LocalAgentConfig()` 或 `GeminiAPIEndpoint` | `GEMINI_API_KEY` 環境變數或 `api_key="..."` | 快速原型製作、個人專案與 Google AI Studio 金鑰。 |
| **[Gemini Enterprise Express Mode](#gemini-enterprise-express-mode)** | `LocalAgentConfig(vertex=True, api_key=...)` 或 `VertexEndpoint(api_key=...)` | Gemini Enterprise / Vertex AI API 金鑰 | 快速設定 Gemini Enterprise，無須 Google Cloud 專案、區域或 ADC。 |
| **[Gemini Enterprise Standard Mode](#gemini-enterprise-standard-mode-adc)** | `LocalAgentConfig(vertex=True, project=..., location=...)` 或 `VertexEndpoint(project=..., location=...)` | 應用程式預設憑證（ADC）， `project`，與 `location` | 正式環境 Google Cloud 工作負載、IAM 治理與區域端點。 |
| **[本機與離線模型](#local-and-offline-inference)** | `LiteRTAgentConfig` 或 `LocalOpenAIAgentConfig` | 無（本機 `.litertlm` 檔案或本機 `base_url`) | 使用 Gemma 4、Ollama、LM Studio 或 vLLM 進行裝置端、隔離網路與零金鑰推論。 |

在所有雲端模式中，明確的 Python 關鍵字引數優先於環境變數。

---

## Gemini Developer API

標題為「Gemini 開發人員 API」的章節

預設情況下， `LocalAgentConfig` 將請求路由至 Gemini Developer API。 在…建立 API 金鑰 [Google AI Studio](https://aistudio.google.com/app/api-keys) 並匯出 `GEMINI_API_KEY`:

```
export GEMINI_API_KEY="your_gemini_api_key"
```

在 Windows PowerShell 上，執行 `$env:GEMINI_API_KEY = "your_gemini_api_key"`.

```
import asyncio
from google.antigravity import Agent, LocalAgentConfig

async def main() -> None:
    # Reads GEMINI_API_KEY from the environment automatically
    async with Agent(LocalAgentConfig()) as agent:
        response = await agent.chat("Hello from the Gemini Developer API.")
        print(await response.text())

asyncio.run(main())
```

若要直接在程式碼中提供金鑰（例如從密鑰 管理員取得後），請傳遞 `api_key` 至 `LocalAgentConfig`:

```
config = LocalAgentConfig(api_key=secret_api_key)
```

如果兩者皆非 `api_key` 亦不 `GEMINI_API_KEY` 已設定，啟動代理會失敗， 原因為 `AntigravityValidationError` （或 `RuntimeError` 在執行階段 初始化期間，若 `GeminiAPIEndpoint(base_url=...)` 繞過用戶端 驗證）。

### 搭配以下項目的進階端點選項 `GeminiAPIEndpoint`

標題為「使用 GeminiAPIEndpoint 的進階端點選項」的章節

使用 `GeminiAPIEndpoint` 在……內部 `ModelTarget` 當您需要自訂代理 URL、 自訂 HTTP 標頭、明確的 API 金鑰或 `GeminiModelOptions` （例如 `thinking_level`, `service_tier`，或 `max_output_tokens`):

```
import os
from google.antigravity import (
    GeminiAPIEndpoint,
    GeminiModelOptions,
    LocalAgentConfig,
    ModelTarget,
    ThinkingLevel,
)

secret_api_key = os.environ["MY_API_KEY"]

endpoint = GeminiAPIEndpoint(
    api_key=secret_api_key,  # Omit to fall back to GEMINI_API_KEY
    base_url="https://my-gemini-gateway.example.com",
    http_headers={"X-Client-Env": "staging"},
    options=GeminiModelOptions(thinking_level=ThinkingLevel.HIGH),
)

config = LocalAgentConfig(
    api_key=secret_api_key,
    model=ModelTarget(name="gemini-4-hydrogen", endpoint=endpoint),
)
```

您也可以重新導向空的 `GeminiAPIEndpoint.base_url` 使用……的欄位 `GOOGLE_GEMINI_BASE_URL` 環境變數（在 `os.environ` 或 `config.env`）。 優先順序為：明確 `GeminiAPIEndpoint(base_url=...)` > `config.env["GOOGLE_GEMINI_BASE_URL"]` > `os.environ["GOOGLE_GEMINI_BASE_URL"]`。 當明確的 `base_url` 於 `GeminiAPIEndpoint` 會略過 Python 的事前檢查 金鑰驗證器（與 `GOOGLE_GEMINI_BASE_URL` 單獨使用）， `localharness` 執行階段仍需要非空 `api_key` 或 `GEMINI_API_KEY` 在工作階段 開始時（如果您的 Proxy 使用……進行驗證，請傳遞您的閘道金鑰或預留位置 `http_headers`，或使用 `VertexEndpoint(base_url=...)` 適用於沒有 API 金鑰的閘道）。 `GOOGLE_GEMINI_BASE_URL` 不會影響 `VertexEndpoint`.

---

## Gemini Enterprise Express Mode

標題為「Gemini Enterprise 快速模式」的章節

Gemini Enterprise Agent Platform（舊稱 Vertex AI）支援透過 Express Mode 進行 API 金鑰驗證，因此您可以呼叫後端，而無須設定 Google Cloud 專案、區域位置或應用程式預設憑證。

設定 `vertex=True` 與 `api_key` 於 `LocalAgentConfig` （SDK 不會讀取 `VERTEX_API_KEY` 來自 `os.environ` 自動執行，因此請將金鑰明確傳遞給 `api_key`):

```
import asyncio
import os
from google.antigravity import Agent, LocalAgentConfig

async def main() -> None:
    config = LocalAgentConfig(
        vertex=True,
        api_key=os.environ["VERTEX_API_KEY"],
    )
    async with Agent(config) as agent:
        response = await agent.chat("Summarize README.md in three bullets.")
        print(await response.text())

asyncio.run(main())
```

或建構一個 `VertexEndpoint` 在附加時直接 `GeminiModelOptions` （傳遞 `vertex=True` 和 `api_key` 於 `LocalAgentConfig` 讓預設的 `ModelType.IMAGE` 目標也使用有效的 Express Mode 端點）：

```
import os
from google.antigravity import (
    GeminiModelOptions,
    LocalAgentConfig,
    ModelTarget,
    ThinkingLevel,
    VertexEndpoint,
)

vertex_api_key = os.environ["VERTEX_API_KEY"]

config = LocalAgentConfig(
    vertex=True,
    api_key=vertex_api_key,
    model=ModelTarget(
        name="gemini-4-hydrogen",
        endpoint=VertexEndpoint(
            api_key=vertex_api_key,
            options=GeminiModelOptions(thinking_level=ThinkingLevel.MEDIUM),
        ),
    ),
)
```

---

## Gemini Enterprise Standard Mode（ADC）

標題為「Gemini Enterprise 標準模式 (ADC)」的章節

針對透過區域性路由的 Google Cloud 部署 `aiplatform.googleapis.com` 具備 IAM 存取控制的端點，請使用 應用程式預設憑證（ADC）進行驗證，並提供您的 Google Cloud `project` 和 `location`.

### 使用 ADC 驗證

標題為「使用 ADC 進行驗證」的章節

如需本機開發，請使用 Google Cloud CLI 登入：

```
gcloud auth application-default login
```

在 Google Cloud 執行階段（Cloud Run、GKE Workload Identity、Compute Engine）或使用 Workload Identity Federation 的 CI 工作流程中，ADC 會自動探索已附加的服務帳戶憑證，無須執行 `gcloud`.

### 使用 Python 引數或環境變數設定

標題為「使用 Python 引數或環境變數進行設定」的章節

通過 `vertex=True`, `project`，與 `location` 於 `LocalAgentConfig`:

```
import asyncio
from google.antigravity import Agent, LocalAgentConfig

async def main() -> None:
    config = LocalAgentConfig(
        vertex=True,
        project="your-gcp-project",
        location="us-central1",
    )
    async with Agent(config) as agent:
        response = await agent.chat("Hello from Gemini Enterprise.")
        print(await response.text())

asyncio.run(main())
```

或者，匯出環境變數並具現化 `LocalAgentConfig()` 不帶任何驗證引數。或者 `GOOGLE_GENAI_USE_VERTEXAI` 或 `GOOGLE_GENAI_USE_ENTERPRISE` （設定為 `True` 或 `1`，不區分大小寫）啟用 Gemini Enterprise 後端：

```
export GOOGLE_GENAI_USE_VERTEXAI=True  # Or: export GOOGLE_GENAI_USE_ENTERPRISE=True
export GOOGLE_CLOUD_PROJECT="your-gcp-project"
export GOOGLE_CLOUD_LOCATION="us-central1"
```

在 Windows PowerShell 上，使用以下設定每個變數 `$env:NAME = "value"` 而非 `export NAME="value"`.

```
config = LocalAgentConfig()  # Uses VertexEndpoint with project/location from env
```

兩者皆是 `project` 和 `location` 必須存在（來自引數或環境 變數），除非 `api_key` 或自訂 `base_url` 已設定。請參閱 [`vertex.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/vertex.py) 適用於涵蓋快速模式與標準模式的可執行腳本。

### 透過自訂閘道或 Proxy 路由

標題為「透過自訂閘道或 Proxy 路由」的章節

若要透過企業 API 閘道或 Proxy 轉送 Gemini Enterprise 流量， 請傳遞 `base_url` 以及選用 `http_headers` 於 `VertexEndpoint`:

```
from google.antigravity import (
    LocalAgentConfig,
    ModelTarget,
    ModelType,
    VertexEndpoint,
)

gateway_endpoint = VertexEndpoint(
    base_url="https://ai-gateway.internal.example.com/vertex",
    http_headers={"Authorization": f"Bearer {gateway_token}"},
)

config = LocalAgentConfig(
    models=[
        ModelTarget(
            name="gemini-4-hydrogen",
            types=[ModelType.TEXT],
            endpoint=gateway_endpoint,
        ),
        ModelTarget(
            name="gemini-3.1-flash-lite-image",
            types=[ModelType.IMAGE],
            endpoint=gateway_endpoint,
        ),
    ],
)
```

何時 `base_url` 指定於 `VertexEndpoint`，SDK 會跳過自動填入 `GOOGLE_CLOUD_PROJECT` 和 `GOOGLE_CLOUD_LOCATION` 來自您的殼層環境 （防止非預期的 `/projects/.../locations/...` 路徑重寫），並將 驗證檢查交由閘道處理。請同時設定 `ModelType.TEXT` 和 `ModelType.IMAGE` 目標，位於 `models` （或提供有效的頂層簡寫 憑證）：若您覆寫 `model` 單獨使用， `LocalAgentConfig` 仍會附加 並驗證預設值 `ModelType.IMAGE` 目標（在工作階段開始時），即使在 `BuiltinTools.GENERATE_IMAGE` 已停用（請參閱 [模型與設定](/docs/sdk/models)).

---

## 本機與離線推論

標題為「本機與離線推論」的章節

若要完全離線執行代理，不使用雲端 API 金鑰或 Google Cloud 憑證，請使用下列其中一個本機設定類別：

- **`LiteRTAgentConfig`**：執行 `.litertlm` 檢查點（例如 Gemma 4 26B A4B），透過受管理的本機 LiteRT-LM 伺服器，直接在您的 GPU、NPU 或 CPU 上執行。
- **`LocalOpenAIAgentConfig`**：連接至公開 OpenAI 相容 API 的外部本地伺服器，例如 Ollama（`http://localhost:11434/v1`），LM Studio （`http://localhost:1234/v1`），或 vLLM（`http://localhost:8000/v1`).

```
import os
from google.antigravity import LiteRTAgentConfig, LocalOpenAIAgentConfig

# Managed on-device LiteRT checkpoint (no API key)
litert_config = LiteRTAgentConfig(
    model_path=os.path.expanduser(
        "~/.litert-lm/models/gemma4-26b/model.litertlm"
    ),
)

# External local OpenAI-compatible server (no API key)
ollama_config = LocalOpenAIAgentConfig(
    model="gemma4:26b",
    base_url="http://localhost:11434/v1",
).lightweight()
```

請參閱 [本機模型](/docs/sdk/local-models) 適用於安裝、硬體 需求、裝置端視覺與設定選項。

---

## 環境變數參考

標題為「環境變數參考資料」的章節

下表列出 Python SDK 直接讀取的全部 8 個環境變數（另有標準 Google Cloud ADC 變數，例如 `GOOGLE_APPLICATION_CREDENTIALS` 在標準模式中）。除了 `GOOGLE_GEMINI_BASE_URL` 和 `ANTIGRAVITY_HARNESS_PATH`，這些變數會自以下項目 驗證 `os.environ` 而非 `config.env` （傳入 `api_key=...` 取代 設定 `env={"GEMINI_API_KEY": ...}`):

| 變數 | 可接受的值 | 供以下項目使用 | 描述 |
| --- | --- | --- | --- |
| **`GEMINI_API_KEY`** | API 金鑰字串 | `GeminiAPIEndpoint`, `LocalAgentConfig` | 以下情況的 Gemini Developer API 預設 API 金鑰： `api_key` 未於程式碼中傳遞。 |
| **`GOOGLE_GEMINI_BASE_URL`** | URL 字串（或 `""` 於 `config.env` 至清除） | `LocalConnectionStrategy` (`GeminiAPIEndpoint`) | 填入空白 `GeminiAPIEndpoint.base_url` 欄位。 `config.env` 覆寫設定 `os.environ`，以及明確的 `endpoint.base_url` 覆寫兩者。不適用於 `VertexEndpoint`. |
| **`GOOGLE_GENAI_USE_VERTEXAI`** | `"true"` 或 `"1"` （不區分大小寫） | `LocalAgentConfig` | 設定 `vertex=True` 當 `vertex` 未明確傳遞時，會將預設端點切換為 `VertexEndpoint`. |
| **`GOOGLE_GENAI_USE_ENTERPRISE`** | `"true"` 或 `"1"` （不區分大小寫） | `LocalAgentConfig` | 別名： `GOOGLE_GENAI_USE_VERTEXAI` 會設定 `vertex=True` 適用於 Gemini Enterprise Agent Platform，當 `vertex` 已省略。 |
| **`GOOGLE_CLOUD_PROJECT`** | Google Cloud 專案 ID | `VertexEndpoint` | 填入 `VertexEndpoint.project` 在標準模式中，當兩者皆無 `project`, `api_key`，亦不 `base_url` 已指定。 |
| **`GOOGLE_CLOUD_LOCATION`** | 區域（例如， `"us-central1"` 或 `"global"`) | `VertexEndpoint` | 填入 `VertexEndpoint.location` 在標準模式中，當兩者皆無 `location`, `api_key`，亦不 `base_url` 已指定。 |
| **`ANTIGRAVITY_HARNESS_PATH`** | 以下項目的檔案路徑： `localharness` | `LocalConnectionStrategy` | 覆寫 wheel 的自動探索功能 `localharness` 二進位檔。已簽入 `config.env` 首先，接著 `os.environ`. |
| **`ANTIGRAVITY_ALLOW_CPU`** | `"1"` | `LiteRTConnectionStrategy` | 執行時隱藏啟動警告 `LiteRTAgentConfig` 在未經驗證 Metal 或 CUDA GPU 加速的主機上。 |

---

## 安全性最佳做法

標題為「安全性最佳做法」的章節

- **讓機密資訊遠離原始碼**：從 環境變數或密鑰管理器讀取 API 金鑰與閘道權杖，而非硬式編碼 `api_key` 於 已提交的檔案或筆記本中。
- **在正式環境與 CI 中優先使用 ADC**：使用標準模式（`vertex=True` 與 `project` 和 `location`）以附加的服務帳戶或 Workload Identity Federation 作為後盾，而非長效 API 金鑰。
- **謹慎處理子程序環境**：The `localharness` 子處理程序 （以及任何允許的 `run_command` 工具呼叫）會繼承 `os.environ` 與…合併 `config.env`。透過以下項目傳入金鑰 `api_key` 取代在啟用殼層執行時匯出環境殼層 變數，並限制 `run_command` 與 [政策與沙箱機制](/docs/sdk/policies).
- **避免不小心混用端點**：傳入明確的 `vertex=False` 若您的 程式碼即使在……殼層中也必須以 Gemini Developer API 為目標 `GOOGLE_GENAI_USE_VERTEXAI` 或 `GOOGLE_GENAI_USE_ENTERPRISE` 已匯出。

## 後續步驟

「後續步驟」章節

- **[模型與設定](/docs/sdk/models)**：設定 `ModelTarget`, `GeminiModelOptions`，重試、預設值，以及 `LocalAgentConfig` 參數。
- **[本機模型](/docs/sdk/local-models)**：無需 API 金鑰即可執行代理，搭配 `LiteRTAgentConfig` 或 `LocalOpenAIAgentConfig`.
- **[政策與沙箱機制](/docs/sdk/policies)**：強制執行執行階段工具 核准、工作區限制與 OS 命令沙箱。

上一個
快速入門

下一步
模型與設定

您的下載已開始您如何得知我們？請選一個。這有助於我們接觸更多像您一樣的人。感謝您讓我們知道！
