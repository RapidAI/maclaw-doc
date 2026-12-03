<!-- compat-anchors -->
<a id="gui-排障与诊断"></a>

# GUI 疑難排解與診斷

<!-- i18n-switcher -->
> **语言 / Language / 語言 / Хэл:** [简体中文](../../../zh-CN/docs/gui/troubleshooting.md) · [English](../../../en/docs/gui/troubleshooting.md) · [繁體中文](troubleshooting.md) · [Монгол](../../../mn-Cyrl/docs/gui/troubleshooting.md)


[返回首頁](../../README.md) · [GUI 總覽](index.md) · [AI 助手與工作階段](chat.md) · [設定詳解](settings.md) · [FAQ](../common/faq.md)

遇到問題時，優先使用應用程式內建的診斷入口，再按下面的清單排查。

---

<a id="内置诊断工具"></a>

## 內建診斷工具

開啟 **關於** 頁面（功能欄底部系統選單），可以使用九個快捷入口：

| 入口 | 用途 |
| --- | --- |
| **官方網站** | 開啟 <https://www.maclaw.top> |
| **開發者社群** | 開啟 `<HubCenter 地址>/developer` |
| **檢視日誌 / 錯誤日誌** | 讀取 `maclaw.log` 最後 500 行 |
| **記憶健康** | 查看長期記憶狀態 |
| **系統診斷** | 執行環境與元件狀態 |
| **安全事件** | 查看安全稽核記錄 |
| **問題回饋** | 開啟 issue 頁面或產生問題報告 |
| **程式碼儲存庫** | 開啟 <https://github.com/rapidai/maclaw> |

**關於** 頁面還顯示：版本、建置編號、租戶名稱、Hub 註冊名稱、Hub 地址、Hub Center 地址、手機號碼、郵件、機器 ID。疑難排解時提供這些資訊能讓問題更快定位，但**請勿公開機器 ID 與 token 截圖**。

---

<a id="日志文件位置"></a>

## 日誌檔案位置

| 日誌 | 路徑 | 說明 |
| --- | --- | --- |
| 主日誌 | `~/.maclaw/logs/maclaw.log` | 超過 10 MB 輪替為 `maclaw.log.1` |
| 註冊日誌 | `~/.maclaw/logs/registration.log` | 帳號註冊與綁定 |
| 記憶召回日誌 | `~/.maclaw/logs/memory_recall.log` | 需開啟 `memory_recall_log_enabled` |
| Bot 日誌 | `~/.maclaw/logs/bots/<bot-id>.log` | 每個 Bot 一個檔案 |
| 下載日誌 | `~/.maclaw/logs/download.log` | 瀏覽器下載工作 |
| 工具路由日誌 | `~/.maclaw/logs/tool_route.log` | 工具選擇過程 |

- 詳細日誌預設關閉（`log_detail_enabled=false`），疑難排解時可暫時開啟，解決後關閉以減少敏感資訊寫入磁碟。
- 問題報告彈窗支援 `Ctrl + V` 貼上截圖；日誌可打包為 `maclaw_log_<时间戳>.zip`。
- 問題回饋信箱為 `znsoft@163.com`（原始碼中的 `mailto` 設定）。

---

<a id="启动与环境问题"></a>

## 啟動與環境問題

| 症狀 | 排查方向 |
| --- | --- |
| 啟動視窗一直顯示「環境準備中」 | 檢查 Node.js、Git、Python 狀態；必要時調整 `pause_env_check` 後重新啟動 |
| 視窗空白或介面錯亂 | 檢查前端快取標記 `.maclaw-frontend-build.sha256`；清理 WebView2 profile 後重新啟動（清理會遺失本機介面狀態） |
| 更新後介面還是舊的 | 確認執行的是新版本；在 **關於** 頁查看版本與建置編號，必要時執行 **線上更新** |
| 連線埠/執行個體衝突 | 命令列 `maclaw-gui --quit` 關閉已有執行個體再啟動 |
| Linux 找不到 WebKit | 使用與系統版本相符的 AppImage（u2404 / u2604），CI 產物已捆綁 WebKit |

