<!-- compat-anchors -->
<a id="maclawsrv-5-分钟接入"></a>

# MaClawSrv 5 分鐘接入

<!-- i18n-switcher -->
> **语言 / Language / 語言 / Хэл:** [简体中文](../../../zh-CN/docs/maclawsrv/getting-started.md) · [English](../../../en/docs/maclawsrv/getting-started.md) · [繁體中文](getting-started.md) · [Монгол](../../../mn-Cyrl/docs/maclawsrv/getting-started.md)


[返回首頁](../../README.md) · [MaClawSrv 總覽](index.md) · [設定詳解](configuration.md) · [疑難排解](troubleshooting.md)

本文給出從零到「發出第一則訊息」的最短路徑，適合前端、第三方工具與外部服務接入。完整欄位說明以執行中的 `GET /openapi.json` 為準。

---

<a id="你需要先知道的四件事"></a>

## 你需要先知道的四件事

1. 管理介面用 `X-MaClaw-Admin-Secret`；使用者介面用 Bearer token。
2. Admin Web 可以用 owner/operator 帳號密碼登入，也可以直接用 `MACLAW_ADMIN_SECRET` 作為 root secret；`MACLAW_ADMIN_SETUP_TOKEN` 只用來首次建立 owner。
3. `config`、`skill`、`MCP` 是 user 級共用資源，不是 Instance 私有資源。
4. 聊天主入口是 `POST /api/v1/instances/{instanceId}/messages`。

---

<a id="步骤-1管理员创建-tenant--user--credential"></a>

## 步驟 1：管理員建立 tenant / user / credential

以下介面需要管理員密鑰：

```http
POST /api/v1/admin/tenants
POST /api/v1/admin/tenants/{tenantId}/users
POST /api/v1/admin/tenants/{tenantId}/users/{userId}/credentials
```

請求標頭：

```http
X-MaClaw-Admin-Secret: <你的管理员密钥>
Content-Type: application/json
```

欄位名稱與結構請查看 `/openapi.json`；建立 credential 時會回傳 `api_key` 與 `api_secret`，其中 **api_secret 只在建立回應中完整回傳一次**。

---

<a id="步骤-2换取用户-token"></a>

## 步驟 2：換取使用者 token

```sh
curl -sS -X POST http://127.0.0.1:18080/api/v1/auth/token \
  -H 'Content-Type: application/json' \
  -d '{
    "api_key": "ak_demo",
    "api_secret": "demo-secret"
  }'
```

後續請求帶上：

```http
Authorization: Bearer <access_token>
```

Token 預設有效期 12 小時。

---

<a id="步骤-3读取并补全用户配置"></a>

## 步驟 3：讀取並補全使用者設定

```http
GET  /api/v1/config/schema
GET  /api/v1/config
POST /api/v1/config/validate
PUT  /api/v1/config
```

最小設定範例：

```json
{
  "maclaw_llm_url": "https://api.openai.com/v1",
  "maclaw_llm_key": "sk-xxx",
  "maclaw_llm_model": "gpt-5.4"
}
```

> 先把 `POST /api/v1/config/validate` 的問題展示給使用者，再執行 `PUT`。請勿把設定當成 Instance 級設定。

