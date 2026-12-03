<!-- compat-anchors -->
<a id="maclawsrv-5-分钟接入"></a>

# MaClawSrv: Get Started in 5 Minutes

<!-- i18n-switcher -->
> **语言 / Language / 語言 / Хэл:** [简体中文](../../../zh-CN/docs/maclawsrv/getting-started.md) · [English](getting-started.md) · [繁體中文](../../../zh-TW/docs/maclawsrv/getting-started.md) · [Монгол](../../../mn-Cyrl/docs/maclawsrv/getting-started.md)


[Back to home](../../README.md) · [MaClawSrv overview](index.md) · [Configuration in detail](configuration.md) · [Troubleshooting](troubleshooting.md)

This guide covers the shortest path from zero to "sending your first message," for front-end apps, third-party tools and external services. For complete field details, refer to the running `GET /openapi.json`.

---

<a id="你需要先知道的四件事"></a>

## Four things to know first

1. Admin endpoints use `X-MaClaw-Admin-Secret`; user endpoints use a Bearer token.
2. Admin Web can be accessed with owner/operator credentials or directly with `MACLAW_ADMIN_SECRET` as the root secret; `MACLAW_ADMIN_SETUP_TOKEN` is only used to create the initial owner.
3. `config`, `skill` and `MCP` are user-level shared resources, not Instance-private.
4. The main chat entry point is `POST /api/v1/instances/{instanceId}/messages`.

---

<a id="步骤-1管理员创建-tenant--user--credential"></a>

## Step 1: Administrator creates tenant / user / credential

The following endpoints require the admin secret:

```http
POST /api/v1/admin/tenants
POST /api/v1/admin/tenants/{tenantId}/users
POST /api/v1/admin/tenants/{tenantId}/users/{userId}/credentials
```

Request headers:

```http
X-MaClaw-Admin-Secret: <your admin secret>
Content-Type: application/json
```

For field names and structure, see `/openapi.json`; creating a credential returns `api_key` and `api_secret`, and **api_secret is returned in full only once, in the creation response**.

---

<a id="步骤-2换取用户-token"></a>

## Step 2: Exchange for a user token

```sh
curl -sS -X POST http://127.0.0.1:18080/api/v1/auth/token \
  -H 'Content-Type: application/json' \
  -d '{
    "api_key": "ak_demo",
    "api_secret": "demo-secret"
  }'
```

Include this in subsequent requests:

```http
Authorization: Bearer <access_token>
```

Tokens are valid for 12 hours by default.

---

<a id="步骤-3读取并补全用户配置"></a>

## Step 3: Read and complete the user configuration

```http
GET  /api/v1/config/schema
GET  /api/v1/config
POST /api/v1/config/validate
PUT  /api/v1/config
```

Minimal configuration example:

```json
{
  "maclaw_llm_url": "https://api.openai.com/v1",
  "maclaw_llm_key": "sk-xxx",
  "maclaw_llm_model": "gpt-5.4"
}
```

> Show any issues from `POST /api/v1/config/validate` to the user before executing `PUT`. Don't treat configuration as Instance-level settings.

For more keys, see [Configuration in detail](configuration.md#用户配置用户级共享).

---

<a id="步骤-4创建-instance"></a>

## Step 4: Create an Instance

```sh
curl -sS -X POST http://127.0.0.1:18080/api/v1/instances \
  -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "name": "primary-agent",
    "description": "demo"
  }'
```

Then check capabilities:

```http
GET /api/v1/instances/{instanceId}/capabilities
GET /api/v1/instances/{instanceId}/runtime-capabilities
```

`capabilities` tells you:

- Whether sessions are supported;
- Whether ask-user is supported;
- Whether local bash / SSH is available;
- Which tools can currently be shown to users.

**Don't assume local bash is available.**

---

<a id="步骤-5发第一条消息"></a>

## Step 5: Send your first message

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

A successful response usually contains `session`, `run` and `message`.

Optional request headers:

- `Idempotency-Key`: avoids duplicate submissions;
- `Prefer: respond-async` or `async=true`: returns `202`, suitable for long tasks.

---

<a id="步骤-6拿结果"></a>

## Step 6: Get results

<a id="方式-a轮询最稳妥"></a>

### Method A: Polling (most reliable)

```http
GET /api/v1/instances/{instanceId}/runs/{runId}
GET /api/v1/instances/{instanceId}/sessions/{sessionId}/messages
```

<a id="方式-bsse更实时"></a>

### Method B: SSE (more real-time)

```http
GET /api/v1/instances/{instanceId}/runs/{runId}/events
```

SSE supports `Last-Event-ID` resume. After receiving the `done` event, fetch `messages` once more to ensure eventual consistency.

> The chat record is based on the `messages` list; don't rely only on the `run` response body.

---

<a id="其他常用接口"></a>

## Other common endpoints

| Category | Endpoints |
| --- | --- |
| Identity | `GET /api/v1/me`, `POST /api/v1/auth/token` |
| Configuration | `/api/v1/config/schema`, `/api/v1/config`, `/api/v1/config/validate|test` |
| Instance | CRUD, `capabilities`, `runtime-capabilities`, `stop`, `resume`, `summary` |
| Session | CRUD, `archive`, `restore`, `messages` |
| Run | `list`, `get`, `events`, `cancel`, `pause`, `resume`, `supplement` |
| Knowledge | `/api/v1/knowledge/import/*`, `/search`, `/export`, `/images/*` |
| Skill / MCP | Search, install, start/stop, health checks, import/export, etc. |
| Job | `GET /api/v1/jobs`, `GET /api/v1/jobs/{jobId}`, `POST .../cancel` |
| Operations | `/health`, `/readyz`, `/version`, `/metrics`, `/openapi.json` |

Pagination: `limit` defaults to 100, max 500; `before` is the cursor.

---

<a id="命令行工具"></a>

## Command-line tools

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

The `runs` subcommand only reads desktop run events, useful for troubleshooting.

---

<a id="最常见的坑"></a>

## Most common pitfalls

1. Treating config as Instance-level settings;
2. Treating Skill / MCP as Instance-private resources;
3. Assuming bash / SSH is available without checking `capabilities`;
4. Relying only on the `run` response body without fetching `messages`;
5. Ignoring `config_validation.issues`, causing model calls to fail;
6. Committing `api_secret` or Bearer tokens to public repositories.

---

<a id="下一步"></a>

## Next steps

- Configure models, proxies and sandbox: [Configuration in detail](configuration.md)
- Manage tenants and credentials: [Admin console](admin.md)
- Integration fails: [Troubleshooting](troubleshooting.md)

---

<a id="源码依据"></a>

## Source basis

- [MaClawSrv/QUICKSTART.zh-CN.md](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/MaClawSrv/QUICKSTART.zh-CN.md)
- [MaClawSrv/openapi.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/MaClawSrv/openapi.go)
- [MaClawSrv/main.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/MaClawSrv/main.go)