Windows WebView2 使用者資料目錄位於 `%APPDATA%/<品牌 exe 名>`（預設 `MaClaw.exe`）。

---

<a id="模型与网络问题"></a>

## 模型與網路問題

| 症狀 | 排查方向 |
| --- | --- |
| 模型連線失敗 | 在 **設定 → 大型語言模型設定** 點擊 **檢測並儲存**；檢查 URL、模型名稱、API Key |
| 請求逾時 | 檢查 `agent_response_timeout_sec`、`maclaw_llm_timeout_sec` 與網路品質 |
| 公司網路無法存取 | 在 **設定 → 代理設定** 設定代理伺服器，使用 **測試代理** 驗證狀態/延遲/出口 IP |
| 工具路由不合理 | 檢查[程式設計設定](settings.md#编程设置)的 `model_routes`；查看 `tool_route.log` |
| 回覆被截斷 | 檢查 `maclaw_llm_context_length`、最大迭代次數與工作複雜度 |

---

<a id="权限与审批问题"></a>

## 權限與核准問題

| 症狀 | 排查方向 |
| --- | --- |
| 一直彈出目錄越權確認 | 在核准彈窗選擇 **允許該目錄**；或調整工作目錄設定 |
| 想減少確認次數 | 切到 **工作區信任 (Workspace)**；僅在信任的目錄使用 |
| 命令被拒絕 | 查看 **命令確認** 彈窗中的具體命令，確認無破壞性操作後再放行 |
| 誤開完全控制 | 立即切回 **請求授權 (Ask)**，並在 **安全策略** 查看稽核記錄 |

權限模式說明見[AI 助手與工作階段](chat.md#权限模式与审批)。

---

<a id="数据与知识库问题"></a>

## 資料與知識庫問題

| 症狀 | 排查方向 |
| --- | --- |
| 知識庫檢索不到檔案 | 檢查匯入是否完成、來源是否被篩選；查看 **檢索 / 品質** 子頁 |
| 語意搜尋無結果 | 檢查 **AI 模型** 中的嵌入模型設定 |
| Office 檔案解析異常 | 檢查 `office_read_engine`、`office_read_formats`、`office_read_fallback` |
| 記憶沒有生效 | 在 **記憶管理** 查看條目；開啟 `memory_recall_log_enabled` 觀察召回 |
| 想遷移資料 | 使用 **設定 → 遷出與遷入**，透過目前 Hub 租戶遷移 |

---

<a id="什么时候联系管理员"></a>

## 什麼時候聯絡管理員

以下情況通常需要管理員或部署者處理，而不是一般使用者自行改設定：

- Hub / HubCenter 無法存取、註冊審核未通過；
- 帳號沒有租戶、模型服務額度或邀請碼；
- [desktopd](../desktopd/index.md) 節點無法使用、雲端桌面容器啟動失敗；
- [MaClawSrv](../maclawsrv/index.md) 的 `/admin` 初始化、憑證或沙箱策略問題。

---

<a id="提交问题前的检查清单"></a>

## 提交問題前的檢查清單

1. 記錄 **關於** 頁中的版本、建置編號、Hub 地址；
2. 匯出 **錯誤日誌** 或打包 `maclaw_log_*.zip`，並檢查是否含密鑰；
3. 寫下重現步驟、預期結果、實際結果；
4. 說明是否使用了代理伺服器、自訂模型或多租戶環境；
5. 提交至 <https://github.com/rapidai/maclaw/issues/new> 或應用程式內 **問題回饋**。

---

<a id="源码依据"></a>

## 原始碼依據

- [guiapp/frontend/src/components/AboutPanel.tsx](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/guiapp/frontend/src/components/AboutPanel.tsx)
- [guiapp/app_wails_bindings.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/guiapp/app_wails_bindings.go)
- [guiapp/main.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/guiapp/main.go)
- [corelib/paths.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/corelib/paths.go)
