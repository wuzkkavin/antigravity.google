網路與端點
2-0
Antigravity 應用程式
業務
網路與端點 Antigravity App 企業版
Antigravity 應用程式
# 網路與端點

標題為「網路與端點」的區段

為 Google Cloud 上的 Google Antigravity 設定區域部署位置、企業防火牆與雙向 TLS（mTLS）允許清單，以及 Private Service Connect（PSC）路由。

## 區域端點

「區域端點」章節

為 **Gemini 企業版** 在 Google Cloud 主控台中管理的方案、Antigravity CLI、Antigravity App 與 IDE 擴充功能支援多區域部署端點，以滿足區域資料駐留要求：

| 區域 | 位置 ID | 支援的功能 |
| --- | --- | --- |
| **全域** | `global` | 文字生成、程式碼推論、多模態、圖像生成 |
| **美國** （多區域） | `us` | 文字生成、程式碼推論、多模態 |
| **EU** （多區域） | `eu` | 文字生成、程式碼推論、多模態 |

關於完整的端點規格，請參閱 [Google Cloud 部署端點文件](https://docs.cloud.google.com/gemini-enterprise-agent-platform/resources/locations#global).

## 網路允許清單與 mTLS 端點

「網路允許清單與 mTLS 端點」章節

如果你的組織使用企業防火牆、Proxy 或情境感知存取規則限制對外開發人員流量，請透過 TCP 連接埠將以下端點加入允許清單 `443` 適用於 Antigravity 應用程式、Antigravity CLI (`agy`), 以及 Antigravity IDE 擴充功能：

| 服務與協定 | 允許的主機名稱（TCP 連接埠 443） |
| --- | --- |
| **OAuth、SSO & BYOID / WIF 登入** （標準 HTTPS） | `accounts.google.com`
`oauth2.googleapis.com`
`auth.cloud.google` *(BYOID/WIF)*
`sts.googleapis.com` *(BYOID/WIF)*
`antigravity.google` |
| **AI Developer Tools Orchestration — 全球、美國、歐盟** （標準 HTTPS） | `businessaicode.googleapis.com`
`businessaicode.us.rep.googleapis.com`
`businessaicode.eu.rep.googleapis.com` |
| **AI 開發者工具編排** （雙向 TLS） | `businessaicode.mtls.googleapis.com` |
| **Gemini Platform API — Global、US、EU** （標準 HTTPS） | `aiplatform.googleapis.com`
`*-aiplatform.googleapis.com`
`aiplatform.us.rep.googleapis.com`
`aiplatform.eu.rep.googleapis.com` |
| **Gemini Platform API** （雙向 TLS） | `aiplatform.mtls.googleapis.com` |
| **Discovery Engine — 全球、美國、歐盟** （標準 HTTPS） | `discoveryengine.googleapis.com`
`us-discoveryengine.googleapis.com`
`eu-discoveryengine.googleapis.com` |
| **Discovery Engine — 全球、美國、歐盟** （雙向 TLS） | `discoveryengine.mtls.googleapis.com`
`us-discoveryengine.mtls.googleapis.com`
`eu-discoveryengine.mtls.googleapis.com` |
| **Client Services，設定 & 專案探索** （標準 HTTPS） | `cloudcode-pa.googleapis.com`
`cloudresourcemanager.googleapis.com`
`www.googleapis.com` |
| **App 與 CLI 更新及安裝程式** （標準 HTTPS） | `antigravity-hub-auto-updater-974169037036.us-central1.run.app`
`antigravity-cli-auto-updater-974169037036.us-central1.run.app`
`storage.googleapis.com` （路徑 `/antigravity-public/`) |

## 防止使用個人 Google 帳戶登入

標題為「防止使用個人 Google 帳戶登入」的區段

為 **Gemini 企業版** 和 **Google Cloud 專案** 部署（受 Google Cloud 服務條款規範），Antigravity 會將個人消費者方案工作階段與 Gemini Enterprise 或 Google Cloud 專案工作階段路由至分開的 API 網域。為防止您企業網路或受管理工作站上的使用者使用個人 Google 帳戶或消費者方案，請在您的 DNS 篩選器、企業防火牆或 Proxy 封鎖對消費者端點的外送存取——同時保持 `cloudcode-pa.googleapis.com` 與上方允許的企業端點：

- `daily-cloudcode-pa.googleapis.com`
- `aicode.googleapis.com`

由於此封鎖在網域（DNS 或 TLS SNI）層級運作，因此不需要第 7 層 SSL 攔截網頁 Proxy。對於透過企業 Proxy 或閘道路由流量的組織，請參閱 [為 Antigravity 設定企業閘道](https://docs.cloud.google.com/gemini/enterprise/docs/ai-developer-tools/deploy-enterprise-gateway) 在 Google Cloud 文件中。

## 用於區域端點的 Private Service Connect (PSC)

標題為「Private Service Connect (PSC) for regional endpoints」的章節

當您選取 `us` 或 `eu` 位置時，Antigravity 會連線到多區域端點（`*.<location>.rep.googleapis.com`），例如 `businessaicode.us.rep.googleapis.com` 和 `aiplatform.us.rep.googleapis.com`.

Global Private Google Access VIPs (`private.googleapis.com` 和 `restricted.googleapis.com`) 與全球 Private Service Connect (PSC) 端點為以下項目提供單層萬用字元 TLS 憑證： `*.googleapis.com` 不符合多層級 `*.<location>.rep.googleapis.com` 子網域。若您的網路透過 PSC、Private Google Access 或 VPC Service Controls 私下路由 Google API，位於 `us` 或 `eu` 位置，請完成下列步驟：

1. **建立 PSC 區域端點**: 設定 [Private Service Connect 區域端點](https://docs.cloud.google.com/vpc/docs/access-regional-google-apis-endpoints) 在您的 VPC 中，為您在所選區域使用的每個多區域 API（`businessaicode.<location>.rep.googleapis.com`，與 `aiplatform.<location>.rep.googleapis.com` 當使用隨用隨付計費或 Application Default Credentials 時）。
2. **設定私人的 Cloud DNS 區域**：為每個區域主機名稱建立私人 Cloud DNS 區域（例如， `businessaicode.us.rep.googleapis.com.`) 搭配 `A` 記錄，指向保留的內部區域 PSC IP 位址。
3. **讓全域端點持續透過您的全域端點路由**: 路由 `businessaicode.googleapis.com` 和 `cloudcode-pa.googleapis.com` 透過您的 [全域 PSC 端點](https://docs.cloud.google.com/vpc/docs/configure-private-service-connect-apis) 或 Private Google Access 設定，讓初始授權探索與模型目錄要求能成功。

## 相關頁面

標題為「相關頁面」的章節

管理員控制與安全性

設定 VPC Service Controls（VPC-SC）、稽核記錄與人機協作工具權限。
疑難排解

解決區域 x509 TLS 憑證不相符與連線錯誤。
上一個
模型與混合執行

下一步
疑難排解

您的下載已開始您如何得知我們？請選一個。這有助於我們接觸更多像您一樣的人。感謝您讓我們知道！
