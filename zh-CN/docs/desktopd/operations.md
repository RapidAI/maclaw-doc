# desktopd 部署、运维与排障

<!-- i18n-switcher -->
> **语言 / Language / 語言 / Хэл:** [简体中文](operations.md) · [English](../../../en/docs/desktopd/operations.md) · [繁體中文](../../../zh-TW/docs/desktopd/operations.md) · [Монгол](../../../mn-Cyrl/docs/desktopd/operations.md)


[返回首页](../../README.md) · [desktopd 总览](index.md) · [配置详解](configuration.md)

> **管理员 / 运维章节。** 本文命令均在部署主机上执行。

---

## 部署

### 前提条件

- Linux x86_64 / aarch64 主机；
- Docker 与 systemd；
- 至少能访问镜像源或本地已有 `maclaw-gui:2` 镜像；
- 对外只暴露必要端口，API 默认绑定 `127.0.0.1:18081`。

### 常用部署方式

```sh
# Windows 运维机执行（可带目标主机别名）
deploy_desktopd.cmd [mypapers|maclaw|<host>]

# Linux / macOS
deploy/linux/rollout_desktop_gui2.sh

# 本地构建二进制
go build -o bin/desktopd ./desktopd/cmd/desktopd
```

部署脚本会：安装二进制、首次生成 `DESKTOPD_TOKEN`、写入 `.env`、构建/检查镜像、注册 systemd 服务 `maclaw-desktopd`。首次生成的 token 不会打印到控制台。

> 已在生产运行的桌面不要用部署脚本做日常二进制更新：它会重写 systemd 单元并可能重建镜像。日常更新只替换二进制后重启服务。

---

## 服务管理

```sh
# 启动 / 重启 / 停止
systemctl restart maclaw-desktopd
systemctl stop maclaw-desktopd

# 状态
systemctl status maclaw-desktopd

# 日志
journalctl -u maclaw-desktopd -f
tail -F <部署目录>/logs/desktopd.log
```

停止 desktopd 不会自动停止已有容器；容器仍可继续运行。

Ubuntu 18.04 / systemd 237 若因 `StandardOutput=append:` 无法启动，删除 systemd 单元中的 `StandardOutput/Error=append:` 两行后执行：

```sh
systemctl daemon-reload
systemctl restart maclaw-desktopd
```

---

## 管理面板

1. 本地打开 `http://127.0.0.1:18081/admin`；
2. 远程时用隧道：

   ```sh
   ssh -L 18081:127.0.0.1:18081 <user>@<host>
   ```

3. 首次初始化面板管理员账号（默认只允许 loopback）；
4. 在面板中可以：
   - 查看 `/admin/api/overview` 状态与容器；
   - 新增/删除额外 API key；
   - 配置出网代理与代理 token；
   - 查看 HubLink 状态并执行注册。

---

## HubLink 注册

### 方式一：环境变量自动注册

在 `.env` 中配置：

```dotenv
DESKTOPD_HUB_URL=https://hub.example.com
DESKTOPD_HUB_ENROLL_CODE=<16 位十六进制一次性码>
```

desktopd 首启时用 enrollment code 换取 `node_id` / `node_secret` / `hub_url`，写入 `<stateDir>/hub_link.json`（权限 0600）。报名码 3 小时有效，只能使用一次，且属于发码 Hub 的某个租户。

注册后 desktopd 会上报主机容量、桌面尺寸与内网地址：

- `POST /api/v1/edge/capacity`
- `POST /api/v1/edge/resources`
- `POST /api/v1/edge/direct-base`

### 方式二：面板调用

GUI 或管理面板可调用 `POST /v1/hub/link` 完成注册/解绑，并用 `GET /v1/hub/link` 查看状态。

### 方式三：botnode 隧道

设置 `DESKTOPD_HUB_LINK=off` 后，desktopd 不直接连 Hub，由 botnode 建立出站隧道；Hub 记录内部地址 `http://desktopd.<node id>.node.invalid`。

### Hub 侧配置

Hub 管理员使用 `POST /api/admin/desktop-services` 登记桌面服务，`access_token` 填写面板中任一 API key。配置示例见 `desktopd/deploy/desktop_service.settings.example.json`。

