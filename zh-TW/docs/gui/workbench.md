<!-- compat-anchors -->
<a id="工作台扩展功能"></a>

# 工作台擴充功能

<!-- i18n-switcher -->
> **语言 / Language / 語言 / Хэл:** [简体中文](../../../zh-CN/docs/gui/workbench.md) · [English](../../../en/docs/gui/workbench.md) · [繁體中文](workbench.md) · [Монгол](../../../mn-Cyrl/docs/gui/workbench.md)


[返回首頁](../../README.md) · [GUI 總覽](index.md) · [AI 助手與工作階段](chat.md) · [設定詳解](settings.md)

除了對話，GUI 還提供工作、工作流程、技能、連接器、知識庫等模組。它們是功能欄 **專業功能**、**擴充**、**資料庫**、**連接** 選單後面的頁面。

---

<a id="任务监控"></a>

## 工作監控

入口：功能欄 **工作**。

工作監控包含四個標籤：

| 標籤 | 用途 |
| --- | --- |
| **背景** | 查看正在執行或已完成的背景工作 |
| **排程工作** | 建立、暫停、恢復、立即觸發、刪除定時工作 |
| **直通工作** | 使用 `/run` 直通命令範本；即使大型語言模型不可用也可回傳輸出 |
| **Bot 工作** | 查看 Bot 產生的工作 |

適合情境：每天定時產生報表、批次處理檔案、讓工作在背景執行完成後查看結果。

---

<a id="工作流"></a>

## 工作流程

入口：**專業功能 → 工作流程**。

工作流程頁面可以搜尋範本，並跳回 AI 助手新建工作。每個工作流程通常依「需求確認 → 方案設計 → 分步執行」推進，關鍵階段會等待你確認。

內建範本涵蓋商業計畫、競品分析、合約審查、論文寫作、專利申請、PPT 設計、程式設計專案、維運變更等情境。具體範本數量與可見性隨版本變化。

---

<a id="技能"></a>

## 技能

入口：**擴充 → 技能**。

技能（Skill）就像幫 AI 裝 App：安裝後 Agent 獲得新的工作能力。

常見操作：

- 在 **我的技能** 中查看已安裝技能，啟用/停用、編輯、備份；
- 在 **能力市集** 搜尋並安裝技能；
- **新建 Skill**：依技能定義撰寫步驟與參數；
- 使用匯入/匯出、批次修復/最佳化、經驗稽核等管理工具（視版本可見）。

原始碼內建技能包括：合約審查（`contract-review`）、文件脫敏（`doc-redact`）、PDF/Word 處理、PPT 產生、表格分析等。

> 技能與 MCP 的區別：技能更像「教 Agent 做一類事的操作說明」，MCP 更像「把外部系統能力接進來」。兩者都可在[設定](settings.md)中管理。

---

<a id="mcp"></a>

## MCP

入口：**擴充 → 連接器（MCP）**。

MCP 頁面有三個標籤：

| 標籤 | 用途 |
| --- | --- |
| **本機 (Stdio)** | 新增本機程序型 MCP Server |
| **遠端 (HTTP)** | 新增 HTTP 型 MCP Server |
| **能力市集** | 探索並安裝現成的連接器 |

常用操作：

1. 點擊 **+ 新增** 或 **註冊 MCP Server**，填寫名稱、啟動命令或 URL；
2. 設定驗證方式：`none`、`api_key`、`bearer`，可新增自訂 Header；
3. 使用 **匯入 JSON** 批次匯入已有設定；
4. 啟用/停用、設定自動啟動、執行健康檢查；
5. 在對話中直接呼叫連接器提供的工具。

> 遠端 MCP 的健康檢查週期與逾時可在設定中調整；新增 MCP 會在下次工具呼叫時生效。

---

<a id="插件"></a>

## 外掛

入口：**擴充 → 外掛**。

外掛頁面用於安裝與管理擴充包，具體可用項目取決於版本與授權。看不到該入口時，表示 `plugins_enabled` 未開啟。

---

<a id="小程序"></a>

## 小程式

入口：功能欄 **小程式**。

可以瀏覽、開啟小程式；入口是否顯示由設定中的 `show_app_entry` 控制。相關手冊可從 Hub 的 `/maclaw-app-manual` 頁面開啟。

---

<a id="知识库"></a>

## 知識庫

