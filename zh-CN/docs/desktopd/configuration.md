# desktopd 配置详解

<!-- i18n-switcher -->
> **语言 / Language / 語言 / Хэл:** [简体中文](configuration.md) · [English](../../../en/docs/desktopd/configuration.md) · [繁體中文](../../../zh-TW/docs/desktopd/configuration.md) · [Монгол](../../../mn-Cyrl/docs/desktopd/configuration.md)


[返回首页](../../README.md) · [desktopd 总览](index.md) · [部署、运维与排障](operations.md)

> **管理员 / 运维章节。** desktopd 没有命令行参数，全部配置通过环境变量读入；部署脚本把这些变量写进 `.env` 文件，由 systemd `EnvironmentFile` 加载。

---

## 配置文件位置

| 部署方式 | 配置文件 | 权限 |
| --- | --- | --- |
| 常规部署 | `/data/soft/maclaw_desktopd/.env` | 600 |
| Bot 节点 runbook | `/etc/maclaw/desktopd.env` | 600 |
| 示例 | `desktopd/deploy/desktopd.env.example` | — |

格式是纯 `KEY=VALUE`，不是 YAML。

- 状态目录默认是 `data`（部署时指向 `<部署目录>/state`）；
- HubLink 凭证在 `<stateDir>/hub_link.json`；
- `DESKTOPD_STATE_DIR=off` 完全禁用管理面板；
- 二进制本身没有 `flag` / `os.Args` 参数；部署脚本的位置参数（`mypapers`、`maclaw`、`<host>`）不是 desktopd 参数。

---

## 常用变量（用户最可能接触）

| 变量 | 默认值 | 作用 |
| --- | --- | --- |
| `DESKTOPD_TOKEN` | 无，**必填** | `/v1/*` 主 Bearer key；未设置会直接退出 |
| `DESKTOPD_ADDR` | 二进制 `:18081`；部署写 `127.0.0.1:18081` | API 监听地址；裸跑二进制请显式设置 |
| `DESKTOPD_ADVERTISE_HOST` | 部署时设为主机名 | 对外 API 名；未设 PUBLIC_URL 时 CDP/noVNC 走 `https://<host>/v1/desktops/tunnel/...` |
| `DESKTOPD_PUBLIC_URL` | 空 | 覆盖隧道公开基址，如 `https://dockerd.example.com` |
| `DESKTOPD_PUBLISH_BIND` | `127.0.0.1` | 容器浏览器/屏幕端口发布绑定；`0.0.0.0` 会被拒绝 |
| `DESKTOPD_INTRANET` | 关 | 内网桌面模式：忽略对外地址，会话 URL 走 Hub link |
| `DESKTOPD_STATE_DIR` | `data` | 面板账号、额外 key、HubLink 状态；`off` 禁用面板 |
| `DESKTOPD_MAX_IDLE` | 空（永不回收） | 空闲回收超时，如 `24h`；推荐 `20m` |
| `DESKTOPD_LOG_FILE` | `logs/desktopd.log` | 自写轮转日志；`off` 只写 stderr |
| `DESKTOPD_LOG_MAX_BYTES` / `_MAX_FILES` | `32MiB` / `5` | 单文件大小与保留份数 |
| `DESKTOPD_LOG_STDERR` | 开 | 是否同时输出到 stderr / journal；`0` 关闭 |
| `DESKTOPD_IMAGE_SOURCE` | `ghcr.io/rapidai/maclaw-gui:2` | 缺少本地镜像时的拉取源；支持 `@sha256:`、`off` |
| `DESKTOPD_IMAGE_PULL_TIMEOUT` | `30m` | 拉取超时（Go duration） |
| `DESKTOPD_ALLOW_REMOTE_SETUP` | 关 | `1` 允许非 loopback 一次性面板初始化 |

---

## HubLink 与网络变量