更多鍵請見[設定詳解](configuration.md#用户配置用户级共享)。

---

<a id="步骤-4创建-instance"></a>

## 步驟 4：建立 Instance

```sh
curl -sS -X POST http://127.0.0.1:18080/api/v1/instances \
  -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "name": "primary-agent",
    "description": "demo"
  }'
```

然後查看能力：

```http
GET /api/v1/instances/{instanceId}/capabilities
GET /api/v1/instances/{instanceId}/runtime-capabilities
```

`capabilities` 會告訴你：

- 是否支援 sessions；
- 是否支援 ask-user；
- 是否開放本機 bash / SSH；
- 目前可展示給使用者的工具。

**請勿假設本機 bash 一定可用。**

---

<a id="步骤-5发第一条消息"></a>

## 步驟 5：發第一則訊息

```sh
curl -sS -X POST \
  "http://127.0.0.1:18080/api/v1/instances/$INSTANCE_ID/messages" \
  -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "title": "Demo",
    "content": "Please introduce your capabilities."
  }'
```

成功回應通常包含 `session`、`run`、`message`。

選用請求標頭：

- `Idempotency-Key`：避免重複提交；
- `Prefer: respond-async` 或 `async=true`：回傳 `202`，適合長工作。

---

<a id="步骤-6拿结果"></a>

## 步驟 6：取得結果

<a id="方式-a轮询最稳妥"></a>

### 方式 A：輪詢（最穩妥）

```http
GET /api/v1/instances/{instanceId}/runs/{runId}
GET /api/v1/instances/{instanceId}/sessions/{sessionId}/messages
```

<a id="方式-bsse更实时"></a>

### 方式 B：SSE（更即時）

```http
GET /api/v1/instances/{instanceId}/runs/{runId}/events
```

SSE 支援 `Last-Event-ID` 續傳。收到 `done` 事件後再拉一次 `messages`，確保最終一致性。

> 聊天記錄以 `messages` 列表為準，不要只信 `run` 回傳體。

---

<a id="其他常用接口"></a>

## 其他常用介面

| 分類 | 端點 |
| --- | --- |
| 身分 | `GET /api/v1/me`、`POST /api/v1/auth/token` |
| 設定 | `/api/v1/config/schema`、`/api/v1/config`、`/api/v1/config/validate|test` |
| Instance | CRUD、`capabilities`、`runtime-capabilities`、`stop`、`resume`、`summary` |
| Session | CRUD、`archive`、`restore`、`messages` |
| Run | `list`、`get`、`events`、`cancel`、`pause`、`resume`、`supplement` |
| 知識 | `/api/v1/knowledge/import/*`、`/search`、`/export`、`/images/*` |
| Skill / MCP | 搜尋、安裝、啟停、健康檢查、匯入匯出等 |
| Job | `GET /api/v1/jobs`、`GET /api/v1/jobs/{jobId}`、`POST .../cancel` |
| 維運 | `/health`、`/readyz`、`/version`、`/metrics`、`/openapi.json` |

分頁參數：`limit` 預設 100、最大 500；`before` 作為游標。

---

<a id="命令行工具"></a>

## 命令列工具

```sh
# 本地开发启动
export MACLAW_ADMIN_SECRET="your-admin-secret-at-least-24-chars"
export MACLAW_TOKEN_SECRET="your-token-secret-at-least-32-chars"
go run ./MaClawSrv

# 子命令
maclawsrv model-serve
maclawsrv site-experience show|history|rollback <site> <version>
maclawsrv runs list|tail|failures|find

# CLI 配置远程服务
maclaw-cli srv setup <url> <user-api-token>
```

`runs` 子命令唯讀桌面執行事件，適合疑難排解。

---

<a id="最常见的坑"></a>

## 最常見的坑

1. 把 config 當成 Instance 級設定；
2. 把 Skill / MCP 當成 Instance 私有資源；
3. 沒看 `capabilities` 就假設 bash / SSH 可用；
4. 只看 `run` 回傳體，不拉 `messages`；
5. 忽略 `config_validation.issues`，導致模型呼叫失敗；
6. 把 `api_secret` 或 Bearer token 提交到公開儲存庫。

---

<a id="下一步"></a>

## 下一步

- 設定模型、代理、沙箱：[設定詳解](configuration.md)
- 管理租戶與憑證：[管理後台](admin.md)
- 接入失敗：[疑難排解](troubleshooting.md)

---

<a id="源码依据"></a>

## 原始碼依據

- [MaClawSrv/QUICKSTART.zh-CN.md](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/MaClawSrv/QUICKSTART.zh-CN.md)
- [MaClawSrv/openapi.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/MaClawSrv/openapi.go)
- [MaClawSrv/main.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/MaClawSrv/main.go)