入口：**資料庫 → 知識庫**（開啟設定頁的知識庫標籤）。

知識庫是 Agent 的「外腦」。設定頁內的子頁面包括：**總覽**、**匯入**、**匯出**、**同步**、**企業數位資產**、**檢索**、**來源**、**監控**、**品質**。

常見用法：

1. 在 **匯入** 中選擇文字、URL、目錄或檔案上傳；
2. 建立文集、標記標籤，便於依來源檢索；
3. 在 **檢索** 中依關鍵字、來源、標籤篩選；
4. 設定監控資料夾，讓新增文件自動進入知識庫；
5. 使用分享與加密同步，在裝置/租戶之間遷移知識；
6. 在 **品質** 中查看重複卡片、敏感內容與品質評分。

知識庫與長期記憶的分工請見[元件關係](../concepts.md#知识库与记忆有什么区别)。

---

<a id="资料库--云盘与伴读"></a>

## 資料庫 / 雲端硬碟與伴讀

入口：**資料庫 → 雲端硬碟/文件**。

資料庫頁面用於管理文件。開啟 PDF/Word/PPT 時可以使用 **伴讀** 視窗：拖入檔案、做註解、與 AI 圍繞文件對話。

---

<a id="bot--数字员工--专家"></a>

## Bot / 數位員工 / 專家

| 入口 | 說明 |
| --- | --- |
| **數位員工** | AI 驅動的虛擬職位；可綁定知識、IM 與工具，依角色執行工作 |
| **Bot**（條件顯示） | 桌面 Bot 工作區，管理 Bot、技能目錄、編組與共享產出頁 |
| **專業功能 → AI 專家** | 論文潤飾、論文翻譯、PPT 製作等專家策略；支援自訂專家包 |

相關設定標籤：**機器人技能目錄**、**智慧體編組**、**共享產出頁**、**數位員工**，請見[設定詳解](settings.md#集成与接入)。

---

<a id="连接集成"></a>

## 連接整合

入口：**連接**（快顯選單）或 **設定 → IM / 電子郵件 / GitHub & GitLab / 硬體接入**。

| 整合 | 能做什麼 |
| --- | --- |
| **IM** | 綁定微信、QQ 機器人、Telegram、飛書/企微/釘釘等閘道；手機發訊息指揮 MaClaw |
| **電子郵件** | 設定收件與寄件帳號，讓 Agent 處理郵件 |
| **GitHub & GitLab** | 連接帳號（支援自建 GitLab），用於技能搜尋、更新偵測、程式碼複製 |
| **硬體** | 配對與管理硬體裝置，例如 ClawMate / ESP32 類裝置 |

第三方裝置閘道預設監聽 `127.0.0.1:18777`，供 IoT / 自研用戶端接入；請勿將它直接暴露到公開網路。

---

<a id="关于页快捷入口"></a>

## 關於頁快捷入口

在 **關於** 頁面可以快速存取：

- 官方網站、開發者社群、程式碼儲存庫、問題回饋；
- 檢視日誌、系統診斷、記憶健康、安全事件、錯誤日誌；
- 註冊/清除註冊、修改綁定聯絡方式、產生行動裝置登入 QR Code；
- 線上更新與故障報告。

診斷方法詳見 [GUI 疑難排解](troubleshooting.md)。

---

<a id="源码依据"></a>

## 原始碼依據

- [guiapp/frontend/src/components/remote/RemoteSessionList.tsx](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/guiapp/frontend/src/components/remote/RemoteSessionList.tsx)
- [guiapp/frontend/src/components/pages/WorkflowsPage.tsx](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/guiapp/frontend/src/components/pages/WorkflowsPage.tsx)
- [guiapp/frontend/src/components/remote/SkillsManagementPanelView.tsx](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/guiapp/frontend/src/components/remote/SkillsManagementPanelView.tsx)
- [guiapp/frontend/src/components/remote/MCPManagementPanel.tsx](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/guiapp/frontend/src/components/remote/MCPManagementPanel.tsx)
- [guiapp/frontend/src/components/settings/KnowledgeSettingsPanel.tsx](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/guiapp/frontend/src/components/settings/KnowledgeSettingsPanel.tsx)
- [guiapp/frontend/src/components/AboutPanel.tsx](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/guiapp/frontend/src/components/AboutPanel.tsx)
