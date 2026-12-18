建置外掛
2-0
Antigravity 應用程式
功能
建置外掛 Antigravity 應用程式功能
Antigravity 應用程式
Antigravity CLI
IDE 擴充功能
Antigravity IDE
適用於：
Antigravity 應用程式
Antigravity CLI
IDE 擴充功能
Antigravity IDE
# 建置外掛

標題為「Build plugins」的章節

您可以封裝 [技能](/docs/skills), [Model Context Protocol (MCP) 伺服器](/docs/mcp), [自訂代理與子代理](/docs/subagents), [規則](/docs/rules)，與 [生命週期掛鉤](/docs/hooks) 合併為單一 具版本的外掛程式目錄。一旦在本機以 `agy plugin validate`， 您可以跨工作區共用外掛程式、從 GitHub 存放庫散布，或提交至 [Antigravity Marketplace](/docs/marketplace).

## 快速入門：建立您的第一個外掛程式

標題為「Quickstart: create your first plugin」的章節

建立一個具有自訂技能、可運作的 Antigravity 外掛，並在本機 以三個步驟驗證它：

1. **建立外掛目錄，並 `plugin.json` manifest** 每個外掛都需要 `plugin.json` manifest，位於 `<plugin-root>/plugin.json` （或 `<plugin-root>/.antigravity-plugin/plugin.json`): `mkdir -p my-first-plugin/skills/hello` 建立 `my-first-plugin/plugin.json`: `{
  "$schema": "https://antigravity.google/schemas/v1/plugin.json",
  "name": "my-first-plugin",
  "displayName": "My First Plugin",
  "version": "1.0.0",
  "description": "Starter plugin that greets the user in Antigravity.",
  "suggestedPrompts": [
    "Greet me and explain how this plugin is structured"
  ]
}`
2. **新增技能（`skills/hello/SKILL.md`)** 建立 `my-first-plugin/skills/hello/SKILL.md`: `---
name: hello
description: >-
  Greet the user warmly and explain how this plugin works. Use when
  the user asks for a greeting or wants to test my-first-plugin.
---

Greet the user by name if known, confirm that `my-first-plugin` is
active, and briefly summarize the components an Antigravity plugin
can bundle (skills, MCP servers, subagents, rules, and hooks).`
3. **驗證並在本機安裝** 使用 `agy plugin` CLI 來驗證你的資訊清單並在本機 安裝外掛： `# Validate plugin.json, MCP servers, and component discovery
agy plugin validate --strict ./my-first-plugin

# Install the plugin into your local Antigravity environment
agy plugin install ./my-first-plugin

# Verify the plugin is installed and enabled
agy plugin list`

安裝後，開啟 Antigravity 並叫用 `/hello` 在對話中，或點選 外掛程式詳細資訊頁面中，位於 **自訂項目 > 已安裝**.

## 目錄結構

「目錄結構」章節

外掛是一個目錄，其中包含必要的資訊清單檔案（`plugin.json`）以及 用於文件、視覺素材與 自訂元件的選用檔案或子目錄：

```
plugins/<plugin-name>/
├── plugin.json               # Required manifest (or .antigravity-plugin/plugin.json)
├── README.md                 # Optional pre-install documentation in Marketplace UI
├── assets/                   # Optional visual assets (for example, assets/logo.svg)
│   └── logo.svg
├── scripts/                  # Optional helper scripts (executable 0755 in Marketplace bundles)
├── mcp_config.json           # Optional MCP server definitions
├── hooks.json                # Optional lifecycle hooks definition
├── skills/                   # Optional skills directory
│   └── <skill-name>/
│       ├── SKILL.md          # Required skill instructions and YAML frontmatter
│       ├── scripts/          # Optional skill-scoped helper scripts (executable 0755)
│       └── references/       # Optional reference docs loaded on demand
├── agents/                   # Optional custom agent and subagent templates
│   └── <agent-name>.md
└── rules/                    # Optional rules directory
    ├── AGENTS.md             # Optional always-on plugin rule
    └── <rule-name>.md        # Optional frontmatter-configured rule
```

- **資訊清單位置（`plugin.json` 或 `.antigravity-plugin/plugin.json`)**: 放置 `plugin.json` 於 `<plugin-root>/plugin.json` 用於獨立的 Antigravity 外掛程式，或位於 `<plugin-root>/.antigravity-plugin/plugin.json` 適用於 也會隨附以下項目的多供應商存放庫： `.claude-plugin/plugin.json` 或 `.cursor-plugin/plugin.json` (`.antigravity-plugin/plugin.json` 的優先順序 高於根目錄的 `plugin.json`）。保留元件目錄（`skills/`, `agents/`, `rules/`, `scripts/`, `mcp_config.json`，與 `hooks.json`) at `<plugin-root>`。對於遵循開放 [Agent Plugins 規格](#agent-plugins-specification-100-and-110)的跨用戶端外掛程式，請 宣告一個 `agent-plugins.org` `$schema` 於 `plugin.json`，在 `mcp.json`中定義 MCP 伺服器 ，並將僅適用於 Antigravity 的覆寫放在 `com.google.antigravity/`.
- **安裝前文件（`README.md`)**: 包含一個 `README.md` 於 `<plugin-root>/README.md` （或 `.antigravity-plugin/README.md`）以在安裝前於 Marketplace 詳細檢視中記錄設定先決條件、包含的工具與範例工作流程： ![Antigravity App 中的外掛程式詳細資料檢視畫面，顯示 suggestedPrompts 做為入門提示詞、「總覽」、「技能」、「MCP」、「代理」和「規則」分頁，以及算繪後的 README.md](/assets/image/docs/plugins/plugin-card.png)

### 資訊清單檔案（`plugin.json`)

「資訊清單檔案（plugin.json）」章節

每個外掛都需要 `plugin.json` 檔案，以將該目錄標示為外掛程式 並定義其中繼資料、呈現欄位與出處標示：

```
{
  "$schema": "https://antigravity.google/schemas/v1/plugin.json",
  "name": "acme-cloud",
  "displayName": "Acme Cloud",
  "version": "1.2.0",
  "description": "Deploy and monitor Acme Cloud services in Antigravity.",
  "logo": "assets/logo.svg",
  "suggestedPrompts": [
    "List my failing Acme Cloud deployments from the last 24 hours",
    "Create a staging environment for the current branch",
    "Audit our Acme Cloud IAM policies for overly broad permissions"
  ],
  "author": {
    "name": "Acme Corp",
    "url": "https://acme.example.com"
  },
  "homepage": "https://docs.acme.example.com/antigravity-plugin",
  "repository": "https://github.com/acme/acme-antigravity-plugin",
  "license": "Apache-2.0",
  "keywords": ["acme", "cloud", "deployments", "monitoring"]
}
```

