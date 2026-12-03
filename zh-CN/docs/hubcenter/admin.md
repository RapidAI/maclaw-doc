# HubCenter 管理后台（管理员）

<!-- i18n-switcher -->
> **语言 / Language / 語言 / Хэл:** [简体中文](admin.md) · [English](../../../en/docs/hubcenter/admin.md) · [繁體中文](../../../zh-TW/docs/hubcenter/admin.md) · [Монгол](../../../mn-Cyrl/docs/hubcenter/admin.md)


[返回首页](../../README.md) · [HubCenter 用户指南](index.md) · [Hub 管理后台](../hub/admin.md)

> **管理员 / 运维章节。** 普通用户只需使用首页和市场页面。

---

## 首次初始化与登录

1. 打开 `<HubCenter 地址>/admin`；
2. 首次设置：**管理员用户名**、**管理员密码**、**管理员邮箱**，点击 **保存并初始化**；
3. 后续输入管理员账号密码登录。

后台标题为 `MaClaw Hub Center Admin`，页面提示默认发现入口为 `https://hubs.mypapers.top`（以部署配置为准）。

---

## 导航分组

| 分组 | 条目 |
| --- | --- |
| **总览与路由** | 概览、路由查询、平台能力 |
| **节点与治理** | 节点注册、节点列表与管理、策略、封禁邮箱和 IP、管理员安全 |
| **平台能力** | 能力目录、能力市场、AI 专家市场、宠物市场、SkillMarket、开发者管理 |
| **内容与运维** | 消息发布、吐槽墙、匿名内容管理、故障报告、失败日志、管理操作记录 |
| **系统** | 兑换卡、算力商店、模型接入、LLM Service、Token 银行、用户管理、用户排行、HA Cluster、服务器配置 |

---

## 路由与节点管理

### 注册 Hub

Hub 可以在启动时自动注册（`center.register_on_startup=true`），也可以在 Hub 后台手动触发。Center 侧需要：

- 查看注册请求并通过 `GET /hub-registration/confirm` 邮件确认；
- 确认/禁用/启用/删除 Hub；
- 修改 Hub 名称、可见性与注册策略；
- 设置 `Primary Corporate Email Domain` / `Corporate Email Domains`（逗号或换行分隔，第一个为主路由域名）。

### 路由诊断

- 按邮箱、域名、手机号查询用户应被导向的 Hub；
- 修复陈旧路由；
- 查看企业邮箱域名列表与路由策略；
- API 示例：`/api/admin/routing/*`、`/api/entry/resolve`。

---

## 高可用与运维

| 配置项 | 默认值 | 说明 |
| --- | --- | --- |
| `server.listen_host` / `port` | `0.0.0.0:9388` | 监听地址 |
| `server.public_base_url` | `http://127.0.0.1:9388` | 对外地址 |
| `database.driver` / `dsn` | `sqlite` / `./data/maclaw-hubcenter.db` | 数据库 |
| `database.max_open_conns` 写连接 | 强制 `1` | 否则配置校验失败 |
| `ha.enabled` | 关闭 | HA 开关 |
| `ha.node_id` / `secret` | `hc-1` / `change-me` | 节点身份与集群密钥 |
| `ha.sync_interval_sec` | `180` | 同步间隔 |
| `database.auto_vacuum` | `incremental` | 自动 vacuum |
| `maintenance.window` | `03:00–05:00` | 维护窗口 |
| `runtime.soft_memory_limit_mb` | `1536` | 软内存上限，`-1` 禁用 |

CLI 子命令：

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

健康检查：`/healthz`、`/api/admin/status`。

---

## 平台能力治理

- **能力目录 / 能力市场**：审批上架、评分与统计；
- **SkillMarket**：开发者账户、提交审核、兑换卡、退款、排行榜、安全扫描；
- **专家 / 宠物市场**：审核发布内容；
- **LLM 接入**：provider 数组、序列、暂停/复制/探测/测试聊天、service group、鉴权、用量与分类流量；
- **LLM 代理**：统一入口 `POST /api/llm/v1/chat/completions`，按 Hub 机器凭证鉴权；
- **算力商店与支付**：`/api/cardstore/*`、支付宝回调与半人工确认；
- **Token 银行**：存入、提现、分享与用量统计。

---

## 安全提示

- 修改默认 `change-me` 集群密钥；
- 对外暴露管理后台前配置 TLS 与 IP 白名单；
- 定期备份数据库并检查 HA 节点状态；
- 审核市场上的技能与宠物包，避免恶意定义；
- 日志与截图中打码管理员邮箱、密钥与邀请码。

---

## 源码依据

- [hubcenter/configs/config.example.yaml](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/hubcenter/configs/config.example.yaml)
- [hubcenter/cmd/hubcenter/main.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/hubcenter/cmd/hubcenter/main.go)
- [hubcenter/internal/config/config.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/hubcenter/internal/config/config.go)
- [hubcenter/internal/httpapi/llm_routes.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/hubcenter/internal/httpapi/llm_routes.go)
