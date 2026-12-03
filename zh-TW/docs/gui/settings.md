<!-- compat-anchors -->
<a id="gui-设置详解"></a>

# GUI 設定詳解

<!-- i18n-switcher -->
> **语言 / Language / 語言 / Хэл:** [简体中文](../../../zh-CN/docs/gui/settings.md) · [English](../../../en/docs/gui/settings.md) · [繁體中文](settings.md) · [Монгол](../../../mn-Cyrl/docs/gui/settings.md)


[返回首頁](../../README.md) · [GUI 總覽](index.md) · [AI 助手與工作階段](chat.md) · [疑難排解](troubleshooting.md)

本文按介面分組解釋 **設定** 頁的每個標籤、常見設定鍵與預設值。修改後一般點擊頁面內的 **儲存** 或 **檢測並儲存** 生效；部分開關需要重新啟動應用程式。

---

<a id="设置页总览"></a>

## 設定頁總覽

入口：功能欄 **設定**。設定頁左側分為 5 組，共 30 個內容標籤。

| 分組 | 標籤 |
| --- | --- |
| **基礎設定** | 一般設定、代理設定、UI 設定、寵物、程式設計設定、LaTeX、PPT 風格、PDF 風格 |
| **AI 與模型** | 搜尋引擎、大型語言模型設定、快取服務、AI 模型 |
| **資料與記憶** | 記憶管理、機器人技能目錄、智慧體編組、共享產出頁、知識庫、MIS數據、遷出與遷入 |
| **系統** | 服務兌換、Token 銀行、安全策略、系統、資產管理 |
| **整合與接入** | 數位員工、IM、電子郵件、GitHub & GitLab、雲端 Agent、硬體接入 |

> 部分標籤受授權/功能門控影響：未獲得 Hub 桌面 Bot 權限時，**機器人技能目錄**、**智慧體編組**、**共享產出頁** 可能隱藏；未設定 Hub 租戶時 **雲端 Agent** 可能隱藏。

---

<a id="配置存储位置"></a>

## 設定儲存位置

| 內容 | 位置 |
| --- | --- |
| 主設定 | `~/.maclaw/config.json` |
| 鍵值儲存 | `~/.maclaw/config.db`（SQLite） |
| 日誌 | `~/.maclaw/logs/maclaw.log`，超過 10 MB 輪替為 `maclaw.log.1` |
| 註冊日誌 | `~/.maclaw/logs/registration.log` |
| 工作目錄 | 預設 `~/.maclaw/workspace`，可用 `working_directory` 修改 |
| 資料基準目錄 | `data_dir` 可改變日誌/資料/工作目錄基準；`config.db` 始終在 `~/.maclaw` |
| 介面收合狀態 | 瀏覽器本機儲存：`maclaw:nav-rail-collapsed.v1`、`maclaw:task-pane-collapsed.v1` |

---

<a id="基础设置"></a>

## 基礎設定

<a id="通用设置"></a>

### 一般設定

| 設定鍵 | 預設值 | 作用 |
| --- | --- | --- |
| `language` | 依安裝 | 介面語言：`English`、`简体中文`、`繁體中文`、`Монгол` |
| `show_app_entry` | 開啟 | 顯示 **小程式** 入口 |
| `show_workflow_entry` | 開啟 | 顯示 **工作流程** 入口 |
| `show_utilities_entry` | 開啟 | 顯示 **專業功能** 入口 |
| `survey_enabled` | 開啟 | 啟用問卷 IM 攔截 |
| `recent_task_count` | `5` | 最近工作數量，範圍 0–50；`0` 為隱藏 |
| `working_directory` | 空 → `~/.maclaw/workspace` | Agent 預設工作目錄 |
| `office_read_engine` | `officeread` | Office 文件解析引擎，可選 `legacy` / `dual` / `officeread` |
| `office_read_formats` | 全部 6 種 | `ppt`、`doc`、`xls`、`docx`、`xlsx`、`pptx` |
| `office_read_fallback` | 開啟 | 主引擎失敗時回退 |
| `office_read_emit_markdown` | 關閉 | 是否輸出 Markdown |
| `tray_task_completion_notify` | 開啟 | 工作完成時托盤氣泡通知 |
| `skill_evolution_enabled` | 關閉 | 技能自動進化 |
| `llm_trajectory_logging` | 關閉 | 記錄 LLM 軌跡，疑難排解時再開啟 |
| `log_detail_enabled` | 關閉 | 開啟後記錄詳細日誌；關閉只保留錯誤日誌 |
| `memory_recall_log_enabled` | 關閉 | 記錄記憶召回過程 |
| `gossip_auto_publish` | 開啟 | 自動發布至社群廣場 |
| `show_hub_ranking` | 開啟 | 顯示 Hub 排名入口 |
| `show_ai_trace_entry` | 關閉 | 顯示 AI 追蹤入口 |
| `show_token_usage` | 關閉 | 顯示 Token 用量 |
| `pause_env_check` | 關閉 | 進階項中暫停啟動環境檢查 |