#### 欄位參照

「欄位參考」章節

| 欄位 | 類型 | 必要 | 描述 |
| --- | --- | --- | --- |
| `name` | 字串 | **是** （CLI 與 Marketplace）/ 選用（本機資料夾） | 唯一的、機器可讀的小寫 `kebab-case` 外掛程式的識別碼（`^[a-z0-9]+(-[a-z0-9]+)*$`）。由下列項目要求： `agy plugin validate --strict`, `agy plugin install`，以及 Marketplace；從本機目錄載入且沒有下列項目時，預設為資料夾名稱： `name`. 將隨附的 MCP 伺服器加上命名空間 (`<name>_<server>`). |
| `displayName` | 字串 | **是** （Marketplace）/ 選用（本機） | 在 Marketplace 卡片與外掛程式清單中顯示的易讀產品或品牌標題，用以取代 `name` （例如， `"Acme Cloud"`）。省略諸如此類的後綴： `"Plugin"` 或 `"MCP"`，且不要加上前綴： `"Antigravity"`, `"Gemini"`, `"Claude"`，或 `"Cursor"`. |
| `description` | 字串 | **是** （Marketplace）/ 選用（本機） | 外掛程式用途與功能的簡潔 1–2 句摘要，顯示在 Marketplace 卡片與外掛程式列表上（建議 120–160 個字元）。 |
| `version` | 字串 | **是** （Marketplace）/ 選用（本機） | 外掛程式版本字串（`MAJOR.MINOR.PATCH` 建議使用語意化版本控制，例如 `"1.2.0"`）。每次發行時遞增，讓已安裝的用戶端能偵測更新。 |
| `logo` | 字串 | **是** （Marketplace）/ 選用（本機） | 外掛程式內附的 1:1 方形圖示的相對路徑（`.svg`, `.png`, `.jpg`, `.jpeg`，或 `.webp`, `>= 128x128px` 附約 10% 的透明留白，例如 `"assets/logo.svg"`）。在淺色與深色主題上都必須保持清晰可讀。 |
| `suggestedPrompts` | String[] | 推薦 | 最多 **3** 可在外掛程式詳細資料頁面上以可點擊標籤呈現的實用起始提示詞。 |
| `skills` | String 或 String[] | 否 | 額外的技能目錄，相對於 `<plugin-root>`，在預設值之外額外載入的 `skills/` 資料夾（例如， `["./extra-skills"]`）。使用預設值時省略 `skills/` 目錄。 |
| `disabled` | 布林值 | 否 | 外掛程式在首次安裝時是否以停用狀態啟動 (`false` 預設）。使用者的啟用或停用選擇優先。 |
| `author` | String 或 Object | **是** （Marketplace）/ 選用（本機） | 發行者署名，格式為字串或 `{ "name": "Org Name", "url": "https://example.com" }` (`url` 必須使用 `https://`). |
| `homepage` | 字串 | 推薦 | 公開 `https://` 指向外掛程式文件或產品登陸頁面的 URL。 |
| `repository` | 字串 | 否 | 公開 `https://` 原始碼存放庫 URL（例如 `"https://github.com/acme/acme-antigravity-plugin"`). |
| `license` | 字串 | 推薦 | SPDX 授權識別碼（例如， `"Apache-2.0"`, `"MIT"`，或 `"Proprietary"`). |
| `keywords` | String[] | 推薦 | 用於市集搜尋與篩選的小寫搜尋關鍵字。 |

#### 自動驗證

「自動驗證」章節

若要在 VS Code 或 JetBrains IDE 等編輯器中啟用自動完成與驗證，請加入 `$schema` 鍵，指向官方結構描述 URL：

```
"$schema": "https://antigravity.google/schemas/v1/plugin.json"
```

您也可以從您的 終端機，驗證資訊清單與所有隨附元件，方法是使用 `agy plugin validate`:

```
agy plugin validate --strict ./my-plugin
```