| 变量 | 默认值 | 作用 |
| --- | --- | --- |
| `DESKTOPD_HUB_URL` / `DESKTOPD_HUB_ENROLL_CODE` | 空 | 首启自动向 Hub 注册的一对值 |
| `DESKTOPD_HUB_LINK` | 开 | `off` 移除 HubLink 路由，改由 botnode 隧道注册 |
| `DESKTOPD_PROXY` | 关 | `1` 开启内置出网正向代理 |
| `DESKTOPD_PROXY_ADDR` | `:18082` | 代理监听地址；必须对消费者可达 |
| `DESKTOPD_PROXY_TOKEN` | 空 → 回退 `DESKTOPD_TOKEN` | 代理 key |
| `DESKTOPD_PROXY_TLS_CERT` / `_KEY` | 空 | 代理 TLS 证书与私钥 |
| `DESKTOPD_PROXY_DIRECT` | `xiaohongshu.com,xhscdn.com` | 直连后缀白名单；`off` 全走上游 |
| `DESKTOPD_UPSTREAM_PROXY` | 空 | 级联上游代理 URL |
| `DESKTOPD_UPSTREAM_PROXY_APPLY` | 关 | `1` 写 dockerd drop-in 并重启 docker |
| `DESKTOPD_UPSTREAM_PROXY_NO_PROXY` | 默认列表 | 覆盖 no-proxy 列表 |
| `DESKTOPD_DESKTOP_PROXY_URL` | 空 | 注入容器的代理 URL，必须是 RFC1918 IP + 端口 |

---

## 其他代码读取的变量

这些变量未在 README 主表中列出，但在源码中读取：

| 变量 | 默认值 | 作用 |
| --- | --- | --- |
| `DESKTOPD_SLEEP` | 关 | 开启 stage2 睡眠：固定 5 分钟空闲，先 flush 再停容器；开启后取代 `MAX_IDLE` |
| `DESKTOPD_WORKSPACE_MAX_IDLE` | `24h` | headless 工作区回收 |
| `DESKTOPD_TOOL_WORKSPACE` | 开 | 工具工作区开关；`off` 关闭 |
| `DESKTOPD_BOOT_WATCH` | 开 | 容器重启后恢复画面，20 秒轮询 |
| `DESKTOPD_COMPUTER_DIR` | 默认目录 | 每用户 computer 元信息目录 |
| `DESKTOPD_MCP` | 开 | `off` 时 `/mcp` 返回 404 |
| `DESKTOPD_MCP_TAKEOVER` | 开 | `off` 允许有人观看时仍可操作 |
| `DESKTOPD_CPUS_FLOOR` / `DESKTOPD_BOT_CPUS_EACH` / `DESKTOPD_HOST_CPU_RESERVE` | `3` / `0.75` / `0.5` | bot 共享桌面的 CPU 计算 |
| `DESKTOPD_BOT_ACTIVE_MINUTES` | `30m` | bot 活跃窗口 |

---

## 部署脚本专用变量

这些变量由 `deploy_desktopd.cmd` / 部署脚本使用，不进入 desktopd 二进制：

| 变量 | 默认值 | 作用 |
| --- | --- | --- |
| `DESKTOPD_IMAGE` | `maclaw-gui:2` | 目标镜像 |
| `DESKTOPD_IMAGE_FROM` | `build` | `build` / `pull` / `auto` |
| `DESKTOPD_BASE_IMAGE` / `DESKTOPD_APT_MIRROR` | 随环境 | 构建源与镜像源 |
| `DESKTOPD_SKIP_IMAGE_BUILD` | `0` | `1` 跳过主机构建 |
| `DESKTOPD_PORT` | `18081` | 部署端口 |
| `DESKTOPD_BIND_ADDR` / `DESKTOPD_DEPLOY_DIR` | 随脚本 | 绑定地址与部署目录 |
| `DESKTOPD_REDROID_IMAGE*` | 随脚本 | 可选的 Android 容器镜像 |

---

## 示例 `.env`（占位符，不要直接用于生产）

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

## 安全提示

- `.env` 权限保持 600；备份目录建议 700；
- 主 token、代理 key、gate token 不得相同且不得外泄；
- 代理 key 走明文 HTTP Basic 时公网可见，建议使用 TLS 或限制来源 IP；
- 面板首次 setup 默认只允许 loopback，除非明确需要才设 `DESKTOPD_ALLOW_REMOTE_SETUP=1`；
- 分享日志前用正则打码 `desktop:<token>@` 一类 URL userinfo。

---

## 源码依据

- [desktopd/deploy/desktopd.env.example](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/desktopd/deploy/desktopd.env.example)
- [desktopd/cmd/desktopd/main.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/desktopd/cmd/desktopd/main.go)
- [desktopd/admin.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/desktopd/admin.go)
- [desktopd/mcp.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/desktopd/mcp.go)
