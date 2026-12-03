<!-- compat-anchors -->
<a id="desktopd-总览"></a>

# desktopd overview

<!-- i18n-switcher -->
> **语言 / Language / 語言 / Хэл:** [简体中文](../../../zh-CN/docs/desktopd/index.md) · [English](index.md) · [繁體中文](../../../zh-TW/docs/desktopd/index.md) · [Монгол](../../../mn-Cyrl/docs/desktopd/index.md)


[Back to home](../../README.md) · [Configuration in detail](configuration.md) · [Deployment, operations and troubleshooting](operations.md) · [MaClawSrv](../maclawsrv/index.md)

> **For users and operators.** Regular users don't run desktopd directly; it's usually deployed by an administrator and invoked by Hub or MaClawSrv whenever a "cloud desktop" is needed.

---

<a id="desktopd-是什么"></a>

## What is desktopd

desktopd is a Linux daemon that runs a separate **Chromium desktop container** for each `tenant + user` on a Docker-equipped host. Hub's desktop pool and MaClawSrv call it through the HTTP `/v1/*` API.

```text
Hub / MaClawSrv
      │  HTTP /v1/*（Bearer token）
      ▼
desktopd（Linux 守护进程，默认 18081）
      │  docker run / exec
      ▼
maclaw-desktop-<key> 容器
      │  desktop_supervisor.py
      ▼
Xvfb + XFCE + Chromium + noVNC + CDP gate
```

> **Don't confuse two different "remote" systems**: `docs/01-desktop-remote-engine.md` and `docs/REMOTE_USAGE_AND_DEPLOYMENT.md` in the repository describe the early Windows local GUI + PTY/ConPTY + Hub sync approach (still using the old `D:/workprj/aicoder` path). They are **not** the Go `desktopd` daemon described here. See [Documentation scope and source basis](../common/source-and-status.md).

---

<a id="用户能用它做什么"></a>

## What users can do with it

| Capability | Description |
| --- | --- |
| Remote desktop | Starts a separate desktop for the current user and returns a CDP / noVNC viewing address |
| Screen viewing and takeover | Screenshots (PNG), H.264/WebCodecs viewing, keyboard/mouse takeover; noVNC as fallback |
| Computer Use | Take screenshots, click, type, scroll, drag, and operate windows/clipboard/accessibility tree through `/v1/desktops/ctl` or `/mcp` |
| Files and commands | `/v1/desktops/file`, `/upload`, `/bash`, `/http`, `/install` |
| Session management | `/view`, `/nudge`, `/ensure`, `/stop`, `/restart`, `/reset` |
| Status and health | `GET /v1/health`, `GET /v1/hub/link`, admin panel `/admin/api/overview` |
| Admin panel | View containers, manage API keys, configure proxy settings and check HubLink status in `/admin` |

> desktopd **has no approval endpoint of its own**. Control and approval of risky actions are handled by policies on the Hub / Digital Employee side; MCP human takeover is enabled by default.

---

<a id="快速检查用户运维"></a>

## Quick checks (users / operators)

```sh
# 健康检查（需要 Bearer token）
curl -H "Authorization: Bearer <DESKTOPD_TOKEN>" \
  http://<desktopd host>:18081/v1/health

# 服务状态
systemctl status maclaw-desktopd

# 日志
journalctl -u maclaw-desktopd -f
tail -F <deployment directory>/logs/desktopd.log
```

The health response includes fields such as `ok`, `proxy`, `component`, `version`, `protocol_version`, `commit`, `built_at` and `version_info`.

The admin panel is at `http://<desktopd address>:18081/admin` by default; because the API binds to `127.0.0.1` at deployment, remote access usually uses an SSH tunnel:

```sh
ssh -L 18081:127.0.0.1:18081 <user>@<host>
```

---

<a id="桌面容器规格"></a>

## Desktop container specifications

| Item | Default |
| --- | --- |
| Image | `maclaw-gui:2` (public image `ghcr.io/rapidai/maclaw-gui:2`) |
| OS | Debian 12 + XFCE, Thunar, terminal, Mousepad |
| Browser | Chromium, fcitx5 Pinyin, Noto CJK fonts |
| Remote display | noVNC; H.264/WebCodecs enabled by default, with fallback |
| Screen | `1440x900x24`, overridable with `MACLAW_DESKTOP_GEOMETRY` |
| Resources | `3g` memory / `1.5` CPU / `1g` shm, CPU-only software rendering |
| Per-user container name | `maclaw-desktop-<key>` |

---

<a id="与-hub-的连接方式"></a>

## How it connects to Hub

Method 1: **desktopd HubLink (enabled by default)**

- Exchange a one-time enrollment code for `node_id` / `node_secret` / `hub_url`;
- Credentials are written to `hub_link.json` in the state directory with mode 0600;
- The enrollment code is 16 hexadecimal characters, valid for 3 hours and usable only once;
- An intranet desktopd needs no public address; Hub can reach it through a self-dialed tunnel.

Method 2: **botnode tunnel mode**

- Set `DESKTOPD_HUB_LINK=off`;
- botnode establishes an outbound tunnel; desktopd does not connect to Hub itself;
- Hub records the internal address `http://desktopd.<node id>.node.invalid`.

See [Deployment, operations and troubleshooting](operations.md#hublink-注册).

---

<a id="新手常见问题"></a>

## Common questions for new users

- **Do I need to install desktopd myself?** Usually not; only administrators deploy it on cloud desktop nodes.
- **Is desktopd the same as Computer Use in the GUI?** No. **Computer Use** in the GUI tray is local desktop control; desktopd is a cloud desktop in a Docker container.
- **The cloud desktop won't open?** Check `/v1/health` and the container status first, then `logs/desktopd.log`.
- **A token leaked?** Follow the order in [Token rotation](operations.md#令牌轮换).

---

<a id="源码依据"></a>

## Source basis

- [desktopd/README.md](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/desktopd/README.md)
- [desktopd/cmd/desktopd/main.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/desktopd/cmd/desktopd/main.go)
- [desktopd/hublink.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/desktopd/hublink.go)
- [docs/desktop-gui-v2.md](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/docs/desktop-gui-v2.md)
