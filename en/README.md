<!-- compat-anchors -->
<a id="maclaw-帮助中心"></a>

# MaClaw Help Center

<!-- i18n-switcher -->
> **语言 / Language / 語言 / Хэл:** [简体中文](../zh-CN/README.md) · [English](README.md) · [繁體中文](../zh-TW/README.md) · [Монгол](../mn-Cyrl/README.md)


> MaClaw user help documentation. For **end users**: from UI operations and feature explanations to detailed settings and troubleshooting, organized into modules by component.
>
> This content is based on the source code of [`rapidai/maclaw`](https://github.com/rapidai/maclaw) at commit `6aa03df36ac51bc7f82f7547d7549705506d9f99` (2026-12-02). UI text and configuration keys are subject to the version you actually use; for differences, see [Documentation scope and source basis](docs/common/source-and-status.md).

---

<a id="从哪里开始"></a>

## Where to start

| Your goal | Recommended reading |
| --- | --- |
| First time here, want to get up and running quickly | [Quick Start Guide](docs/quickstart.md) |
| Understand what the components are | [Component relationships and how they work](docs/concepts.md) |
| Use MaClaw day to day on your computer | [Desktop GUI User Guide](docs/gui/index.md) |
| Open the web UI to use Hub / the admin console | [Hub User Guide](docs/hub/index.md) · [Hub Admin Console](docs/hub/admin.md) |
| Access the entry hub, or the capability/expert/pet marketplaces | [HubCenter User Guide](docs/hubcenter/index.md) |
| Deploy or use a remote cloud desktop node | [desktopd User and Operations Guide](docs/desktopd/index.md) |
| Use the server via API or the web workbench | [MaClawSrv User Guide](docs/maclawsrv/index.md) |
| Run into a problem | [FAQ](docs/common/faq.md) · [Glossary](docs/common/glossary.md) |

---

<a id="产品组件一览"></a>

## Components at a glance

| Component | When you'll use it | Common entry point | Details |
| --- | --- | --- | --- |
| **MaClaw GUI (Desktop)** | Write documents, do analysis, code, manage your knowledge base and skills locally | Windows `MaClaw.exe`; macOS `MaClaw.app`; Linux AppImage; terminal `maclaw-tui` | [GUI Guide](docs/gui/index.md) |
| **Hub** | View/bind devices, sessions and credits in a browser; enterprise admin console | `https://<your Hub address>`, default service port `9399` | [Hub Guide](docs/hub/index.md) |
| **HubCenter** | Find your Hub; browse the capability, expert and pet marketplaces and the developer community | `https://<your HubCenter address>`, default service port `9388` | [HubCenter Guide](docs/hubcenter/index.md) |
| **desktopd** | Cloud Chromium desktop: remote screen viewing, takeover, Computer Use | Invoked by Hub / MaClawSrv; operations port `18081` | [desktopd Guide](docs/desktopd/index.md) |
| **MaClawSrv** | Multi-tenant REST Agent service with a built-in `/app` workbench and `/admin` console | `127.0.0.1:18080` by default; often behind nginx in production | [MaClawSrv Guide](docs/maclawsrv/index.md) |

> **New here? What do these names mean?** For everyday local use you only need the GUI. If someone gives you a web address to log in, bind a device, or check credits, that's Hub. HubCenter is the entry point for "finding your Hub and the marketplaces." desktopd and MaClawSrv are usually deployed by an administrator, and you use them indirectly in cloud-desktop/API scenarios.

---

<a id="推荐阅读路径"></a>

## Recommended reading paths

<a id="路径一本地个人使用"></a>

### Path 1: Local personal use

1. [Quick Start](docs/quickstart.md) → install, first launch, configure a model, send your first message
2. [GUI interface and navigation](docs/gui/index.md) → the nav rail, task list, and Settings page
3. [AI assistant and sessions](docs/gui/chat.md) → chat, attachments, approvals, session history
4. [Workbench extensions](docs/gui/workbench.md) → tasks, workflows, skills, MCP, knowledge base
5. [GUI settings in detail](docs/gui/settings.md) → adjust language, proxies, models, UI and security item by item
6. [GUI troubleshooting](docs/gui/troubleshooting.md)

<a id="路径二网页端--团队协作"></a>

### Path 2: Web / team collaboration

1. [Component relationships](docs/concepts.md)
2. [Hub User Guide](docs/hub/index.md) → sign up, bind a device, credits and the card shop
3. [Hub Admin Console](docs/hub/admin.md) (admins) → users, machines, models, service cards
4. [HubCenter User Guide](docs/hubcenter/index.md) → entry resolution, capability marketplace, developer community

<a id="路径三自建服务--云端-agent"></a>

### Path 3: Self-hosted service / cloud Agent

1. [desktopd](docs/desktopd/index.md) plus [Configuration](docs/desktopd/configuration.md) and [Operations](docs/desktopd/operations.md)
2. [MaClawSrv](docs/maclawsrv/index.md) plus [Get started in 5 minutes](docs/maclawsrv/getting-started.md), [Configuration](docs/maclawsrv/configuration.md), [Admin console](docs/maclawsrv/admin.md), [Troubleshooting](docs/maclawsrv/troubleshooting.md)

---

<a id="完整目录"></a>

## Full table of contents

<a id="入门与通用"></a>

### Getting started and general

- [Component relationships and how they work](docs/concepts.md)
- [Quick Start Guide](docs/quickstart.md)
- [FAQ](docs/common/faq.md)
- [Glossary](docs/common/glossary.md)
- [Documentation scope and source basis](docs/common/source-and-status.md)

<a id="桌面-gui"></a>

### Desktop GUI

- [GUI overview and navigation](docs/gui/index.md)
- [AI assistant, sessions and approvals](docs/gui/chat.md)
- [Workbench extensions](docs/gui/workbench.md)
- [Settings in detail](docs/gui/settings.md)
- [Troubleshooting and diagnostics](docs/gui/troubleshooting.md)

<a id="hub--hubcenter"></a>

### Hub / HubCenter

- [Hub User Guide](docs/hub/index.md)
- [Hub Admin Console](docs/hub/admin.md)
- [HubCenter User Guide](docs/hubcenter/index.md)
- [HubCenter Admin Console](docs/hubcenter/admin.md)

<a id="desktopd--maclawsrv"></a>

### desktopd / MaClawSrv

- [desktopd overview](docs/desktopd/index.md)
- [desktopd configuration in detail](docs/desktopd/configuration.md)
- [desktopd deployment, operations and troubleshooting](docs/desktopd/operations.md)
- [MaClawSrv overview](docs/maclawsrv/index.md)
- [MaClawSrv: get started in 5 minutes](docs/maclawsrv/getting-started.md)
- [MaClawSrv configuration in detail](docs/maclawsrv/configuration.md)
- [MaClawSrv Admin Console](docs/maclawsrv/admin.md)
- [MaClawSrv troubleshooting](docs/maclawsrv/troubleshooting.md)

---

<a id="文档约定"></a>

## Documentation conventions

- **Bold text** (such as **Workbench** or **Settings**) usually corresponds to a button, menu, or page title in the UI; `monospace text` (such as `working_directory`) corresponds to a configuration key, command, or API path.
- Sections marked **Admin / Operator** are visible and actionable only to deployers or tenant administrators.
- Some pages, menus and toggles depend on your version, feature gating and tenant authorization. If you can't find something, first check the feature-entry toggles in [GUI Settings](docs/gui/settings.md), or contact your administrator.
- This help system describes only interfaces and capabilities that exist in the source code. Content explicitly marked "Planned / Not implemented" should not be treated as available features. See [Documentation scope and source basis](docs/common/source-and-status.md).

<a id="获取帮助"></a>

## Getting help

On the desktop's **About** page you'll find shortcuts such as **View Logs**, **System Diagnostics**, **Memory Health**, **Security Events**, **Error Logs** and **Send Feedback**. You can also visit:

- Official website: <https://www.maclaw.top>
- Developer community: `<HubCenter address>/developer`
- Source code and issues: <https://github.com/rapidai/maclaw/issues/new>