> 原始碼中不少開關的預設值邏輯是「未明確設為 `false` 即為開啟」。如果你在舊設定裡看不到這些鍵，按「開啟」理解即可。

<a id="代理设置"></a>

### 代理設定

| 設定鍵 | 說明 |
| --- | --- |
| `default_proxy_enabled` | 是否啟用全域代理 |
| `default_proxy_protocol` | `http` / `https` / `socks5`，預設 `http` |
| `default_proxy_host` / `default_proxy_port` | 代理伺服器主機與連線埠 |
| `default_proxy_username` / `default_proxy_password` | 選用驗證資訊 |
| `default_proxy_bypass` | 略過代理伺服器的位址清單 |
| `default_proxy_scope_maclaw` / `default_proxy_scope_agent` | 是否分別作用於 MaClaw 自身與 Agent 子程序 |

頁面提供 **測試代理** 與 **儲存** 按鈕；測試會回傳 HTTP 狀態、延遲與出口 IP。代理伺服器密碼屬於敏感資訊，分享截圖前請先打馬賽克。

<a id="ui-配置"></a>

### UI 設定

| 設定鍵 | 預設值 / 範圍 | 作用 |
| --- | --- | --- |
| `ui_zoom_factor` | `0`（自動），可設 `0.5`–`2.0` | 介面縮放 |
| `chat_font_size` | `14`，範圍 `12`–`24` | 對話字型大小 |
| `chat_font_family` / `coding_font_family` | 依系統 | 對話/程式碼字型 |
| `chat_bubbles_enabled` | 開啟 | 氣泡式對話 |
| `preview_auto_open` | 開啟 | 自動開啟結果預覽 |
| `aiDarkSchemeId` / `aiLightSchemeId` | 依主題 | 深色/淺色配色配置 |

<a id="编程设置"></a>

### 程式設計設定

| 設定鍵 | 作用 |
| --- | --- |
| `coding_quality_gate_enabled` | 編碼品質關卡 |
| `acp_host_enabled` / `acp_host_mirror_ui` | ACP 主機與介面鏡像 |
| `coding_route_pref` | 編碼工作優先路由 |
| `model_routes` | 依情境指定模型路由 |
| `coding_checkpoint_sidecar_max_mb` | 編碼檢查點大小上限 |
| `llm_prompt_cache` | 提示詞快取 |

**寵物**、**LaTeX**、**PPT 風格**、**PDF 風格** 分別用於桌面寵物形象、LaTeX 編譯環境、簡報與 PDF 版面風格，依介面提示選擇即可。

---

<a id="ai-与模型类"></a>

## AI 與模型類

<a id="大模型配置"></a>

### 大型語言模型設定

主要欄位：

| 欄位 | 說明 |
| --- | --- |
| **助手服務提供者** | 目前 Agent 使用的 LLM 服務提供者 |
| **服務提供者管理** | 新增、編輯、刪除服務提供者 |
| **MaClaw 官方** | 使用官方提供的通道 |
| **檢測並儲存** | 測試連通性後儲存 |
| **OAuth/SSO 登入** | 支援的服務提供者一鍵登入 |
| **API 協定** | 如 `openai` 相容協定等 |
| **模型名稱** | 實際呼叫的模型 ID |
| **連線設定** | URL、Key、逾時等 |
| **Agent 執行調校** | 迭代次數、並行等執行參數 |

