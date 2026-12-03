<!-- compat-anchors -->
<a id="maclawsrv-用户指南"></a>

# MaClawSrv User Guide

<!-- i18n-switcher -->
> **语言 / Language / 語言 / Хэл:** [简体中文](../../../zh-CN/docs/maclawsrv/index.md) · [English](index.md) · [繁體中文](../../../zh-TW/docs/maclawsrv/index.md) · [Монгол](../../../mn-Cyrl/docs/maclawsrv/index.md)


[Back to home](../../README.md) · [Get started in 5 minutes](getting-started.md) · [Configuration in detail](configuration.md) · [Admin console](admin.md) · [Troubleshooting](troubleshooting.md)

MaClawSrv is MaClaw's **multi-tenant REST service entry point**: it exposes Agent capabilities to external programs over HTTP API and includes a built-in `/app` user workbench and `/admin` console. It shares the core with the desktop GUI (Agent loop, tools, Skills, MCP, knowledge, memory, coding and ASR/TTS) but has no desktop IDE shell.

---

<a id="谁会用到它"></a>

## Who uses it

- Developers who want to call MaClaw Agent capabilities from their own programs/web pages;
- Teams that need multi-tenant isolation, centralized management and auditing;
- Operators who want to deploy cloud Agent, Digital Employee and cloud desktop capabilities;
- Users who just want to open `<server address>/app` in a browser.

---

<a id="访问入口"></a>

## Access entry points

| Entry | Path | Description |
| --- | --- | --- |
| User workbench | `/app`、`/app/` | Sections: **assistant**, **knowledge**, **skills**, **im**, **settings** |
| Admin console | `/admin`、`/admin/` | Sections: overview, sandbox, logs, config, clientConfig, aiModels, tenants, accounts, knowledge, database, ops |
| Health checks | `/health`、`/livez`、`/readyz` | `/readyz` returns 503 if the data root is not writable |
| Version | `/version`、`/api/version` | Running version |
| Metrics | `/metrics` | Runtime metrics |
| API definition | `/openapi.json`、`/api/v1/openapi.json` | Authoritative source for field-level details |

The service listens on `127.0.0.1:18080` by default; in production nginx usually reverse-proxies 443 to this port. Plaintext HTTP on non-loopback addresses is rejected unless `MACLAW_ALLOW_INSECURE_HTTP=true` is explicitly set; configuring TLS is recommended.

---

<a id="数据模型"></a>

## Data model

```text
tenant（租户）
  └── user（用户）
        ├── config（用户级配置）
        ├── memory / knowledge / skills / MCP（同用户共享）
        └── instance（Agent 实例）
              └── session（会话）
                    └── message / run（消息与运行）
```

Key points:

- Data is isolated by `tenant → user`;
- A user can have multiple Instances, sharing configuration, memory, Skills, MCP and history;
- **config, Skill and MCP are user-level resources, not Instance-private**;
- For chat, prefer `POST /api/v1/instances/{instanceId}/messages`.

---

<a id="核心能力"></a>

## Core capabilities

| Capability | Description |
| --- | --- |
| Sessions and runs | Instance / Session / Message / Run CRUD; SSE event streams support `Last-Event-ID` resume |
| Tools and MCP | MCP search/install/start-stop/health checks/tool lists; dynamic capability publishing requires owner confirmation |
| Skills | Search, install, import/export, validate, improve, upload and delete; scopes: global / tenant / user |
| Memory | `GET/POST /api/v1/memory` and more; protected self-identity entries are read-only |
| Knowledge base | Import text/files/images/URLs/directories/packages/shares, search, export, image resources and access scope |
| Scheduled tasks | `MACLAW_ENABLE_SCHEDULER` is off by default; the admin console supports CRUD / trigger / pause / resume |
| Desktop tools | desktopd can provide screenshots, screen viewing and Computer Use; capabilities are authoritative via the `capabilities` endpoint |
| Bot / IM | bot-threads, bot-intake, bot-schedules; WeChat/QQ Bot binding and third-party IM gateways |
| Cloud Agents | `/api/v1/cloud-agents/*` for management, control, stop/resume and LLM/Git configuration |
| Admin and operations | Tenants/users/credentials, audit, logs, support bundles, Sandbox, runtime diagnostics and Dashboard |

> **Compatibility note**: MaClawSrv itself has no `/v1/chat/completions` or `/v1/models` server endpoints in the source. `openai` is one of the **upstream model protocols** it supports, not an OpenAI-compatible API. See [Documentation scope and source basis](../common/source-and-status.md).

---

<a id="web-工作台-app"></a>

## Web workbench `/app`

`/app` exchanges a short-lived launch token for an access token:

- The launch token is valid for 2 minutes;
- The access token has a 15-minute sliding validity;
- After login, you can use the five sections: assistant, knowledge, skills, im and settings.

This is a different form from the desktop [GUI](../gui/index.md): the GUI is a full local client, while `/app` is a lightweight workbench built into the server.

---

<a id="与其他组件的关系"></a>

## Relationship with other components

- **Hub**: the remote session control plane; Hub's bot system forwards messages to a MaClawSrv Instance's `/messages`;
- **HubCenter**: entry discovery and marketplaces; not involved in MaClawSrv sessions;
- **desktopd**: MaClawSrv's `desktop` tool uses it for screenshots/browser control;
- **GUI**: shares core capabilities but has independent configuration and startup.

See [Component relationships](../concepts.md).

---

<a id="接下来读什么"></a>

## What to read next

- Programmatic access: [Get started in 5 minutes](getting-started.md)
- Configure models, secrets and data directories: [Configuration in detail](configuration.md)
- Manage tenants and credentials: [Admin console](admin.md)
- Health checks and common errors: [Troubleshooting](troubleshooting.md)

---

<a id="源码依据"></a>

## Source basis

- [MaClawSrv/README.md](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/MaClawSrv/README.md)
- [MaClawSrv/main.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/MaClawSrv/main.go)
- [MaClawSrv/openapi.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/MaClawSrv/openapi.go)
- [MaClawSrv/user_web/app.js](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/MaClawSrv/user_web/app.js)
