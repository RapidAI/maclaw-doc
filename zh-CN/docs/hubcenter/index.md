# HubCenter 用户指南

<!-- i18n-switcher -->
> **语言 / Language / 語言 / Хэл:** [简体中文](index.md) · [English](../../../en/docs/hubcenter/index.md) · [繁體中文](../../../zh-TW/docs/hubcenter/index.md) · [Монгол](../../../mn-Cyrl/docs/hubcenter/index.md)


[返回首页](../../README.md) · [Hub 用户指南](../hub/index.md) · [HubCenter 管理后台](admin.md) · [组件关系](../concepts.md)

HubCenter 是 MaClaw 的**入口中心与平台市场**：它告诉你“该去哪个 Hub”，并提供能力、AI 专家、宠物、开发者社区与算力市场。

> 它**不是**统一认证服务器，也不转发实时会话、不签发会话 token。真正判断“你是谁”的是 Hub。

---

## 访问首页

| 项目 | 说明 |
| --- | --- |
| 默认服务端口 | `9388`（HA 示例节点：9388 / 9389 / 9390） |
| 首页 | `/`，标题 `Hub Center · MaClaw deployment hub and control plane` |
| 健康检查 | `/healthz`、`/api/admin/status` |
| 官方入口示例 | `https://hubs.maclaw.top`（以管理员提供的地址为准） |

首页内容包括：**平台能力**、**MaClaw 简介**、**快速入口**、**进入管理后台**，以及“自托管 · 控制平面 · 高可用集群”“Hub Center 功能描述”。

---

## 用户可访问的页面

| 路径 | 页面 | 用途 |
| --- | --- | --- |
| `/` | 首页 | 平台能力、简介、快速入口 |
| `/admin` | **MaClaw Hub Center Admin / 节点中心管理后台** | 管理员入口，见 [HubCenter 管理后台](admin.md) |
| `/skillhub`、`/skillmarket`、`/marketplace`、`/capabilitymarket` | **SkillHub / MaClaw Capability Market** | 搜索、浏览能力/技能 |
| `/skillmarket/user` | **MaClaw SkillMarket** 开发者工作台 | 注册/登录、提交技能、账户管理 |
| `/expert-market` | **AI 专家市场** | **发布你的 AI 专家**、**查看发布要求 →** |
| `/pet-store` | **MaClaw Pet Market** | 标签页：**浏览市场** / **发布宠物包** / **我的发布** |
| `/gossip` | 社区广场 | 匿名内容 |
| `/developer` | **MaClaw 开发者社区** | Skill 开发、宠物开发、AI 专家开发、第三方接入、市场与发布、赚钱指南、开发文档 |
| `/developer/docs/` | 开发文档 | 开发指南 |
| `/compute-store` | **MaClaw LLM 算力市场** | 为 Hub 租户开通算力信用点；填写管理员邮箱、Hub/租户、支付方式，查看待处理订单 |
| `/c/{code}` | 积分赠送链接落地页 | 通过链接领取 Credits |

---

## 入口是怎么被解析的

HubCenter 保存各 Hub 的注册地址与心跳状态。用户登录时，HubCenter 按以下优先级决定去哪个 Hub：

1. **显式用户 → Hub 绑定**（最高优先级）；
2. **精确匹配的企业邮箱域名** `corporate_email_domain`；
3. **空域名的 Hub** 兜底。

相关 API：`POST /api/entry/resolve`、`/api/entry/resolve-domain`。如果你被导向了错误的 Hub，请联系管理员检查路由，参见 [HubCenter 管理后台](admin.md#路由与节点管理)。

---

## 能力市场与开发者路径

### 浏览与安装

1. 打开 `/skillhub` 或 `/capabilitymarket`；
2. 搜索需要的技能/能力；
3. 查看评分、版本与来源；
4. 按页面提示安装到你的环境（桌面端可在 [扩展 → 技能](../gui/workbench.md#技能) 管理）。

### 发布自己的技能

开发者页面给出的路径：

```text
创建项目 → 本地验证 → 提交审核 → 市场上架 → Credits 结算
```

- `/skillmarket/user` 提供注册、登录、找回密码与提交入口；
- AI 专家与宠物包分别通过 `/expert-market`、`/pet-store` 发布；
- 提交审核后按下载与交易获得 Credits。

---

## 算力商店与 Credits

1. 打开 `/compute-store`；
2. 填写 **管理员邮箱**、选择 **Hub / 租户**、**支付方式**；
3. 提交订单后在 **待处理订单** 查看状态；
4. 也可用 `/c/{code}` 链接领取赠送积分。

Credits 余额在 Hub 的 `/get-credits` 和桌面端 **设置 → 资产管理** 中查看。

---

## 常见问题

- **HubCenter 能帮我登录 Hub 吗？** 不能。它只做入口发现；登录/注册在 Hub 完成。
- **市场里的技能装到哪里？** 通常安装到当前桌面端或服务的技能目录，在 [GUI 技能页](../gui/workbench.md#技能) 查看。
- **为什么默认地址有多个？** 代码默认列表包含 `https://hubs.mypapers.top`、`https://hubs.maclaw.top`、`https://hubs2.maclaw.top`；文档中的地址说法不一，以管理员提供地址为准。详见 [文档边界与源码依据](../common/source-and-status.md)。

---

## 源码依据

- [hubcenter/internal/httpapi/router.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/hubcenter/internal/httpapi/router.go)
- [hubcenter/web/home/index.html](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/hubcenter/web/home/index.html)
- [hubcenter/web/developer/index.html](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/hubcenter/web/developer/index.html)
- [hubcenter/web/compute-store/index.html](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/hubcenter/web/compute-store/index.html)
- [docs/05-hubcenter-architecture.md](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/docs/05-hubcenter-architecture.md)
