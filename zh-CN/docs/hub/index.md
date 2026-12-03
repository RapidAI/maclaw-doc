# Hub 用户指南

<!-- i18n-switcher -->
> **语言 / Language / 語言 / Хэл:** [简体中文](index.md) · [English](../../../en/docs/hub/index.md) · [繁體中文](../../../zh-TW/docs/hub/index.md) · [Монгол](../../../mn-Cyrl/docs/hub/index.md)


[返回首页](../../README.md) · [组件关系](../concepts.md) · [Hub 管理后台](admin.md) · [HubCenter 用户指南](../hubcenter/index.md)

Hub 是 MaClaw 的**工作控制面**网页服务：它负责“你是谁、哪台机器、有哪些会话与额度”，但本地编码 Agent 仍在桌面端执行。

---

## 什么时候需要 Hub

- 管理员给了你一个 Hub 网页地址，让你注册、登录、绑定设备；
- 你要查看/管理会话、机器、邀请码、Credits；
- 你要使用审批工作流、知识分享、服务卡商店；
- 你是管理员，需要在后台管理用户、租户、模型服务和系统设置。

只做本地对话时不需要 Hub。参见 [组件关系](../concepts.md)。

---

## 访问地址与入口

| 项目 | 说明 |
| --- | --- |
| 默认服务端口 | `9399`（部署时配置 `server.public_base_url` 为外网地址） |
| 官网入口示例 | `https://hubs.maclaw.top`（以管理员提供的地址为准） |
| 公开首页 | `/` |
| 健康检查 | `/healthz`、`/healthz/ready`、`/version`、`/api/version` |
| TLS | 可开启自签证书，也可关闭后由 nginx 反代 |

> 不要直接把 `http://<公网 IP>:9399` 当作正式入口；生产环境应使用配置了 TLS 的 `public_base_url`。

---

## 用户可访问的页面

| 路径 | 页面 | 你能做什么 |
| --- | --- | --- |
| `/` | 公开落地页 | 查看 “MaClaw 码卡龙” 介绍，**进入管理后台**、**下载客户端** |
| `/bind` | **MaClaw Binding Manager** | 标签页：**Bind Device** / **Query Binding** / **Unbind Device**；填写 **Email**、**Invitation Code**、**Verification Code**；渠道可选 Email / Feishu / Both |
| `/get-credits` | **MaClaw Credits Center** | 选择 **使用官方额度** 或 **使用自己的服务商** |
| `/card_store` | **MaClaw 商店** | 购买服务兑换卡、查看可购买卡种、**找回服务兑换码**（图形验证码 + 找回邮件） |
| `/connector` | 连接器页面 | 查看/配置连接器（受严格 CSP 保护） |
| `/approval_workflow` | **Approval Workflow Designer** | **New** / **Validate** / **Save** / **Submit for Review**；节点类型 Trigger、Form、Approval、Condition Branch、Action、Notification、Sub-Process、Terminal |
| `/user-ranking` | **MaClaw 用户排行榜** | 查看用户排名 |
| `/hub/knowledge/shares/mine` | **Knowledge Shares** | 从 GUI 的 **Manage Shares** 打开，使用临时 viewer session 查看自己分享的知识 |
| `/maclaw-app-manual` | **MaClaw App Studio Manual / 应用工作室使用手册** | 小程序/应用开发说明 |
| `/pet-pack-help` | **MaClaw 宠物角色表演包规范 3.0** | 宠物包规范 |
| `/admin` | Hub 管理后台 | 见 [Hub 管理后台](admin.md) |

---

## 注册与登录

管理员可以在后台将注册认证方式配置为 `email`、`phone` 或 `mixed`。

### 邮箱方式

1. 在注册/登录页提交邮箱请求（`POST /api/auth/email-request`）；
2. 打开邮件中的确认链接（`POST /api/auth/email-confirm`）；
3. 也可使用 `email-poll` 等待确认结果；
4. 部分部署需要邀请码，请向管理员索取。

### 手机号方式

- 短信验证码为 6 位，有效期 5 分钟；
- 每天最多发送 3 次（默认值由管理员配置）；
- 使用 `/api/enroll/sms/send-code`、`verify-and-start` 等端点完成验证。

### 设备绑定与注册

1. 在 `/bind` 选择 **Bind Device**；
2. 填写邮箱、邀请码或验证码；
3. 注册成功后会得到 `email`、`sn`、`user_id`、`machine_id`、`machine_token`；
4. 在桌面端完成对应绑定后，机器与会话会出现在 Hub 中。

> `machine_token` 相当于机器身份凭证，不要发到群聊或贴进公开 issue。

Hub 的注册模式有 `open`、`approval`、`manual` 三种；如果注册后需要审核，请联系管理员在后台处理。

---

## 查看机器与会话

登录后可查看：

- **机器列表** `/api/machines`；
- **会话列表** `/api/sessions`，以及会话详情；
- 远程会话的启动、输入、中断、终止操作由 Hub API 提供；
- WebSocket 通道 `/ws` 用于实时会话数据。

这些能力是 Hub 控制面的一部分；真正执行命令的仍是桌面端或云端节点。

---

## 额度、卡商店与服务商

1. 打开 `/get-credits`；
2. 选择 **使用官方额度**：由平台分配 Credits；
3. 或选择 **使用自己的服务商**：按页面提示配置；
4. 需要购买服务时打开 `/card_store`，选择卡种并支付；
5. 兑换码丢失可用 **找回服务兑换码** 流程。

Credits 余额、消费与兑换卡也可在桌面端 **设置 → 服务兑换 / Token 银行 / 资产管理** 查看，详见 [GUI 设置详解](../gui/settings.md#系统类)。

---

## 审批工作流与知识分享

- `/approval_workflow` 提供可视化流程设计：拖入 Trigger、Form、Approval 等节点，保存后提交审核；
- `/hub/knowledge/shares/mine` 查看自己从 GUI 分享到 Hub 的知识，链接使用临时 viewer session，过期需重新从桌面端打开；
- Hub 后台还提供市场、能力上架审批等功能，见 [Hub 管理后台](admin.md)。

---

## 常见问题

- **看不到 `/app` PWA？** 源码中 Hub 路由未注册 `/app` 静态页，相关文档属于规划内容；当前以桌面端和这里的页面为准。详见 [文档边界与源码依据](../common/source-and-status.md)。
- **登录方式和我预期不一样？** 注册方式由管理员配置（`email` / `phone` / `mixed`）。
- **注册后一直待审核？** Hub 可能处于 `approval` 模式，需要管理员批准。
- **会话列表为空？** 确认桌面端已绑定同一账号，且机器注册成功。

---

## 源码依据

- [hub/internal/httpapi/router.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/hub/internal/httpapi/router.go)
- [hub/web/bind/index.html](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/hub/web/bind/index.html)
- [hub/web/get-credits/index.html](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/hub/web/get-credits/index.html)
- [hub/web/card_store/index.html](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/hub/web/card_store/index.html)
- [hub/internal/httpapi/registration_auth_handlers.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/hub/internal/httpapi/registration_auth_handlers.go)
