<!-- compat-anchors -->
<a id="desktopd-配置详解"></a>

# desktopd configuration in detail

<!-- i18n-switcher -->
> **语言 / Language / 語言 / Хэл:** [简体中文](../../../zh-CN/docs/desktopd/configuration.md) · [English](configuration.md) · [繁體中文](../../../zh-TW/docs/desktopd/configuration.md) · [Монгол](../../../mn-Cyrl/docs/desktopd/configuration.md)


[Back to home](../../README.md) · [desktopd overview](index.md) · [Deployment, operations and troubleshooting](operations.md)

> **Admin / Operator section.** desktopd has no command-line arguments; all configuration is read from environment variables. Deployment scripts write these variables to a `.env` file, which systemd loads via `EnvironmentFile`.

---

<a id="配置文件位置"></a>

## Configuration file locations

| Deployment method | Configuration file | Mode |
| --- | --- | --- |
| Regular deployment | `/data/soft/maclaw_desktopd/.env` | 600 |
| Bot node runbook | `/etc/maclaw/desktopd.env` | 600 |
| Example | `desktopd/deploy/desktopd.env.example` | — |

The format is plain `KEY=VALUE`, not YAML.

- The state directory defaults to `data` (pointing to `<deployment directory>/state` when deployed);
- HubLink credentials are in `<stateDir>/hub_link.json`;
- `DESKTOPD_STATE_DIR=off` completely disables the admin panel;
- The binary itself has no `flag` / `os.Args` arguments; the deployment script's positional arguments (`mypapers`, `maclaw`, `<host>`) are not desktopd arguments.

---

<a id="常用变量用户最可能接触"></a>

## Common variables (most likely to be encountered by users)

| Variable | Default | Purpose |
| --- | --- | --- |
| `DESKTOPD_TOKEN` | None, **required** | Primary Bearer key for `/v1/*`; the process exits if it is unset |
| `DESKTOPD_ADDR` | Binary: `:18081`; deployment writes `127.0.0.1:18081` | API listening address; set it explicitly when running the binary directly |
| `DESKTOPD_ADVERTISE_HOST` | Hostname at deployment | External API name; without PUBLIC_URL, CDP/noVNC uses `https://<host>/v1/desktops/tunnel/...` |
| `DESKTOPD_PUBLIC_URL` | Empty | Overrides the public tunnel base URL, e.g. `https://dockerd.example.com` |
| `DESKTOPD_PUBLISH_BIND` | `127.0.0.1` | Publish binding for container browser/screen ports; `0.0.0.0` is rejected |
| `DESKTOPD_INTRANET` | Off | Intranet desktop mode: ignores external addresses; session URLs go through Hub link |
| `DESKTOPD_STATE_DIR` | `data` | Panel accounts, extra keys and HubLink state; `off` disables the panel |
| `DESKTOPD_MAX_IDLE` | Empty (never reclaimed) | Idle reclamation timeout, e.g. `24h`; `20m` recommended |
| `DESKTOPD_LOG_FILE` | `logs/desktopd.log` | Self-managed rotating log; `off` writes to stderr only |
| `DESKTOPD_LOG_MAX_BYTES` / `_MAX_FILES` | `32MiB` / `5` | Maximum file size and number of retained files |
| `DESKTOPD_LOG_STDERR` | On | Also output to stderr / journal; `0` disables it |
| `DESKTOPD_IMAGE_SOURCE` | `ghcr.io/rapidai/maclaw-gui:2` | Pull source when the local image is missing; supports `@sha256:` and `off` |
| `DESKTOPD_IMAGE_PULL_TIMEOUT` | `30m` | Pull timeout (Go duration) |
| `DESKTOPD_ALLOW_REMOTE_SETUP` | Off | `1` allows one-time panel initialization from non-loopback addresses |

---

<a id="hublink-与网络变量"></a>

## HubLink and network variables

| Variable | Default | Purpose |
| --- | --- | --- |
| `DESKTOPD_HUB_URL` / `DESKTOPD_HUB_ENROLL_CODE` | Empty | A pair of values for automatic Hub registration on first launch |
| `DESKTOPD_HUB_LINK` | On | `off` removes HubLink routes and registers through the botnode tunnel instead |
| `DESKTOPD_PROXY` | Off | `1` enables the built-in outbound forward proxy |
| `DESKTOPD_PROXY_ADDR` | `:18082` | Proxy listening address; must be reachable by consumers |
| `DESKTOPD_PROXY_TOKEN` | Empty → falls back to `DESKTOPD_TOKEN` | Proxy key |
| `DESKTOPD_PROXY_TLS_CERT` / `_KEY` | Empty | Proxy TLS certificate and private key |
| `DESKTOPD_PROXY_DIRECT` | `xiaohongshu.com,xhscdn.com` | Direct-connect suffix allowlist; `off` sends everything upstream |
| `DESKTOPD_UPSTREAM_PROXY` | Empty | Cascading upstream proxy URL |
| `DESKTOPD_UPSTREAM_PROXY_APPLY` | Off | `1` writes a dockerd drop-in and restarts Docker |
| `DESKTOPD_UPSTREAM_PROXY_NO_PROXY` | Default list | Overrides the no-proxy list |
| `DESKTOPD_DESKTOP_PROXY_URL` | Empty | Proxy URL injected into the container; must be an RFC1918 IP + port |

