<!-- compat-anchors -->
<a id="常见问题-faq"></a>

# FAQ

<!-- i18n-switcher -->
> **语言 / Language / 語言 / Хэл:** [简体中文](../../../zh-CN/docs/common/faq.md) · [English](faq.md) · [繁體中文](../../../zh-TW/docs/common/faq.md) · [Монгол](../../../mn-Cyrl/docs/common/faq.md)


[Back to home](../../README.md) · [Quick Start](../quickstart.md) · [Glossary](glossary.md) · [Documentation scope and source basis](source-and-status.md)

---

<a id="入门与账号"></a>

## Getting started and accounts

**Q: What exactly is MaClaw? What do I need to install?**
A: For everyday use, just install the [Desktop GUI](../gui/index.md). Hub, HubCenter, desktopd and MaClawSrv are used for remote collaboration, entry discovery, cloud desktops and REST services respectively; see [Component relationships](../concepts.md).

**Q: What do I need to do on first launch?**
A: Follow the [Quick Start](../quickstart.md): launch → register an account → choose an interface mode → configure an AI model → (optional) bind IM → send your first message.

**Q: Do I need an invitation code to register?**
A: It depends on the deployment. Hub can be configured as `open`, `approval` or `manual`, and some scenarios require an email or invitation code. See [Hub User Guide](../hub/index.md#注册与登录).

**Q: What's the difference between Pro mode and Simple mode?**
A: Pro mode exposes advanced entries such as workflows, tools and MCP; Simple mode focuses on chat. You can also adjust entry visibility in [General Settings](../gui/settings.md#通用设置).

---

<a id="模型与对话"></a>

## Models and chat

**Q: What if I can't connect to a model?**
A: In **Settings → LLM Configuration**, click **Test and Save**; check the URL, model name, Key, proxy and timeout. See [GUI troubleshooting](../gui/troubleshooting.md#模型与网络问题).

**Q: Can I use my own API Key?**
A: Yes. The GUI's **LLM Configuration** supports providers, API protocols, model names and Keys; Hub's `/get-credits` also lets you choose "use your own provider."

**Q: Why do I have to confirm every action?**
A: That's expected behavior in **Ask** mode. You can switch to **Workspace Trust** in a trusted workspace; **Full Control** requires acknowledging a risk confirmation and isn't recommended for everyday use. See [Permission modes and approvals](../gui/chat.md#权限模式与审批).

**Q: How do I get AI to remember my preferences?**
A: Just tell it directly, or view/pin them in **Settings → Memory Management**. For the difference between the knowledge base and long-term memory, see [Component relationships](../concepts.md#知识库与记忆有什么区别).

**Q: I can't find my session history.**
A: Check **Session History** / **Hidden Sessions** in the central task list, and **Restore** them if needed. See [Session tabs and history](../gui/chat.md#会话标签与历史).

---

<a id="功能与扩展"></a>

## Features and extensions

**Q: What's the difference between the knowledge base and the library?**
A: The library / cloud drive manages files; the knowledge base parses imported documents/web pages into searchable knowledge. See [Workbench extensions](../gui/workbench.md#知识库).

**Q: Should I use a Skill or MCP?**
A: A Skill is a set of step-by-step instructions that "teach the Agent to do a kind of task"; MCP is a standard protocol for "connecting external system capabilities." Both are managed in [Workbench extensions](../gui/workbench.md#技能).

**Q: Can I schedule tasks?**
A: Yes. In **Tasks → Scheduled Tasks**, you can create, pause, resume, trigger or delete them. The MaClawSrv scheduler is off by default and must be enabled by an administrator. See [Task monitor](../gui/workbench.md#任务监控).

**Q: What is the reading companion window for?**
A: It opens PDF/Word/PPT files in a separate window, with drag-and-drop, annotations and document-based chat. See [GUI overview](../gui/index.md#第二窗口伴读).

**Q: The mini-program / plugin entry is gone.**
A: Entries are controlled by toggles such as `show_app_entry` and `plugins_enabled`; see [GUI overview](../gui/index.md#功能栏导航).

---

<a id="hub--hubcenter"></a>

## Hub / HubCenter

**Q: Which one handles login, Hub or HubCenter?**
A: Hub handles identity, machines and sessions; HubCenter handles entry discovery and marketplaces, not unified authentication. See [Component relationships](../concepts.md#每个组件负责什么).

**Q: Why is there no `/app` PWA on the website?**
A: The current Hub router in the source does not register an `/app` static page, so the related docs describe planned content. See [Documentation scope and source basis](source-and-status.md).

**Q: I was directed to the wrong Hub.**
A: HubCenter resolves entries in the order "explicit binding → corporate email domain → empty-domain fallback"; contact your administrator to check the routing. See [HubCenter User Guide](../hubcenter/index.md#入口是怎么被解析的).

**Q: How do I use a service redemption card?**
A: Buy or recover a redemption code in Hub's `/card_store`, and check your credits in `/get-credits`; on the desktop you can also check under **Settings → Service Redemption / Asset Management**.

---

<a id="desktopd--maclawsrv"></a>

## desktopd / MaClawSrv

**Q: Do I need to install desktopd myself?**
A: Usually not. It's a cloud desktop node deployed by operations and invoked by Hub / MaClawSrv. See [desktopd overview](../desktopd/index.md).

**Q: Is desktopd the same as "Computer Use" in the GUI?**
A: No. **Computer Use** in the tray is local desktop control; desktopd is a cloud desktop in a Docker container. See [desktopd overview](../desktopd/index.md#新手常见问题).

**Q: Does MaClawSrv provide an OpenAI-compatible API?**
A: The source has no `/v1/chat/completions` server endpoint; `openai` is only one of the upstream model protocols. See [MaClawSrv overview](../maclawsrv/index.md#核心能力).

**Q: Why is the bash tool unavailable when I call the API?**
A: The local bash tool is off by default and requires the trusted-single-user condition; start with `GET .../capabilities`. See [Get started in 5 minutes](../maclawsrv/getting-started.md#步骤-4创建-instance).

**Q: Can MaClawSrv share configuration with the GUI?**
A: Core capabilities are shared, but configuration paths and admin interfaces differ: the GUI uses `~/.maclaw`, while MaClawSrv uses `MACLAW_DATA_ROOT` and isolates by `tenant → user`. See [Configuration in detail](../maclawsrv/configuration.md#数据目录与布局).

---

<a id="安全与隐私"></a>

## Security and privacy

**Q: What must I never share with others?**
A: `machine_token`, `api_secret`, Bearer tokens, `DESKTOPD_TOKEN`, panel keys, the Hub enrollment `recovery_secret`, and tunnel URLs containing tokens.

**Q: How do I view logs?**
A: In the GUI, use **About → View Logs**; the file is at `~/.maclaw/logs/maclaw.log`. For the server, see [MaClawSrv troubleshooting](../maclawsrv/troubleshooting.md#日志与诊断包); for cloud desktops, see [desktopd operations](../desktopd/operations.md#故障排查).

**Q: Is Full Control mode safe?**
A: It relaxes confirmations for file operations, commands and internet access. Use it only on trusted machines and for trusted tasks, and review audits under **Security Policy**. See [Settings in detail](../gui/settings.md#安全策略).

---

<a id="文档本身"></a>

## About these docs

**Q: I can't find a feature mentioned in the help docs.**
A: It may be affected by your version, authorization or feature gating, or the docs may be out of date relative to the source. Check [Documentation scope and source basis](source-and-status.md) first, then verify your version on the [About page](../gui/troubleshooting.md#内置诊断工具).

**Q: Where do I look up a term?**
A: The [Glossary](glossary.md).
