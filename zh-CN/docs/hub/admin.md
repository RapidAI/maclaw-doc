# Hub 管理后台（管理员）

<!-- i18n-switcher -->
> **语言 / Language / 語言 / Хэл:** [简体中文](admin.md) · [English](../../../en/docs/hub/admin.md) · [繁體中文](../../../zh-TW/docs/hub/admin.md) · [Монгол](../../../mn-Cyrl/docs/hub/admin.md)


[返回首页](../../README.md) · [Hub 用户指南](index.md) · [HubCenter 管理后台](../hubcenter/admin.md)

> **管理员 / 运维章节。** 普通用户不需要操作本页面；如果你只是绑定设备或查看额度，请回到 [Hub 用户指南](index.md)。

---

## 首次初始化与登录

1. 浏览器打开 `<Hub 地址>/admin`；
2. 首次进入显示 **First Setup**：
   - **Admin username**
   - **Admin password**
   - **Admin email**
   - 点击 **Save and initialize**；
3. 后续在 **Admin Login** 页面输入管理员账号密码，点击 **Sign In**。

后台标题为 `MaClaw Hub Admin Console`。

---

## 导航分组

左侧导航分为：

| 分组 | 主要条目 |
| --- | --- |
| **Overview / 总览** | 概览、节点中心 Hub Center、企业管理、控制台 |
| **Users & Org / 用户与组织** | 用户管理 Governance、邀请码、用户排行、推荐注册 |
| **Devices & Channels / 设备与通道** | 机器管理、IM 插件、设备绑定 |
| **Capabilities / 能力** | 市场 Marketplace、能力市场、数字员工、宠物市场、算力商店、知识管理 |
| **Models & Commerce / 模型与计费** | 模型接入点 LLM EndPoint、模型服务 Model Services、服务卡、Token 银行、使用统计 |
| **Ops & Settings / 运维与设置** | 系统设置、失败日志、故障报告、消息发布、管理员安全、多机热备 HA Cluster、封禁邮箱和 IP |

角色区别：

- **全局管理员**：可访问 **节点中心**、**控制台**；
- **租户管理员**：可访问用户治理、邀请码、市场、知识、数字资产、IM、机器、模型服务、服务卡、使用统计等租户级条目。

---

## 常用管理任务

### 用户与租户

- 创建/编辑/停用租户，设置企业邮箱域名与可见性；
- 创建租户管理员；
- 查看用户列表、封禁用户、黑名单；
- 管理邀请码与推荐注册。

相关 API：`/api/admin/login/tenants`、租户 CRUD、用户与黑名单接口。

### 机器与会话

- 查看机器列表与会话列表；
- 调试会话状态、查看失败日志；
- 远程命令入口与 WebSocket 会话通道由 Hub 提供。

### 模型与计费

- 配置 LLM provider、测试连接；
- 管理 endpoint API keys、服务组与模型服务；
- 创建服务卡，查看使用统计与访问日志；
- 配置 `system-free` 额度与 class-head 策略（如版本可见）。

### 节点中心（Hub Center）

在 **节点中心** 注册 Hub：

- `Primary Corporate Email Domain` / `Corporate Email Domains`（中文：主企业邮箱域名 / 企业邮箱域名列表），多个域名用逗号或换行分隔，第一个作为主路由域名；
- 提交 `POST /api/admin/center/register` 后提示 **注册已提交。请通过管理员邮箱确认。**；
- 可在后台手动触发注册，或由 Hub 启动时自动注册；
- 注册信息包括 `installation_id`、`owner_email`、`recovery_secret`、`public_base_url`、企业邮箱域名等。

### 其他

- 数字资产开关（默认关闭，可由环境变量开启）；
- 邮件（SMTP）设置；
- 故障报告、消息发布、吐槽墙；
- 多机热备与节点注册；
- 备份/恢复与迁移。

---

## 部署与配置速查

配置文件：`hub/configs/config.yaml`（由 `config.example.yaml` 复制），命令行可用 `--config` 指定。

| 配置项 | 默认值 | 说明 |
| --- | --- | --- |
| `server.listen_host` / `port` | `0.0.0.0:9399` | 监听地址 |
| `server.public_base_url` | `https://hub.example.com` | 对外地址，必须配置正确 |
| `tls.enabled` / `cert` / `key` | 示例开启；代码默认关闭、自动生成证书 | TLS 设置 |
| `database.driver` / `dsn` | `sqlite` / `./data/maclaw-hub.db` | 数据库 |
| `database.wal` / `busy_timeout_ms` | `true` / `10000` | SQLite 参数 |
| `identity.enrollment_mode` | `open` | `open` / `approval` / `manual` |
| `identity.allow_self_enroll` | `true` | 是否允许自助注册 |
| `center.enabled` | `true` | 是否连接 HubCenter |
| `center.base_url(s)` | `https://hubs.mypapers.top`、`https://hubs.maclaw.top`、`https://hubs2.maclaw.top` | 代码默认列表 |
| `center.heartbeat_interval_sec` | `30` | 心跳间隔 |
| `hub.name` / `visibility` | `MaClaw Hub` / `private` | Hub 名称与可见性 |
| `mail.*` | SMTP 参数 | 邮件发送 |
| `logging.level` / `dir` | `info` / `./data/logs` | 日志 |
| `backup.*` | 关闭；`./data/backups`；保留 7/30 天 | 备份策略 |
| `replica.node_id` / `shared_secret` / `peers` | `hub-a` / 空 | 多副本 |

常用环境变量：`MACLAW_HUB_CA_FILE`、`MACLAW_HUB_TLS_INSECURE`、`MACLAW_HUB_ALLOW_HTTP`、`MACLAW_DESKTOP_API_TOKEN`、`MACLAW_HUB_BOT_FILES_DIR` 等。

---

## 启动与维护命令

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

健康检查：`/healthz`、`/healthz/ready`、`/version`、`/api/version`、`/api/admin/status`。调试时 Hub 还会在 `127.0.0.1:6060` 暴露 pprof。

---

## 安全提示

- 管理员密码与 `recovery_secret` 不要复用；
- 注册模式从 `open` 收紧到 `approval` 可减少垃圾账号；
- 定期备份数据库，并验证恢复流程；
- 对外只暴露必要端口，TLS 终止建议放在反向代理；
- 查看日志/截图时打码 `machine_token`、API key 与验证码。

---

## 源码依据

- [hub/web/admin/admin.js](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/hub/web/admin/admin.js)
- [hub/configs/config.example.yaml](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/hub/configs/config.example.yaml)
- [hub/cmd/hub/main.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/hub/cmd/hub/main.go)
- [docs/03-hub-auth-and-admin.md](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/docs/03-hub-auth-and-admin.md)
