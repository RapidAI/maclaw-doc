<!-- compat-anchors -->
<a id="maclawsrv-配置详解"></a>

# MaClawSrv 設定詳解

<!-- i18n-switcher -->
> **语言 / Language / 語言 / Хэл:** [简体中文](../../../zh-CN/docs/maclawsrv/configuration.md) · [English](../../../en/docs/maclawsrv/configuration.md) · [繁體中文](configuration.md) · [Монгол](../../../mn-Cyrl/docs/maclawsrv/configuration.md)


[返回首頁](../../README.md) · [MaClawSrv 總覽](index.md) · [5 分鐘接入](getting-started.md) · [管理後台](admin.md)

MaClawSrv 有兩層設定：

- **服務級設定**：環境變數，由維運人員設定；
- **使用者設定**：透過 `/api/v1/config` 讀寫，屬於 user 級共用資源。

---

<a id="数据目录与布局"></a>

## 資料目錄與結構

服務資料根由 `MACLAW_DATA_ROOT` 指定，預設 `~/.maclaw_srv`。

```text
<dataRoot>/
  state/                         # 状态与兼容文件
  admin_state.db                 # 管理端状态（SQLite, WAL）
  runtime_rate_limit.db          # 共享限流状态
  tenants/<tenantId>/users/<userId>/
    data/config.json
    config/app_config.json
    instances/<instanceId>/bootstrap.json
    workspace/
  knowledge/knowledge.db
  coding_runtime.db
  logs/maclaw_srv.log
```

> README 中提到的 `state/store.json` 是遷移前的相容配置；目前預設 store backend 是 `sqlite`，新資料庫會匯入舊的 `store.json`。

---

<a id="服务级环境变量"></a>

## 服務級環境變數

| 變數 | 預設值 | 說明 |
| --- | --- | --- |
| `MACLAW_HTTP_ADDR` | `127.0.0.1:18080` | 監聽位址 |
| `MACLAW_DATA_ROOT` | `~/.maclaw_srv` | 資料根目錄 |
| `MACLAW_ADMIN_SECRET` | 無，**必填** | 管理介面 root secret，至少 24 字元 |
| `MACLAW_TOKEN_SECRET` | 無，**必填** | 使用者 token 簽章密鑰，至少 32 字元 |
| `MACLAW_CREDENTIAL_PEPPER` | 空 | 如設定至少 16 字元 |
| `MACLAW_ADMIN_SETUP_TOKEN` | 空 | 僅首次建立 owner 使用，不是 Admin Secret |
| `MACLAW_ALLOW_INSECURE_HTTP` | `false` | 非 loopback 明文 HTTP 開關 |
| `MACLAW_TLS_CERT_FILE` / `MACLAW_TLS_KEY_FILE` | 空 | TLS 憑證與私鑰 |
| `MACLAW_ENABLE_SCHEDULER` | `false` | 一般排程工作總開關 |
| `MACLAW_ADMIN_WEB_DEFAULT_LOCALE` | `zh-CN` | 管理後台預設語言，可選 `en-US` |
| `MACLAW_SANDBOX_MODE` | `auto` | `landlock` / `bwrap` / `nsjail` / `none` |
| `MACLAW_SANDBOX_STRICT` | `false` | 嚴格沙箱 |
| `MACLAW_SANDBOX_INSTALL_POLICY` | `suggest` | 安裝策略 |
| `MACLAW_SANDBOX_REPORT_RETENTION` | `20` | 報告保留數量 |
| `MACLAW_LOG_FILE` | `<dataRoot>/logs/maclaw_srv.log` | 日誌檔案 |
| `MACLAW_RUNTIME_RATE_LIMIT_RATE` | 未設定（關閉） | tokens/s 限流 |
| `MACLAW_RUNTIME_RATE_LIMIT_BURST` | 依設定 | 突發額度 |
| `MACLAW_RUNTIME_RATE_LIMIT_TENANT_LIMIT` | `1024` | 租戶級限流 |
| `MACLAW_HUB_URL` | 空 | 模型下載映像檔相關 |
| `MACLAW_DISABLE_MODEL_DOWNLOADS` | 空 | 停用模型下載 |
| `MACLAW_EMBEDDING_MODEL_PATH` / `_DISABLED` | 空 | 嵌入模型 |
| `MACLAW_MODEL_MIRROR_URLS` | 空 | 模型映像檔來源 |
| `MACLAW_MODEL_SERVICE_SOCKET` / `_TIMEOUT_SEC` / `MACLAW_MODEL_IDLE_UNLOAD_SEC` | 依設定 | 本機 `model-serve` |
| `MACLAW_KNOWLEDGE_MAX_FILE_SIZE` | 依設定 | 知識檔案大小上限 |

