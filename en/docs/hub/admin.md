<!-- compat-anchors -->
<a id="hub-管理后台管理员"></a>

# Hub Admin Console (Administrators)

<!-- i18n-switcher -->
> **语言 / Language / 語言 / Хэл:** [简体中文](../../../zh-CN/docs/hub/admin.md) · [English](admin.md) · [繁體中文](../../../zh-TW/docs/hub/admin.md) · [Монгол](../../../mn-Cyrl/docs/hub/admin.md)


[Back to home](../../README.md) · [Hub User Guide](index.md) · [HubCenter Admin Console](../hubcenter/admin.md)

> **Admin / Operator section.** Regular users don't need this page; if you're just binding a device or checking credits, go back to the [Hub User Guide](index.md).

---

<a id="首次初始化与登录"></a>

## First-time setup and login

1. Open `<Hub address>/admin` in a browser;
2. The first visit shows **First Setup**:
   - **Admin username**
   - **Admin password**
   - **Admin email**
   - Click **Save and initialize**;
3. Afterwards, enter your admin credentials on the **Admin Login** page and click **Sign In**.

The console title is `MaClaw Hub Admin Console`.

---

<a id="导航分组"></a>

## Navigation groups

The left navigation is divided into:

| Group | Main items |
| --- | --- |
| **Overview** | Overview, Node Center (Hub Center), enterprise management and console |
| **Users & Org** | User Governance, invitation codes, user ranking and referral registration |
| **Devices & Channels** | Machine management, IM plugins and device binding |
| **Capabilities** | Marketplace, capability market, Digital Employees, pet market, compute shop and knowledge management |
| **Models & Commerce** | LLM EndPoint, Model Services, service cards, Token Bank and usage statistics |
| **Ops & Settings** | System settings, failure logs, issue reports, announcements, admin security, HA Cluster and banned emails/IPs |

Role differences:

- **Global administrators**: can access **Node Center** and **Console**;
- **Tenant administrators**: can access tenant-level items such as user governance, invitation codes, marketplace, knowledge, digital assets, IM, machines, model services, service cards and usage statistics.

---

<a id="常用管理任务"></a>

## Common admin tasks

<a id="用户与租户"></a>

### Users and tenants

- Create/edit/disable tenants and set corporate email domains and visibility;
- Create tenant administrators;
- View user lists, ban users and manage the blacklist;
- Manage invitation codes and referral registration.

Related APIs: `/api/admin/login/tenants`, tenant CRUD and user/blacklist endpoints.

<a id="机器与会话"></a>

### Machines and sessions

- View machine and session lists;
- Debug session status and view failure logs;
- Hub provides the remote command entry and WebSocket session channel.

<a id="模型与计费"></a>

### Models and billing

- Configure LLM providers and test connections;
- Manage endpoint API keys, service groups and model services;
- Create service cards and view usage statistics and access logs;
- Configure `system-free` credits and class-head policies (if visible in your version).

<a id="节点中心hub-center"></a>

### Node Center (Hub Center)

Register a Hub in **Node Center**:

- **Primary Corporate Email Domain** / **Corporate Email Domains** (multiple domains separated by commas or newlines; the first is the primary routing domain);
- After submitting `POST /api/admin/center/register`, you'll see **Registration submitted. Please confirm via the administrator email.**;
- Registration can be triggered manually in the console or automatically at Hub startup;
- Registration information includes `installation_id`, `owner_email`, `recovery_secret`, `public_base_url` and corporate email domains.

<a id="其他"></a>

### Other

- Digital assets toggle (off by default, can be enabled via environment variable);
- Email (SMTP) settings;
- Issue reports, announcements and the gossip wall;
- Multi-node hot standby and node registration;
- Backup/restore and migration.

---

<a id="部署与配置速查"></a>

## Deployment and configuration quick reference

Configuration file: `hub/configs/config.yaml` (copied from `config.example.yaml`); specify it on the command line with `--config`.

| Config item | Default | Description |
| --- | --- | --- |
| `server.listen_host` / `port` | `0.0.0.0:9399` | Listening address |
| `server.public_base_url` | `https://hub.example.com` | External address; must be configured correctly |
| `tls.enabled` / `cert` / `key` | Enabled in the example; off by default in code, certificates auto-generated | TLS settings |
| `database.driver` / `dsn` | `sqlite` / `./data/maclaw-hub.db` | Database |
| `database.wal` / `busy_timeout_ms` | `true` / `10000` | SQLite parameters |
| `identity.enrollment_mode` | `open` | `open` / `approval` / `manual` |
| `identity.allow_self_enroll` | `true` | Whether self-registration is allowed |
| `center.enabled` | `true` | Whether to connect to HubCenter |
| `center.base_url(s)` | `https://hubs.mypapers.top`、`https://hubs.maclaw.top`、`https://hubs2.maclaw.top` | Code default list |
| `center.heartbeat_interval_sec` | `30` | Heartbeat interval |
| `hub.name` / `visibility` | `MaClaw Hub` / `private` | Hub name and visibility |
| `mail.*` | SMTP parameters | Email delivery |
| `logging.level` / `dir` | `info` / `./data/logs` | Logs |
| `backup.*` | Off; `./data/backups`; retain for 7/30 days | Backup policy |
| `replica.node_id` / `shared_secret` / `peers` | `hub-a` / empty | Multiple replicas |

Common environment variables: `MACLAW_HUB_CA_FILE`, `MACLAW_HUB_TLS_INSECURE`, `MACLAW_HUB_ALLOW_HTTP`, `MACLAW_DESKTOP_API_TOKEN`, `MACLAW_HUB_BOT_FILES_DIR`, etc.

---

<a id="启动与维护命令"></a>

## Startup and maintenance commands

```sh
# 开发运行
go run ./cmd/hub
go run ./cmd/hub --config ./configs/config.yaml

# Windows 一键脚本（自动复制示例配置）
run.cmd

# Linux 构建
go build -o maclaw-hub ./cmd/hub
./start.sh

# CLI 子命令
maclaw-hub admin reset
maclaw-hub backup
maclaw-hub restore
maclaw-hub tenant
maclaw-hub help
```

Health checks: `/healthz`、`/healthz/ready`、`/version`、`/api/version` and `/api/admin/status`. For debugging, Hub also exposes pprof at `127.0.0.1:6060`.

---

<a id="安全提示"></a>

## Security tips

- Don't reuse the administrator password and `recovery_secret`;
- Tightening the registration mode from `open` to `approval` reduces spam accounts;
- Back up the database regularly and verify the restore process;
- Expose only necessary ports and terminate TLS at a reverse proxy;
- Blur `machine_token`, API keys and verification codes when viewing logs/screenshots.

---

<a id="源码依据"></a>

## Source basis

- [hub/web/admin/admin.js](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/hub/web/admin/admin.js)
- [hub/configs/config.example.yaml](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/hub/configs/config.example.yaml)
- [hub/cmd/hub/main.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/hub/cmd/hub/main.go)
- [docs/03-hub-auth-and-admin.md](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/docs/03-hub-auth-and-admin.md)
