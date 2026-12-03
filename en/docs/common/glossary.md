<!-- compat-anchors -->
<a id="术语表"></a>

# Glossary

<!-- i18n-switcher -->
> **语言 / Language / 語言 / Хэл:** [简体中文](../../../zh-CN/docs/common/glossary.md) · [English](glossary.md) · [繁體中文](../../../zh-TW/docs/common/glossary.md) · [Монгол](../../../mn-Cyrl/docs/common/glossary.md)


[Back to home](../../README.md) · [Component relationships](../concepts.md) · [FAQ](faq.md)

| Term | Meaning | Related page |
| --- | --- | --- |
| **MaClaw** | Product name; the default desktop window title is "码卡龙 8 MaClaw（企缘）" | [GUI overview](../gui/index.md) |
| **GUI / Workbench** | The Wails + React desktop client; the default page is the AI assistant Workbench | [GUI overview](../gui/index.md) |
| **Hub** | Work control plane: identity, devices, sessions, credits, admin console | [Hub User Guide](../hub/index.md) |
| **HubCenter** | Entry discovery and platform marketplaces: Hub registration/heartbeat, email routing, capability/expert/pet marketplaces | [HubCenter User Guide](../hubcenter/index.md) |
| **desktopd** | Cloud desktop node daemon that starts a Chromium container for each `tenant + user` | [desktopd overview](../desktopd/index.md) |
| **MaClawSrv** | Multi-tenant REST Agent service with built-in `/app` and `/admin` | [MaClawSrv overview](../maclawsrv/index.md) |
| **Agent** | An intelligent entity that understands intent, plans steps and calls tools to complete tasks | [AI assistant](../gui/chat.md) |
| **Tenant** | The top-level unit of multi-tenant isolation; contains users | [MaClawSrv overview](../maclawsrv/index.md#数据模型) |
| **User** | An account under a tenant; config / Skill / MCP are user-level shared resources | [MaClawSrv configuration](../maclawsrv/configuration.md#用户配置用户级共享) |
| **Instance** | An Agent instance under a user; one user can have several, sharing configuration and history | [Get started in 5 minutes](../maclawsrv/getting-started.md#步骤-4创建-instance) |
| **Session** | A conversation context containing multiple messages | [Session tabs and history](../gui/chat.md#会话标签与历史) |
| **Run** | One Agent execution triggered by a message; you can query its status and SSE events | [Get started in 5 minutes](../maclawsrv/getting-started.md#步骤-6拿结果) |
| **Message** | A single user input or Agent output in a session; the chat record is based on the messages list | [Get started in 5 minutes](../maclawsrv/getting-started.md#步骤-6拿结果) |
| **Skill** | A reusable definition that teaches the Agent to do a kind of task, like installing an app for AI | [Skills](../gui/workbench.md#技能) |
| **MCP** | Model Context Protocol, the standard protocol for connecting external system capabilities to an Agent; Stdio / HTTP variants | [MCP](../gui/workbench.md#mcp) |
| **Connector** | The GUI's name for the MCP management page | [MCP](../gui/workbench.md#mcp) |
| **Workflow** | A structured task template that advances by stages, waiting for user confirmation at key stages | [Workflows](../gui/workbench.md#工作流) |
| **Knowledge Base (external brain)** | Documents/web pages imported by the user, emphasizing sources and retrieval | [Knowledge Base](../gui/workbench.md#知识库) |
| **Long-term Memory (internal brain)** | Preferences/facts accumulated automatically during chats, emphasizing lifecycle management | [Memory Management](../gui/settings.md#记忆管理) |
| **Bot / Digital Employee** | An AI entity that performs tasks by role or position; can collaborate as an "employee" in IM | [Bot / Digital Employee / Expert](../gui/workbench.md#bot--数字员工--专家) |
| **Expert** | A policy that constrains the Agent with role prompts and capability tiers, such as paper polishing or PPT creation | [Bot / Digital Employee / Expert](../gui/workbench.md#bot--数字员工--专家) |
| **Approval / Permission mode** | Controls whether the Agent can read directories, run commands and access the network; three modes: Ask / Workspace / Full Control | [Permission modes and approvals](../gui/chat.md#权限模式与审批) |
| **machine_token** | Hub machine identity credential, bound to `machine_id` | [Hub User Guide](../hub/index.md#设备绑定与注册) |
| **api_key / api_secret** | MaClawSrv user credential; the secret is returned in full only once, at creation | [Get started in 5 minutes](../maclawsrv/getting-started.md#步骤-1管理员创建-tenant--user--credential) |
| **Bearer token** | A short-lived token for calling user APIs, obtained in exchange for `api_key/api_secret` | [Get started in 5 minutes](../maclawsrv/getting-started.md#步骤-2换取用户-token) |
| **X-MaClaw-Admin-Secret** | The root secret for calling MaClawSrv admin APIs | [Admin console](../maclawsrv/admin.md#首次初始化与登录) |
| **DESKTOPD_TOKEN** | The primary Bearer key for desktopd `/v1/*` | [desktopd configuration](../desktopd/configuration.md#常用变量用户最可能接触) |
| **gate token** | The screen-access token for a cloud desktop container's CDP/noVNC, usually distributed with the URL | [desktopd operations](../desktopd/operations.md#api-速查) |
| **enrollment code** | A one-time enrollment code for desktopd to connect to Hub; 16 hexadecimal characters, valid for 3 hours | [HubLink registration](../desktopd/operations.md#hublink-注册) |
| **CDP / noVNC** | The browser debugging protocol and web-based VNC, used to remotely view/operate a cloud desktop | [desktopd overview](../desktopd/index.md#用户能用它做什么) |
| **H.264 takeover** | Watch an H.264 screen stream via WebCodecs/MSE and inject keyboard/mouse input, falling back to noVNC on failure | [desktopd overview](../desktopd/index.md#桌面容器规格) |
| **Computer Use** | The AI's ability to operate a GUI: screenshots, clicking, typing, scrolling, etc. | [desktopd overview](../desktopd/index.md#用户能用它做什么) |
| **SSE** | Server-Sent Events; MaClawSrv pushes run events through `runs/{runId}/events` | [Get started in 5 minutes](../maclawsrv/getting-started.md#步骤-6拿结果) |
| **launch token / access token** | The short-lived entry token and sliding access token for `/app` (2 minutes / 15 minutes) | [MaClawSrv overview](../maclawsrv/index.md#web-工作台-app) |
| **Credits / Token Bank** | Platform credits and the mechanism of exchanging deposited provider token quota for credits | [Hub User Guide](../hub/index.md#额度卡商店与服务商) |
| **AG-UI / MIS data** | Agent dynamic UI and enterprise structured data services, used for natural-language-driven business operations | [Settings in detail](../gui/settings.md#数据与记忆类) |
| **AppImage** | An install-free Linux app format; choose u2404 / u2604 by Ubuntu version | [Quick Start](../quickstart.md#第一步安装并启动桌面端) |
| **WebView2** | The web rendering component used by the Windows desktop app; user data is at `%APPDATA%/<branded exe name>` | [GUI troubleshooting](../gui/troubleshooting.md#启动与环境问题) |