> 安全變數禁止使用開發預設值；部署指令碼會產生隨機密鑰寫入 `.env`（權限 600）。

---

<a id="用户配置用户级共享"></a>

## 使用者設定（使用者級共用）

透過 `/api/v1/config/schema` 取得完整 schema（`schema_version=maclaw.app-config/v1`）。常用鍵：

| 鍵 | 用途 |
| --- | --- |
| `maclaw_llm_url` / `maclaw_llm_key` / `maclaw_llm_model` | 上游模型 URL、密鑰、模型名稱 |
| `maclaw_llm_protocol` | 上游協定，如 `openai` / `anthropic` |
| `maclaw_llm_context_length` / `maclaw_llm_timeout_sec` | 上下文長度與逾時 |
| `maclaw_llm_providers` / `maclaw_llm_current_provider` | 多服務提供者與目前選擇 |
| `maclaw_agent_max_iterations` / `subagent_concurrency` | Agent 迭代與並行 |
| `web_search_providers` | 連網搜尋提供者 |
| `default_proxy_*` | 代理設定 |
| `mcp_servers` / `local_mcp_servers` / `ssh_hosts` | MCP 與 SSH 主機 |
| `skill_hub_urls` | 技能市集位址 |
| `vector_search_enabled` | 向量檢索，預設開啟 |
| `asr_enabled` / `tts_enabled` / `tts_voice_id` | 語音辨識與合成 |
| `knowledge_vision_llm` | 知識庫視覺模型 |
| `model_routes` | 模型路由 |
| `daily_llm_budget_usd` | 每日預算 |
| `moa` | MoA 黏性預設 |
| `language` / `ui_mode` | 語言與介面模式 |
| `security_policy_mode` | 安全策略模式 |
| `semantic_tool_scope_routing` | 語意工具範圍路由 |

預設值以 schema 為準；原始碼中明確預設開啟的包括 `vector_search_enabled`、`asr_enabled`、`tts_enabled`、`ocr_enabled`、`knowledge_auto_recall_enabled`、`computer_use_enabled`、`shared_agent_loop_enabled`。OCR 層級預設 `small`。

---

<a id="token-与凭证"></a>

## Token 與憑證

- 使用者憑證透過管理 API 建立，包含 `api_key` / `api_secret`；
- `api_secret` 只在建立回應中回傳一次，請立即儲存；
- 支援 rotate-secret / rotate-key、設定 `expires_at`；
- 可按 `status/expired/expiring` 篩選，到期警示視窗預設 7 天、最大 365 天；
- 使用者 token TTL 12 小時；Web access token 滑動 15 分鐘，launch token 2 分鐘。

---

<a id="数据库与依赖"></a>

## 資料庫與相依套件

- SQLite（`modernc.org/sqlite`），無 Redis 相依；
- 已見資料庫：`admin_state.db`、`runtime_rate_limit.db`、`knowledge/knowledge.db`、`coding_runtime.db`；
- 其他狀態檔案：`scheduled_tasks.json`、`desktop-bot-specs.json`、`database_audit.jsonl`、`skill_source_control.json` 等。

---

<a id="部署脚本相关变量"></a>

## 部署指令碼相關變數

`deploy_maclawsrv.cmd [hub|mypapers|maclaw]` 可覆蓋：

| 變數 | 說明 |
| --- | --- |
| `REMOTE_HOST` / `REMOTE_PORT` / `REMOTE_USER` / `REMOTE_PASS` / `HOSTKEY` | 目標主機 |
| `MACLAWSRV_DEPLOY_DIR` | 部署目錄，預設 `/data/soft/maclaw_srv` |
| `MACLAWSRV_BIND_ADDR` | 預設 `:18080` |
| `MACLAW_ALLOW_INSECURE_HTTP` | 指令碼預設可能為 true，正式環境建議 false + TLS |
| `MACLAW_ENABLE_SCHEDULER` | 是否啟用排程器 |
| `MACLAW_ADMIN_WEB_DEFAULT_LOCALE` | 後台語言 |

指令碼會註冊 systemd 服務 `maclawsrv.service`（`Restart=always`、`RestartSec=3`），無 systemd 時回退 `start.sh`。

---

<a id="源码依据"></a>

## 原始碼依據

- [MaClawSrv/main.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/MaClawSrv/main.go)
- [MaClawSrv/admin_service_config.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/MaClawSrv/admin_service_config.go)
- [corelib/config/app_config_schema.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/corelib/config/app_config_schema.go)
- [deploy_maclawsrv.cmd](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/deploy_maclawsrv.cmd)
