結構化輸出 - Antigravity SDK
sdk
Antigravity SDK
Antigravity SDK
結構化輸出 - Antigravity SDK Antigravity SDK Antigravity SDK
Antigravity SDK
# 結構化輸出

標題為「結構化輸出」的章節

設定 `response_schema` 於 `LocalAgentConfig` （或任何 `AgentConfig` 子類別），當下游程式碼需要經過驗證、可供機器讀取的 JSON 酬載 而非自由格式散文時。代理仍可在回合中跨多個步驟推理，並 在傳回最終結構化結果前呼叫工具。

## 強制執行回應結構描述

標題為「強制執行回應結構描述」的章節

`response_schema` 接受三種格式（`dict[str, Any] | type[pydantic.BaseModel] | str | None`):

| 格式 | 設定時的驗證 | 序列化方式 |
| --- | --- | --- |
| `pydantic.BaseModel` 子類別 | 檢查 `issubclass(schema, pydantic.BaseModel)` | 呼叫 `schema.model_json_schema()` 並序列化為 JSON。 |
| `dict[str, Any]` | 接受 JSON Schema 對應 | 使用…序列化字典 `json.dumps(...)`. |
| `str` | 使用…解析 `json.loads(...)` 並引發 `ValueError` 在無效的 JSON 上 | 依原樣傳送經驗證的 JSON Schema 字串。 |

傳遞任何其他類型（包括已具現化的… `BaseModel` 物件，而非 類別）會引發 `ValueError`。原始 `dict` 和 `str` 結構描述必須定義一個 頂層 JSON 物件（`"type": "object"`），後端會於宣告時在 執行階段強制執行 `finish` 工具，而非在以下期間 `LocalAgentConfig` 驗證；將頂層清單或純量值包裝在具名物件 屬性內。

