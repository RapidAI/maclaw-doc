<!-- compat-anchors -->
<a id="desktopd-部署运维与排障"></a>

# desktopd deployment, operations and troubleshooting

<!-- i18n-switcher -->
> **语言 / Language / 語言 / Хэл:** [简体中文](../../../zh-CN/docs/desktopd/operations.md) · [English](operations.md) · [繁體中文](../../../zh-TW/docs/desktopd/operations.md) · [Монгол](../../../mn-Cyrl/docs/desktopd/operations.md)


[Back to home](../../README.md) · [desktopd overview](index.md) · [Configuration in detail](configuration.md)

> **Admin / Operator section.** All commands in this guide run on the deployment host.

---

<a id="部署"></a>

## Deployment

<a id="前提条件"></a>

### Prerequisites

- A Linux x86_64 / aarch64 host;
- Docker and systemd;
- Access to an image registry, or a local `maclaw-gui:2` image;
- Expose only the necessary ports; the API binds to `127.0.0.1:18081` by default.

<a id="常用部署方式"></a>

### Common deployment methods

```sh
# Windows 运维机执行（可带目标主机别名）
deploy_desktopd.cmd [mypapers|maclaw|<host>]

# Linux / macOS
deploy/linux/rollout_desktop_gui2.sh

# 本地构建二进制
go build -o bin/desktopd ./desktopd/cmd/desktopd
```

The deployment script installs the binary, generates `DESKTOPD_TOKEN` on first run, writes `.env`, builds/checks the image and registers the systemd service `maclaw-desktopd`. The initially generated token is not printed to the console.

> Don't use the deployment script for routine binary updates on desktops already running in production: it rewrites the systemd unit and may rebuild the image. For routine updates, just replace the binary and restart the service.

---

<a id="服务管理"></a>

## Service management

```sh
# 启动 / 重启 / 停止
systemctl restart maclaw-desktopd
systemctl stop maclaw-desktopd

# 状态
systemctl status maclaw-desktopd

# 日志
journalctl -u maclaw-desktopd -f
tail -F <deployment directory>/logs/desktopd.log
```

Stopping desktopd does not stop existing containers; they can keep running.

If Ubuntu 18.04 / systemd 237 fails to start because of `StandardOutput=append:`, remove the `StandardOutput/Error=append:` lines from the systemd unit, then run:

```sh
systemctl daemon-reload
systemctl restart maclaw-desktopd
```

---

<a id="管理面板"></a>

## Admin panel

1. Open `http://127.0.0.1:18081/admin` locally;
2. For remote access, use a tunnel:

   ```sh
   ssh -L 18081:127.0.0.1:18081 <user>@<host>
   ```

3. Initialize the panel admin account on first use (loopback only by default);
4. In the panel you can:
   - View `/admin/api/overview` status and containers;
   - Add/remove extra API keys;
   - Configure the outbound proxy and proxy token;
   - Check HubLink status and perform registration.

---

<a id="hublink-注册"></a>

## HubLink registration

<a id="方式一环境变量自动注册"></a>

### Method 1: automatic registration via environment variables

Configure in `.env`:

```dotenv
DESKTOPD_HUB_URL=https://hub.example.com
DESKTOPD_HUB_ENROLL_CODE=<16-digit hexadecimal one-time code>
```

On first launch, desktopd exchanges the enrollment code for `node_id` / `node_secret` / `hub_url` and writes them to `<stateDir>/hub_link.json` (mode 0600). The enrollment code is valid for 3 hours, can be used once, and belongs to a tenant of the issuing Hub.

After registration, desktopd reports host capacity, desktop dimensions and its intranet address:

- `POST /api/v1/edge/capacity`
- `POST /api/v1/edge/resources`
- `POST /api/v1/edge/direct-base`

<a id="方式二面板调用"></a>

### Method 2: panel call

The GUI or admin panel can call `POST /v1/hub/link` to register/unregister and `GET /v1/hub/link` to check status.

<a id="方式三botnode-隧道"></a>

### Method 3: botnode tunnel

With `DESKTOPD_HUB_LINK=off`, desktopd does not connect to Hub directly; botnode establishes an outbound tunnel and Hub records the internal address `http://desktopd.<node id>.node.invalid`.