---

<a id="其他代码读取的变量"></a>

## Other variables read by the code

These variables are not listed in the main README table but are read in the source code:

| Variable | Default | Purpose |
| --- | --- | --- |
| `DESKTOPD_SLEEP` | Off | Enables stage-2 sleep: after a fixed 5 minutes idle, flush first then stop the container; when enabled it supersedes `MAX_IDLE` |
| `DESKTOPD_WORKSPACE_MAX_IDLE` | `24h` | Headless workspace reclamation |
| `DESKTOPD_TOOL_WORKSPACE` | On | Tool workspace toggle; `off` disables it |
| `DESKTOPD_BOOT_WATCH` | On | Restores the display after a container restart, polling every 20 seconds |
| `DESKTOPD_COMPUTER_DIR` | Default directory | Per-user computer metadata directory |
| `DESKTOPD_MCP` | On | With `off`, `/mcp` returns 404 |
| `DESKTOPD_MCP_TAKEOVER` | On | `off` allows control even while someone is watching |
| `DESKTOPD_CPUS_FLOOR` / `DESKTOPD_BOT_CPUS_EACH` / `DESKTOPD_HOST_CPU_RESERVE` | `3` / `0.75` / `0.5` | CPU calculation for bot shared desktops |
| `DESKTOPD_BOT_ACTIVE_MINUTES` | `30m` | Bot activity window |

---

<a id="部署脚本专用变量"></a>

## Deployment-script-only variables

These variables are used by `deploy_desktopd.cmd` / deployment scripts and do not reach the desktopd binary:

| Variable | Default | Purpose |
| --- | --- | --- |
| `DESKTOPD_IMAGE` | `maclaw-gui:2` | Target image |
| `DESKTOPD_IMAGE_FROM` | `build` | `build` / `pull` / `auto` |
| `DESKTOPD_BASE_IMAGE` / `DESKTOPD_APT_MIRROR` | Depends on environment | Build source and mirror source |
| `DESKTOPD_SKIP_IMAGE_BUILD` | `0` | `1` skips host-side build |
| `DESKTOPD_PORT` | `18081` | Deployment port |
| `DESKTOPD_BIND_ADDR` / `DESKTOPD_DEPLOY_DIR` | Depends on script | Bind address and deployment directory |
| `DESKTOPD_REDROID_IMAGE*` | Depends on script | Optional Android container image |

---

<a id="示例-env占位符不要直接用于生产"></a>

## Example `.env` (placeholders, do not use directly in production)

```dotenv
DESKTOPD_TOKEN=replace-with-a-long-random-token
DESKTOPD_ADDR=127.0.0.1:18081
DESKTOPD_ADVERTISE_HOST=desktop.example.com
DESKTOPD_PUBLISH_BIND=127.0.0.1
DESKTOPD_STATE_DIR=/data/soft/maclaw_desktopd/state
DESKTOPD_MAX_IDLE=24h
DESKTOPD_LOG_FILE=/data/soft/maclaw_desktopd/logs/desktopd.log
DESKTOPD_IMAGE_SOURCE=ghcr.io/rapidai/maclaw-gui:2
DESKTOPD_IMAGE_PULL_TIMEOUT=30m
```

---

<a id="安全提示"></a>

## Security tips

- Keep `.env` at mode 600; use 700 for the backup directory;
- The primary token, proxy key and gate token must be different and must not be exposed;
- A proxy key sent over plaintext HTTP Basic is visible on the public internet; use TLS or restrict source IPs;
- First-time panel setup allows loopback only by default; set `DESKTOPD_ALLOW_REMOTE_SETUP=1` only if clearly needed;
- Before sharing logs, redact URL userinfo such as `desktop:<token>@` with a regex.

---

<a id="源码依据"></a>

## Source basis

- [desktopd/deploy/desktopd.env.example](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/desktopd/deploy/desktopd.env.example)
- [desktopd/cmd/desktopd/main.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/desktopd/cmd/desktopd/main.go)
- [desktopd/admin.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/desktopd/admin.go)
- [desktopd/mcp.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/desktopd/mcp.go)