如果您的存放庫也隨附其他工具的設定檔，請參閱 [多工具儲存庫中的警告](#warnings-in-multi-tool-repositories) 以取得關於預期警告與 CI 檢查的指引。

#### 完整 JSON 結構描述

「完整 JSON 架構」章節

官方 JSON 結構描述託管於 `https://antigravity.google/schemas/v1/plugin.json`:

```
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://antigravity.google/schemas/v1/plugin.json",
  "title": "Antigravity plugin manifest",
  "type": "object",
  "required": ["name"],
  "additionalProperties": false,
  "properties": {
    "$schema": { "type": "string" },
    "name": {
      "type": "string",
      "pattern": "^[a-z0-9]+(-[a-z0-9]+)*$"
    },
    "displayName": { "type": "string" },
    "description": { "type": "string" },
    "version": { "type": "string" },
    "disabled": { "type": "boolean", "default": false },
    "logo": { "type": "string" },
    "suggestedPrompts": {
      "type": "array",
      "items": { "type": "string", "pattern": "\\S" },
      "maxItems": 3
    },
    "skills": {
      "oneOf": [
        { "type": "string", "pattern": "\\S" },
        { "type": "array", "items": { "type": "string", "pattern": "\\S" } }
      ]
    },
    "author": {
      "anyOf": [
        { "type": "string" },
        {
          "type": "object",
          "additionalProperties": false,
          "properties": {
            "name": { "type": "string" },
            "email": { "type": "string" },
            "url": { "type": "string" }
          }
        }
      ]
    },
    "homepage": { "type": "string" },
    "repository": { "type": "string" },
    "license": { "type": "string" },
    "keywords": {
      "type": "array",
      "items": { "type": "string" }
    },
    "extensions": {
      "type": "object",
      "additionalProperties": { "type": "object" }
    }
  }
}
```

### 支援的元件

「支援的元件」章節

外掛程式可以打包下列元件的任意組合，相對於 `<plugin-root>`:

| 元件 | 預設路徑 | 目的 |
| --- | --- | --- |
| **[技能](#agent-skills)** | `skills/<skill-name>/SKILL.md` | 任務專屬的程序指令、指令碼與參考文件，依需求載入或透過以下方式載入 `/<skill-name>`. |
| **[MCP 伺服器](#mcp-servers)** | `mcp_config.json` | 遠端 HTTPS 或本機 `stdio` Model Context Protocol 工具伺服器，包括 OAuth 與使用者提示輸入的憑證變數。 |
| **[子代理](#subagents)** | `agents/<agent-name>.md` | 具備專屬系統提示詞、模型層級與工具許可清單的專門自訂代理與子代理。 |
| **[規則](#rules)** | `rules/AGENTS.md` 或 `rules/<rule-name>.md` | 持續性的行為限制、領域護欄，或 glob 範圍的程式設計標準。 |
| **[生命週期掛鉤](#lifecycle-hooks)** | `hooks.json` | 同步 shell 指令或提示詞評估，用於檢查、封鎖或擴充代理生命週期事件與工具呼叫。 |

### 外掛程式路徑變數

標題為「Plugin path variables」的章節

已安裝的外掛程式會解壓縮至唯讀的外掛程式目錄 (`~/.gemini/config/plugins/<plugin-name>`）會在外掛程式更新時 被取代。為了讓您的外掛程式在不同機器與作業 系統間保持自足，請在外掛程式的 MCP 伺服器設定中參照這些變數 ，而非寫死絕對路徑：

| 變數 | 解析為 |
| --- | --- |
| `${PLUGIN_ROOT}` | 唯讀外掛程式根目錄的絕對路徑 (`~/.gemini/config/plugins/<plugin-name>`）。展開於 `args`, `cwd`，以及自訂的 `env` MCP 伺服器定義中的值，並自動匯出為 `PLUGIN_ROOT` 在每個外掛程式 MCP 伺服器的環境中。 |
| `${PLUGIN_DATA}` | 在您的工作區之外為外掛程式建立的持久性、可寫入資料目錄的絕對路徑。展開於 `args`, `cwd`，以及自訂的 `env` MCP 伺服器定義中的值，並自動匯出為 `PLUGIN_DATA` 在每個外掛程式 MCP 伺服器的環境中。 |
| `${VARIABLE_NAME}` | 由使用者提供、在下列位置宣告的憑證或設定值： `mcpServers.<server>.variables` （展開於 `command`, `args`, `env`, `url`, `headers`，與 `oauth`). |

Antigravity 會自動設定 `PLUGIN_ROOT` 和 `PLUGIN_DATA` 每個外掛程式 MCP 伺服器處理序的環境 變數，並擴充 `${PLUGIN_ROOT}` 和 `${PLUGIN_DATA}` 內部 `args`, `cwd`，以及自訂的 `env` 鍵，位於您的 MCP 伺服器 設定中：

```
{
  "mcpServers": {
    "my-local-mcp-server": {
      "command": "python3",
      "args": ["${PLUGIN_ROOT}/scripts/mcp_server.py"],
      "env": {
        "CACHE_DIR": "${PLUGIN_DATA}/cache"
      }
    }
  }
}
```

如需所有支援的 MCP 伺服器屬性，請參閱 [MCP 設定結構](/docs/mcp#mcp-configuration-structure).

---

## 撰寫外掛程式元件

標題為「Authoring plugin components」的章節

### 代理技能

「代理技能」章節

[技能](/docs/skills) 將領域專屬指示、指令碼與 參考檔案打包於 `skills/<skill-name>/SKILL.md`. 在工作階段啟動時，只會載入每個 技能的 `name` 和 `description` 會載入到上下文中；完整的 `SKILL.md` 其主體只有在代理觸發該技能，或使用者執行下列操作時，才會依需求載入： `/<skill-name>`.

```
skills/
└── deploy-service/
    ├── SKILL.md           # Required: YAML frontmatter and instructions
    ├── scripts/           # Optional: helper scripts (executable 0755)
    ├── references/        # Optional: reference docs read on demand
    └── assets/            # Optional: templates or static files
```

```
---
name: deploy-service
description: >-
  Deploy and verify a service on Acme Cloud. Use when the user asks to
  deploy, roll out, or promote a service to staging or production.
---

## Instructions
1. Run `node scripts/check-credentials.mjs` from this skill directory to
   verify active Acme Cloud credentials.
2. Follow the rollout checklist in `references/rollout-checklist.md`.
```

| Frontmatter 欄位 | 必要 | 描述 |
| --- | --- | --- |
| `name` | **是** | 小寫 `kebab-case` 識別碼（`1–64` 字元），其 **必須與上層目錄名稱相符** (`skills/<name>/SKILL.md`）。公開為 `/<name>` 在對話中。 |
| `description` | **是** | 同時說明這兩者 **什麼** 該技能的用途，以及 **當** 代理應觸發它的時機（`1–1,024` 字元）。 |
| `disable-model-invocation` | 否 | 何時 `true`, 可防止模型自動叫用，讓技能僅在透過以下方式明確叫用時執行: `/<name>`。預設為 `false`. |
| `license` / `compatibility` | 否 | 選用的授權識別碼或環境先決條件（例如必要的 CLI 工具或網路存取）。 |

### MCP 伺服器

標題為「MCP servers」的章節

外掛程式可以封裝 [MCP 伺服器](/docs/mcp) 定義，使用標準的 `mcpServers` 物件結構，位於 `<plugin-root>/mcp_config.json`. 在 執行階段，每個伺服器鍵 `<server-key>` 以其所屬外掛程式名稱作為命名空間，形式為 `<plugin-name>_<server-key>`.

- **遠端 HTTPS（`url` / `serverUrl`）與本機的比較 `stdio` (`command` + `args`)**: 偏好遠端 HTTPS MCP 端點或跨平台 Node.js 指令碼 (`"command": "node"`）讓您的外掛程式可在 macOS、Linux 與 Windows 上運作。
- **使用者提示輸入的憑證 (`variables`）與 OAuth（`oauth`)**: 宣告 `variables` 在伺服器項目內（`mcpServers.<server>.variables`）在啟用外掛程式前於設定對話框中提示 使用者提供 API 金鑰，或設定 `oauth` 供瀏覽器登入使用。
- **遠端代理相容性**: [遠端代理](/docs/remote-agents) 會在 隔離的無頭環境中執行，無法在 CLI 或 `stdio` 處理程序。若要支援 Remote Agents， 請提供代管的 HTTPS MCP 伺服器，並搭配 OAuth 或使用者提示的標頭 `variables`，或確保您的外掛程式使用的任何 CLI 工具可透過 環境變數接受憑證，而非要求互動式本機瀏覽器 登入。

```
{
  "mcpServers": {
    "cloud-oauth": {
      "url": "https://mcp.acme.example.com/v1/mcp",
      "oauth": {
        "clientId": "antigravity-marketplace-client"
      }
    },
    "cloud-token": {
      "url": "https://api.acme.example.com/mcp",
      "headers": {
        "Authorization": "Bearer ${ACME_API_TOKEN}"
      },
      "variables": [
        {
          "name": "ACME_API_TOKEN",
          "title": "Acme Cloud API Token",
          "description": "Personal access token with read:services and deploy scopes.",
          "link": "https://console.acme.example.com/settings/tokens"
        }
      ]
    },
    "local-helper": {
      "command": "node",
      "args": [
        "${PLUGIN_ROOT}/scripts/mcp-server.mjs",
        "--data-dir",
        "${PLUGIN_DATA}"
      ]
    }
  }
}
```

| 變數欄位 | 類型 | 必要 | 描述 |
| --- | --- | --- | --- |
| `name` | 字串 | **是** | 變數識別碼（例如， `"ACME_API_TOKEN"`），以插值方式表示為 `${ACME_API_TOKEN}` 於 `command`, `args`, `env`, `url`，或 `headers`. |
| `title` | 字串 | 否 | 在憑證設定提示中顯示的易讀標籤（預設為 `name`). |
| `description` | 字串 | 否 | 說明要提供什麼值，以及任何必要權杖範圍的說明文字。 |
| `link` | 字串 | 否 | 使用者按一下以建立或查詢憑證時開啟的 URL。 |

#### 本機介面與遠端代理的 OAuth

標題為「OAuth for local surfaces and Remote Agents」的章節

代管的 HTTPS MCP 外掛程式可在本機介面（Antigravity 應用程式、Antigravity CLI 與 Antigravity IDE）與 [遠端代理](/docs/remote-agents)。您設定 OAuth 提供者的方式 取決於其是否支援 [RFC 7591 動態用戶端註冊](https://datatracker.ietf.org/doc/html/rfc7591) （DCR）：

- **開啟動態用戶端註冊（RFC 7591）**：若您的授權伺服器 提供 `registration_endpoint` 並接受任何 `https://` 重新導向 URI，無須 手動加入允許清單或預先註冊用戶端。Antigravity 會 動態註冊自己的 OAuth 用戶端（`Google Antigravity` 在本機 介面與 `Google Antigravity Remote` 在 Remote Agents 上），並自動傳送 相符的重新導向 URI。
- **使用重新導向 URI 允許清單的動態用戶端註冊**：若您的 授權伺服器限制 `redirect_uris` 在註冊期間，將以下內容加入允許清單 **兩者** 回呼 URI（新增 Remote Agents 項目時請保留本機項目）： `# Antigravity App, Antigravity CLI, and Antigravity IDE
https://antigravity.google/oauth-callback

# Antigravity Remote Agents (antigravity.google.com)
https://antigravity.google.com/oauth/callback`
- **無動態用戶端註冊（預先註冊的 OAuth 用戶端）**：在您的 OAuth 用戶端上 註冊上述兩個重新導向 URI：  **公開 PKCE 用戶端（無用戶端密鑰）**: 宣告 `oauth.clientId` 直接位於您的外掛程式的 `mcp_config.json` （如 `cloud-oauth` 上述範例）。 **機密用戶端（需要用戶端密鑰）**：切勿提交 明文 `clientSecret` 位於已發佈外掛程式的 `mcp_config.json`。透過以下方式分享 您為 Remote Agents 預先註冊的 OAuth 用戶端憑證 [Antigravity Marketplace 合作夥伴申請表單](https://forms.gle/2EX5RFYPoJe1UgxR9) 或您的 Google 合作夥伴聯絡人。

隨附的 MCP 伺服器會出現在 **MCP** 外掛詳細資訊頁面上的分頁：

![Antigravity 應用程式中 Dart and Flutter 外掛程式詳細資料檢視的「MCP」分頁，列出隨附的 dart-mcp-server](/assets/image/docs/plugins/plugin-mcp-tab.png)

如要將互動式 HTML 檢視（行內卡片、側邊面板看板、全頁側邊欄檢視或自訂檔案檢視器）附加至外掛程式的 MCP 工具，請參閱 **[MCP Apps 指南](/docs/mcp-apps)**.

### 子代理

標題為「Subagents」的章節

定義專門的 [自訂代理與子代理](/docs/subagents) 以 Markdown 檔案形式，位於 `agents/<agent-name>.md` （或 `agents/<agent-name>/agent.md`）。一個 隨附代理可以作為背景 **子代理** 由主 代理委派的工作 (`subagent: true`）及/或由使用者直接選取為 **主要工作階段代理** (`mainAgent: true`):

```
---
name: security-reviewer
description: >-
  Reviews code changes and infrastructure configs for security
  vulnerabilities. Delegate to this agent before deploying.
model: pro
mainAgent: true
subagent: true
commandExecutionPolicy: sandbox
tools:
  - read_file
  - search_web
  - send_message
inheritMcp: true
---

You are a read-only security specialist. Audit the requested files for
hardcoded secrets, injection risks, and overly permissive IAM roles.
Return a prioritized findings table with file paths and line numbers.
```

| Frontmatter 欄位 | 預設 | 描述 |
| --- | --- | --- |
| `name` | *（必填）* | 唯一的代理識別碼 (`kebab-case`). |
| `description` | *（必填）* | 說明父代理應在何時、為何將工作委派給此代理（或在 UI/CLI 中選取時此代理會做什麼）。 |
| `mainAgent` | `true` | 何時 `true`, 使用者可以在 App 中將此代理選為主要工作階段代理，透過 `/agents` 在 CLI 中，或透過 `agy --agent <name>` 從終端機。 |
| `subagent` | `true` | 何時 `true`, 主要代理可以透過以下方式在背景產生此代理: `invoke_subagent`. |
| `model` | `"inherit"` | 以子代理身分叫用時的模型層級（`"inherit"`, `"flash_lite"`, `"flash"`，或 `"pro"`). |
| `tools` | 所有工具 | 內建工具的允許清單（`send_message` 永遠包含）。省略檔案編輯與 shell 工具，即可建立唯讀審查者。 |
| `commandExecutionPolicy` | `"sandbox"` | shell 指令的自動執行政策（`"off"`, `"auto"`, `"eager"`，或 `"sandbox"`). |
| `skills` | `[]` | 選用的技能路徑清單（例如 `skills/deploy-service`）為此代理所載入。 |
| `inheritMcp` / `inheritCustomizations` | `true` | 控制代理是否繼承工作區 MCP 伺服器 (`inheritMcp`）與技能、規則與掛鉤（`inheritCustomizations`). |

隨附的自訂代理與子代理會出現在 **代理** 外掛詳細資訊頁面上的分頁：

![Antigravity 應用程式中 Dart and Flutter 外掛程式詳細資料檢視的「代理」分頁，列出隨附的 flutter_a11y_agent 自訂代理](/assets/image/docs/plugins/plugin-agents-tab.png)

### 規則

「規則」章節

[規則](/docs/rules) 在下列位置定義持久的程式設計標準或領域防護措施： `<plugin-root>/rules/`:

- **`rules/AGENTS.md` （或 `rules/GEMINI.md`)**: 自動載入為 **持續開啟** 規則（只要外掛啟用即可，不需要 YAML frontmatter ）。
- **具名規則檔案（`rules/<rule-name>.md`)**: 包含 YAML frontmatter，其中包含 `trigger` 模式 (`always_on`, `model_decision`, `glob`，或 `manual`）。針對 `glob` 觸發條件、 `globs` 必須是 **以逗號分隔的字串**:

```
---
trigger: glob
globs: "**/*.tf, **/*.tfvars, infra/**/*.yaml"
description: Terraform and infrastructure naming conventions
---

- All Terraform resources must include `environment` and `owner` tags.
- Never use `0.0.0.0/0` in ingress security group rules without an
  explicit waiver comment.
```

| `trigger` 值 | 必填欄位 | 行為 |
| --- | --- | --- |
| `always_on` | *（無）* | 當外掛程式啟用時，會注入到每個對話工作階段。 |
| `model_decision` | `description` | 在代理判定規則的 `description` 與目前的工作相符。 |
| `glob` | `globs` (String) | 當符合逗號分隔 glob 模式的檔案出現在脈絡中時，自動啟用。 |
| `manual` | *（無）* | 僅在使用者明確以以下方式參照時才啟用： `@<rule-name>`. |

隨附的規則會出現在 **規則** 外掛詳細資訊頁面上的分頁：

![Antigravity 應用程式中 Dart and Flutter 外掛程式詳細資料檢視的「Rules」分頁，列出隨附的 flutter-hot-reload.md 規則](/assets/image/docs/plugins/plugin-rules-tab.png)

### 生命週期掛鉤

標題為「Lifecycle hooks」的章節

定義同步的 [生命週期掛鉤](/docs/hooks) 於 `<plugin-root>/hooks.json`. 其中的每個頂層鍵 `hooks.json` 是具名的掛鉤 群組，對應至生命週期事件陣列（`PreToolUse` 和 `PostToolUse` 將處理常式包裝在 `{ "matcher": "...", "hooks": [...] }`, 而 `SessionStart`, `PreInvocation`, `PostInvocation`，與 `Stop` 採用扁平陣列的掛鉤處理常式 物件）。

指令掛鉤執行時的工作目錄為 (`cwd`）設定為 `<plugin-root>`， 在下列位置以 JSON 形式接收事件上下文： `stdin`，且必須以下列結束代碼結束： **`0`** 並 將 JSON 回應物件寫入 `stdout` （例如， `{"decision": "deny", "reason": "..."}` 於 `PreToolUse` 或 `{"decision": "continue", "reason": "..."}` 於 `Stop`）。任何非零結束代碼都會 記錄為掛鉤執行錯誤並被忽略（fail open）：

```
{
  "policy-guard": {
    "enabled": true,
    "PreToolUse": [
      {
        "matcher": "run_command|edit_file",
        "hooks": [
          {
            "type": "command",
            "command": "node ./scripts/policy.mjs",
            "timeout": 10
          }
        ]
      }
    ],
    "Stop": [
      {
        "type": "command",
        "command": "node ./scripts/verify.mjs",
        "timeout": 15
      }
    ]
  }
}
```

| 事件 | 在下列情況觸發 | `"matcher"` 目標 | 常見 `stdout` JSON 回應（exit `0`) |
| --- | --- | --- | --- |
| `SessionStart` | 新對話已初始化 | *（無 — 平坦處理常式陣列）* | 返回 `{"injectSteps": [{"userMessage": "..."}]}` 注入啟動上下文。 |
| `PreInvocation` | 模型處理使用者回合前 | *（無 — 平坦處理常式陣列）* | 返回 `{"injectSteps": [...]}` 在模型產生之前附加動態上下文。 |
| `PostInvocation` | 模型完成其回應回合後 | *（無 — 平坦處理常式陣列）* | 返回 `{"injectSteps": [...], "terminationBehavior": "force_continue"}` 用於回合後檢查。 |
| `PreToolUse` | 工具執行前 | 工具名稱正規表示式 (`"run_command"`, `"edit_file|write_file"`, `"call_mcp_tool|mcp_.*"`) | 返回 `{"decision": "deny", "reason": "..."}` 封鎖， `"ask"` / `"force_ask"` 提示，或 `"overwrite": {...}` 重寫參數。 |
| `PostToolUse` | 工具完成後 | 工具名稱正規表示式 | 接收工具呼叫與任何錯誤。在 Antigravity App `v2.38.0` 及更新版本與 Antigravity CLI `v1.5.22` 及更新版本中，它也會接收工具輸出（`result`）。回傳 `{}`，或回傳 `{"overwriteResult": "..."}` （App `v2.38.0+`，CLI `v1.5.21+`）以取代代理看到的輸出。 |
| `Stop` | 代理迴圈結束前 | *（無 — 平坦處理常式陣列）* | 返回 `{"decision": "continue", "reason": "..."}` 以防止完成並讓代理持續執行，直到檢查通過，或 `{}` 以允許停止。 |

---

## 代理外掛程式規格（1.0.0 與 1.1.0）

標題為「代理外掛程式規格（1.0.0 與 1.1.0）」的章節

除了原生 Antigravity 外掛程式格式外，Antigravity 也支援 遵循開放 [Agent Plugins 規格](https://agent-plugins.org/specification) (`agent-plugins.org`）的可攜式外掛程式。當你想在多個相容的 AI 程式設計工具之間 散佈單一外掛程式套件，同時將 Antigravity 專屬設定隔離在 `com.google.antigravity` 命名空間中時，請使用此格式。

- **Agent Plugins 1.0.0**：支援於 Antigravity App `v2.29.0` 及更新版本與 Antigravity CLI `v1.5.9` 及更新版本。
- **Agent Plugins 1.1.0** （新增可攜式 `hooks.json`，包括 `UserPromptSubmit`）：支援於 Antigravity App `v2.39.0` 及更新版本。

### 規格 `$schema` URL

標題為「規格 $schema URL」的章節

Antigravity 會從 `$schema` 中的 `plugin.json`URL 偵測 Agent Plugins 套件。外掛程式中的任何 `mcp.json` 或 `hooks.json` 都必須宣告 相符的發行版本。宣告不受支援 `agent-plugins.org` 結構描述版本的外掛程式會被拒絕且不會載入。

| 檔案 | Agent Plugins 1.0.0 `$schema` | Agent Plugins 1.1.0 `$schema` |
| --- | --- | --- |
| `plugin.json` | `https://agent-plugins.org/schemas/1.0.0/plugin.schema.json` | `https://agent-plugins.org/schemas/1.1.0/plugin.schema.json` |
| `mcp.json` | `https://agent-plugins.org/schemas/1.0.0/mcp.schema.json` | `https://agent-plugins.org/schemas/1.1.0/mcp.schema.json` |
| `hooks.json` | *（1.0.0 不支援）* | `https://agent-plugins.org/schemas/1.1.0/hooks.schema.json` |

```
{
  "$schema": "https://agent-plugins.org/schemas/1.1.0/plugin.schema.json",
  "name": "acme-portable",
  "version": "1.0.0",
  "description": "Cross-client Acme Cloud plugin.",
  "extensions": {
    "com.google.antigravity": {}
  }
}
```

當外掛程式宣告 Agent Plugins `$schema`時，技能只會從 `skills/<skill-name>/SKILL.md` 載入（原生 `plugin.json` `skills` 路徑清單會被 忽略）。

### 可攜式 MCP 伺服器（`mcp.json`）與 Antigravity overlay

標題為「可攜式 MCP 伺服器（mcp.json）與 Antigravity overlay」的章節

Agent Plugins 套件在 `<plugin-root>/mcp.json` 下方 `mcpServers`中宣告 MCP 伺服器。每個伺服器都必須指定一個 `type`:

| 傳輸方式（`type`) | 支援 `mcp.json` 欄位 |
| --- | --- |
| `"stdio"` | `type`, `command`, `args`, `env`, `cwd` |
| `"streamable-http"` | `type`, `url`, `headers` |

```
{
  "$schema": "https://agent-plugins.org/schemas/1.1.0/mcp.schema.json",
  "mcpServers": {
    "acme-api": {
      "type": "streamable-http",
      "url": "https://mcp.acme.example.com/v1/mcp"
    },
    "acme-local": {
      "type": "stdio",
      "command": "node",
      "args": ["${PLUGIN_ROOT}/scripts/mcp-server.mjs"]
    }
  }
}
```

若要設定 Antigravity 專屬、 `mcp.json` 無法表達的 MCP 欄位， 請在 `<plugin-root>/com.google.antigravity/mcp_config.json` 新增 overlay 檔案，使用與 `mcp.json`相同的伺服器名稱。Antigravity 會將這些 overlay 欄位合併到相符的 `mcp.json` 伺服器上：

| Overlay 欄位 | 目的 |
| --- | --- |
| `authProviderType` | 為伺服器選取內建驗證提供者類型。 |
| `oauth` | 設定 OAuth 用戶端中繼資料（例如 `clientId`). |
| `tools`, `enabledTools`, `disabledTools` | 控制伺服器的哪些工具會公開給代理。 |
| `timeoutSeconds` | 設定每次呼叫的要求逾時秒數。 |
| `disabled` | 預設停用伺服器，當 `true`. |

`mcp.json` 對傳輸欄位仍具權威性（`command`, `args`, `url`， 與 `headers`）。列在 `com.google.antigravity/mcp_config.json` 中但 未在 `mcp.json` 中宣告者會被忽略。

### 可攜式掛鉤（`hooks.json`, 1.1.0)

標題為「可攜式掛鉤（hooks.json，1.1.0）」的章節

在 Agent Plugins 1.1.0 中， `<plugin-root>/hooks.json` 使用可攜式的 [Agent Plugins 掛鉤格式](https://agent-plugins.org/plugin-authors/hooks) (`https://agent-plugins.org/schemas/1.1.0/hooks.schema.json`），並具有頂層 `hooks` 物件，將事件名稱對應到處理常式陣列。每個處理常式都指定一個 `command` （位於 `PATH` 或 `./` 上的裸可執行檔名稱，或在 `<plugin-root>`), 選用的 `args` 陣列，以及選用的 `extensions` 物件 （Antigravity 會忽略）。 `command` 直接執行，而非作為 shell 指令字串，且每個 `args` 作為獨立引數傳入的項目。 Antigravity 會展開 `${PLUGIN_ROOT}` 和 `${PLUGIN_DATA}` 僅在 `args` (不在 `command`), 匯出 `PLUGIN_ROOT` 和 `PLUGIN_DATA` 在環境中，將 工作目錄設為 `<plugin-root>`, 並套用 `30`秒逾時。

```
{
  "$schema": "https://agent-plugins.org/schemas/1.1.0/hooks.schema.json",
  "hooks": {
    "UserPromptSubmit": [
      {
        "command": "node",
        "args": ["${PLUGIN_ROOT}/scripts/check-prompt.mjs"]
      }
    ],
    "PreToolUse": [
      {
        "command": "./scripts/guard-tool.sh"
      }
    ]
  }
}
```

可攜式掛鉤使用 `snake_case` JSON 通訊協定，適用於 `stdin` 和 `stdout` 且 適用於工具事件的所有工具（沒有 `matcher` field). `session_id` 一律是根對話 ID，包括子代理工具呼叫。傳回 空輸出（或僅含空白）表示無意見，或傳回符合下方其中一種事件結果形式的單一 JSON 物件 ；與原生掛鉤不同， `{}` 不是 有效的無意見輸出。執行錯誤、非零結束代碼、逾時 或無效的 JSON 會採取 fail open（記錄後忽略）。

| 事件 | 金鑰 `stdin` 欄位 | 支援 `stdout` JSON（結束 `0`) | 行為 |
| --- | --- | --- | --- |
| `SessionStart` | `hook_event_name`, `session_id`, `cwd` | `{"additional_context": "..."}` | 在第一次模型呼叫前注入上下文。不會為子代理或工作流程工作者執行。 |
| `UserPromptSubmit` | `hook_event_name`, `session_id`, `cwd`, `prompt` | `{"additional_context": "..."}` 或 `{"decision": "deny", "reason": "..."}` | 在使用者訊息送達代理前執行。被拒絕的提示詞永遠不會排入佇列或加入對話。 |
| `PreToolUse` | `hook_event_name`, `session_id`, `cwd`, `tool_use_id`, `tool_name`, `tool_input` | `{"decision": "allow"}` 或 `{"decision": "deny", "reason": "..."}` | `"allow"` 交由其餘掛鉤與權限檢查決定；任何 `"deny"` 都會封鎖工具呼叫，並將每個拒絕原因回傳給代理。 |
| `PostToolUse` | `hook_event_name`, `session_id`, `cwd`, `tool_use_id`, `tool_name`, `tool_input`, `tool_result` | `{"additional_context": "..."}` | 將上下文附加到顯示給代理的工具結果（若工具失敗或未回傳文字則略過）。 |
| `Stop` | `hook_event_name`, `session_id`, `cwd`, `continuation_active` | `{"decision": "continue", "reason": "..."}` | 讓代理持續執行，並附上每個回傳的原因。僅在頂層對話正常完成時執行。 |

### 驗證可攜式外掛程式套件

標題為「驗證可攜式外掛程式套件」的章節

`agy plugin validate` 偵測 1.0.0 與 1.1.0 `$schema` 於 `plugin.json` 並 依相符的規格規則驗證外掛程式，包括：

- 檢查 `mcp.json` 是否符合宣告的規格版本，並驗證 下列檔案中的 overlay 欄位： `com.google.antigravity/mcp_config.json`.
- 驗證 1.1.0 可攜式 `hooks.json` 檔案，包括 `UserPromptSubmit` 處理常式、指令範圍限制規則、無效引數，以及當本機 `./` 掛鉤指令碼路徑不存在於外掛程式中時發出警告。

---

## 外掛程式 `auth.json` 重新導向允許清單

標題為「外掛程式 auth.json 重新導向允許清單」的章節

在 `<plugin-root>/auth.json` 中宣告憑證提供者、供 沙箱化外掛程式 CLI 使用的外掛程式，可以設定 `additionalAllowedUnauthenticatedHTTPHosts` ，適用於 API 將下載或資產要求重新導向至動態 主機（例如各租用戶儲存空間或 CDN 子網域），而這些主機無法列入 `domains`:

```
{
  "providers": {
    "acme-storage": {
      "type": "oauth2",
      "domains": ["api.acme.example.com"],
      "clis": ["acme"],
      "additionalAllowedUnauthenticatedHTTPHosts": [
        "*.sharepoint.com",
        "downloads.acme-cdn.example.net"
      ]
    }
  }
}
```

| 規則 | 行為 |
| --- | --- |
| **支援的主機格式** | 裸 ASCII 主機名稱（不含結構描述、連接埠、路徑、空白或 userinfo），或單一前置 `*.` 子網域萬用字元，且其後至少有兩個網域標籤 `*.` （例如， `"*.sharepoint.com"`). |
| **公開尾碼限制** | 萬用字元不能跨越公開尾碼（例如， `"*.co.uk"` 會被拒絕）；請改為指定尾碼下的已註冊網域。 |
| **不轉送憑證** | 憑證永遠不會注入或轉送至 `additionalAllowedUnauthenticatedHTTPHosts`中的主機。只有 `domains` 中的主機才會接收注入的憑證。 |
| **沙箱範圍** | 僅擴大該提供者所服務外掛程式 CLI 沙箱內的網路存取。主要代理沙箱不變，受其他外掛程式 CLI 把關的主機仍會被拒絕。 |

---

## 驗證與發佈外掛程式

標題為「Validating and publishing plugins」的章節

### 驗證並在本機測試 (`agy plugin validate`)

標題為「Validate and test locally (agy plugin validate)」的章節

在散布外掛程式或提交至市集之前，請驗證 外掛程式目錄，並在本機測試安裝。 `agy plugin validate` 使用 Antigravity 所用的相同載入器讀取你的外掛程式，並依嚴重性分組結果：

- **錯誤**：載入器會略過該檔案或外掛程式，或元件無法啟動 或套用。一律以非零狀態碼結束。
- **警告**：外掛程式會載入，但檔案或欄位會被忽略、改用 預設值，或導致無法在市集發佈（例如非 kebab-case `name`， 缺少 `version`，或無效 `logo` 路徑）。結束 `0` 依預設；傳遞 `--strict` 也會在警告時失敗。
- **備註**：關於外掛程式載入方式的資訊詳情（例如 MCP `variables` 讓外掛程式保持停用狀態，直到完成設定，或遺失的 `logo` 顯示一般圖示）。絕不會使驗證失敗。

```
# Validate plugin.json, MCP servers, hooks, and component discovery
agy plugin validate ./my-plugin

# Fail on warnings as well as errors (recommended for standalone plugins)
agy plugin validate --strict ./my-plugin

# Print the validation report as machine-readable JSON
agy plugin validate --json ./my-plugin

# Install the local plugin folder into your profile
agy plugin install ./my-plugin

# Inspect discovered components in JSON format
agy plugin list --json
```

### 多工具儲存庫中的警告

標題為「多工具儲存庫中的警告」的章節

#### 為何出現這些警告

標題為「為何出現這些警告」的章節

`agy plugin validate` 每當外掛程式目錄中的檔案被 Antigravity 載入器忽略或遮蔽時，就會發出警告。在單一工具儲存庫中，這有助於發現意外的錯誤設定（例如，為 MCP 設定命名 `.mcp.json` 而非 `mcp_config.json`，或將外掛程式規則放在 `AGENTS.md` 而非 `rules/AGENTS.md`).

在支援其他 AI 編碼工具或貢獻者文件、並與 Antigravity 並存的多工具存放庫中，讓 Antigravity 忽略供其他工具使用的檔案是預期的行為：

| 檔案 | 在 Antigravity 中的行為 |
| --- | --- |
| `.mcp.json` 和 `mcp.json` | `.mcp.json` 會被 Antigravity 忽略，並在封裝 Marketplace 套件時排除。 `mcp.json` 在原生外掛程式中會被忽略（原生外掛程式從 `mcp_config.json`載入），並於其宣告時載入，當 `plugin.json` 宣告一個 [Agent Plugins 規格](#agent-plugins-specification-100-and-110) `$schema`. |
| `plugin.json` （存放庫根目錄） | 在以下情況下會被安全遮蔽 `.antigravity-plugin/plugin.json` 存在。 `.antigravity-plugin/plugin.json` 在執行階段優先，並提升至根目錄 `plugin.json` 當 Marketplace 套件組合建置時。 |
| `AGENTS.md` （存放庫根目錄） | 在儲存庫根目錄可安全忽略，因為 Antigravity 只會從以下位置載入外掛程式規則 `rules/` （例如 `rules/AGENTS.md`）。這可避免貢獻者文件以現行規則的形式注入終端使用者工作階段。 |

Antigravity 不會從原生外掛程式載入的其他工具專屬檔案（例如根目錄的 `GEMINI.md`, `hooks/hooks.json`，或 `commands/`）會發出類似的警告，當其 Antigravity 對應項目（`rules/`, `hooks.json`，與 `skills/`）是在外掛程式根目錄設定。

#### CI 建議

標題為「CI 建議」的章節

皆非 `agy plugin install` Antigravity Marketplace 打包管線也不會因以下原因而遭到阻擋 `--strict` 針對遭到遮蔽或其他工具檔案的警告。對於多工具儲存庫中的 CI 檢查，請使用下列其中一個選項：

- **執行 `agy plugin validate` 無 `--strict`**：遇到任何驗證錯誤時失敗（以非零狀態碼結束），同時允許多工具警告： `agy plugin validate ./my-plugin`
- **使用以下方式篩選已知的多工具檔案： `--json`**：對所有其他警告（例如非 kebab-case `name`，缺少 `version`，或無效 `logo` 路徑），同時忽略已知多工具檔案上的警告（`.mcp.json`, `mcp.json`, `AGENTS.md`，以及被遮蔽的根 `plugin.json` 當 `.antigravity-plugin/plugin.json` 處於啟用狀態）： `# Exit non-zero on any error, or any warning outside known multi-tool files
agy plugin validate --json ./my-plugin | jq -e '
  .manifest as $manifest |
  [.findings[] | select(
    .severity == "error" or (
      .severity == "warning" and
      (.file != ".mcp.json" and .file != "mcp.json" and .file != "AGENTS.md") and
      (.file != "plugin.json" or $manifest == "plugin.json")
    )
  )] | length == 0
'`

### 發佈前檢查清單與常見陷阱

標題為「Pre-publish checklist and common pitfalls」的章節

在分享或提交您的外掛程式之前，請確認下列要求：

| 檢查 | 需求與修復 |
| --- | --- |
| **CLI 驗證** | `agy plugin validate ./my-plugin` 結束，代碼為 `0` 錯誤。傳遞 `--strict` 供獨立外掛程式使用，或在以下位置篩選預期的其他工具警告 [多工具儲存庫](#warnings-in-multi-tool-repositories). |
| **外掛程式命名 & 品牌** | `name` 為小寫 `kebab-case` (`^[a-z0-9]+(-[a-z0-9]+)*$`），與 `name` / `displayName` 呈現您的產品或服務，而不必以以下內容開頭 `"Antigravity"`, `"Gemini"`, `"Claude"`，或 `"Cursor"`. |
| **技能資料夾名稱** | 每個 `SKILL.md` frontmatter `name` 與其上層目錄名稱相符（`skills/<name>/SKILL.md`). |
| **規則 `globs` 格式** | `globs` 於 `rules/<rule>.md` 是以逗號分隔的字串（`"**/*.tf, **/*.yaml"`），而非 YAML 陣列。 |
| **MCP `variables` 範圍** | `variables` 宣告於 `mcpServers.<server>.variables` 於 `mcp_config.json` （不在其根目錄： `mcp_config.json`），與 `PLUGIN_ROOT` / `PLUGIN_DATA` 不會在以下位置重複出現： `"env"`. |
| **掛鉤結構 & 路徑** | `<plugin-root>/hooks.json` 將事件陣列包裝在具名的掛鉤物件中、使用相對指令碼路徑（`./scripts/...`）而非 `${PLUGIN_ROOT}`，並對下列項目使用平坦處理常式陣列： `Stop`, `SessionStart`, `PreInvocation`，與 `PostInvocation`. |
| **Bundled local 標誌 & 可執行檔** | `logo` 於 `plugin.json` 指向外掛內隨附的 1:1 正方形檔案（例如 `"assets/logo.svg"`），且輔助可執行檔放置於 `scripts/` 讓它們保留 `0755` Marketplace 套件中的權限。 |
| **OAuth 重新導向 URI & 用戶端** | 使用 OAuth 的代管 HTTPS MCP 外掛程式支援開放式 [RFC 7591 動態用戶端註冊](https://datatracker.ietf.org/doc/html/rfc7591) （接受任何 `https://` 重新導向 URI），請將以下兩者都加入允許清單 `https://antigravity.google/oauth-callback` （本機）與 `https://antigravity.google.com/oauth/callback` （Remote Agents），或提供預先註冊的 OAuth 用戶端（切勿提交明文 `clientSecret` 於 `mcp_config.json`). |

### 發佈至 Antigravity Marketplace

標題為「Publish to the Antigravity Marketplace」的章節

當您的外掛程式通過 `agy plugin validate` （Antigravity 檔案零錯誤且無未解決的警告），並包含完整的 `plugin.json` (`name`, `displayName`, `description`, `version`, `logo`, `suggestedPrompts`， 與 `author`), `README.md`，以及隨附的標誌素材，請透過 [Antigravity Marketplace 合作夥伴申請表單](https://forms.gle/2EX5RFYPoJe1UgxR9).

### 分享外掛程式的深層連結

標題為「分享外掛程式的深層連結」的章節

外掛程式發佈到 Antigravity 市集後，您可以嵌入 `antigravity://` 文件、版本說明或 GitHub 中的深層連結 `README.md` 讓已登入的使用者可以直接前往 Antigravity App 中您的外掛程式詳細資料頁面：

| 目的地 | 深層連結 URL |
| --- | --- |
| **合作夥伴外掛程式詳細資訊頁面** | `antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/<plugin-name>` |
| **合作夥伴外掛程式（短連結）** | `antigravity://plugin/<plugin-name>?marketplace=antigravity-plugins-partners` |
| **Google 外掛程式詳細資訊頁面** | `antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/<plugin-name>` |
| **Google 外掛程式（短連結）** | `antigravity://plugin/<plugin-name>` |
| **市集技能詳細資訊頁面** | `antigravity://customizations/marketplaces/<marketplace>/skills/<skill-name>` |
| **市集瀏覽分頁** | `antigravity://customizations/marketplaces` |

取代 `<plugin-name>` 搭配 `name` 欄位，來自您已發佈的 `plugin.json` 資訊清單。如果連結指向未知的目錄項目，Antigravity App 會安全地 回復為 **自訂 > Marketplace** 瀏覽分頁。將您的深層 連結與以下連結搭配使用 [下載 Antigravity](/download) 適用於新使用者，以及 適用於終端機使用者的對應 CLI 安裝指令：

```
<!-- HTML link for partner documentation -->
<a href="antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/my-plugin">
  Open in Antigravity
</a>
```

```
# Install a published partner plugin from the Antigravity CLI
agy plugin install my-plugin@antigravity-plugins-partners

# Install a published Google plugin from the Antigravity CLI
agy plugin install my-plugin
```

您也可以在以下位置連結至外掛程式的網頁卡片 [市集目錄](/docs/marketplace/?plugin=stripe#browse-marketplace-plugins) 使用 `https://antigravity.google/docs/marketplace/?plugin=<plugin-name>#browse-marketplace-plugins`.

---

## 後續步驟

「後續步驟」章節

- **[外掛程式](/docs/plugins)**: 了解如何安裝、設定與使用 Antigravity App、Antigravity CLI 與 Antigravity IDE 中的外掛程式。
- **[市集](/docs/marketplace)**: 從 Antigravity Marketplace 瀏覽並安裝精選的 Google 與 合作夥伴外掛.
- **[技能](/docs/skills)**, **[MCP](/docs/mcp)**, **[MCP Apps](/docs/mcp-apps)**, **[自訂子代理](/docs/subagents)**, **[規則](/docs/rules)**，與 **[生命週期掛鉤](/docs/hooks)**: 深入了解每個自訂元件.

上一個
技能

下一步
權限

您的下載已開始您如何得知我們？請選一個。這有助於我們接觸更多像您一樣的人。感謝您讓我們知道！
