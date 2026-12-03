<!-- compat-anchors -->
<a id="maclawsrv-管理后台管理员"></a>

# MaClawSrv Admin Console (Administrators)

<!-- i18n-switcher -->
> **语言 / Language / 語言 / Хэл:** [简体中文](../../../zh-CN/docs/maclawsrv/admin.md) · [English](admin.md) · [繁體中文](../../../zh-TW/docs/maclawsrv/admin.md) · [Монгол](../../../mn-Cyrl/docs/maclawsrv/admin.md)


[Back to home](../../README.md) · [MaClawSrv overview](index.md) · [Configuration in detail](configuration.md) · [Troubleshooting](troubleshooting.md)

> **Admin / Operator section.** This guide covers `<server address>/admin` and `/api/v1/admin/*`.

---

<a id="首次初始化与登录"></a>

## First-time initialization and login

1. Check status: `GET /api/v1/admin/bootstrap/status`;
2. Initialize on first use: `POST /api/v1/admin/bootstrap/initialize`;
   - Creates an account with `role=owner`;
   - Passwords must be at least 10 characters and are stored with bcrypt;
   - If `MACLAW_ADMIN_SETUP_TOKEN` is configured, it must be provided during initialization;
3. Login methods:
   - Owner/operator credentials: `POST /api/v1/admin/auth/login`;
   - Or the header `X-MaClaw-Admin-Secret: <MACLAW_ADMIN_SECRET>` (root secret for automation/emergencies, not a user password).

`reveal-admin-secret` requires the owner to re-enter their password in the session and records an audit entry.

---

<a id="web-管理后台栏目"></a>

## Web admin console sections

`overview`, `sandbox`, `logs`, `config`, `clientConfig`, `aiModels`, `tenants`, `accounts`, `knowledge`, `database`, `ops`.

| Section | Common operations |
| --- | --- |
| **overview** | Overview, Dashboard, Insights and alerts |
| **tenants / accounts** | Tenant/user CRUD, suspend/resume, delete checks and retirement plans |
| **config / clientConfig / aiModels** | Service configuration, client configuration and AI models |
| **knowledge / database** | Knowledge base, database approvals and audit |
| **sandbox** | Sandbox mode, installation policies and reports |
| **logs / ops** | Log search/tail/download/rotate, runtime status, support bundles and scheduled tasks |

---

<a id="租户用户与凭证"></a>

## Tenants, users and credentials

<a id="租户与用户"></a>

### Tenants and users

- Create tenants and set status and ownership;
- Create users under a tenant;
- Suspend/resume users;
- Run delete-check before deletion and review retire-plan;
- Export/import admin data.

<a id="凭证"></a>

### Credentials

- The server generates `api_key` / `api_secret`;
- `api_secret` is shown in full only at creation;
- Supports rotate-secret / rotate-key;
- You can set `expires_at` and filter by status;
- The expiration alert window defaults to 7 days and can be up to 365 days.

> Credentials belong to the user, not the Instance. After rotation, remember to update all callers.

---

<a id="审计日志与诊断"></a>

## Audit, logs and diagnostics

| Feature | Endpoint / location |
| --- | --- |
| Audit events | `GET /api/v1/admin/audit-events`, supporting `resource_id`, `actor_type` and `since/until` |
| Log sources and search | `/api/v1/admin/logs/*` |
| Support bundle | `GET /api/v1/admin/support-bundle?download=true` (redacted) |
| Readiness check | `GET /api/v1/admin/system/readiness` |
| Runtime diagnostics | `/api/v1/admin/runtime/status|goroutines|profiles/{name}|gc` |
| Metrics | `GET /metrics` |
| Scheduled tasks | `/api/v1/admin/scheduler/tasks` CRUD + trigger / pause / resume |

The command line only reads desktop events:

```sh
maclawsrv runs list
maclawsrv runs tail
maclawsrv runs failures
maclawsrv runs find <keyword>
```

---

<a id="沙箱与审批"></a>

## Sandbox and approvals

- Sandbox modes: `landlock` / `bwrap` / `nsjail` / `none`, default `auto`;
- Local bash is off by default and requires the trusted-single-user condition;
- SSH / SSH file transfer must be explicitly enabled;
- Database write approval: `POST /api/v1/admin/database/approvals`, one-time and fingerprint-bound, owner only;
- Dynamic capability publishing for MCP / Skill requires owner and `confirm=true`;
- Desktop publishing requires explicit pre-authorization in the message; otherwise it returns `request_takeover`.

---

<a id="能力管理"></a>

## Capability management

| Capability | Management |
| --- | --- |
| Skill | Search, install, import/export, validate, improve, upload and delete; scopes: global / tenant / user |
| MCP | Server CRUD, start/stop, health checks and tool lists; use `async=true` + `Idempotency-Key` for async operations |
| Knowledge | Import, search, export and access scope; enterprise knowledge bases can be synced from Hub |
| IM / Devices | WeChat/QQ Bot QR binding, status/restart, IM audit and CSV export, and device pairing |
| Cloud Agents | `/api/v1/cloud-agents/{id}` CRUD/control/stop/resume/llm/git |
| Platform APIs | `/api/platform/*`: virtual employees, source-user assistant instances/knowledge/settings links and sync tasks |

Async tasks: `GET /api/v1/jobs`, `GET /api/v1/jobs/{jobId}`, `POST .../cancel` and `DELETE ...`.

---

<a id="api-分组速查"></a>

## API groups quick reference

| Group | Example endpoints |
| --- | --- |
| System | `/health`, `/livez`, `/readyz`, `/version`, `/metrics`, `/openapi.json` |
| Authentication | `/api/v1/auth/token`, `/api/v1/me` |
| User configuration | `/api/v1/config/schema`, `/api/v1/config` |
| Runtime | `/api/v1/instances/*`, `sessions/*`, `messages`, `runs/*` |
| Capabilities | `/api/v1/skills/*`, `/api/v1/mcp/*` |
| Admin | `/api/v1/admin/*` |
| Platform | `/api/platform/*`, `/api/v1/cloud-agents/*` |
| Gateways | `/api/im-gateway/v1/*`, `/api/device-gateway/v1/*` |

---

<a id="已知缺口不要当作现有功能"></a>

## Known gaps (do not treat as existing features)

The source documentation explicitly lists the following as still planned: full API key reissue/expiry policies, service-level webhooks/event subscriptions (only run SSE is available now), richer metrics/alerting dashboards, analyses of popular/over-quota/inactive tenants, soft delete/recycle bin and cross-environment migration. **Image-to-image retrieval** in the knowledge base is unavailable until a shared multimodal encoder is configured.

See [Documentation scope and source basis](../common/source-and-status.md).

---

<a id="源码依据"></a>

## Source basis

- [MaClawSrv/admin_web/app.js](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/MaClawSrv/admin_web/app.js)
- [MaClawSrv/admin_auth.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/MaClawSrv/admin_auth.go)
- [MaClawSrv/http_routes_admin.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/MaClawSrv/http_routes_admin.go)
- [MaClawSrv/GAP_ANALYSIS.md](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/MaClawSrv/GAP_ANALYSIS.md)