[Pydantic 模型](#tab-panel-415)[JSON Schema 字典](#tab-panel-416)[JSON Schema 字串](#tab-panel-417)Pydantic 模型[標題為「Pydantic 模型」的章節](#sr-tab-1)`import pydantic
from google.antigravity import Agent, LocalAgentConfig

class ActionItem(pydantic.BaseModel):
    """A single follow-up task extracted from meeting notes."""

    assignee: str
    task: str
    deadline: str

class MeetingSummary(pydantic.BaseModel):
    """Structured summary of a meeting."""

    summary: str
    action_items: list[ActionItem]

async def fetch_meeting_notes(meeting_id: str) -> str:
    """Returns raw unstructured notes for the requested meeting ID."""
    if meeting_id == "meeting-2026-05":
        return (
            "Reviewed release readiness. Alice will update integration tests "
            "by Monday. Bob will run final latency benchmarks tomorrow."
        )
    return "Meeting notes not found."

config = LocalAgentConfig(
    tools=[fetch_meeting_notes],
    response_schema=MeetingSummary,
)

async with Agent(config) as agent:
    response = await agent.chat(
        "Fetch notes for 'meeting-2026-05' and extract the summary and action items."
    )
    payload = await response.structured_output()
    if payload is not None:
        result = MeetingSummary.model_validate(payload)
        for item in result.action_items:
            print(f"{item.assignee}: {item.task} (due {item.deadline})")`JSON Schema 字典[標題為「JSON Schema 字典」的章節](#sr-tab-2)`from google.antigravity import Agent, LocalAgentConfig

release_schema = {
    "type": "object",
    "properties": {
        "summary": {"type": "string"},
        "action_items": {
            "type": "array",
            "items": {
                "type": "object",
                "properties": {
                    "assignee": {"type": "string"},
                    "task": {"type": "string"},
                    "deadline": {"type": "string"},
                },
                "required": ["assignee", "task", "deadline"],
            },
        },
    },
    "required": ["summary", "action_items"],
}

config = LocalAgentConfig(response_schema=release_schema)

async with Agent(config) as agent:
    response = await agent.chat(
        "Alice updates docs by Friday; Bob cuts the release tag on Monday."
    )
    data = await response.structured_output()
    print(data)`JSON Schema 字串[標題為「JSON Schema 字串」的章節](#sr-tab-3)`import json
from google.antigravity import Agent, LocalAgentConfig

# Useful when loading a .schema.json file from disk
schema_json = json.dumps({
    "type": "object",
    "properties": {
        "service": {"type": "string"},
        "healthy": {"type": "boolean"},
        "issues": {"type": "array", "items": {"type": "string"}},
    },
    "required": ["service", "healthy", "issues"],
})

config = LocalAgentConfig(response_schema=schema_json)

async with Agent(config) as agent:
    response = await agent.chat(
        "Status check: payments-api returned 200 OK with zero alerts."
    )
    data = await response.structured_output()
    print(data)`

### 如何 `response_schema` 繫結至 `finish` 工具

標題為「response_schema 如何繫結至完成工具」的章節

當您初始化 `Agent(config)` 與 `response_schema`，SDK 會將結構描述序列化 為 `CapabilitiesConfig.finish_tool_schema_json` 並將其繫結至 內建 `finish` 工具（`BuiltinTools.FINISH`）。於回合期間，模型仍可 呼叫讀取、寫入、搜尋或自訂工具；完成任務後， 它會透過以下項目提交符合結構描述的 JSON： `finish` 步驟 （`types.StepType.FINISH`).

## 擷取並驗證結構化承載資料

標題為「擷取並驗證結構化承載」的章節

SDK 會為解析後的 JSON 值公開兩個存取器：

- **`await response.structured_output() -> Any | None`**：排空 `ChatResponse` 串流（若尚未完成）、重新引發任何串流或 取消錯誤，並傳回已剖析的 JSON 物件（通常是 `dict`） 針對該回合快照，或 `None` 若未產生結構化完成承載 （例如，若 [預算上限](/docs/sdk/sessions) 提早停止了 回合）。
- **`agent.conversation.get_last_structured_output() -> Any | None`**： 同步存取子，位於 `Conversation` 會傳回最近完成的根目錄中已剖析的結構化 輸出 `FINISH` 步驟，或 `None` 若 輪次尚未完成或未產生承載。每個新的 `send()` 或 `chat()` 呼叫會重設此值，直到下一個完成步驟到達。

因為這兩種方法都會傳回解碼後的 Python 資料（ `dict` 符合您的 JSON 結構描述），而非 Pydantic 執行個體，請呼叫 `Model.model_validate(payload)` 至 建構具型別的 Pydantic 模型：

```
payload = await response.structured_output()
if payload is None:
    # Fall back to text and inspect stop_reason if the turn ended without one
    print(f"No structured payload (stop_reason={response.stop_reason.value})")
    print(await response.text())
else:
    typed = MeetingSummary.model_validate(payload)
    # Also accessible synchronously on the conversation until the next turn:
    assert agent.conversation.get_last_structured_output() == payload
```

## 調整自動結構描述驗證重試

標題為「調整自動結構描述驗證重試」的章節

如果模型發出格式錯誤的工具呼叫，或承載無法通過 `response_schema` 驗證，在執行階段自動提示模型修正其輸出，最高 達 **4 次重試** 依預設。如果在用盡……後驗證仍失敗 `max_retries`, `await response.structured_output()` 傳回 `None`.

使用…覆寫此限制 `RetryConfig(model_output_retry=ModelOutputRetryConfig(max_retries=...))`， 其中 `max_retries` 是整數 `>= 0` （或 `None` 至保留後端預設值）。 設定 `max_retries=0` 至在以下情況快速失敗而不進行驗證重試，或在以下情況引發錯誤： 深度巢狀結構描述：

```
from google.antigravity import (
    Agent,
    LocalAgentConfig,
    ModelOutputRetryConfig,
    RetryConfig,
)

config = LocalAgentConfig(
    response_schema=MeetingSummary,
    retry_config=RetryConfig(
        model_output_retry=ModelOutputRetryConfig(
            max_retries=2,  # Reduce from the default of 4 retries
        ),
    ),
)

async with Agent(config) as agent:
    response = await agent.chat("Extract action items from README.md.")
    data = await response.structured_output()
```

您可以合併 `model_output_retry` 與 `ModelAPIRetryConfig` 適用於暫時性 網路與速率限制退避；請參閱 [模型與設定](/docs/sdk/models).

## 結合串流與多模態輸入

標題為「結合串流與多模態輸入」的章節

`response_schema` 可搭配串流游標與多模態 `Content` 同一輪次中的輸入。

### 在讀取結構化輸出前串流推理過程

標題為「在讀取結構化輸出前串流推理過程」的章節

全部 `ChatResponse` 游標共用同一個輪次緩衝區，因此您可以串流 `response.thoughts`, `response.tool_calls`，或 `async for token in response` 以 即時方式，接著呼叫 `await response.structured_output()` 在相同 回應上，無須重新執行該輪：

```
import pydantic
from google.antigravity import Agent, LocalAgentConfig

class CodeAudit(pydantic.BaseModel):
    severity: str
    findings: list[str]
    recommended_fix: str

config = LocalAgentConfig(response_schema=CodeAudit)

async with Agent(config) as agent:
    response = await agent.chat("Audit src/auth.py for token handling issues.")

    async for thought in response.thoughts:
        print(thought, end="", flush=True)

    async for token in response:
        print(token, end="", flush=True)

    payload = await response.structured_output()
    if payload is not None:
        audit = CodeAudit.model_validate(payload)
        print(f"\nSeverity: {audit.severity} ({len(audit.findings)} findings)")
```

請注意，排空 `response.thoughts` 依序完成該回合後 再重播任何已緩衝的文字權杖（使用 `response.chunks` 或 `asyncio.gather` 至 同時串流游標；請參閱 [串流與多模態](/docs/sdk/streaming)）， 以及 `response.text()` 當模型直接透過… 提交結果時可能為空 `finish` 不發出另外的文字回覆。

### 從圖片與文件中擷取具型別的資料

標題為「從圖片與文件擷取具型別的資料」的章節

配對 `response_schema` 與 `from_file`, `Image`, `Document`, `Audio`，或 `Video` 附件，位於 `Content` 清單，用於從 非結構化檔案中擷取具型別的記錄：

```
import pydantic
from google.antigravity import (
    Agent,
    Document,
    Image,
    LocalAgentConfig,
    from_file,
)

class LineItem(pydantic.BaseModel):
    description: str
    quantity: int
    unit_price: float

class InvoiceRecord(pydantic.BaseModel):
    vendor: str
    invoice_date: str
    currency: str
    items: list[LineItem]
    total: float

config = LocalAgentConfig(response_schema=InvoiceRecord)

async with Agent(config) as agent:
    invoice_pdf = from_file("invoices/inv-2048.pdf")
    receipt_photo = Image.from_file("invoices/receipt-2048.png")
    notes = Document.from_file("invoices/po-notes.txt")

    response = await agent.chat([
        "Extract the invoice fields and verify line items against the receipt and notes:",
        invoice_pdf,
        receipt_photo,
        notes,
    ])

    payload = await response.structured_output()
    if payload is not None:
        record = InvoiceRecord.model_validate(payload)
        print(f"{record.vendor}: {record.total} {record.currency}")
```

如需完整 `ChatResponse` 串流 API、並行游標消耗、 四種媒體類別皆支援的 MIME 類型、圖片產生與回合 取消，請參閱 [串流與多模態](/docs/sdk/streaming).

## 範例程式碼

「範例程式碼」章節

探索 GitHub 上 SDK 存放區中的可執行範例：

- [`structured_output.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/structured_output.py)：強制執行巢狀 Pydantic `response_schema` 在呼叫自訂非同步工具的代理上。

## 後續步驟

「後續步驟」章節

- [串流與多模態](/docs/sdk/streaming)：完整參考，適用於 `ChatResponse` 串流、媒體載入器、支援的 MIME 類型與取消。
- [工作階段與內容](/docs/sdk/sessions)：檢查 `Step.structured_output` 於 `conversation.history`，持續工作階段，並設定預算。
- [模型與設定](/docs/sdk/models)：設定 `RetryConfig`, `ModelAPIRetryConfig`，與 `ThinkingLevel`.
- [工具與技能](/docs/sdk/tools)：設定 `BuiltinTools` 以及自訂 Python 工具，搭配結構化輸出。

上一個
串流與多模態

下一步
工作階段與內容

您的下載已開始您如何得知我們？請選一個。這有助於我們接觸更多像您一樣的人。感謝您讓我們知道！
