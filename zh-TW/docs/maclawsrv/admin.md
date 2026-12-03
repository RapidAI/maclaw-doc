<!-- compat-anchors -->
<a id="maclawsrv-管理后台管理员"></a>

# MaClawSrv 管理後台（管理員）

<!-- i18n-switcher -->
> **语言 / Language / 語言 / Хэл:** [简体中文](../../../zh-CN/docs/maclawsrv/admin.md) · [English](../../../en/docs/maclawsrv/admin.md) · [繁體中文](admin.md) · [Монгол](../../../mn-Cyrl/docs/maclawsrv/admin.md)


[返回首頁](../../README.md) · [MaClawSrv 總覽](index.md) · [設定詳解](configuration.md) · [疑難排解](troubleshooting.md)

> **管理員 / 維運章節。** 本文對應 `<服务地址>/admin` 與 `/api/v1/admin/*`。

---

<a id="首次初始化与登录"></a>

## 首次初始化與登入

1. 查詢狀態：`GET /api/v1/admin/bootstrap/status`；
2. 首次初始化：`POST /api/v1/admin/bootstrap/initialize`；
   - 建立 `role=owner` 的帳號；
   - 密碼最短 10 位，以 bcrypt 儲存；
   - 若設定了 `MACLAW_ADMIN_SETUP_TOKEN`，初始化時需要提供；
3. 登入方式：
   - owner / operator 帳號密碼：`POST /api/v1/admin/auth/login`；
   - 或請求標頭 `X-MaClaw-Admin-Secret: <MACLAW_ADMIN_SECRET>`（root secret，用於自動化/應急，不是使用者密碼）。

`reveal-admin-secret` 需要 owner 工作階段重新輸入密碼，並記錄稽核。

---

<a id="web-管理后台栏目"></a>

## Web 管理後台欄目

`overview`、`sandbox`、`logs`、`config`、`clientConfig`、`aiModels`、`tenants`、`accounts`、`knowledge`、`database`、`ops`。

| 欄目 | 常見操作 |
| --- | --- |
| **overview** | 總覽、Dashboard、Insights、警示 |
| **tenants / accounts** | 租戶與使用者 CRUD、暫停/恢復、刪除檢查與退休計畫 |
| **config / clientConfig / aiModels** | 服務設定、客戶端設定、AI 模型 |
| **knowledge / database** | 知識庫、資料庫核准與稽核 |
| **sandbox** | 沙箱模式、安裝策略、報告 |
| **logs / ops** | 日誌搜尋/tail/download/rotate、執行階段狀態、支援套件、排程工作 |

---

<a id="租户用户与凭证"></a>

## 租戶、使用者與憑證

<a id="租户与用户"></a>

### 租戶與使用者

- 建立租戶、設定狀態與歸屬；
- 在租戶下建立使用者；
- 暫停/恢復使用者；
- 刪除前執行 delete-check，查看 retire-plan；
- 匯出/匯入管理資料。

<a id="凭证"></a>

### 憑證

- 服務端產生 `api_key` / `api_secret`；
- `api_secret` 只在建立時完整顯示；
- 支援 rotate-secret / rotate-key；
- 可設定 `expires_at`，依狀態篩選；
- 到期警示視窗預設 7 天，最大 365 天。

> 憑證屬於使用者，不屬於 Instance。輪替後記得同步更新所有呼叫方。

---

<a id="审计日志与诊断"></a>

## 稽核、日誌與診斷

| 功能 | 端點 / 位置 |
| --- | --- |
| 稽核事件 | `GET /api/v1/admin/audit-events`，支援 `resource_id`、`actor_type`、`since/until` |
| 日誌來源與搜尋 | `/api/v1/admin/logs/*` |
| 支援套件 | `GET /api/v1/admin/support-bundle?download=true`（去識別化） |
| 就緒檢查 | `GET /api/v1/admin/system/readiness` |
| 執行階段診斷 | `/api/v1/admin/runtime/status|goroutines|profiles/{name}|gc` |
| 指標 | `GET /metrics` |
| 排程工作 | `/api/v1/admin/scheduler/tasks` CRUD + trigger / pause / resume |