---

## API 速查

全部 `/v1/*` 接受主 `DESKTOPD_TOKEN` 或面板签发的额外 key（Bearer）。

| 分组 | 端点 |
| --- | --- |
| 健康 | `GET /v1/health`、`GET /v1/hub/link` |
| 会话生命周期 | `POST /v1/desktops`、`/session`、`/view`、`/nudge`、`/ensure`、`/stop`、`/restart`、`/reset` |
| 画面与操作 | `POST /v1/desktops/app`、`/open`、`/ctl`，`GET\|POST /v1/desktops/screenshot` |
| 文件与命令 | `POST /v1/desktops/file`、`/upload`、`/bash`、`/http`、`/install` |
| 计算机使用 | `POST /mcp`（Streamable HTTP，使用屏幕 gate token） |
| Bot | `POST /v1/desktops/bot-release`、`/bot-prune` |
| 隧道画面 | `/v1/desktops/tunnel/<userkey>/{cdp,vnc/...}`、`/v1/desktops/viewer/<ticket>/...` |
| 面板 | `/admin`、`/admin/api/*` |

> 隧道 / CDP / noVNC 不使用 desktopd API token，而由容器内 gate 校验 Bearer；token 以 URL userinfo 形式随 URL 分发。不要把这类 URL 贴到公开渠道。

---

## 令牌轮换

推荐顺序：

1. 在桌面管理面板 **新增** 一个 API key；
2. 修改 Hub 的 desktop service 配置，改用新 key；
3. 验证 `/v1/health` 与会话创建正常；
4. 回到面板 **删除** 旧 key；
5. 如需更换主 token，修改 `.env` 中的 `DESKTOPD_TOKEN` 并重启服务，同时更新所有消费者。

---

## 故障排查

| 症状 | 排查 |
| --- | --- |
| 启动时报端口占用 | 检查 `DESKTOPD_ADDR` 与已有进程；默认应为 `127.0.0.1:18081` |
| `/v1/*` 返回 401 | 核对 `.env` 的 token 与 Hub 配置中的 `access_token` 是否一致 |
| 容器镜像缺失 | 检查 `DESKTOPD_IMAGE_SOURCE`、网络与 `DESKTOPD_IMAGE_PULL_TIMEOUT` |
| noVNC 黑屏 | 检查 supervisor、Xvfb、Chromium 状态；H.264 不可用时会自动回退 noVNC |
| 看不到 H.264 | 确认容器未设置 `MACLAW_DESKTOP_H264=off`，浏览器支持 WebCodecs/MSE |
| 面板无法远程初始化 | 默认只允许 loopback；用 SSH 隧道，或明确设置 `DESKTOPD_ALLOW_REMOTE_SETUP=1` |
| token 出现在日志里 | 用 `sed -E 's/desktop:[0-9a-f]{16,}@/desktop:<redacted>@/g'` 打码后再分享 |
| HubLink 注册失败 | 检查报名码是否过期/已用、Hub URL 是否可达、状态目录是否可写 |
| 跨租户请求被拒绝 | 报名后 `guardDesktopTenant` 会拒绝跨租户请求，确认调用方身份 |

---

## 安全边界

- 桌面是 Docker 容器，**不是 VM**；文档明确 Firecracker / CRIU 不在当前主机范围内；
- `allow_bash` / `install` 仅管理员开启，`/mcp` 不允许 `desktop_install`；
- MCP 人工接管默认开启（`DESKTOPD_MCP_TAKEOVER`）；
- 代理永不转发到 loopback、私网与云 metadata 地址；
- 注册码与 node secret 不写入日志；HubLink 凭证文件权限 0600。

---

## 源码依据

- [desktopd/remote_deploy.sh](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/desktopd/remote_deploy.sh)
- [desktopd/http.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/desktopd/http.go)
- [desktopd/hublink.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/desktopd/hublink.go)
- [deploy_desktopd.cmd](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/deploy_desktopd.cmd)
- [docs/desktop-gui-v2.md](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/docs/desktop-gui-v2.md)
