代理技能
2-0
Antigravity 應用程式
功能
代理技能 Antigravity 應用程式功能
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
# 代理技能

「代理技能」章節

技能是 [開放標準](https://agentskills.io/home) 用來擴充代理 功能。技能是包含 的資料夾 `SKILL.md` 檔案含代理在處理特定任務時可遵循的 指示。

## 什麼是技能？

「什麼是技能？」章節

技能是可重複使用的知識套件，可擴展代理的能力。 每個技能包含：

- **指示**：關於如何處理特定任務的明確協定。
- **最佳實務**：要遵循的慣例、風格指南與檢查清單。
- **指令碼與資源**：代理可執行的 選用輔助指令碼與資料結構描述。

在每一輪中，代理會看到可用技能的清單，包括其名稱與 說明。若某項技能看起來與您的任務相關，代理會讀取完整 指示並加以遵循。

## 技能剖析

「技能剖析」章節

技能以目錄套件的形式組織，包含必要的 `SKILL.md` 檔案：

```
my-skill/
├── SKILL.md       # Required skill instructions and metadata
├── references/    # Optional detailed docs loaded on demand
├── scripts/       # Optional executable scripts
├── examples/      # Optional reference implementations
└── resources/     # Optional templates, schemas, or data files
```

### 資訊清單格式（`SKILL.md`)

「資訊清單格式（SKILL.md）」章節

每個 `SKILL.md` 檔案開頭是定義其名稱與 觸發條件的 YAML frontmatter：

```
---
name: code-review
description: Reviews code changes for bugs, style issues, and best practices. Use when reviewing pull requests or checking code quality.
---

# Code Review Skill

When reviewing code, follow these steps:

## Review checklist

1. **Correctness**: Verify that the code satisfies specifications.
2. **Edge cases**: Ensure error conditions and boundaries are handled.
3. **Style**: Follow project naming and architectural patterns.
4. **Performance**: Identify potential bottlenecks or inefficiencies.
```

### Frontmatter 欄位

「前置資訊欄位」章節

YAML 前置資訊支援下列欄位：

| 欄位 | 必要 | 描述 |
| --- | --- | --- |
| `name` | 否 | 技能的唯一識別碼（小寫，空格以連字號取代）。若未提供，預設為資料夾名稱。 |
| `description` | 是 | 清楚描述技能的功能與使用時機。這是代理決定是否套用該技能時所看到的內容。 |
| `disable-slash-command` | 否 | Boolean（預設 `false`）。設為 `true`時，會將技能從 `/` 斜線指令選單中隱藏，並停用 `/<skill-name>` 叫用，同時保留讓代理自動發現與使用該技能的能力。 |

## 代理如何使用技能

「代理使用技能的方式」章節

技能遵循 **漸進式揭露** 模式：

1. **探索**: 在每個回合，代理都會看到可用技能的清單，包含 其名稱與說明。
2. **啟用**：若技能看似與您的任務相關，代理會讀取 完整的 `SKILL.md` 內容。
3. **執行**：代理在處理 您的任務時會遵循技能的指示。

您不需要明確告訴代理使用技能——它會根據情境自行決定。不過，若您想確保使用某個技能，可以直接提及該技能的名稱。

## 大小限制與權杖預算

「大小限制與符記預算」章節

為保持上下文視窗的回應速度並確保技能在單次載入時可靠載入，Antigravity 會在執行階段強制執行大小與預算限制，此外還有 [Agent Skills 規格](https://agentskills.io/specification) 指南：

| 上限 | 門檻 | 行為 |
| --- | --- | --- |
| **每次讀取的檔案上限** | 800 行或 45 KiB（`46,080` 位元組） | 當代理按需啟用技能時（自主啟用或透過 `/<skill-name>`），每次檔案讀取最多回傳 800 行或 46,080 位元組。超過該閾值的內容需要額外的讀取呼叫，且可能被遺漏。 |
| **預載主體上限** | 24 KB (`24,000` 位元組） | 當 Antigravity 直接解析並內嵌技能主體時（例如預載技能），會在 YAML frontmatter 之後，從底部起截斷 Markdown 主體 24,000 個位元組，保留檔案頂部。外掛程式驗證也會在以下情況發出警告： `SKILL.md` 內文超過 24,000 個位元組。 |
| **自訂項目總預算** | 20,000 個權杖 | 所有啟用中的使用者技能與自訂子代理、工作流程及 MCP 工具共用 20,000 權杖的自訂預算（與 20,000 權杖的 [規則預算](/docs/rules#size-limits-and-token-budgets)分開計算）。內建技能不計入此預算。每個使用者技能會計算其名稱、路徑與 `description` 計入此預算。超出時，Antigravity 會先淘汰最大的項目，將被淘汰的技能縮減為僅含名稱、沒有描述的項目。 |
| **建議的標準界限** | `name`：64 個字元， `description`：1,024 個字元，內文：少於 500 行 | 由 Agent Skills 開放標準推薦，具備跨工具可攜性與可靠的單次讀取載入。 |

### 如何在限制內容納技能

標題為「How to fit skills within limits」的章節

如果您的 `SKILL.md` 檔案接近或超出這些限制，請使用漸進式揭露 重構：

- **將深入內容卸載至 `references/`**：將 API 表格、資料結構描述、較長的 範例與次要子工作流程移至以下位置的專注 Markdown 檔案中 `references/`。請將參考檔案維持在單一層級深度，並直接 從以下位置連結至這些檔案 `SKILL.md` 並附上簡短說明，指出何時應讀取每個檔案，讓代理僅在 需要時才載入它們。
- **將可重複使用的邏輯抽取至 `scripts/`**：將冗長的內嵌 Shell 操作步驟或多步驟程式碼區塊，替換為以下位置的可執行指令碼 `scripts/` （並 將範本或靜態資料存放在 `resources/` 或 `examples/`）。指示 代理執行指令碼，而非讀取其完整原始碼。
- **將廣泛的技能拆分為聚焦的技能**：若其中一個 `SKILL.md` 涵蓋數個 不相關的工作流程，請將其拆分為各自單一用途的技能。每個技能 會保持較短的篇幅，觸發也更精準。
- **刪減樣板內容與通用建議**：移除代理已知的一般程式設計最佳實務 或背景說明。請保留 `SKILL.md` 聚焦於 確切的指令、決策點，以及專案特定的邊緣案例。
- **保留 `description` 簡潔**：由於每個技能的 `description` 會在每個輪次計入共用的 20,000 權杖自訂預算， 冗長的描述會讓您的技能在啟用多個技能 或 MCP 工具時， 成為最先被淘汰的候選對象。

## 最佳實務

「最佳實務」章節

### 保持技能聚焦

「保持技能聚焦」章節

每個技能都應專注做好一件事。與其建立「包山包海」的技能，不如為不同任務建立各自獨立的技能。

### 撰寫清晰的描述

「撰寫清楚的描述」章節

描述是代理決定是否使用您技能的依據。請具體說明技能的功能與適用時機。

### 新增負面觸發條件

標題為「Add negative triggers」的章節

隨著技能庫不斷擴充，重疊的關鍵字可能導致代理 啟用錯誤的技能（過度觸發）。請新增明確的 **負面觸發條件** 至您的 YAML `description` 使用類似以下的詞組 `"Don't use for..."` 或 `"Don't trigger when..."` 以定義明確的邊界，並引導代理朝向 正確的替代方案。

```
---
name: database-migrations
description: >-
  Creates, validates, and applies PostgreSQL schema migrations using Prisma.
  Use when adding tables, altering columns, or writing migration scripts.
  Don't use for ad-hoc read queries, seed data, or ORM query debugging
  (use the database-query skill instead).
---
```

撰寫否定觸發條件時，請遵循以下準則：

- **指出常見的相似任務**：列出與您的技能共用 詞彙但需要不同程序的相鄰工作流程（例如， 區分結構描述遷移與唯讀 SQL 查詢）。
- **為正確的替代方案命名**：當另一個技能處理被排除的任務時， 請直接在括號中寫出其名稱，讓代理立即路由至該技能。
- **保持排除項目簡短**：在以下內容結尾處寫一句話 `description` 通常 已足以避免誤觸發，且不會膨脹您的自訂 權杖預算。

### 將指令碼作為黑箱使用

「將指令碼視為黑箱使用」章節

若您的技能包含指令碼，請鼓勵代理使用執行它們 `--help` 先閱讀，而非閱讀整個原始碼。這能讓代理的上下文 專注於任務。

### 包含決策樹

「納入決策樹」章節

對於複雜的技能，新增一個區段，協助代理依情境選擇正確的方法 。

## 依介面區分的技能

「依介面分類的技能」章節

探索如何在您偏好的介面上建立與管理技能：

[Antigravity 應用程式](#tab-panel-423)[Antigravity CLI](#tab-panel-424)[Antigravity IDE](#tab-panel-425)Antigravity 應用程式[「Antigravity App」章節](#sr-tab-1)Antigravity 應用程式技能位置[「Antigravity App 技能位置」章節](#antigravity-app-skill-locations)Antigravity App 會從以下位置載入技能： 位置範圍`<workspace-root>/.agents/skills/<skill-folder>/`工作區專用`~/.gemini/config/skills/<skill-folder>/`全域（所有工作區；優先於 `~/.agents/skills/`)`~/.agents/skills/<skill-folder>/`全域（跨工具的 Agent Skills 位置；所有工作區）每個範圍各有不同的用途： **工作區技能**: 範圍限定於單一專案，並提交至版本 控制，以便在您的工程團隊間分享。Antigravity 也會讀取 `.agents/skills/` 在每個上層資料夾中，直到儲存庫根目錄（包括 `.git` 與非同地 `.jj` 儲存庫）。 **全域技能**：可在你工作站上的所有專案中使用。位於 `~/.gemini/config/skills/` 的技能，優先於同名技能，位於 `~/.agents/skills/`. Antigravity 會掃描 `skills/` 一層深度，因此每個技能資料夾直接位於 `skills/`內。你也可以將技能整理在版本化目錄中 （`<package>/<version>/SKILL.md`，其中 `<version>` 是 SemVer 目錄名稱 ，例如 `1.0.0` 或 `v2.1.0`）；Antigravity 會自動解析 `stable` 通道（若有定義），否則解析最高 SemVer 版本。若要從 其他目錄或更深的子資料夾載入技能，請將它們登錄在 `.agents/skills.json` （工作區）或 `~/.gemini/config/skills.json` （全域）， 支援開頭的 `~` 和 `~/` (`~\` 在 Windows 上）家目錄展開。 共用儲存庫也可以設定 `personal_customization_dir` 於 `.gemini/config.json` 在儲存庫根目錄（附 `{user}` 佔位符），以 從儲存庫資料夾載入每位使用者專屬的技能。請參閱 [自訂項目探索](/docs/customization-discovery#discovery-manifests) 了解清單語法與優先順序規則，或執行 [`/agy-customizations`](/docs/commands/agy-customizations) 在聊天中載入內建的 自訂參考資料。在 Antigravity 應用程式中呼叫技能[「在 Antigravity App 中呼叫技能」章節](#invoking-skills-in-the-antigravity-app)您可以透過兩種方式在 Antigravity 應用程式中呼叫技能： **自主呼叫**：代理會根據您的提示詞自動讀取並遵循相關 技能。 **手動斜線指令**：輸入 `/<skill-name>` 在訊息框中，以 明確叫用技能。 被叫用與參照的技能會以可點擊的技能標籤出現在 對話中。將游標懸停在標籤上可預覽技能的名稱與說明，或 點擊它以開啟其 `SKILL.md` 檔案。Antigravity CLI[「Antigravity CLI」章節](#sr-tab-2)CLI 技能位置[「CLI 技能位置」章節](#cli-skill-locations)Antigravity CLI 完整支援本機與全域代理技能： 位置範圍`<workspace-root>/.agents/skills/<skill-folder>/`工作區專用`~/.gemini/config/skills/<skill-folder>/`全域（所有工作區，與 Antigravity App 共用；優先於 `~/.agents/skills/`)`~/.agents/skills/<skill-folder>/`全域（跨工具的 Agent Skills 位置；所有工作區）`~/.gemini/config/plugins/<plugin-folder>/skills/`外掛程式提供的技能（[外掛程式](/docs/plugins))Antigravity 也會讀取 `.agents/skills/` 在每個上層資料夾中，直到 儲存庫根目錄（包括 `.git` 與非同地 `.jj` 儲存庫），並 支援版本化技能目錄（`<package>/<version>/SKILL.md`，解析 `stable` 通道或最高 SemVer 版本）。Antigravity CLI 也會從 載入技能 `~/.gemini/antigravity-cli/skills/` 和 `~/.gemini/skills/`，而 Antigravity App 不會讀取。Antigravity 會掃描 `skills/` 一層深度；若要 納入其他目錄或巢狀子資料夾中的技能，請新增 `.agents/skills.json` 或 `~/.gemini/config/skills.json` 探索清單（附 開頭的 `~`/`~/` 展開，或 `~\` 在 Windows 上），或設定 `personal_customization_dir` 於 `.gemini/config.json` 在儲存庫根目錄，用於 共用儲存庫中的每位使用者專屬資料夾。詳情請見 [自訂項目探索](/docs/customization-discovery?tab=cli#discovery-manifests) 或執行 [`/agy-customizations`](/docs/commands/agy-customizations).斜線指令轉換[「斜線指令轉換」章節](#slash-command-conversion)每當你定義技能時（除非它設定 `disable-slash-command: true`）， CLI **會自動將它轉換成斜線指令** 在互動式 TUI 內。例如，建立名為 `deploy-staging` 使 `/deploy-staging` 可在提示詞方塊中使用。若你在 CLI 執行期間新增、編輯或移除 技能，請執行 `/skills reload` 從 磁碟重新載入技能，不必重新啟動工作階段（CLI 會印出新增、 更新與移除技能的摘要），或開始新對話。使用外掛管理技能[「使用外掛管理技能」章節](#managing-skills-with-plugins)技能也可以打包在外掛程式中，並透過下列方式管理 `agy plugin`:`# List installed plugins (pass --json to include bundled skill names and paths)
agy plugin list
agy plugin list --json

# Install a plugin from the official marketplace (defaults to @antigravity-plugins-official)
agy plugin install <plugin-name>

# Install a skill bundle from a GitHub URL or local plugin path
agy plugin install https://github.com/<owner>/<repo>
agy plugin install ./my-skills-plugin`Antigravity IDE[「Antigravity IDE」章節](#sr-tab-3)Antigravity IDE 技能位置[「Antigravity IDE 技能位置」章節](#antigravity-ide-skill-locations)在獨立的 Antigravity IDE 中，技能從以下位置探索： 位置範圍`<workspace-root>/.agents/skills/<skill-folder>/`工作區專用`~/.gemini/config/skills/<skill-folder>/`全域（所有工作區；舊版 `~/.gemini/antigravity/skills/` 亦支援）您可以從以下位置檢視所有啟用中的技能 **自訂項目** 選單，於代理 側邊面板。

## 後續步驟

「後續步驟」章節

- [提示與指示](/docs/learn/prompting)：了解如何分層運用規則、 可重複使用的技能與聚焦的回合提示詞。
- [規則](/docs/rules)：設定持續性的工作區限制條件與編碼標準。
- [自訂項目探索](/docs/customization-discovery)：了解一層掃描深度、探索清單（`skills.json`）、個人儲存庫資料夾與優先順序規則。
- [自訂指令（`/agy-customizations`)](/docs/commands/agy-customizations)：在聊天中載入內建自訂指南，以建立技能與清單或排除其問題。
- [Learn 指令（`/learn`)](/docs/commands/learn)：將工作階段中 得來不易的修正轉化為可重複使用的技能與規則。

上一個
邊車

下一步
建置外掛

您的下載已開始您如何得知我們？請選一個。這有助於我們接觸更多像您一樣的人。感謝您讓我們知道！
