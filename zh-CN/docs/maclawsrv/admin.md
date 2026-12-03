# MaClawSrv 管理后台（管理员）

<!-- i18n-switcher -->
> **语言 / Language / 語言 / Хэл:** [简体中文](admin.md) · [English](../../../en/docs/maclawsrv/admin.md) · [繁體中文](../../../zh-TW/docs/maclawsrv/admin.md) · [Монгол](../../../mn-Cyrl/docs/maclawsrv/admin.md)


[返回首页](../../README.md) · [MaClawSrv 总览](index.md) · [配置详解](configuration.md) · [排障](troubleshooting.md)

> **管理员 / 运维章节。** 本文对应 `<服务地址>/admin` 与 `/api/v1/admin/*`。

---

## 首次初始化与登录

1. 查询状态：`GET /api/v1/admin/bootstrap/status`；
2. 首次初始化：`POST /api/v1/admin/bootstrap/initialize`；
   - 创建 `role=owner` 的账号；
   - 密码最短 10 位，bcrypt 存储；
   - 若配置了 `MACLAW_ADMIN_SETUP_TOKEN`，初始化时需要提供；
3. 登录方式：
   - owner / operator 账号密码：`POST /api/v1/admin/auth/login`；
   - 或请求头 `X-MaClaw-Admin-Secret: <MACLAW_ADMIN_SECRET>`（root secret，用于自动化/应急，不是用户密码）。

`reveal-admin-secret` 需要 owner 会话重新输入密码，并记录审计。

---

## Web 管理后台栏目

`overview`、`sandbox`、`logs`、`config`、`clientConfig`、`aiModels`、`tenants`、`accounts`、`knowledge`、`database`、`ops`。

| 栏目 | 常见操作 |
| --- | --- |
| **overview** | 总览、Dashboard、Insights、告警 |
| **tenants / accounts** | 租户与用户 CRUD、暂停/恢复、删除检查与退休计划 |
| **config / clientConfig / aiModels** | 服务配置、客户端配置、AI 模型 |
| **knowledge / database** | 知识库、数据库审批与审计 |
| **sandbox** | 沙箱模式、安装策略、报告 |
| **logs / ops** | 日志搜索/tail/download/rotate、运行时状态、支持包、定时任务 |

---

## 租户、用户与凭证

### 租户与用户

- 创建租户、设置状态与归属；
- 在租户下创建用户；
- 暂停/恢复用户；
- 删除前执行 delete-check，查看 retire-plan；
- 导出/导入管理数据。

### 凭证

- 服务端生成 `api_key` / `api_secret`；
- `api_secret` 只在创建时完整显示；
- 支持 rotate-secret / rotate-key；
- 可设置 `expires_at`，按状态过滤；
- 到期告警窗口默认 7 天，最大 365 天。

> 凭证属于用户，不属于 Instance。轮换后记得同步更新所有调用方。

---

## 审计、日志与诊断

| 功能 | 端点 / 位置 |
| --- | --- |
| 审计事件 | `GET /api/v1/admin/audit-events`，支持 `resource_id`、`actor_type`、`since/until` |
| 日志源与搜索 | `/api/v1/admin/logs/*` |
| 支持包 | `GET /api/v1/admin/support-bundle?download=true`（脱敏） |
| 就绪检查 | `GET /api/v1/admin/system/readiness` |
| 运行时诊断 | `/api/v1/admin/runtime/status|goroutines|profiles/{name}|gc` |
| 指标 | `GET /metrics` |
| 定时任务 | `/api/v1/admin/scheduler/tasks` CRUD + trigger / pause / resume |

命令行只读桌面事件：

```sh
maclawsrv runs list
maclawsrv runs tail
maclawsrv runs failures
maclawsrv runs find <关键词>
```

---

## 沙箱与审批

- 沙箱模式：`landlock` / `bwrap` / `nsjail` / `none`，默认 `auto`；
- 本地 bash 默认关闭，需要 trusted-single-user 条件；
- SSH / SSH 文件传输需要显式开启；
- 数据库写审批：`POST /api/v1/admin/database/approvals`，一次性、指纹绑定，仅 owner；
- MCP / Skill 动态能力发布需要 owner 且 `confirm=true`；
- 桌面发布需在消息中显式预授权，否则返回 `request_takeover`。

---

## 能力管理

| 能力 | 管理内容 |
| --- | --- |
| Skill | 搜索、安装、导入/导出、校验、改进、上传、删除；作用域 global / tenant / user |
| MCP | server CRUD、start/stop、健康检查、工具列表；异步操作用 `async=true` + `Idempotency-Key` |
| 知识 | 导入、搜索、导出、访问范围；企业知识库可从 Hub 同步 |
| IM / 设备 | 微信/QQ Bot 扫码绑定、状态/重启、IM 审计与 CSV 导出、设备配对 |
| 云 Agent | `/api/v1/cloud-agents/{id}` CRUD/control/stop/resume/llm/git |
| 平台接口 | `/api/platform/*`：虚拟员工、source-user 助手实例/知识/设置链接、同步任务 |

异步任务：`GET /api/v1/jobs`、`GET /api/v1/jobs/{jobId}`、`POST .../cancel`、`DELETE ...`。

---

## API 分组速查

| 分组 | 端点示例 |
| --- | --- |
| 系统 | `/health`、`/livez`、`/readyz`、`/version`、`/metrics`、`/openapi.json` |
| 鉴权 | `/api/v1/auth/token`、`/api/v1/me` |
| 用户配置 | `/api/v1/config/schema`、`/api/v1/config` |
| Runtime | `/api/v1/instances/*`、`sessions/*`、`messages`、`runs/*` |
| 能力 | `/api/v1/skills/*`、`/api/v1/mcp/*` |
| 管理 | `/api/v1/admin/*` |
| 平台 | `/api/platform/*`、`/api/v1/cloud-agents/*` |
| 网关 | `/api/im-gateway/v1/*`、`/api/device-gateway/v1/*` |

---

## 已知缺口（不要当作现有功能）

源码文档明确列出：完整 API key 重发/过期策略、服务级 webhook/事件订阅（目前只有 run SSE）、更丰富指标/告警面板、热门/超额/不活跃租户分析、软删除/回收站、跨环境迁移等仍在规划中。知识库的**图片到图片检索**在配置共享多模态编码器前不可用。

详见 [文档边界与源码依据](../common/source-and-status.md)。

---

## 源码依据

- [MaClawSrv/admin_web/app.js](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/MaClawSrv/admin_web/app.js)
- [MaClawSrv/admin_auth.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/MaClawSrv/admin_auth.go)
- [MaClawSrv/http_routes_admin.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/MaClawSrv/http_routes_admin.go)
- [MaClawSrv/GAP_ANALYSIS.md](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/MaClawSrv/GAP_ANALYSIS.md)