側邊欄還提供服務提供者/模型快速切換。設定不生效時先用 **檢測並儲存**，再查看[代理設定](#代理设置)與[日誌疑難排解](troubleshooting.md)。

<a id="缓存服务--ai-模型"></a>

### 快取服務 / AI 模型

- **快取服務**：對 OpenAI 相容 LLM 請求做本機快取，降低重複請求成本。
- **AI 模型**：向量搜尋與嵌入模型管理；影響知識庫語意檢索。圖片對圖片檢索需要共用多模態編碼器，未設定時不可用。
- **搜尋引擎**：設定連網搜尋提供者。

---

<a id="数据与记忆类"></a>

## 資料與記憶類

<a id="记忆管理"></a>

### 記憶管理

查看、編輯、管理長期記憶。常見操作：

- 置頂重要記憶，使其不被自動淘汰；
- 封存不常用記憶；
- 使用 LLM 驅動的去重、語意合併與壓縮；
- 基於 LRU 的垃圾回收；自我認知類記憶不會被淘汰。

記憶檢索綜合時效性、重要性與相關性；開啟 `memory_recall_log_enabled` 可記錄召回過程用於疑難排解。

<a id="知识库"></a>

### 知識庫

九個子頁面：**總覽 / 匯入 / 匯出 / 同步 / 企業數位資產 / 檢索 / 來源 / 監控 / 品質**。詳細使用方法見[工作台擴充功能](workbench.md#知识库)。

<a id="mis数据--迁出与迁入"></a>

### MIS數據 / 遷出與遷入

- **MIS數據**：連接企業結構化資料服務；透過 Agent 業務操作而非裸 SQL 存取資料。
- **遷出與遷入**：透過目前 Hub 租戶遷移記憶與本機知識庫。

**機器人技能目錄**、**智慧體編組**、**共享產出頁** 與 Bot/數位員工協作相關，請見[工作台擴充功能](workbench.md#bot--数字员工--专家)。

---

<a id="系统类"></a>

## 系統類

<a id="安全策略"></a>

### 安全策略

用於設定安全策略模式與查看稽核日誌。與此直接相關的對話權限模式見[AI 助手與工作階段](chat.md#权限模式与审批)。

> **完全控制** 會放寬檔案、命令與網際網路存取的確認，切換時需勾選三項風險確認。正式環境或共用電腦上建議保持 **請求授權**。

<a id="系统"></a>

### 系統

| 設定鍵 | 預設值 / 範圍 | 作用 |
| --- | --- | --- |
| `heartbeat_interval_sec` | 依版本 | 心跳間隔 |
| `screen_dim_timeout_min` | 依版本 | 熄螢幕逾時 |
| `agent_response_timeout_sec` | `600`（240–600） | Agent 回應逾時 |
| `skill_runner_timeout_sec` | `600`（240–14400） | 技能執行逾時 |
| `maclaw_llm_timeout_sec` | `600` | LLM 呼叫逾時 |
| `workstation_mode` | 依版本 | 工作站模式 |
| `audio_input_device_id` / `audio_output_device_id` | 依系統 | 音訊裝置 |
| `data_dir` | 空 | 資料基準目錄 |
| `system_cleanup` | — | 系統清理入口 |

**服務兌換** 用於查看 Credits 並兌換服務碼；**Token 銀行** 可存入服務提供者 Token 額度換取點數；**資產管理** 查看餘額、消費、儲值與兌換卡。

---

<a id="集成与接入"></a>

## 整合與接入

| 標籤 | 用途 |
| --- | --- |
| **數位員工** | 常用數位員工管理 |
| **IM** | QQ 機器人、Telegram Bot、微信等通道設定 |
| **電子郵件** | 收件/寄件帳號 |
| **GitHub & GitLab** | 帳號連接，用於技能搜尋、更新偵測、程式碼複製 |
| **雲端 Agent** | 選擇公有/私有 MaClawSrv，安裝自己的服務 |
| **硬體接入** | 配對硬體裝置 |

這些頁面的具體使用流程見[連接整合](workbench.md#连接集成)。

---

<a id="源码依据"></a>

## 原始碼依據

- [guiapp/frontend/src/config/settingsTabs.ts](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/guiapp/frontend/src/config/settingsTabs.ts)
- [guiapp/frontend/src/components/settings/GeneralSettingsPanel.tsx](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/guiapp/frontend/src/components/settings/GeneralSettingsPanel.tsx)
- [guiapp/frontend/src/components/settings/ProxySettingsPanel.tsx](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/guiapp/frontend/src/components/settings/ProxySettingsPanel.tsx)
- [guiapp/frontend/src/components/settings/UISettingsPanel.tsx](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/guiapp/frontend/src/components/settings/UISettingsPanel.tsx)
- [guiapp/frontend/src/components/settings/SystemSettingsPanel.tsx](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/guiapp/frontend/src/components/settings/SystemSettingsPanel.tsx)
- [corelib/app_config.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/corelib/app_config.go)
