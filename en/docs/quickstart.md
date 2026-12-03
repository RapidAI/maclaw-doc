<!-- compat-anchors -->
<a id="快速上手指南"></a>

# Quick Start Guide

<!-- i18n-switcher -->
> **语言 / Language / 語言 / Хэл:** [简体中文](../../zh-CN/docs/quickstart.md) · [English](quickstart.md) · [繁體中文](../../zh-TW/docs/quickstart.md) · [Монгол](../../mn-Cyrl/docs/quickstart.md)


[Back to home](../README.md) · [Component relationships](concepts.md) · [GUI overview](gui/index.md) · [FAQ](common/faq.md)

This guide helps you get the most common path working in the shortest time: **local desktop chat**. If you were given a web address or an API address, jump straight to [Other getting-started paths](#其他上手路径) at the end.

---

<a id="开始前你需要准备什么"></a>

## What you need before you start

| Item | Details |
| --- | --- |
| A computer | Windows, macOS or Linux; on Linux, choose the AppImage for your system version |
| An LLM provider account | Such as GLM, DeepSeek, Mistral AI, etc.; you can also use a preconfigured official trial channel |
| Network access | The first launch checks the environment and may install/update components; model calls need network access |
| Optional: a Hub account | Needed only for remote collaboration, device management, the credits center, etc. |

---

<a id="第一步安装并启动桌面端"></a>

## Step 1: Install and launch the desktop app

| OS | File to run | Notes |
| --- | --- | --- |
| Windows | `MaClaw.exe` | Double-click to run |
| macOS | `MaClaw.app` | Drag into Applications, then open |
| Linux (Ubuntu 24.04) | `MaClaw-x86_64-u2404.AppImage` | CI build already bundles WebKit |
| Linux (Ubuntu 26.04) | `MaClaw-x86_64-u2604.AppImage` | Same as above |
| Terminal | `maclaw-tui` | Use when there is no graphical interface |

The first launch shows a "Preparing Environment" progress window that checks your runtime (Node.js, Git, Python, etc.) and displays the status. When it finishes, you land on the **Workbench** (the AI assistant page).

> If the first launch stalls at the environment check, check `pause_env_check` under **Settings → General Settings → Advanced**; see [GUI troubleshooting](gui/troubleshooting.md) for fixes.

---

<a id="第二步完成首次配置"></a>

## Step 2: Complete the first-time setup

The first-run walkthrough described in the product docs has four steps. If your current version doesn't show the walkthrough, open **Settings** and complete the setup manually.

<a id="1-注册账号"></a>

### 1. Register an account

- Enter your email to register; some regions or deployments require an invitation code.
- Once registered, you can use the remote collaboration features.

<a id="2-选择界面模式"></a>

### 2. Choose an interface mode

- **Professional mode (Pro)**: Exposes the full set of advanced features, for developers.
- **Simple mode**: Focuses on conversational office work, for regular users.
- You can switch at any time. Whether a feature entry appears is controlled by toggles such as `show_app_entry`, `show_workflow_entry` and `show_utilities_entry` under **Settings → General Settings**; see [GUI settings in detail](gui/settings.md#通用设置).

<a id="3-配置-ai-模型"></a>

### 3. Configure an AI model

1. Open **Settings → LLM Configuration**.
2. Select an assistant provider, or open **Provider Management** to add one.
3. Fill in the API protocol, model name and API Key; for channels that support OAuth/SSO login, follow the on-screen instructions.
4. Click **Test and Save** to confirm connectivity.
5. To fine-tune, you can also set **Agent Runtime Tuning**, the [cache service](gui/settings.md#ai-与模型类) and [model routing](gui/settings.md#编程设置).

<a id="4-绑定-im可选"></a>

### 4. Bind IM (optional)

In **Settings → IM**, configure channels such as QQ bot, Telegram Bot or WeChat; scan the QR code or enter the gateway information as prompted. Once bound, you can message MaClaw from your phone. See [GUI workbench extensions](gui/workbench.md#连接集成).

---

<a id="第三步发起第一次对话"></a>

## Step 3: Start your first conversation

1. Click **Workbench** in the nav rail on the left.
2. Select or create a task tab above the task list in the middle; on your first visit you can also pick a topic, role or quick task on the welcome page.
3. Type your request in the input box, for example:

   ```text
   帮我把这份 PDF 总结成一页中文摘要，并列出三个待确认的问题。
   ```

4. To attach a file, use the attachment feature in the input box to select a local file; result previews support images, Markdown, code, PDF/Word/Excel/PPT and more.
5. Press **Enter** to send; **Shift + Enter** inserts a new line.

<a id="理解权限与审批"></a>

### Understanding permissions and approvals

During a conversation the Agent may need to read directories, run commands or access the network. The permission menu near the input box offers three modes:

| Mode | Meaning | Best for |
| --- | --- | --- |
| **Ask** | Prompts for confirmation when a risky action occurs | Default and safest |
| **Workspace Trust** | Reduces repeated confirmations inside a trusted workspace | Project directories you've already verified as safe |
| **Full Control** | Skips some confirmations | Only when you explicitly accept the risks of file operations, terminal commands and internet access |

Dialogs may include **Directory Access Confirmation**, **Command Confirmation**, **Remote Command Confirmation** and **Tool Call Confirmation**; choose **Deny**, **Only This Time**, **Allow This Directory**, **Allow from Now On** or **Full Access** as appropriate. Pressing **Esc** is the same as denying. For details, see [AI assistant, sessions and approvals](gui/chat.md#权限模式与审批).

---

<a id="第四步查看和管理结果"></a>

## Step 4: View and manage results

| What you want to do | Where to go |
| --- | --- |
| Continue an earlier task | The session tab in the central task list, or **Session History** |
| Rename a session | Select the tab and press **F2** |
| View generated code / documents | The result preview panel in the chat; code supports diff, find and go-to-line |
| Find something said before | [Memory Management](gui/settings.md#记忆管理) or session history search |
| Have AI follow a fixed process in the future | [Skills](gui/workbench.md#技能), [Workflows](gui/workbench.md#工作流) or [Scheduled Tasks](gui/workbench.md#任务监控) |
| Let AI use external tools | [MCP connectors](gui/workbench.md#mcp) |
| Import materials for AI to reference | [Knowledge Base](gui/workbench.md#知识库) |

---

<a id="常用快捷键"></a>

## Common keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| `Enter` | Send a message |
| `Shift + Enter` / `Ctrl(Cmd) + Enter` | New line |
| `Ctrl(Cmd) + B` | Collapse/expand the task list |
| `Ctrl(Cmd) + Shift + B` | Collapse/expand the leftmost nav rail |
| `F2` | Rename a session tab |
| `Esc` | Close a dialog, or deny the current approval |
| `Ctrl(Cmd) + F` / `Ctrl(Cmd) + G` in code preview | Find / go to line |
| `Alt + Z` in code preview | Word wrap |

For the full list, see [AI assistant, sessions and approvals](gui/chat.md#快捷键汇总).

---

<a id="其他上手路径"></a>

## Other getting-started paths

<a id="网页端-hub"></a>

### Web Hub

1. Open the Hub address your administrator gave you (default service port `9399`).
2. On the `/bind` page, bind your device using your email or an invitation code; follow the prompts to get a verification code.
3. In `/get-credits`, choose to use official credits or your own provider; if needed, buy a service redemption card in `/card_store`.
4. Administrators can open `/admin` to initialize the console.

See [Hub User Guide](hub/index.md).

<a id="hubcenter-入口中心"></a>

### HubCenter entry hub

Open the HubCenter address (default port `9388`). The home page offers shortcuts such as **Admin Console**, **Capability Marketplace**, **Expert Marketplace** and **Community Plaza**. See [HubCenter User Guide](hubcenter/index.md).

<a id="maclawsrvapi--web-工作台"></a>

### MaClawSrv (API / web workbench)

- Open `<server address>/app` in a browser: use a short-lived launch token to enter the user workbench.
- Open `<server address>/admin` in a browser: for administrator initialization and operations.
- For programmatic access, follow [Get started in 5 minutes](maclawsrv/getting-started.md) to create a tenant, user, credential and Instance in order, then send a message.
- The service listens on `127.0.0.1:18080` by default; in production it is usually exposed on 443 through nginx.

<a id="desktopd远程云桌面"></a>

### desktopd (remote cloud desktop)

Regular users normally don't install this manually. If an administrator asks you to check a node, visit `<node address>:18081/v1/health` or the admin panel at `/admin`. See [desktopd overview](desktopd/index.md).

---

<a id="下一步"></a>

## Next steps

- Get familiar with the UI: [GUI overview and navigation](gui/index.md)
- Dive into features: [Workbench extensions](gui/workbench.md)
- Configure item by item: [GUI settings in detail](gui/settings.md)
- Run into a problem: [FAQ](common/faq.md)
