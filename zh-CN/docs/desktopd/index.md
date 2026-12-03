# desktopd 总览

<!-- i18n-switcher -->
> **语言 / Language / 語言 / Хэл:** [简体中文](index.md) · [English](../../../en/docs/desktopd/index.md) · [繁體中文](../../../zh-TW/docs/desktopd/index.md) · [Монгол](../../../mn-Cyrl/docs/desktopd/index.md)


[返回首页](../../README.md) · [配置详解](configuration.md) · [部署、运维与排障](operations.md) · [MaClawSrv](../maclawsrv/index.md)

> **面向用户与运维的说明。** 普通用户一般不直接运行 desktopd；它通常由管理员部署，Hub 或 MaClawSrv 在需要“云桌面”时调用它。

---

## desktopd 是什么

desktopd 是一个 Linux 守护进程：在一台装有 Docker 的主机上，为每个 `tenant + user` 运行一个独立的 **Chromium 桌面容器**。Hub 的桌面池与 MaClawSrv 通过 HTTP `/v1/*` API 调用它。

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

> **不要混淆两套“远程”**：仓库中 `docs/01-desktop-remote-engine.md` 与 `docs/REMOTE_USAGE_AND_DEPLOYMENT.md` 描述的是早期 Windows 本地 GUI + PTY/ConPTY + Hub 同步方案（路径还是旧的 `D:/workprj/aicoder`），**不是**这里的 Go `desktopd` 守护进程。详见 [文档边界与源码依据](../common/source-and-status.md)。

---

## 用户能用它做什么

| 能力 | 说明 |
| --- | --- |
| 远程桌面 | 为当前用户启动独立桌面，返回 CDP / noVNC 观看地址 |
| 看屏与接管 | 截图（PNG）、H.264/WebCodecs 观看、键鼠接管；noVNC 作为回退 |
| Computer Use | 通过 `/v1/desktops/ctl` 或 `/mcp` 执行截图、点击、键入、滚动、拖拽、窗口/剪贴板/无障碍树等操作 |
| 文件与命令 | `/v1/desktops/file`、`/upload`、`/bash`、`/http`、`/install` |
| 会话管理 | `/view`、`/nudge`、`/ensure`、`/stop`、`/restart`、`/reset` |
| 状态与健康 | `GET /v1/health`、`GET /v1/hub/link`、管理面板 `/admin/api/overview` |
| 管理面板 | `/admin` 中查看容器、管理 API key、代理设置、HubLink 状态 |

> desktopd **自身没有审批端点**。危险动作的控制与审批由 Hub / 数字员工侧策略处理；MCP 的人工接管默认开启。

---

## 快速检查（用户/运维）

```sh
# 健康检查（需要 Bearer token）
curl -H "Authorization: Bearer <DESKTOPD_TOKEN>" \
  http://<desktopd 主机>:18081/v1/health

# 服务状态
systemctl status maclaw-desktopd

# 日志
journalctl -u maclaw-desktopd -f
tail -F <部署目录>/logs/desktopd.log
```

健康响应包含 `ok`、`proxy`、`component`、`version`、`protocol_version`、`commit`、`built_at`、`version_info` 等字段。

管理面板默认在 `http://<desktopd 地址>:18081/admin`；因为部署时 API 绑定 `127.0.0.1`，远程访问通常用 SSH 隧道：

```sh
ssh -L 18081:127.0.0.1:18081 <user>@<host>
```

---

## 桌面容器规格

| 项目 | 默认值 |
| --- | --- |
| 镜像 | `maclaw-gui:2`（公开镜像 `ghcr.io/rapidai/maclaw-gui:2`） |
| 系统 | Debian 12 + XFCE、Thunar、终端、Mousepad |
| 浏览器 | Chromium、fcitx5 拼音、Noto CJK 字体 |
| 远程画面 | noVNC；H.264/WebCodecs 默认开启，可回退 |
| 屏幕 | `1440x900x24`，可用 `MACLAW_DESKTOP_GEOMETRY` 覆盖 |
| 资源 | `3g` 内存 / `1.5` CPU / `1g` shm，纯 CPU 软件渲染 |
| 每用户容器名 | `maclaw-desktop-<key>` |

---

## 与 Hub 的连接方式

方式一：**desktopd HubLink（默认开启）**

- 用一次性 enrollment code 换取 `node_id` / `node_secret` / `hub_url`；
- 凭证写入状态目录的 `hub_link.json`，权限 0600；
- 报名码为 16 位十六进制，3 小时有效，只能使用一次；
- 内网 desktopd 不需要公网地址，Hub 可通过自拨隧道访问。

方式二：**botnode 隧道模式**

- 设置 `DESKTOPD_HUB_LINK=off`；
- 由 botnode 建立出站隧道，desktopd 自己不连 Hub；
- Hub 记录内部地址 `http://desktopd.<node id>.node.invalid`。

详见 [部署、运维与排障](operations.md#hublink-注册)。

---

## 新手常见问题

- **需要自己安装 desktopd 吗？** 一般不需要；只有管理员在云端桌面节点上部署。
- **desktopd 和 GUI 里的桌面操控一样吗？** 不是。GUI 托盘里的 **桌面操控 (Computer Use)** 是本地桌面控制；desktopd 是 Docker 容器里的云桌面。
- **云桌面打不开？** 先看 `/v1/health` 与容器状态，再查 `logs/desktopd.log`。
- **token 泄露怎么办？** 按 [令牌轮换](operations.md#令牌轮换) 的顺序处理。

---

## 源码依据

- [desktopd/README.md](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/desktopd/README.md)
- [desktopd/cmd/desktopd/main.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/desktopd/cmd/desktopd/main.go)
- [desktopd/hublink.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/desktopd/hublink.go)
- [docs/desktop-gui-v2.md](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/docs/desktop-gui-v2.md)