命令列唯讀桌面事件：

```sh
maclawsrv runs list
maclawsrv runs tail
maclawsrv runs failures
maclawsrv runs find <关键词>
```

---

<a id="沙箱与审批"></a>

## 沙箱與核准

- 沙箱模式：`landlock` / `bwrap` / `nsjail` / `none`，預設 `auto`；
- 本機 bash 預設關閉，需要 trusted-single-user 條件；
- SSH / SSH 檔案傳輸需要明確開啟；
- 資料庫寫入核准：`POST /api/v1/admin/database/approvals`，一次性、指紋綁定，僅 owner；
- MCP / Skill 動態能力發布需要 owner 且 `confirm=true`；
- 桌面發布需在訊息中明確預授權，否則回傳 `request_takeover`。

---

<a id="能力管理"></a>

## 能力管理

| 能力 | 管理內容 |
| --- | --- |
| Skill | 搜尋、安裝、匯入/匯出、校驗、改進、上傳、刪除；作用域 global / tenant / user |
| MCP | server CRUD、start/stop、健康檢查、工具列表；非同步操作用 `async=true` + `Idempotency-Key` |
| 知識 | 匯入、搜尋、匯出、存取範圍；企業知識庫可從 Hub 同步 |
| IM / 裝置 | 微信/QQ Bot 掃碼綁定、狀態/重新啟動、IM 稽核與 CSV 匯出、裝置配對 |
| 雲端 Agent | `/api/v1/cloud-agents/{id}` CRUD/control/stop/resume/llm/git |
| 平台介面 | `/api/platform/*`：虛擬員工、source-user 助手執行個體/知識/設定連結、同步工作 |

非同步工作：`GET /api/v1/jobs`、`GET /api/v1/jobs/{jobId}`、`POST .../cancel`、`DELETE ...`。

---

<a id="api-分组速查"></a>

## API 分組速查

| 分組 | 端點範例 |
| --- | --- |
| 系統 | `/health`、`/livez`、`/readyz`、`/version`、`/metrics`、`/openapi.json` |
| 驗證 | `/api/v1/auth/token`、`/api/v1/me` |
| 使用者設定 | `/api/v1/config/schema`、`/api/v1/config` |
| Runtime | `/api/v1/instances/*`、`sessions/*`、`messages`、`runs/*` |
| 能力 | `/api/v1/skills/*`、`/api/v1/mcp/*` |
| 管理 | `/api/v1/admin/*` |
| 平台 | `/api/platform/*`、`/api/v1/cloud-agents/*` |
| 閘道 | `/api/im-gateway/v1/*`、`/api/device-gateway/v1/*` |

---

<a id="已知缺口不要当作现有功能"></a>

## 已知缺口（請勿視為現有功能）

原始碼文件明確列出：完整 API key 重發/過期策略、服務級 webhook/事件訂閱（目前只有 run SSE）、更豐富指標/警示面板、熱門/超額/不活躍租戶分析、軟刪除/回收桶、跨環境遷移等仍在規劃中。知識庫的**圖片對圖片檢索**在設定共用多模態編碼器前不可用。

詳見[文件範圍與原始碼依據](../common/source-and-status.md)。

---

<a id="源码依据"></a>

## 原始碼依據

- [MaClawSrv/admin_web/app.js](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/MaClawSrv/admin_web/app.js)
- [MaClawSrv/admin_auth.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/MaClawSrv/admin_auth.go)
- [MaClawSrv/http_routes_admin.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/MaClawSrv/http_routes_admin.go)
- [MaClawSrv/GAP_ANALYSIS.md](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/MaClawSrv/GAP_ANALYSIS.md)
