Zed - IDE 擴充功能
ide
IDE 擴充功能
開始使用
Zed - IDE 擴充功能 IDE 擴充功能 開始使用
IDE 擴充功能
# Zed

「Zed」章節

Antigravity 直接整合至 **Zed** 編輯器，在原生 Rust 驅動的工作流程中實現高效能、代理式編輯。

---

## 先決條件

「前置條件」章節

安裝擴充功能前，請確認符合下列必要條件：

- **Zed**：macOS 或 Linux 上的 0.140.0 版或更新版本。
- **Antigravity 權利**：任何 Antigravity 方案（含免費方案）的 Google 帳戶，或 **Gemini 企業版**.

---

## 安裝與設定

「安裝與設定」章節

完成下列步驟以在 Zed 中安裝 Antigravity：

1. 開啟 Zed。
2. 開啟指令面板（Cmd + Shift + P 於 macOS， Ctrl + Shift + P 於 Linux 與 Windows）。
3. 輸入 `agent: open settings` 並按下 Enter.
4. 導覽至 **外部代理** > **新增** > **從註冊表安裝**.
5. 搜尋 **Antigravity**.
6. 按一下 **安裝**.
7. 開啟 **代理面板**，按一下 **+**，選擇 **Antigravity** 下方 **外部代理**，並在提示時使用你的 Google 帳號或以下方式登入 **Gemini 企業版** 憑證。

![Zed 中的 Antigravity](/assets/image/blog/zed-extension-marketplace.png)

---

## 權限與檔案存取

標題為“權限與檔案存取”的章節

Zed 中的 Antigravity 使用 Antigravity CLI 權限模型，控制代理可存取哪些檔案、目錄與工具。

若要設定允許／拒絕規則或限制敏感檔案的存取，請參閱 [權限](/docs/permissions?tab=cli).

---

## 後續步驟

「後續步驟」章節

- **[代理用戶端通訊協定 (ACP)](/docs/ide/extensions/acp)**：深入了解 ACP 工作階段、掛鉤、旗標、自訂 `agy acp` 設定與疑難排解。
- **[掛鉤](/docs/hooks?tab=cli)**：在工具呼叫、模型叫用與回合之前或之後執行自訂指令碼。
- **[Gemini 企業版](/docs/enterprise)**：設定企業登入、授權選取與治理。

上一個
Android Studio

下一步
Xcode

您的下載已開始您如何得知我們？請選一個。這有助於我們接觸更多像您一樣的人。感謝您讓我們知道！
