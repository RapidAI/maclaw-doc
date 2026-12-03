<!-- compat-anchors -->
<a id="组件关系与工作方式"></a>

# Component Relationships and How They Work

<!-- i18n-switcher -->
> **语言 / Language / 語言 / Хэл:** [简体中文](../../zh-CN/docs/concepts.md) · [English](concepts.md) · [繁體中文](../../zh-TW/docs/concepts.md) · [Монгол](../../mn-Cyrl/docs/concepts.md)


[Back to home](../README.md) · [Quick Start](quickstart.md) · [Glossary](common/glossary.md)

MaClaw is not a single program but a set of components that can be **deployed separately and combined as needed**. Once you understand how they divide the work, you can tell "which interface to use for a given task."

---

<a id="一句话理解"></a>

## In a nutshell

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

<a id="每个组件负责什么"></a>

## What each component is responsible for

| Component | Role | What it **does** | What it **doesn't** do |
| --- | --- | --- | --- |
| **MaClaw GUI** | Local desktop app (Wails + React) | Hosts AI chat, tool calls, approval dialogs, knowledge base, skills, MCP, task monitor and Settings | Does not handle the full governance of the cloud account system; Hub manages the remote control plane for devices and sessions |
| **Hub** | Work control plane (web service) | Identity registration, machines/SN, session cache, remote command entry, credits and card shop, admin console, marketplace pages | Does not run the local coding Agent in its own process; local PTY/CLI is still handled by the desktop app |
| **HubCenter** | Entry discovery and platform hub | Hub registration and heartbeat, entry resolution by email/domain, capability/expert/pet marketplaces, developer community, compute shop | Not a unified authentication server; does not relay live sessions or issue session viewer tokens |
| **desktopd** | Linux cloud desktop node (daemon) | Starts an isolated Chromium container for each `tenant + user`, providing screenshots, screen viewing, keyboard/mouse takeover, file/command access and an MCP interface | Not a replacement for the local Windows GUI; has no approval endpoint of its own and does not self-update |
| **MaClawSrv** | Multi-tenant Agent REST service | Exposes Instance / Session / Message / Run, Skill, MCP, knowledge, memory, the admin console and the user workbench over HTTP API | The source code does not provide an OpenAI-compatible `/v1/chat/completions` endpoint; `openai` is only one of the upstream model protocols |

> A one-line summary of HubCenter: **Center answers "where does the user go"; Hub answers "who is the user."**

---

<a id="三种典型使用形态"></a>

## Three typical usage patterns

<a id="1-纯本地使用"></a>

### 1. Fully local use

Install only [MaClaw GUI](gui/index.md). Account registration, model configuration, chat and the knowledge base all happen in the desktop app. Ideal for personal office work, writing and code assistance.

<a id="2-远程网页--团队协作"></a>

### 2. Remote web / team collaboration

Desktop GUI + Hub (+ HubCenter):

- Bind your Hub account and machine in the desktop app;
- View devices, sessions, invitation codes and credits on the Hub website;
- Administrators manage users, tenants and model service cards in the Hub admin console;
- HubCenter handles entry discovery and displays marketplace content.

See [Hub User Guide](hub/index.md) and [HubCenter User Guide](hubcenter/index.md).

<a id="3-云端-agent--api-集成"></a>

### 3. Cloud Agent / API integration

MaClawSrv + desktopd:

- Third-party programs call MaClawSrv through the REST API to create Instances, Sessions and Runs;
- When you need to "see the screen, click buttons, or operate a browser," MaClawSrv or Hub invokes a desktopd desktop container;
- Administrators manage tenants, credentials, audit logs, sandboxes and scheduled tasks through `/admin`.

See [MaClawSrv overview](maclawsrv/index.md) and [desktopd overview](desktopd/index.md).

---

<a id="身份与凭证别混用"></a>

## Identities and credentials: don't mix them up

| Scenario | What you have | Where you use it |
| --- | --- | --- |
| Desktop account | Email/phone number, invitation code (if required) | GUI registration and binding, Hub web login |
| Hub machine credential | `machine_id` / `machine_token` | Communication between the desktop app and Hub; never share it |
| Hub admin console | Administrator account and password | `/admin` |
| MaClawSrv user | `api_key` + `api_secret` in exchange for a Bearer token | `/api/v1/*` user endpoints |
| MaClawSrv admin | `X-MaClaw-Admin-Secret` or an owner/operator account | `/api/v1/admin/*` and `/admin` |
| desktopd | `DESKTOPD_TOKEN`, extra keys issued by the panel | `/v1/*`; tunnels and screen feeds use a separate gate token |
| desktopd registering with Hub | One-time enrollment code | Establishes HubLink on first use; expires and can be used only once |

> **Security baseline**: API secrets and local tokens are shown in full only once, at creation. Blur tokens before sharing screenshots in logs. See the "Security" section of each component.

---

<a id="数据放在哪里用户视角"></a>

## Where the data lives (user perspective)

| Data | Local GUI | MaClawSrv |
| --- | --- | --- |
| Main configuration | `~/.maclaw/config.json`; values actually stored in `~/.maclaw/config.db` | User configuration is stored server-side by `tenant → user` and read/written through `/api/v1/config` |
| Working directory | `~/.maclaw/workspace` by default; change with `working_directory` | `<data root>/tenants/<tenant>/users/<user>/workspace` |
| Logs | `~/.maclaw/logs/maclaw.log` and others | `<data root>/logs/maclaw_srv.log` |
| Knowledge base / memory | Local knowledge base and long-term memory; migratable in Settings | Server-side knowledge base and user memory, isolated per user |

`data_dir` changes the base path for local logs/data/working directory; `config.db` always stays in `~/.maclaw`. See [GUI settings in detail](gui/settings.md) and [MaClawSrv configuration](maclawsrv/configuration.md).

---

<a id="知识库与记忆有什么区别"></a>

## What's the difference between the knowledge base and memory?

- **Knowledge base (external brain)**: Documents, URLs and directories you import yourself. Good for "looking things up and citing sources." Entry points: [GUI workbench extensions](gui/workbench.md), [GUI Settings → Knowledge Base](gui/settings.md).
- **Long-term memory (internal brain)**: Preferences, facts and project background accumulated automatically during chats. Good for "it understands you better over time." Entry point: [GUI Settings → Memory Management](gui/settings.md).
- Both feed into the Agent's context, but they are managed differently: the knowledge base emphasizes sources and retrieval, while memory emphasizes lifecycle (pinning, archiving, compression and recycling).

---

<a id="接下来读什么"></a>

## What to read next

- To get started right away: [Quick Start Guide](quickstart.md)
- To look up a term: [Glossary](common/glossary.md)
- If the docs don't match the UI: [Documentation scope and source basis](common/source-and-status.md)
