# 组件关系与工作方式

<!-- i18n-switcher -->
> **语言 / Language / 語言 / Хэл:** [简体中文](concepts.md) · [English](../../en/docs/concepts.md) · [繁體中文](../../zh-TW/docs/concepts.md) · [Монгол](../../mn-Cyrl/docs/concepts.md)


[返回首页](../README.md) · [快速上手](quickstart.md) · [术语表](common/glossary.md)

MaClaw 不是一个单独的程序，而是一组可以**分开部署、组合使用**的组件。理解它们的分工后，就能判断“这件事该在哪个界面做”。

---

## 一句话理解

```text
你的电脑/浏览器
   │
   ├─ MaClaw GUI ───────── 日常使用：对话、文件、知识库、技能、设置
   │       │
   │       └─（可选）连接 Hub ── 远程会话、设备注册、额度、管理后台
   │
   ├─ Hub ───────────────── 控制面：你是谁、哪台机器、有哪些会话与权限
   │       │
   │       └─ HubCenter ─── 入口中心：你该去哪个 Hub、市场上有什么能力
   │
   ├─ MaClawSrv ─────────── 多租户 REST 服务：/app 工作台 + /admin 后台 + API
   │       │
   │       └─ desktopd ──── 云端桌面节点：给每个用户跑一个 Chromium 桌面容器
   │
   └─ desktopd ──────────── 也可被 Hub 的桌面池直接调用
```

---

## 每个组件负责什么

| 组件 | 定位 | 它**做**什么 | 它**不做**什么 |
| --- | --- | --- | --- |
| **MaClaw GUI** | 本地桌面应用（Wails + React） | 托管 AI 对话、工具调用、审批弹窗、知识库、技能、MCP、任务监控、设置 | 不负责云端账号体系的全部治理；Hub 才管设备与会话的远程控制面 |
| **Hub** | 工作控制面（Web 服务） | 身份注册、机器/SN、会话缓存、远程命令入口、额度与卡商店、管理后台、市场页面 | 不在自身进程里执行本地编码 Agent；本地 PTY/CLI 仍由桌面端承载 |
| **HubCenter** | 入口发现与平台中心 | Hub 注册与心跳、按邮箱/域名解析入口、能力/专家/宠物市场、开发者社区、算力商店 | 不是统一认证服务器，不转发实时会话，不签发会话 viewer token |
| **desktopd** | Linux 云桌面节点（守护进程） | 为每个 `tenant + user` 启动独立 Chromium 容器，提供截图、看屏、键鼠接管、文件/命令、MCP 接口 | 不是本地 Windows GUI 的替代品；自身没有审批端点，也不做自更新 |
| **MaClawSrv** | 多租户 Agent REST 服务 | 通过 HTTP API 暴露 Instance / Session / Message / Run、Skill、MCP、知识、记忆、管理后台与用户工作台 | 源码中未提供 OpenAI 兼容的 `/v1/chat/completions` 服务端点；`openai` 只是上游模型协议之一 |

> HubCenter 的一句总结：**Center 回答“用户去哪”，Hub 回答“用户是谁”。**

---

## 三种典型使用形态

### 1. 纯本地使用

只安装 [MaClaw GUI](gui/index.md)。账号注册、模型配置、对话和知识库都在桌面端完成。适合个人办公、写作、代码辅助。

### 2. 远程网页 / 团队协作

桌面 GUI + Hub（+ HubCenter）：

- 桌面端绑定 Hub 账号与机器；
- 在 Hub 网页查看设备、会话、邀请码、额度；
- 管理员在 Hub 后台管理用户、租户、模型服务卡；
- HubCenter 负责发现入口与展示市场内容。

详见 [Hub 用户指南](hub/index.md) 与 [HubCenter 用户指南](hubcenter/index.md)。

### 3. 云端 Agent / API 集成

MaClawSrv + desktopd：

- 第三方程序通过 REST API 调用 MaClawSrv，创建 Instance、Session、Run；
- 需要“看屏幕、点按钮、操作浏览器”时，MaClawSrv 或 Hub 调用 desktopd 的桌面容器；
- 管理员通过 `/admin` 管理租户、凭证、审计、沙箱与定时任务。

详见 [MaClawSrv 总览](maclawsrv/index.md) 与 [desktopd 总览](desktopd/index.md)。

---

## 身份与凭证：别混用

| 场景 | 你手里的东西 | 用在哪里 |
| --- | --- | --- |
| 桌面端账号 | 邮箱/手机号、邀请码（如需） | GUI 注册绑定、Hub 网页登录 |
| Hub 机器凭证 | `machine_id` / `machine_token` | 桌面端与 Hub 通信，不要发给别人 |
| Hub 管理后台 | 管理员账号密码 | `/admin` |
| MaClawSrv 用户 | `api_key` + `api_secret` 换取 Bearer token | `/api/v1/*` 用户接口 |
| MaClawSrv 管理员 | `X-MaClaw-Admin-Secret` 或 owner/operator 账号 | `/api/v1/admin/*` 与 `/admin` |
| desktopd | `DESKTOPD_TOKEN`、面板签发的额外 key | `/v1/*`；隧道/画面另有 gate token |
| desktopd 注册 Hub | 一次性 enrollment code | 首次建立 HubLink，过期且只能用一次 |

> **安全底线**：API secret 与本机 token 只在创建时完整显示一次；日志中分享截图前请打码 token。详见各组件的“安全”小节。

---

## 数据放在哪里（用户视角）

| 数据 | 本地 GUI | MaClawSrv |
| --- | --- | --- |
| 主配置 | `~/.maclaw/config.json`，键值实际落在 `~/.maclaw/config.db` | 用户配置在服务端按 `tenant → user` 保存，经 `/api/v1/config` 读写 |
| 工作目录 | 默认 `~/.maclaw/workspace`，可用 `working_directory` 改 | `<数据根>/tenants/<tenant>/users/<user>/workspace` |
| 日志 | `~/.maclaw/logs/maclaw.log` 等 | `<数据根>/logs/maclaw_srv.log` |
| 知识库 / 记忆 | 本地知识库与长期记忆，设置页可迁移 | 服务端 knowledge 库与用户记忆，按用户隔离 |

`data_dir` 可以改变本地日志/数据/工作目录的基准路径；`config.db` 固定留在 `~/.maclaw`。详见 [GUI 设置详解](gui/settings.md) 与 [MaClawSrv 配置](maclawsrv/configuration.md)。

---

## 知识库与记忆有什么区别？

- **知识库（外脑）**：你主动导入的文档、网址、目录。适合“查资料、引用来源”。入口：[GUI 工作台扩展功能](gui/workbench.md)、[GUI 设置 → 知识库](gui/settings.md)。
- **长期记忆（内脑）**：对话中自动沉淀的偏好、事实、项目背景。适合“它越来越懂你”。入口：[GUI 设置 → 记忆管理](gui/settings.md)。
- 两者会同时参与 Agent 的上下文构建，但管理方式不同：知识强调来源与检索，记忆强调生命周期（置顶、归档、压缩、回收）。

---

## 接下来读什么

- 想马上开始：[快速上手指南](quickstart.md)
- 查某个名词：[术语表](common/glossary.md)
- 发现文档说法与界面不一致：[文档边界与源码依据](common/source-and-status.md)