<a id="hub-侧配置"></a>

### Hub-side configuration

Hub administrators register the desktop service with `POST /api/admin/desktop-services`, putting any panel API key in `access_token`. See `desktopd/deploy/desktop_service.settings.example.json` for a sample configuration.

---

<a id="api-速查"></a>

## API quick reference

All `/v1/*` endpoints accept the primary `DESKTOPD_TOKEN` or an extra key issued by the panel (Bearer).

| Group | Endpoints |
| --- | --- |
| Health | `GET /v1/health`、`GET /v1/hub/link` |
| Session lifecycle | `POST /v1/desktops`、`/session`、`/view`、`/nudge`、`/ensure`、`/stop`、`/restart`、`/reset` |
| Display and control | `POST /v1/desktops/app`、`/open`、`/ctl`，`GET\|POST /v1/desktops/screenshot` |
| Files and commands | `POST /v1/desktops/file`、`/upload`、`/bash`、`/http`、`/install` |
| Computer Use | `POST /mcp` (Streamable HTTP, using the screen gate token) |
| Bot | `POST /v1/desktops/bot-release`、`/bot-prune` |
| Tunneled display | `/v1/desktops/tunnel/<userkey>/{cdp,vnc/...}`、`/v1/desktops/viewer/<ticket>/...` |
| Panel | `/admin`、`/admin/api/*` |

> Tunnel / CDP / noVNC do not use the desktopd API token; the in-container gate validates the Bearer token, which is distributed as URL userinfo. Don't post such URLs in public channels.

---

<a id="令牌轮换"></a>

## Token rotation

Recommended order:

1. **Add** an API key in the desktop admin panel;
2. Update the Hub desktop service configuration to use the new key;
3. Verify that `/v1/health` and session creation work;
4. Return to the panel and **delete** the old key;
5. To replace the primary token, change `DESKTOPD_TOKEN` in `.env`, restart the service and update all consumers.

---

<a id="故障排查"></a>

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| Port already in use at startup | Check `DESKTOPD_ADDR` and existing processes; the default should be `127.0.0.1:18081` |
| `/v1/*` returns 401 | Check that the token in `.env` matches `access_token` in the Hub configuration |
| Container image missing | Check `DESKTOPD_IMAGE_SOURCE`, network access and `DESKTOPD_IMAGE_PULL_TIMEOUT` |
| noVNC black screen | Check the supervisor, Xvfb and Chromium status; when H.264 is unavailable it falls back to noVNC automatically |
| No H.264 stream | Confirm the container does not set `MACLAW_DESKTOP_H264=off` and that the browser supports WebCodecs/MSE |
| Panel cannot be initialized remotely | Loopback only by default; use an SSH tunnel, or explicitly set `DESKTOPD_ALLOW_REMOTE_SETUP=1` |
| Token appears in logs | Redact with `sed -E 's/desktop:[0-9a-f]{16,}@/desktop:<redacted>@/g'` before sharing |
| HubLink registration fails | Check whether the enrollment code has expired or been used, whether the Hub URL is reachable and whether the state directory is writable |
| Cross-tenant request rejected | After enrollment, `guardDesktopTenant` rejects cross-tenant requests; confirm the caller's identity |

---

<a id="安全边界"></a>

## Security boundaries

- Desktops are Docker containers, **not VMs**; the docs explicitly place Firecracker / CRIU outside the current host scope;
- `allow_bash` / `install` are enabled only by administrators, and `/mcp` does not allow `desktop_install`;
- MCP human takeover is on by default (`DESKTOPD_MCP_TAKEOVER`);
- The proxy never forwards to loopback, private networks or cloud metadata addresses;
- Enrollment codes and node secrets are never logged; HubLink credential files have mode 0600.

---

<a id="源码依据"></a>

## Source basis

- [desktopd/remote_deploy.sh](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/desktopd/remote_deploy.sh)
- [desktopd/http.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/desktopd/http.go)
- [desktopd/hublink.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/desktopd/hublink.go)
- [deploy_desktopd.cmd](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/deploy_desktopd.cmd)
- [docs/desktop-gui-v2.md](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/docs/desktop-gui-v2.md)
