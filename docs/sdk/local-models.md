本機模型 - Antigravity SDK
sdk
Antigravity SDK
Antigravity SDK
本機模型 - Antigravity SDK Antigravity SDK Antigravity SDK
Antigravity SDK
# 本機模型

標題為「本機模型」的章節

使用本機模型在您自己的硬體上執行 Antigravity 代理，無須雲端 API 金鑰或網際網路連線。請根據您託管權重的方式，選擇兩種設定類別之一：

- **[`LiteRTAgentConfig`](#on-device-execution-with-litert-litertagentconfig)**：執行 `.litertlm` 模型檢查點（例如 [Gemma 4 26B A4B](https://blog.google/innovation-and-ai/technology/developers-tools/gemma-4/)） 直接在裝置上執行，使用 Google AI Edge 的 [LiteRT-LM](https://developers.google.com/edge/litert-lm/overview) 執行階段， 具備硬體加速（`LiteRTBackend.GPU`, `LiteRTBackend.NPU`，或 `LiteRTBackend.CPU`），裝置端視覺、思考串流與自動 KV 前綴快取。
- **[`LocalOpenAIAgentConfig`](#external-openai-compatible-servers-localopenaiagentconfig)**：連接 至公開 OpenAI 相容 API 的外部本地伺服器，例如 [Ollama](https://ollama.com), [LM Studio](https://lmstudio.ai), or [vLLM](https://docs.vllm.ai).

## 使用 LiteRT 進行裝置端執行（`LiteRTAgentConfig`)

標題為「使用 LiteRT 進行裝置端執行 (LiteRTAgentConfig)」的章節

`LiteRTAgentConfig` 載入您的 `.litertlm` 檢查點，載入處理程序內 `litert_lm.Engine` 並繫結受管理的本機回送伺服器（`127.0.0.1`）持續 期間 `Agent` 工作階段。根據預設，推論會在以下項目上執行 `LiteRTBackend.GPU` (Apple Silicon 上為 Metal，Linux 與 Windows 上為 CUDA)。你 可以切換至 `LiteRTBackend.NPU` （包括 [NVIDIA TensorRT-RTX（預覽）](#nvidia-tensorrt-rtx-preview) 在 Linux 與 Windows RTX GPU 上）或 `LiteRTBackend.CPU` 透過 `backend`.

如果您開始 `LiteRTAgentConfig` 在未偵測到 Metal 或 CUDA 加速的主機上使用預設 GPU 後端時，SDK 會記錄啟動警告 ，因為 CPU 上的量化本機推論可能很慢。傳遞 `backend=LiteRTBackend.CPU` （或 `"cpu"`）於刻意在 CPU 上執行時，或 匯出 `ANTIGRAVITY_ALLOW_CPU=1` 至隱藏警告。

### 設定 LiteRT 與 Gemma 4 26B A4B

「設定 LiteRT 與 Gemma 4 26B A4B」章節

1. 建立並啟用 Python 3.10+ 虛擬環境： `python3 -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate`
2. 安裝 SDK 與 `litert-lm` 套件（使用 `litert-lm >= 0.19.1` 支援 裝置端視覺）： `pip install google-antigravity litert-lm`
3. 使用以下項目匯入 Gemma 4 26B A4B 檢查點： `litert-lm` CLI： `litert-lm import \
  --from-huggingface-repo=litert-community/gemma-4-26B-A4B-it-litert-lm \
  gemma-4-26B-A4B-it-gpu.litertlm \
  gemma4-26b` 此命令會在以下位置註冊檢查點 `~/.litert-lm/models/gemma4-26b/model.litertlm`。使用 `gemma-4-26B-A4B-it-gpu.litertlm` 來自以下的檢查點 [LiteRT-LM Hugging Face 儲存庫](https://huggingface.co/litert-community/gemma-4-26B-A4B-it-litert-lm) 用於標準 GPU 與視覺工作流程，或請參閱 [NVIDIA TensorRT-RTX（預覽）](#nvidia-tensorrt-rtx-preview) 用於統一的 `gemma-4-26B-A4B-it.litertlm` 檢查點。

### 執行本機 LiteRT 代理

「執行本機 LiteRT 代理」章節

傳遞路徑至您的… `.litertlm` 檔案，位於 `LiteRTAgentConfig`。您也可以 串流來自以下項目的模型推理增量 `response.thoughts` (`v0.1.24+`，配置 8,192 個權杖的預設思考預算）以及回應文字權杖：

```
import asyncio
import os
import sys

from google.antigravity import Agent, LiteRTAgentConfig, LiteRTBackend

MODEL_PATH = os.path.expanduser(
    "~/.litert-lm/models/gemma4-26b/model.litertlm"
)

async def main() -> None:
    # .lightweight() presets and 40,960-token compaction are applied automatically
    config = LiteRTAgentConfig(
        model_path=MODEL_PATH,
        backend=LiteRTBackend.GPU,
    )

    async with Agent(config) as agent:
        response = await agent.chat("Summarize README.md in three bullets.")

        async def stream_thoughts() -> None:
            header_printed = False
            async for thought in response.thoughts:
                if not header_printed:
                    print("[thought] ", end="", file=sys.stderr, flush=True)
                    header_printed = True
                print(thought, end="", file=sys.stderr, flush=True)
            if header_printed:
                print(file=sys.stderr, flush=True)

        async def stream_text() -> None:
            async for token in response:
                print(token, end="", flush=True)

        await asyncio.gather(stream_thoughts(), stream_text())
        print()

if __name__ == "__main__":
    asyncio.run(main())
```

預設情況下， `LiteRTAgentConfig` 允許工作區檔案操作，並拒絕 `run_command` 透過 `policy.confirm_run_command()`。若要讓本地代理 於專用專案資料夾內建立檔案並執行 shell 命令，請設定 `workspaces` 並附加工具政策（配對 `policy.allow_all()` 與 `policy.workspace_only()` 至將檔案工具限制在該資料夾內；請參閱 [政策與沙箱機制](/docs/sdk/policies)):

```
import asyncio
import os

from google.antigravity import Agent, LiteRTAgentConfig, policy

async def main() -> None:
    workspace = os.path.expanduser("~/my-local-project")
    os.makedirs(workspace, exist_ok=True)

    config = LiteRTAgentConfig(
        model_path=os.path.expanduser(
            "~/.litert-lm/models/gemma4-26b/model.litertlm"
        ),
        workspaces=[workspace],
        policies=[policy.allow_all(), *policy.workspace_only([workspace])],
    )

    async with Agent(config) as agent:
        response = await agent.chat(
            "Create a static webpage index.html with a dark-mode toggle."
        )
        async for token in response:
            print(token, end="", flush=True)
        print()

if __name__ == "__main__":
    asyncio.run(main())
```

### NVIDIA TensorRT-RTX（預覽）

標題為“NVIDIA TensorRT-RTX（預覽）”的章節

在 Linux 上（`x86_64`) 與 Windows 11 (`x64`) 搭載 NVIDIA RTX 30 系列 GPU 或更新型號（至少 16 GB VRAM）的電腦，設定 `backend=LiteRTBackend.NPU` （或 `backend="npu"`) 透過 LiteRT 的 NVIDIA TensorRT-RTX 整合執行推論。相較於標準 GPU 後端，TensorRT-RTX 的 解碼速度大約快 3 倍（例如在 RTX 5080 上），啟用 Multi-Token Prediction (MTP) 推測 解碼時還可再加速 1.2 倍 至 1.45 倍。請參閱 [Hugging Face 模型卡](https://huggingface.co/litert-community/gemma-4-26B-A4B-it-litert-lm) 以取得完整基準測試。

TensorRT-RTX 與 MTP 使用統一的 [`gemma-4-26B-A4B-it.litertlm`](https://huggingface.co/litert-community/gemma-4-26B-A4B-it-litert-lm/blob/main/gemma-4-26B-A4B-it.litertlm) 檢查點（支援文字、視覺與 MTP），並需要 Python 3.11 或更新版本上的 LiteRT-LM nightly 建置。

1. 在全新的 Python 3.11+ 虛擬環境中， 安裝 SDK 以及 LiteRT-LM 與 NVIDIA nightly 套件： `pip install --pre google-antigravity litert-lm-nightly ai-edge-litert-sdk-nvidia-nightly`
2. 匯入統一的 `gemma-4-26B-A4B-it.litertlm` 檢查點： `litert-lm import \
  --from-huggingface-repo=litert-community/gemma-4-26B-A4B-it-litert-lm \
  gemma-4-26B-A4B-it.litertlm \
  gemma4-26b` 如果你先前匯入了 `gemma-4-26B-A4B-it-gpu.litertlm` 在 `gemma4-26b` 別名，請傳入 `gemma-4-26B-A4B-it.litertlm` 明確地如上所示 （或選擇獨立的本機別名），以免重用僅供 GPU 使用的 檢查點。
3. 設定 `LiteRTAgentConfig` 與 `backend="npu"` （或 `LiteRTBackend.NPU`) 並可選擇透過以下方式啟用 MTP 推測解碼 `enable_speculative_decoding=True`: `import os

from google.antigravity import LiteRTAgentConfig

config = LiteRTAgentConfig(
    model_path=os.path.expanduser(
        "~/.litert-lm/models/gemma4-26b/model.litertlm"
    ),
    backend="npu",  # NVIDIA TensorRT-RTX
    enable_speculative_decoding=True,  # Optional: enable MTP speculative decoding
)`

首次載入時，LiteRT-LM 會為你的 GPU 編譯 TensorRT-RTX 引擎，並將其快取在下列位置旁 `model_path` (`litert_nvidia_tensorrt_aot_cache` 和 `litert_nvidia_dispatch_runtime_cache`)。如需系統需求與 疑難排解，請參閱 [NVIDIA TensorRT-RTX 與 LiteRT-LM](https://developers.google.com/edge/litert/next/nvidia).

### 裝置端視覺支援

標題為「裝置端視覺支援」的章節

使用 `LiteRTAgentConfig` 至使用具備視覺功能的本機分析圖片 `.litertlm` 檢查點，例如 Gemma 4 26B A4B。這可實現離線 UI 驗證、螢幕截圖偵錯與圖表檢查，而無須透過網路傳送 圖片。

啟動時， `LiteRTAgentConfig` 使用……檢查您的檢查點 `litert_lm.ModelInfo` 至檢查是否支援視覺輸入，並選取 第一個支援的 `'gpu'` 或 `'cpu'` 視覺後端，由檢查點回報 （退回至 `LiteRTBackend.CPU` 若未回報任何項目）。您可以透過……覆寫該 選擇 `vision_backend` （並類似地設定 `audio_backend` 至覆寫音訊硬體 路由）。請將圖片與文字一起傳遞，位於 `agent.chat()` 使用 `from_file()` 或 `Image` （請參閱 [串流與多模態](/docs/sdk/streaming)):

```
import asyncio
import os

from google.antigravity import Agent, LiteRTAgentConfig, from_file

MODEL_PATH = os.path.expanduser(
    "~/.litert-lm/models/gemma4-26b/model.litertlm"
)

async def main() -> None:
    config = LiteRTAgentConfig(
        model_path=MODEL_PATH,
        # Optional: override the auto-detected vision backend ("gpu", "cpu", or "npu")
        # vision_backend="gpu",
    )

    async with Agent(config) as agent:
        response = await agent.chat([
            "Inspect this UI screenshot and list any layout issues:",
            from_file("screenshot.png"),
        ])
        async for token in response:
            print(token, end="", flush=True)
        print()

if __name__ == "__main__":
    asyncio.run(main())
```

### 多輪次 KV 前置詞快取

標題為「多回合 KV 前置快取」的章節

`LiteRTAgentConfig` 會自動快取跨連續 輪次的進行中 LiteRT-LM 對話。當訊息前置詞、工具結構描述與伺服器設定 與前一輪相符時，受管理的回送伺服器會重複使用其記憶體內 KV 快取，而非重新計算靜態系統指示、工具宣告與 較早的記錄，僅預先填入新附加的提示詞與工具輸出。

另外，LiteRT-LM 會在首次啟動時編譯模型圖表（增加 一次性的暖機延遲，之後的執行會重複使用快取的產出物）， 並將這些已編譯的圖表產出物儲存在磁碟上，位置鄰近 `model_path` 依預設。若要將編譯產出物重新導向至不同的 目錄，請先建立該目錄，再將其展開後的路徑傳入 `cache_dir` （波浪號 `~` 不會自動展開，且 `litert_lm.Engine` 需要 目錄存在）：

```
cache_dir = os.path.expanduser("~/.litert-lm/cache")
os.makedirs(cache_dir, exist_ok=True)

config = LiteRTAgentConfig(
    model_path=MODEL_PATH,
    cache_dir=cache_dir,
)
```

### 自動輕量預設與壓縮

標題為「自動輕量預設值與壓縮」的章節

`LiteRTAgentConfig` 套用 [`.lightweight()` 預設集](/docs/sdk/models#fluent-configuration-presets) 在初始化期間自動執行，因此您不需要呼叫 `.lightweight()` 您自己：

- 將內建工具限制為 `BuiltinTools.minimal()` (`run_command`, `view_file`, `create_file`，與 `edit_file`).
- 設定 `agent_behavior=AgentBehavior.MINIMAL` 和 `enable_subagents=False` 至 最小化提示詞權杖額外負擔。
- 衍生自 `CompactionConfig(token_threshold=40960)` 來自預設值 `65,536` KV 快取配置減去 `16,384` 每輪最大輸出上限與 `8,192`—權杖安全性緩衝區（防止多回合 工作階段期間 KV 快取溢出）。

任何明確的 `capabilities` 或 `compaction_config` 您傳遞給 `LiteRTAgentConfig` 覆寫這些預設值，同時保留其餘 輕量設定不變。

### `LiteRTAgentConfig` 選項

標題為「LiteRTAgentConfig 選項」的章節

除了標準 [`LocalAgentConfig` 執行階段欄位](/docs/sdk/models#localagentconfig-fields-reference) (`tools`, `policies`, `hooks`, `triggers`, `capabilities`, `mcp_servers`, `subagents`, `workspaces`, `env`, `skills_paths`, `inline_skills`, `response_schema`, `save_dir`, `conversation_id`, `session_continuation_mode`, `app_data_dir`, `system_instructions`, `budget_config`, `retry_config`，與 `debug_config`), [`LiteRTAgentConfig`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/google/antigravity/connections/local/litert_connection_config.py) 支援下列選項：

| 金鑰 | 類型 | 預設 | 允許的值 | 描述 |
| --- | --- | --- | --- | --- |
| **`model_path`** | `str` | *必要* | 已展開 `.litertlm` 檔案路徑 | 本機的路徑 `.litertlm` 模型檢查點檔案。波浪號（`~`）不會自動展開；請使用 `os.path.expanduser()`. |
| **`backend`** | `LiteRTBackend` 或 `str` | `LiteRTBackend.GPU` | `'gpu'`, `'cpu'`, `'npu'` | 用於主要模型推論的硬體後端（以字串傳入時不區分大小寫）。使用 `'npu'` 以執行 [NVIDIA TensorRT-RTX（預覽）](#nvidia-tensorrt-rtx-preview) 在受支援的 Linux 與 Windows RTX GPU 上。 |
| **`vision_backend`** | `LiteRTBackend`, `str`，或 `None` | `None` （自動偵測） | `'gpu'`, `'cpu'`, `'npu'`, `None` | 視覺處理的硬體後端覆寫。當 `None`，檢查 `litert_lm.ModelInfo` 並選取 `'gpu'` 或 `'cpu'` 若檢查點支援視覺。 |
| **`audio_backend`** | `LiteRTBackend`, `str`，或 `None` | `None` | `'gpu'`, `'cpu'`, `'npu'`, `None` | 音訊處理的硬體後端覆寫。 |
| **`enable_speculative_decoding`** | `bool` | `False` | `True`, `False` | 啟用 Multi-Token Prediction (MTP) 推測解碼，在支援的檢查點上加速權杖生成（例如 `gemma-4-26B-A4B-it.litertlm` 與 [NVIDIA TensorRT-RTX（預覽）](#nvidia-tensorrt-rtx-preview)). |
| **`cache_dir`** | `str` 或 `None` | `None` | 現有的已展開目錄路徑或 `None` | 覆寫磁碟上的編譯快取目錄（預設為與…並列 `model_path`)。必須是已展開的路徑，指向既有且可寫入的目錄。不會重新導向 NVIDIA TensorRT-RTX 引擎快取，該快取儲存在以下位置旁邊 `model_path`. |
| **`port`** | `int` | `0` | `0` 或 TCP 連接埠 | 本機回送（`127.0.0.1`）適用於受管 LiteRT 伺服器的連接埠（`0` 自動選擇可用的通訊埠）。 |
| **`download_if_missing`** | `bool` | `False` | `True`, `False` | 自動權重下載的保留旗標（目前在…中無作用 `v0.1.24`；缺少的 `model_path` 一律引發 `AntigravityValidationError`，因此請事先匯入檢查點，搭配 `litert-lm import`). |
| **`compaction_config`** | `CompactionConfig` 或 `None` | `token_threshold=40960` | `CompactionConfig` 或 `None` | 覆寫自動衍生的壓縮上限（`65,536` KV 快取減去 `16,384` 最大輸出減去 `8,192` 緩衝區）。 |

## 外部 OpenAI 相容伺服器（`LocalOpenAIAgentConfig`)

標題為「外部 OpenAI 相容伺服器（LocalOpenAIAgentConfig）」的章節

若要連線至公開 OpenAI 相容 Chat Completions API 的本機伺服器（`/chat/completions`，例如 Ollama、LM Studio 或 vLLM），請使用 `LocalOpenAIAgentConfig`。不同於 `LiteRTAgentConfig`, `LocalOpenAIAgentConfig` 不適用 `.lightweight()` 自動執行；鏈結 `.lightweight()` 明確 修剪系統指示、將內建工具限制為 `BuiltinTools.minimal()`， 停用子代理，並設定 `65,536`—權杖壓縮閾值，適用於 較小上下文的本地模型。

例如，將代理連接至執行 Gemma 4 的本機 Ollama 伺服器：

```
import asyncio
from google.antigravity import Agent, LocalOpenAIAgentConfig

async def main() -> None:
    config = LocalOpenAIAgentConfig(
        model="gemma4:26b",
        base_url="http://localhost:11434/v1",
    ).lightweight()

    async with Agent(config) as agent:
        response = await agent.chat("Summarize README.md in three bullets.")
        async for token in response:
            print(token, end="", flush=True)
        print()

        if response.usage_metadata:
            print(f"Total tokens: {response.usage_metadata.total_token_count}")

if __name__ == "__main__":
    asyncio.run(main())
```

### `LocalOpenAIAgentConfig` 選項

標題為「LocalOpenAIAgentConfig 選項」的章節

[`LocalOpenAIAgentConfig`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/google/antigravity/connections/local/local_openai_connection_config.py) 支援所有標準 [`LocalAgentConfig` 執行階段欄位](/docs/sdk/models#localagentconfig-fields-reference) 以及下列連線參數：

- **`base_url`** (`str` 或 `None`，工作階段開始時為必要）：本地伺服器 OpenAI 相容端點的基礎 URL，例如 `"http://localhost:11434/v1"` 適用於 Ollama， `"http://localhost:1234/v1"` 適用於 LM Studio，或 `"http://localhost:8000/v1"` 適用於 vLLM。如果 `base_url` 已省略 （且未於……提供 `model.endpoint.base_url`），啟動工作階段會引發 `types.AntigravityValidationError`.
- **`model`** (`str`, `ModelTarget`，或 `None`，工作階段開始時為必要）： 在您的本地伺服器上註冊的模型識別碼，例如 `"gemma4:26b"` 或 `"gemma-4-26B-A4B-it"`。預設為 `None` 在設定物件上，但必須在開始工作階段前設定非空模型名稱（省略會導致對話初始化失敗，原因為 `RuntimeError`）。當 `ModelTarget` 已 傳遞， `LocalOpenAIAgentConfig` 僅轉送模型 `name` 和 `endpoint.base_url` （任何 `api_key`, `http_headers`，或 `options` 於 `model.endpoint` 會被忽略）。

### 權杖用量、重試與錯誤處理

標題為「權杖用量、重試與錯誤處理」的章節

與 OpenAI 相容伺服器通訊時（`v0.1.24+`），本地執行階段：

- 填入輪次與工作階段 `UsageMetadata` 來自串流 Chat Completions SSE 區塊，可透過……存取 `response.usage_metadata` 和 `agent.conversation.total_usage`.
- 自動重試暫時性 HTTP `429` 和 `5xx` 回應（遵循 伺服器 `Retry-After` 標頭與您已設定的 `retry_config`).
- 引發 `types.AntigravityConnectionError` 在不可重試的 HTTP 上 `400`, `401`， 與 `403` 回應，以及 `types.AntigravityExecutionError` 在其他終端機 HTTP 失敗上，例如 `404` 或已耗盡 `429`/`5xx` 重試（請參閱 [可觀察性、評估與錯誤](/docs/sdk/observability)).

## 範例程式碼與後續步驟

標題為「範例程式碼與後續步驟」的章節

- **[`local_models.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/local_models.py)**： 可執行的入門指令碼，涵蓋兩者 `LiteRTAgentConfig` 和 `LocalOpenAIAgentConfig` 使用 `--dry_run` 設定檢查旗標。
- **[`multimodal.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/multimodal.py)**： 附加本地圖片與其他媒體，搭配 `from_file()` 和 `Image.from_file()`.
- **[Antigravity Hybrid Gauntlet](https://goo.gle/47cKYyV)**：混合工作流程， 將雲端 Gemini 規劃器與本地 Gemma 4 26B 代理配對，以進行裝置端 程式碼稽核與修補。
- **[模型與設定](/docs/sdk/models)**：調整 `.lightweight()`, `retry_config`，以及核心代理設定欄位。
- **[工作階段與內容](/docs/sdk/sessions)**：監控壓縮事件、 持續本地軌跡，並強制執行權杖預算。

上一個
模型與設定

下一步
角色與指示

您的下載已開始您如何得知我們？請選一個。這有助於我們接觸更多像您一樣的人。感謝您讓我們知道！
