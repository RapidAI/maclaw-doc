# 术语表

<!-- i18n-switcher -->
> **语言 / Language / 語言 / Хэл:** [简体中文](glossary.md) · [English](../../../en/docs/common/glossary.md) · [繁體中文](../../../zh-TW/docs/common/glossary.md) · [Монгол](../../../mn-Cyrl/docs/common/glossary.md)


[返回首页](../../README.md) · [组件关系](../concepts.md) · [FAQ](faq.md)

| 术语 | 含义 | 相关页面 |
| --- | --- | --- |
| **MaClaw / 码卡龙** | 产品名；桌面端默认窗口标题为“码卡龙 8 MaClaw（企缘）” | [GUI 总览](../gui/index.md) |
| **GUI / 工作台** | Wails + React 桌面客户端；默认页面是 AI 助手工作台 | [GUI 总览](../gui/index.md) |
| **Hub** | 工作控制面：身份、设备、会话、额度、管理后台 | [Hub 用户指南](../hub/index.md) |
| **HubCenter** | 入口发现与平台市场：Hub 注册/心跳、邮箱路由、能力/专家/宠物市场 | [HubCenter 用户指南](../hubcenter/index.md) |
| **desktopd** | 云桌面节点守护进程，为每个 `tenant + user` 启动 Chromium 容器 | [desktopd 总览](../desktopd/index.md) |
| **MaClawSrv** | 多租户 REST Agent 服务，内置 `/app` 与 `/admin` | [MaClawSrv 总览](../maclawsrv/index.md) |
| **Agent** | 能理解意图、规划步骤并调用工具完成任务的智能体 | [AI 助手](../gui/chat.md) |
| **Tenant（租户）** | 多租户隔离的最上层单位，下面有 user | [MaClawSrv 总览](../maclawsrv/index.md#数据模型) |
| **User（用户）** | 租户下的账号；config / Skill / MCP 是 user 级共享资源 | [MaClawSrv 配置](../maclawsrv/configuration.md#用户配置用户级共享) |
| **Instance** | 用户下的 Agent 实例；同一用户可有多个，共享配置与历史 | [5 分钟接入](../maclawsrv/getting-started.md#步骤-4创建-instance) |
| **Session（会话）** | 一段对话上下文，包含多条消息 | [会话标签与历史](../gui/chat.md#会话标签与历史) |
| **Run（运行）** | 一次消息触发的 Agent 执行过程，可查询状态与 SSE 事件 | [5 分钟接入](../maclawsrv/getting-started.md#步骤-6拿结果) |
| **Message（消息）** | 会话中的单条用户输入或 Agent 输出；聊天记录以 messages 列表为准 | [5 分钟接入](../maclawsrv/getting-started.md#步骤-6拿结果) |
| **Skill（技能）** | 教 Agent 做某类事的可复用定义，像给 AI 装 App | [技能](../gui/workbench.md#技能) |
| **MCP** | Model Context Protocol，把外部系统能力接入 Agent 的标准协议；分 Stdio / HTTP | [MCP](../gui/workbench.md#mcp) |
| **Connector（连接器）** | GUI 中对 MCP 管理页面的称呼 | [MCP](../gui/workbench.md#mcp) |
| **工作流** | 按阶段推进的结构化任务模板，关键阶段等待用户确认 | [工作流](../gui/workbench.md#工作流) |
| **知识库（外脑）** | 用户主动导入的文档/网页知识，强调来源与检索 | [知识库](../gui/workbench.md#知识库) |
| **长期记忆（内脑）** | 对话中自动沉淀的偏好/事实，强调生命周期管理 | [记忆管理](../gui/settings.md#记忆管理) |
| **Bot / 数字员工** | 按角色或岗位执行任务的 AI 实体；可在 IM 中以“员工”身份协作 | [Bot / 数字员工 / 专家](../gui/workbench.md#bot--数字员工--专家) |
| **专家（Expert）** | 用角色提示词与能力档位约束 Agent 的策略，如论文润色、PPT 制作 | [Bot / 数字员工 / 专家](../gui/workbench.md#bot--数字员工--专家) |
| **审批 / 权限模式** | 控制 Agent 是否能读目录、执行命令、访问网络；三档 Ask / Workspace / Full control | [权限模式与审批](../gui/chat.md#权限模式与审批) |
| **machine_token** | Hub 机器身份凭证，绑定到 `machine_id` | [Hub 用户指南](../hub/index.md#设备绑定与注册) |
| **api_key / api_secret** | MaClawSrv 用户凭证；secret 只在创建时完整返回一次 | [5 分钟接入](../maclawsrv/getting-started.md#步骤-1管理员创建-tenant--user--credential) |
| **Bearer token** | 调用用户 API 的短期令牌，由 `api_key/api_secret` 换取 | [5 分钟接入](../maclawsrv/getting-started.md#步骤-2换取用户-token) |
| **X-MaClaw-Admin-Secret** | 调用 MaClawSrv 管理 API 的 root secret | [管理后台](../maclawsrv/admin.md#首次初始化与登录) |
| **DESKTOPD_TOKEN** | desktopd `/v1/*` 主 Bearer key | [desktopd 配置](../desktopd/configuration.md#常用变量用户最可能接触) |
| **gate token** | 云桌面容器 CDP/noVNC 的画面访问令牌，通常随 URL 分发 | [desktopd 运维](../desktopd/operations.md#api-速查) |
| **enrollment code** | desktopd 连接 Hub 的一次性报名码，16 位十六进制、3 小时有效 | [HubLink 注册](../desktopd/operations.md#hublink-注册) |
| **CDP / noVNC** | 浏览器调试协议与网页版 VNC，用于远程查看/操作云桌面 | [desktopd 总览](../desktopd/index.md#用户能用它做什么) |
| **H.264 接管** | 通过 WebCodecs/MSE 观看 H.264 屏幕流并注入键鼠，失败回退 noVNC | [desktopd 总览](../desktopd/index.md#桌面容器规格) |
| **Computer Use** | AI 操作图形界面的能力：截图、点击、键入、滚动等 | [desktopd 总览](../desktopd/index.md#用户能用它做什么) |
| **SSE** | Server-Sent Events；MaClawSrv 用 `runs/{runId}/events` 推送运行事件 | [5 分钟接入](../maclawsrv/getting-started.md#步骤-6拿结果) |
| **launch token / access token** | `/app` 的短期入口令牌与滑动访问令牌（2 分钟 / 15 分钟） | [MaClawSrv 总览](../maclawsrv/index.md#web-工作台-app) |
| **Credits / Token 银行** | 平台积分与存入服务商 Token 额度换积分的机制 | [Hub 用户指南](../hub/index.md#额度卡商店与服务商) |
| **AG-UI / MIS数据** | Agent 动态 UI 与企业结构化数据服务，用于自然语言驱动业务操作 | [设置详解](../gui/settings.md#数据与记忆类) |
| **AppImage** | Linux 免安装应用格式；按 Ubuntu 版本选择 u2404 / u2604 | [快速上手](../quickstart.md#第一步安装并启动桌面端) |
| **WebView2** | Windows 桌面端使用的网页渲染组件，用户数据位于 `%APPDATA%/<品牌 exe 名>` | [GUI 排障](../gui/troubleshooting.md#启动与环境问题) |
