<!-- compat-anchors -->
<a id="hubcenter-管理后台管理员"></a>

# HubCenter Admin Console (Administrators)

<!-- i18n-switcher -->
> **语言 / Language / 語言 / Хэл:** [简体中文](../../../zh-CN/docs/hubcenter/admin.md) · [English](admin.md) · [繁體中文](../../../zh-TW/docs/hubcenter/admin.md) · [Монгол](../../../mn-Cyrl/docs/hubcenter/admin.md)


[Back to home](../../README.md) · [HubCenter User Guide](index.md) · [Hub Admin Console](../hub/admin.md)

> **Admin / Operator section.** Regular users only need the home page and marketplace pages.

---

<a id="首次初始化与登录"></a>

## First-time setup and login

1. Open `<HubCenter address>/admin`;
2. On first setup, enter **Administrator Username**, **Administrator Password** and **Administrator Email**, then click **Save and Initialize**;
3. Afterwards, log in with your administrator credentials.

The console title is `MaClaw Hub Center Admin`, and the page notes the default discovery entry as `https://hubs.mypapers.top` (subject to deployment configuration).

---

<a id="导航分组"></a>

## Navigation groups

| Group | Items |
| --- | --- |
| **Overview and Routing** | Overview, routing lookup and platform capabilities |
| **Nodes and Governance** | Node registration, node list & management, policies, banned emails/IPs and admin security |
| **Platform Capabilities** | Capability catalog, capability marketplace, AI Expert marketplace, pet market, SkillMarket and developer management |
| **Content and Operations** | Announcements, gossip wall, anonymous content management, issue reports, failure logs and admin action history |
| **System** | Redemption cards, compute shop, model integration, LLM Service, Token Bank, user management, user ranking, HA Cluster and server configuration |

---

<a id="路由与节点管理"></a>

## Routing and node management

<a id="注册-hub"></a>

### Registering a Hub

A Hub can register automatically at startup (`center.register_on_startup=true`) or be triggered manually in the Hub console. On the Center side you can:

- Review registration requests and confirm by email via `GET /hub-registration/confirm`;
- Confirm/disable/enable/delete Hubs;
- Change Hub name, visibility and registration policy;
- Set `Primary Corporate Email Domain` / `Corporate Email Domains` (comma- or newline-separated; the first is the primary routing domain).

<a id="路由诊断"></a>

### Routing diagnostics

- Look up which Hub a user should be directed to by email, domain or phone number;
- Fix stale routes;
- View corporate email domain lists and routing policies;
- Example APIs: `/api/admin/routing/*` and `/api/entry/resolve`.

---

<a id="高可用与运维"></a>

## High availability and operations

| Config item | Default | Description |
| --- | --- | --- |
| `server.listen_host` / `port` | `0.0.0.0:9388` | Listening address |
| `server.public_base_url` | `http://127.0.0.1:9388` | External address |
| `database.driver` / `dsn` | `sqlite` / `./data/maclaw-hubcenter.db` | Database |
| `database.max_open_conns` write connections | Forced to `1` | Otherwise configuration validation fails |
| `ha.enabled` | Off | HA toggle |
| `ha.node_id` / `secret` | `hc-1` / `change-me` | Node identity and cluster secret |
| `ha.sync_interval_sec` | `180` | Sync interval |
| `database.auto_vacuum` | `incremental` | Automatic vacuum |
| `maintenance.window` | `03:00–05:00` | Maintenance window |
| `runtime.soft_memory_limit_mb` | `1536` | Soft memory limit; `-1` disables it |

CLI subcommands:

```sh
maclaw-hubcenter admin reset
maclaw-hubcenter backup
maclaw-hubcenter restore
maclaw-hubcenter maintenance ha-prune
maclaw-hubcenter maintenance vacuum
maclaw-hubcenter maintenance compact
maclaw-hubcenter --compact-db
maclaw-hubcenter help
```

Health checks: `/healthz` and `/api/admin/status`.

---

<a id="平台能力治理"></a>

## Platform capability governance

- **Capability Catalog / Capability Marketplace**: approvals for listings, ratings and statistics;
- **SkillMarket**: developer accounts, submission reviews, redemption cards, refunds, leaderboards and security scans;
- **Expert / Pet Marketplaces**: review published content;
- **LLM Integration**: provider arrays, sequences, pause/copy/probe/test chat, service groups, authentication, usage and categorized traffic;
- **LLM Proxy**: unified entry `POST /api/llm/v1/chat/completions`, authenticated with Hub machine credentials;
- **Compute Shop and Payments**: `/api/cardstore/*`, Alipay callbacks and semi-manual confirmation;
- **Token Bank**: deposits, withdrawals, sharing and usage statistics.

---

<a id="安全提示"></a>

## Security tips

- Change the default `change-me` cluster secret;
- Configure TLS and an IP allowlist before exposing the console publicly;
- Back up the database regularly and check HA node status;
- Review Skills and pet packs in the marketplace to avoid malicious definitions;
- Blur administrator emails, secrets and invitation codes in logs and screenshots.

---

<a id="源码依据"></a>

## Source basis

- [hubcenter/configs/config.example.yaml](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/hubcenter/configs/config.example.yaml)
- [hubcenter/cmd/hubcenter/main.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/hubcenter/cmd/hubcenter/main.go)
- [hubcenter/internal/config/config.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/hubcenter/internal/config/config.go)
- [hubcenter/internal/httpapi/llm_routes.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/hubcenter/internal/httpapi/llm_routes.go)
