# MaClawSrv 用户指南

<!-- i18n-switcher -->
> **语言 / Language / 語言 / Хэл:** [简体中文](index.md) · [English](../../../en/docs/maclawsrv/index.md) · [繁體中文](../../../zh-TW/docs/maclawsrv/index.md) · [Монгол](../../../mn-Cyrl/docs/maclawsrv/index.md)


[返回首页](../../README.md) · [5 分钟接入](getting-started.md) · [配置详解](configuration.md) · [管理后台](admin.md) · [排障](troubleshooting.md)

MaClawSrv 是 MaClaw 的**多租户 REST 服务入口**：把 Agent 能力以 HTTP API 暴露给外部程序，同时内置 `/app` 用户工作台和 `/admin` 管理后台。它与桌面 GUI 共享核心（Agent 循环、工具、技能、MCP、知识、记忆、编码、ASR/TTS），但不带桌面 IDE 外壳。

---

## 谁会用到它

- 想从自己的程序/网页调用 MaClaw Agent 能力的开发者；
- 需要多租户隔离、集中管理和审计的团队；
- 希望部署云端 Agent、数字员工、云桌面能力的运维人员；
- 只想用浏览器打开 `<服务地址>/app` 的用户。

---

## 访问入口

| 入口 | 路径 | 说明 |
| --- | --- | --- |
| 用户工作台 | `/app`、`/app/` | 栏目：**assistant**、**knowledge**、**skills**、**im**、**settings** |
| 管理后台 | `/admin`、`/admin/` | 栏目：overview、sandbox、logs、config、clientConfig、aiModels、tenants、accounts、knowledge、database、ops |
| 健康检查 | `/health`、`/livez`、`/readyz` | `/readyz` 返回 503 表示数据目录不可写 |
| 版本 | `/version`、`/api/version` | 运行版本 |
| 指标 | `/metrics` | 运行指标 |
| API 定义 | `/openapi.json`、`/api/v1/openapi.json` | 字段级权威来源 |

服务默认监听 `127.0.0.1:18080`；生产环境通常由 nginx 将 443 反向代理到该端口。非 loopback 明文 HTTP 会被拒绝，除非显式设置 `MACLAW_ALLOW_INSECURE_HTTP=true`，建议配置 TLS。

---

## 数据模型

```text
tenant（租户）
  └── user（用户）
        ├── config（用户级配置）
        ├── memory / knowledge / skills / MCP（同用户共享）
        └── instance（Agent 实例）
              └── session（会话）
                    └── message / run（消息与运行）
```

要点：

- 数据按 `tenant → user` 隔离；
- 同一用户下可有多个 Instance，它们共享配置、记忆、Skill、MCP 与历史；
- **config、Skill、MCP 是 user 级资源，不是 Instance 私有资源**；
- 聊天优先使用 `POST /api/v1/instances/{instanceId}/messages`。

---

## 核心能力

| 能力 | 说明 |
| --- | --- |
| 会话与运行 | Instance / Session / Message / Run CRUD；SSE 事件流支持 `Last-Event-ID` 续传 |
| 工具与 MCP | MCP 搜索/安装/启停/健康检查/工具列表；动态能力发布需 owner 确认 |
| 技能 | 搜索、安装、导入/导出、校验、改进、上传、删除；作用域 global / tenant / user |
| 记忆 | `GET/POST /api/v1/memory` 等；受保护的自我身份条目只读 |
| 知识库 | 文本/文件/图片/URL/目录/包/分享导入、搜索、导出、图片资源与访问范围 |
| 定时任务 | `MACLAW_ENABLE_SCHEDULER` 默认关闭；管理端可 CRUD / trigger / pause / resume |
| 桌面工具 | 可通过 desktopd 提供截图、看屏与 Computer Use；能力以 `capabilities` 接口为准 |
| Bot / IM | bot-threads、bot-intake、bot-schedules；微信/QQ Bot 绑定与第三方 IM gateway |
| 云 Agent | `/api/v1/cloud-agents/*` 管理、控制、停止/恢复、LLM/Git 配置 |
| 管理运维 | 租户/用户/凭证、审计、日志、支持包、Sandbox、运行时诊断、Dashboard |

> **兼容性提醒**：源码中 MaClawSrv 本身没有 `/v1/chat/completions` 或 `/v1/models` 服务端点。`openai` 是它支持的**上游模型协议**之一，不代表它提供 OpenAI 兼容 API。详见 [文档边界与源码依据](../common/source-and-status.md)。

---

## Web 工作台 `/app`

`/app` 使用短期 launch token 换取 access token：

- launch token 有效期 2 分钟；
- access token 滑动有效期 15 分钟；
- 登录后可使用 assistant、knowledge、skills、im、settings 五个栏目。

这与桌面 [GUI](../gui/index.md) 是不同形态：GUI 是本地完整客户端，`/app` 是服务端内置的轻量工作台。

---

## 与其他组件的关系

- **Hub**：远程会话控制面；Hub 的 bot 系统会把消息转发到 MaClawSrv Instance 的 `/messages`；
- **HubCenter**：入口发现与市场，不参与 MaClawSrv 的会话；
- **desktopd**：MaClawSrv 的 `desktop` 工具通过它截图/操作浏览器；
- **GUI**：共享核心能力，但配置与启动方式独立。

详见 [组件关系](../concepts.md)。

---

## 接下来读什么

- 程序接入：[5 分钟接入](getting-started.md)
- 配置模型、密钥、数据目录：[配置详解](configuration.md)
- 管理租户与凭证：[管理后台](admin.md)
- 健康检查与常见错误：[排障](troubleshooting.md)

---

## 源码依据

- [MaClawSrv/README.md](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/MaClawSrv/README.md)
- [MaClawSrv/main.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/MaClawSrv/main.go)
- [MaClawSrv/openapi.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/MaClawSrv/openapi.go)
- [MaClawSrv/user_web/app.js](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/MaClawSrv/user_web/app.js)
