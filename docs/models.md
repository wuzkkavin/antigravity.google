選擇模型
2-0
Antigravity 應用程式
開始使用
選擇模型 Antigravity App 開始使用
Antigravity 應用程式
Antigravity CLI
網頁
IDE 擴充功能
Antigravity IDE
適用於：
Antigravity 應用程式
Antigravity CLI
網頁
IDE 擴充功能
Antigravity IDE
# 選擇模型

「選擇模型」章節

Antigravity 讓您存取 Google DeepMind 與合作夥伴供應商的領先前沿推理模型。您可以隨時切換模型並選擇思考等級（`Low`, `Medium`, `High`，或 `Extra` 在支援的模型上），在快速編輯的回應速度與複雜架構及偵錯工作的更深入多步驟推理之間取得平衡。若要在同一對話中將頂尖規劃器模型與較快的執行器模型配對，請選取 [Orchestrator](#orchestrator).

## 選取模型

「選擇模型」章節

您可以從對話提示框下方的模型選擇器選單，選擇要使用的推理模型：

Plan Segmented Control
Model
Available on paid Google AI Pro and Ultra plans
Gemini 4 Neon
Paid Pro
Gemini 4 Carbon
Paid Pro
Claude Sonnet 5.5
Paid Pro
Claude Opus 5.5
Paid Pro
View Usage Action
Usage Popout
Gemini Models
Weekly Limit Remaining
100%
Five Hour Limit Remaining
100%
Claude models
Weekly Limit Remaining
100%
Five Hour Limit Remaining
100%
† 適用於付費的 Google AI Pro 方案，或可在符合資格的高階裝置上試用。若要切換為付費的 Google AI Pro 方案， [提交請求](https://one.google.com/support).

‡ 於 [Gemini 企業版](/docs/business/models#supported-models-in-gemini-enterprise)，Orchestrator 僅以 Gemini 4 Carbon（High）作為規劃者，搭配 Gemini 4 Hydrogen（High）作為執行者；自訂規劃者與執行者選取僅適用於 Google AI Pro 與 Google AI Ultra。

灰顯的模型僅供參考，需要付費的 Google AI Pro 或 Google AI Ultra 方案。請參閱 [方案](/docs/plans/) 以取得詳細資訊。

大多數可調整的 Gemini 模型提供 `Low`, `Medium` （預設值），且 `High` 思考等級。 **Gemini 4 Neon** 和 **Gemini 4 Hydrogen** 新增標示為以下內容的第四層級 **`Extra`** 在模型選取器中，這會設定 **超高** 推理預算（`xhigh` 於 [Antigravity CLI](/docs/cli/commands/effort), 例如 `--model gemini-4-neon-xhigh` 或 `--effort xhigh`），當任務需要最大推理深度時。

您選擇的推理模型會在對話內的訊息之間保持不變。如果您在代理執行期間變更推理模型，它會繼續使用先前選擇的推理模型，直到完成該回合的步驟（或直到您取消目前的執行）。

## 推理模型

「推理模型」章節

對於核心推理模型，Antigravity 提供領先的前沿模型。可用性取決於你的方案：

| 模型 | 免費 & Google AI Plus | Google AI Pro | Google AI Ultra | 企業版 |
| --- | --- | --- | --- | --- |
| ![](/assets/image/icons/models/gemini.png)[Gemini 4 Neon](/blog/gemini-4-neon-in-google-antigravity) | ❌ | ✅† | ✅ | ✅ |
| ![](/assets/image/icons/models/gemini.png)[Gemini 4 Carbon](/blog/gemini-4-carbon-in-google-antigravity) | ❌ | ✅† | ✅ | ✅ |
| ![](/assets/image/icons/models/gemini.png)[Gemini 4 Hydrogen](/blog/gemini-4-hydrogen-in-google-antigravity) | ✅ | ✅ | ✅ | ✅ |
| [Orchestrator](/docs/models#orchestrator) | ❌ | ✅† | ✅ | ✅‡ |
| ![](/assets/image/icons/models/gemini.png)[Gemini 4 Argon](/blog/gemini-4-argon-in-google-antigravity) | ❌ | ❌ | ❌ | ✅ |
| ![](/assets/image/icons/models/gemini.png)[Gemini 3.8 Flash](/blog/gemini-3-8-flash-in-google-antigravity) | ❌ | ❌ | ❌ | ✅ |
| ![](/assets/image/icons/models/gemini.png)[Gemini 3.7 Flash](/blog/gemini-3-7-flash-in-google-antigravity) | ❌ | ❌ | ❌ | ✅ |
| ![](/assets/image/icons/models/gemini.png)[Gemini 3.6 Flash](/blog/gemini-3-6-flash-in-google-antigravity) | ❌ | ❌ | ❌ | ✅ |
| ![](/assets/image/icons/models/gemini.png)[Gemini 3.1 Pro](/blog/gemini-3-1-pro-in-google-antigravity) | ❌ | ❌ | ❌ | ✅ |
| ![](/assets/image/icons/models/claude.svg)Claude Sonnet 5.5（thinking）** | ❌ | ✅** | ✅ | ✅ |
| ![](/assets/image/icons/models/claude.svg)Claude Opus 5.5（thinking）** | ❌ | ✅** | ✅ | ✅ |

** 僅適用於 Google AI Pro 的非試用訂閱。若要取消試用並切換為付費的 Google AI Pro 方案， [提交請求](https://one.google.com/support).

† 適用於付費的 Google AI Pro 方案，或可在符合資格的高階裝置上試用。若要切換為付費的 Google AI Pro 方案， [提交請求](https://one.google.com/support).

‡ 於 [Gemini 企業版](/docs/business/models#supported-models-in-gemini-enterprise)，Orchestrator 僅以 Gemini 4 Carbon（High）作為規劃者，搭配 Gemini 4 Hydrogen（High）作為執行者；自訂規劃者與執行者選取僅適用於 Google AI Pro 與 Google AI Ultra。

如要深入了解推理模型速率限制，包括付費 Google AI Pro 方案與 Google AI Pro 試用版之間的差異，請參閱 [計畫頁面](/docs/plans)。若您將 Antigravity 與 Gemini Enterprise 搭配使用，請參閱 [Gemini Enterprise 中支援的模型](/docs/business/models#supported-models-in-gemini-enterprise).

**Gemini 4 Hydrogen** 適用於所有方案，且為 Free、Google AI Plus 及標準 Google AI Pro 試用帳戶的預設模型。 **Gemini 4 Carbon** 包含於付費 Google AI Pro 方案（以及搭配符合資格高階裝置的試用版）、Google AI Ultra 和 Gemini Enterprise，且在共用的 Gemini 額度內提供。

### Gemini 4 Neon

標題為「Gemini 4 Neon」的章節

**Gemini 4 Neon** 會出現在每個包含該模型的方案的模型選取器頂端。如果您尚未選擇模型，它是新對話的預設模型；如果您已選取模型，Antigravity 會保留您的選擇。您可以隨時切換至任何其他模型。

- **思考等級**: `Low`, `Medium` （預設值）， `High`，與 `Extra`。在…中 [Antigravity CLI](/docs/cli/commands/effort)，這些是 `low`, `medium`, `high`，與 `xhigh` （例如， `--model gemini-4-neon-xhigh`).
- **上下文視窗**：最多 512K 個權杖。
- **可用性**：Google AI Ultra、Google AI Pro（付費方案，或符合資格的高階裝置試用），以及 [Gemini 企業版](/docs/business/models#supported-models-in-gemini-enterprise)。 Gemini 4 Neon 不適用於 Free 與 Plus 方案。
- **Orchestrator**：在 Google AI Ultra 與 Google AI Pro 上，選取 [Orchestrator](#orchestrator) 以使用 Gemini 4 Neon 進行規劃，並將 實作步驟交給更快的執行器，或選擇 Gemini 4 Neon 本身作為 執行器（在 Gemini Enterprise 中，Orchestrator 僅將 Gemini 4 Carbon 與 Gemini 4 Hydrogen 配對）。

## Orchestrator

標題為「Orchestrator」的章節

**Orchestrator** 是模型選擇器選項，適用於 **Google AI Ultra**, **Google AI Pro** （付費方案，或符合資格的高階裝置試用），且 **[Gemini 企業版](/docs/business/models#supported-models-in-gemini-enterprise)** 可在單一對話中配對兩個模型：較大的 **Orchestrator （規劃器）模型** 規劃並檢視工作，而較快的 **執行者模型** 執行搜尋、檔案編輯、建置與測試。

開啟 **Google AI Ultra** 和 **Google AI Pro** 於 **Antigravity 應用程式**，您可 在以下位置選擇協調器與執行器模型及其思考層級 **設定** > **模型** > **Orchestrator 設定**，或將滑鼠停留 **Orchestrator** 在模型選取器中覆寫單一對話的規劃器：

| 角色 | 職責 | 支援的模型 |
| --- | --- | --- |
| **協調器模型** （規劃者） | 探索程式碼庫、撰寫計畫並檢視進度 | [**Gemini 4 Neon**](#gemini-4-neon) （預設值）， [**Gemini 4 Carbon**](/blog/gemini-4-carbon-in-google-antigravity), **Claude Opus 5.5** |
| **執行器模型** | 搜尋、編輯檔案、執行建置與測試 | [**Gemini 4 Hydrogen**](/blog/gemini-4-hydrogen-in-google-antigravity) （預設值）， [**Gemini 4 Neon**](#gemini-4-neon), **Claude Sonnet 5.5** |

可用的模型與思考層級符合你的方案（請參閱 [推理模型表格](#reasoning-model)）。若您選取 **Gemini 4 Neon** 同時擔任 編排器與執行器，但處於不同的思考等級（例如， `High` 用於規劃與 `Low` 執行），Orchestrator 會照常在 兩者之間交接；如果您將兩者設為相同的思考等級，Antigravity 會直接執行該 模型，無須另外交接。在 **Antigravity CLI** 在 Google AI Ultra 和 Google AI Pro 上， `/model` 提供單一 **Orchestrator** 資料列，您可以在其中 選擇 **規劃工具** （且於 `v1.5.14+`，按下 Tab 以選擇 **執行器** 及其 effort 等級）。

每個規劃器與執行器模型也可依您的方案，在模型選取器中作為獨立選項使用。Orchestrator 會自動協調它們，讓您獲得頂尖的規劃品質，同時比單獨執行規劃器更快完成，並使用更少的權杖。

Orchestrator 不是會預先分類您的提示詞、再將整個要求傳送給單一模型的路由器。相反地，兩個模型會在同一項任務中協作，並隨著工作進展來回交接控制權：

- **協調者模型負責規劃。** 您傳送的每則訊息都會先進入唯讀規劃階段，規劃器會在這個階段探索程式碼庫、釐清不明確之處，並撰寫具體的實作計畫，包含應觸發重新規劃的條件。如果您的訊息是不需要變更的問題、審查或說明，規劃器會直接回答；對於步驟已確定的小型後續事項，則會立即交出簡短計畫。
- **執行者模型負責執行工作。** 計畫就緒後，執行器 （例如 **Gemini 4 Hydrogen**）接手搜尋、套用檔案編輯、撰寫 程式碼、執行建置與測試，並根據計畫驗證結果。
- **發生意外狀況時，控制權會交還。** 如果執行器遇到阻礙，例如驗證步驟連續失敗兩次、介面行為與預期不同，或是計畫未確定的設計選擇，它會將控制權交還給規劃器，規劃器會檢查對話狀態、修復計畫，再將執行交還給執行器。
- **協調者模型會檢閱進度。** 在較長的任務中，每當您在執行器工作時傳送訊息，執行器都會向規劃器報告進度，規劃器會對照計畫檢查已完成的工作，然後完成已完成的工作、繼續執行剩餘步驟，或更新計畫。

這些交接會在單一回應中自動完成，因此您無需在規劃與執行之間手動切換模型。如要在單一模型上執行每個步驟，請直接在模型選取器中選取該模型。可用性取決於您的方案；請參閱 [推理模型表格](#reasoning-model).

### 選取 Orchestrator

標題為「選取 Orchestrator」的章節

[Antigravity 應用程式](#tab-panel-382)[Antigravity CLI](#tab-panel-383)Antigravity 應用程式[「Antigravity App」章節](#sr-tab-1)  點按對話提示詞方塊下方的模型選取器。   按一下 **Orchestrator** 選取它。在 Google AI Ultra 和 Google AI Pro 上， 點按 **Orchestrator** 使用你作用中的 **協調器模型** 來自 **設定** > **模型** > **Orchestrator 設定** （顯示在…旁邊 **Orchestrator**, 例如 `Gemini 4 Neon Medium`），或你可以將滑鼠停留 **Orchestrator** 僅為目前 對話選取規劃器模型與思考層級。  在 Antigravity App 中選取 Orchestrator：開啟提示詞方塊下方的模型選取器，將游標停留在 Orchestrator 上的 New 標記以查看摘要，開啟 Orchestrator 子選單，選取 Gemini 4 Carbon High 做為對話的規劃者，然後輸入任務。如要變更預設 **協調器模型** 和 **執行器模型** 套用於所有 新的 Orchestrator 對話，請開啟 **設定** > **模型** 並更新 **Orchestrator 設定**:![Antigravity App 中「設定 > 模型」下的 Orchestrator 設定，顯示預設的協調器模型與執行器模型選取器。](/assets/image/docs/models/orchestrator-settings-v3.png)如同其他模型，Orchestrator 在對話的其餘時間會保持選取狀態，直到您選擇其他模型為止。App 中的自訂協調器與執行器模型選擇適用於本機對話。Antigravity CLI[「Antigravity CLI」章節](#sr-tab-2)在 Antigravity CLI 中選取 Orchestrator：按 Tab 補全 /model，反白 Orchestrator 列，使用 Planner 列上的左、右方向鍵選擇 Carbon，按 Enter 確認，並確認 /effort 不適用於它。你可以透過下列任一方式選取 Orchestrator：  **互動式選取器**：執行 `/model`，醒目顯示 **Orchestrator** （在 Google AI Ultra 與 Google AI Pro 上，請使用 ← / → 以選擇 **規劃工具**—以及在 `v1.5.14+`，按下 Tab 以選擇 **執行器** 及其 effort 等級），然後按下 Enter。您的選擇會在 各工作階段中保留。   **啟動時**：啟動 CLI 或在…中 執行時，傳入模型的名稱或識別碼 [無頭模式](/docs/cli/headless) （使用 `--model gemini-pro-orchestrator` 於 [Gemini 企業版](/docs/business/models#selecting-models-and-thinking-levels)): `agy --model "Orchestrator (Neon)"
agy -p "Add input validation to the signup form and run the tests." --model "Orchestrator (Carbon)"`  執行 `agy models` 以列出您帳戶可用的每個模型識別碼。 由於 Orchestrator 規劃器與執行器的 effort 等級是在內部設定 `/model`，獨立 `--effort` 和 `/effort` 不適用於它；執行 `/effort` 在選取 Orchestrator 時，會回報 effort 無法 針對其調整，例如 `Effort isn't adjustable for Orchestrator (Carbon).`

### 何時使用 Orchestrator

標題為「何時使用 Orchestrator」的章節

- **Orchestrator（建議的預設值）**：大多數日常開發工作，例如 功能開發、錯誤修正、重構與多檔案偵錯，您希望由頂級規劃器模型（例如 Gemini 4 Neon、Gemini 4 Carbon 或 Claude Opus 5.5）規劃並審查工作，同時由執行器模型（預設為 Gemini 4 Hydrogen，或 Gemini 4 Neon、Claude Sonnet 5.5）執行 實作步驟。
- **Gemini 4 Neon 或 Gemini 4 Carbon**：每個中間步驟都 需要在單一模型上發揮最大推理深度的工作，例如從頭設計複雜的 分散式系統、釐清細微的並行競爭條件，或執行多儲存庫遷移。
- **Gemini 4 Hydrogen**：快速的日常編碼與維護工作，你 不需要獨立的規劃階段，例如套件 升級、程式碼去重、建立樣板程式碼、為定義明確的函式撰寫單元測試、更新文件，或產生快速指令碼。

Orchestrator 在對話中維持單一代理，並在每個回合內於規劃與執行之間交接。若要讓多個代理平行工作或互相檢查工作成果，請使用 [子代理](/docs/subagents), [群組](/docs/swarm), [提升](/docs/boost)，或 [Teamwork](/docs/teamwork).

## 使用你自己的 Gemini API 金鑰

標題為「自備 Gemini API 金鑰」的章節

如果你在桌面版以個人 Google 帳戶登入 **Antigravity 應用程式** (`v2.38.0+`），你可以從 加入自己的 Gemini API 金鑰 [Google AI Studio](https://aistudio.google.com/apikey) 直接針對 Gemini Developer API 執行 Gemini 模型。當你希望本機對話模型用量直接計入你的 Gemini API 帳戶，而非取用你的 Antigravity 方案配額時，請使用此選項。

### 在 Antigravity App 中設定 Gemini API 金鑰

標題為「在 Antigravity App 中設定 Gemini API 金鑰」的章節

若要新增個人 Gemini API 金鑰，請執行以下步驟：

1. 在以下位置建立 Gemini API 金鑰 [Google AI Studio](https://aistudio.google.com/apikey).
2. 登入桌面版 **Antigravity 應用程式** (`v2.38.0+`）使用你的個人 Google 帳號。
3. 開啟 **設定** > **模型** 並找到 **API 金鑰** 上方區段 **模型配額**.
4. 將你的金鑰貼上到 **Gemini API 金鑰** 欄位，然後按下 Enter 或點擊欄位外側以自動儲存。按下 Esc 捨棄未儲存的草稿。
5. 按一下 **重新啟動** 在以下項目旁邊 **未啟用 — 重新啟動以套用** 通知（或手動重新啟動 Antigravity App）。重新啟動後，狀態會變更為 **使用中**.

![Antigravity App 中「設定 > 模型」下的 API 金鑰區段，顯示已啟用的遮罩 Gemini API 金鑰，位於模型配額卡上方。](/assets/image/docs/models/byok-api-keys-settings.png)

當你的金鑰作用中時，本機對話中的模型選擇器會顯示 **使用你的 Gemini API 金鑰** 使用 **管理 API 金鑰** 返回以下位置的快捷鍵 **設定** > **模型** > **API 金鑰**:

![個人 Gemini API 金鑰啟用時 Antigravity App 的模型選擇器選單，列出 Gemini 模型，並附「正在使用你的 Gemini API 金鑰」備註與「管理 API 金鑰」快捷方式。](/assets/image/docs/models/byok-model-selector.png)

- **取代已儲存的金鑰**：將新金鑰貼到 **Gemini API 金鑰**，按下 Enter （或點擊欄位外側），然後點擊 **重新啟動** 旁邊 **使用先前的金鑰 — 重新啟動以更新**.
- **切換回你的 Antigravity 方案配額**：沒有啟用／停用切換開關，也沒有個別對話開關。點擊 **Delete 鍵** （垃圾桶）圖示，位於 **Gemini API 金鑰** 欄位，然後點擊 **重新啟動** 旁邊 **金鑰仍啟用中 — 重新啟動以停止**。若之後要再次使用 API 金鑰，請重新貼上並儲存，然後重新啟動。

### 哪些功能使用你的 API 金鑰，哪些使用你的 Antigravity 方案

標題為「哪些功能使用你的 API 金鑰，哪些使用你的 Antigravity 方案」的章節

當個人 Gemini API 金鑰在以下環境作用中時 **Antigravity 應用程式**，你會保持登入 Google 帳號，並且 **你的 API 金鑰一律優先於你的 Antigravity 方案** 以了解支援的本機功能。Antigravity 不會優先消耗你的方案配額，若你的 API 金鑰達到速率限制、配額用盡或傳回驗證錯誤，也不會自動切換回你的方案——在你修正或更換金鑰，或刪除金鑰並重新啟動之前，請求都會失敗。

只有本機模型推論與 commit 訊息生成會透過你的 API 金鑰傳送；其他功能繼續使用你的 Antigravity 方案：

| 功能 | API 金鑰啟用時的計費與路由 |
| --- | --- |
| **本機對話（代理模型）** | 你的個人 Gemini API 金鑰（Gemini Developer API 定價） |
| **Commit 訊息生成** | 你的個人 Gemini API 金鑰（Gemini Developer API 定價） |
| **雲端（遠端）對話** | 你的 Antigravity 方案配額與完整方案模型清單 |
| **語音模式、聽寫與其他非模型功能** | 你的 Antigravity 方案配額 |

### 金鑰儲存

標題為「金鑰儲存」的章節

你的 Gemini API 金鑰儲存在你電腦本機。完整金鑰在「設定」中僅可寫入——儲存後，輸入欄只顯示遮罩佔位符，呈現最後兩個字元：

- **macOS 與 Windows**：儲存在作業系統的認證管理員或鑰匙圈中，位於 `antigravity.byok` 服務。
- **Linux**：儲存在 `0600` （擁有者可讀寫）檔案，位於 `~/.config/antigravity/byok-secrets.json` （在你的使用者設定目錄內）。

### 限制

標題為「限制」的章節

在以下位置使用個人 Gemini API 金鑰時，請留意下列限制 **Antigravity 應用程式**:

- **僅限個人 Google 帳戶**：不支援 Google Workspace、 [Gemini 企業版](/docs/business), [隨用隨付](/docs/gemini-api)，或企業管理帳號。組織應改用 Gemini Enterprise 或 Google Cloud 的 Pay As You Go。
- **桌面版 Antigravity App（`v2.38.0+`）僅限**：The **API 金鑰** 設定無法在 Antigravity Web、Android、IDE 擴充功能或 CLI 啟動的 Web 工作階段中使用。若要使用 CLI，請設定 `modelProvider` 和 `GEMINI_API_KEY` 如……所述 [使用 Gemini API 金鑰](/docs/install?tab=cli#using-a-gemini-api-key).
- **需要登入**：與 Antigravity CLI 不同，Antigravity App 要求你保持登入個人 Google 帳號，讓帳號設定、雲端對話與非模型功能持續運作。
- **僅本機對話可使用 Gemini 模型**：金鑰啟用時，本地端對話只能使用 Gemini Developer API 上提供的 Gemini 模型。第三方合作夥伴模型（例如 Claude 與 OpenAI 模型）在本地端對話中無法使用，直到你刪除金鑰並重新啟動。
- **僅限本機對話**: [遠端（雲端）代理](/docs/remote-agents) 一律使用你的 Antigravity 方案配額與方案模型目錄，而非你的個人 API 金鑰。
- **沒有開／關切換或自動備援**：儲存金鑰會在下次啟動時啟用——沒有不刪除就暫停已儲存金鑰的切換開關，沒有個別對話開關，若金鑰達到配額或速率上限或驗證失敗，也不會自動退回 Antigravity 方案配額。若要切回方案，請刪除金鑰並重新啟動；若要再次使用金鑰，請重新輸入並重新啟動。
- **需要重新啟動**：儲存、取代或刪除金鑰，僅在重新啟動 Antigravity App 後生效（路由在啟動時鎖定）。
- **無法透過遠端控制管理**：檢視 API 金鑰狀態以及儲存或刪除金鑰，在 下遭到封鎖 [遠端控制](/docs/remote-control).
- **機器範圍儲存**：已儲存的金鑰依作業系統使用者登入儲存，而非依 Google 帳號，不過只有在你以符合資格的個人 Google 帳號登入時才會啟用。
- **App 中沒有自訂端點 URL**：Antigravity App 直接向公開的 Gemini Developer API 傳送請求。自訂的 Gemini 相容基礎 URL（`GOOGLE_GEMINI_BASE_URL`）支援於 [Antigravity CLI](/docs/install?tab=cli#point-the-cli-to-a-custom-endpoint) 專用。
- **使用時才驗證**：儲存時不會測試金鑰。若金鑰無效、已撤銷或無權存取某模型，傳送訊息時請求會失敗。請在 檢查金鑰 [Google AI Studio](https://aistudio.google.com/apikey) 或在以下位置取代或刪除它 **設定** > **模型** > **API 金鑰**.

## 其他模型

「其他模型」章節

Antigravity 在技術堆疊的各部分使用不可自訂的其他模型：

- **[Nano Banana 2](/blog/nano-banana-pro)**：當代理產生 UI 模型、產生圖片以填充網頁或應用程式、建立系統或架構圖，或執行其他生成式圖片任務時，由生成式圖片工具使用。

上一個
驗證

下一步
與 Google 攜手建置

您的下載已開始您如何得知我們？請選一個。這有助於我們接觸更多像您一樣的人。感謝您讓我們知道！
