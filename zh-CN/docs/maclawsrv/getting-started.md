# MaClawSrv 5 分钟接入

<!-- i18n-switcher -->
> **语言 / Language / 語言 / Хэл:** [简体中文](getting-started.md) · [English](../../../en/docs/maclawsrv/getting-started.md) · [繁體中文](../../../zh-TW/docs/maclawsrv/getting-started.md) · [Монгол](../../../mn-Cyrl/docs/maclawsrv/getting-started.md)


[返回首页](../../README.md) · [MaClawSrv 总览](index.md) · [配置详解](configuration.md) · [排障](troubleshooting.md)

本文给出从零到“发出第一条消息”的最短链路，适合前端、第三方工具与外部服务接入。完整字段说明以运行中的 `GET /openapi.json` 为准。

---

## 你需要先知道的四件事

1. 管理接口用 `X-MaClaw-Admin-Secret`；用户接口用 Bearer token。
2. Admin Web 可以用 owner/operator 账号密码登录，也可以直接用 `MACLAW_ADMIN_SECRET` 作为 root secret；`MACLAW_ADMIN_SETUP_TOKEN` 只用于首次创建 owner。
3. `config`、`skill`、`MCP` 是 user 级共享资源，不是 Instance 私有资源。
4. 聊天主入口是 `POST /api/v1/instances/{instanceId}/messages`。

---

## 步骤 1：管理员创建 tenant / user / credential

以下接口需要管理员密钥：

```http
POST /api/v1/admin/tenants
POST /api/v1/admin/tenants/{tenantId}/users
POST /api/v1/admin/tenants/{tenantId}/users/{userId}/credentials
```

请求头：

```http
X-MaClaw-Admin-Secret: <你的管理员密钥>
Content-Type: application/json
```

字段名称与结构请查看 `/openapi.json`；创建 credential 时会返回 `api_key` 与 `api_secret`，其中 **api_secret 只在创建响应中完整返回一次**。

---

## 步骤 2：换取用户 token

```sh
curl -sS -X POST http://127.0.0.1:18080/api/v1/auth/token \
  -H 'Content-Type: application/json' \
  -d '{
    "api_key": "ak_demo",
    "api_secret": "demo-secret"
  }'
```

后续请求带上：

```http
Authorization: Bearer <access_token>
```

Token 默认有效期 12 小时。

---

## 步骤 3：读取并补全用户配置

```http
GET  /api/v1/config/schema
GET  /api/v1/config
POST /api/v1/config/validate
PUT  /api/v1/config
```

最小配置示例：

```json
{
  "maclaw_llm_url": "https://api.openai.com/v1",
  "maclaw_llm_key": "sk-xxx",
  "maclaw_llm_model": "gpt-5.4"
}
```

> 先把 `POST /api/v1/config/validate` 的问题展示给用户，再执行 `PUT`。不要把配置当 Instance 级设置。

更多键见 [配置详解](configuration.md#用户配置用户级共享)。

---

## 步骤 4：创建 Instance

```sh
curl -sS -X POST http://127.0.0.1:18080/api/v1/instances \
  -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "name": "primary-agent",
    "description": "demo"
  }'
```

然后查看能力：

```http
GET /api/v1/instances/{instanceId}/capabilities
GET /api/v1/instances/{instanceId}/runtime-capabilities
```

`capabilities` 会告诉你：

- 是否支持 sessions；
- 是否支持 ask-user；
- 是否开放本地 bash / SSH；
- 当前可展示给用户的工具。

**不要假设本地 bash 一定可用。**

---

## 步骤 5：发第一条消息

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

成功响应通常包含 `session`、`run`、`message`。

可选请求头：

- `Idempotency-Key`：避免重复提交；
- `Prefer: respond-async` 或 `async=true`：返回 `202`，适合长任务。

---

## 步骤 6：拿结果

### 方式 A：轮询（最稳妥）

```http
GET /api/v1/instances/{instanceId}/runs/{runId}
GET /api/v1/instances/{instanceId}/sessions/{sessionId}/messages
```

### 方式 B：SSE（更实时）

```http
GET /api/v1/instances/{instanceId}/runs/{runId}/events
```

SSE 支持 `Last-Event-ID` 续传。收到 `done` 事件后再拉一次 `messages`，保证最终一致性。

> 聊天记录以 `messages` 列表为准，不要只信 `run` 返回体。

---

## 其他常用接口

| 分类 | 端点 |
| --- | --- |
| 身份 | `GET /api/v1/me`、`POST /api/v1/auth/token` |
| 配置 | `/api/v1/config/schema`、`/api/v1/config`、`/api/v1/config/validate|test` |
| Instance | CRUD、`capabilities`、`runtime-capabilities`、`stop`、`resume`、`summary` |
| Session | CRUD、`archive`、`restore`、`messages` |
| Run | `list`、`get`、`events`、`cancel`、`pause`、`resume`、`supplement` |
| 知识 | `/api/v1/knowledge/import/*`、`/search`、`/export`、`/images/*` |
| Skill / MCP | 搜索、安装、启停、健康检查、导入导出等 |
| Job | `GET /api/v1/jobs`、`GET /api/v1/jobs/{jobId}`、`POST .../cancel` |
| 运维 | `/health`、`/readyz`、`/version`、`/metrics`、`/openapi.json` |

分页参数：`limit` 默认 100、最大 500；`before` 作为游标。

---

## 命令行工具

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

`runs` 子命令只读桌面运行事件，适合排障。

---

## 最常见的坑

1. 把 config 当 Instance 级配置；
2. 把 Skill / MCP 当 Instance 私有资源；
3. 没看 `capabilities` 就假设 bash / SSH 可用；
4. 只看 `run` 返回体，不拉 `messages`；
5. 忽略 `config_validation.issues`，导致模型调用失败；
6. 把 `api_secret` 或 Bearer token 提交到公开仓库。

---

## 下一步

- 配置模型、代理、沙箱：[配置详解](configuration.md)
- 管理租户与凭证：[管理后台](admin.md)
- 接入失败：[排障](troubleshooting.md)

---

## 源码依据

- [MaClawSrv/QUICKSTART.zh-CN.md](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/MaClawSrv/QUICKSTART.zh-CN.md)
- [MaClawSrv/openapi.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/MaClawSrv/openapi.go)
- [MaClawSrv/main.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/MaClawSrv/main.go)
