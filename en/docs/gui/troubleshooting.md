<!-- compat-anchors -->
<a id="gui-排障与诊断"></a>

# GUI Troubleshooting and Diagnostics

<!-- i18n-switcher -->
> **语言 / Language / 語言 / Хэл:** [简体中文](../../../zh-CN/docs/gui/troubleshooting.md) · [English](troubleshooting.md) · [繁體中文](../../../zh-TW/docs/gui/troubleshooting.md) · [Монгол](../../../mn-Cyrl/docs/gui/troubleshooting.md)


[Back to home](../../README.md) · [GUI overview](index.md) · [AI Assistant and Sessions](chat.md) · [Settings in detail](settings.md) · [FAQ](../common/faq.md)

When something goes wrong, start with the app's built-in diagnostics, then work through the checklists below.

---

<a id="内置诊断工具"></a>

## Built-in diagnostic tools

Open the **About** page (bottom of the nav rail, under the system menu) to access nine shortcuts:

| Shortcut | Purpose |
| --- | --- |
| **Official Website** | Opens <https://www.maclaw.top> |
| **Developer Community** | Opens `<HubCenter address>/developer` |
| **View Logs / Error Logs** | Reads the last 500 lines of `maclaw.log` |
| **Memory Health** | Checks long-term memory status |
| **System Diagnostics** | Runtime environment and component status |
| **Security Events** | Views security audit records |
| **Send Feedback** | Opens the issue page or generates a problem report |
| **Source Repository** | Opens <https://github.com/rapidai/maclaw> |

**About** also displays: version, build number, tenant name, Hub registration name, Hub address, Hub Center address, phone number, email and machine ID. Providing this information speeds up troubleshooting, but **never share screenshots containing your machine ID or tokens**.

---

<a id="日志文件位置"></a>

## Log file locations

| Log | Path | Description |
| --- | --- | --- |
| Main log | `~/.maclaw/logs/maclaw.log` | Rotates to `maclaw.log.1` above 10 MB |
| Registration log | `~/.maclaw/logs/registration.log` | Account registration and binding |
| Memory recall log | `~/.maclaw/logs/memory_recall.log` | Requires `memory_recall_log_enabled` |
| Bot logs | `~/.maclaw/logs/bots/<bot-id>.log` | One file per Bot |
| Download log | `~/.maclaw/logs/download.log` | Browser download tasks |
| Tool routing log | `~/.maclaw/logs/tool_route.log` | Tool selection process |

- Detailed logging is off by default (`log_detail_enabled=false`); enable it temporarily while troubleshooting and turn it off afterwards to reduce sensitive data on disk.
- The issue report dialog supports pasting screenshots with `Ctrl + V`; logs can be packaged as `maclaw_log_<timestamp>.zip`.
- The feedback email is `znsoft@163.com` (from the `mailto` configuration in the source).

---

<a id="启动与环境问题"></a>

## Startup and environment issues

| Symptom | What to check |
| --- | --- |
| The startup window stays on "Preparing Environment" | Check Node.js, Git and Python status; adjust `pause_env_check` and restart if needed |
| Blank window or garbled UI | Check the frontend cache marker `.maclaw-frontend-build.sha256`; clear the WebView2 profile and restart (this loses local UI state) |
| UI is still old after an update | Confirm you're running the new version; check the version and build number on the **About** page, and run **Online Update** if needed |
| Port/instance conflict | Run `maclaw-gui --quit` to close the existing instance, then restart |
| WebKit not found on Linux | Use the AppImage matching your system version (u2404 / u2604); CI builds bundle WebKit |

The Windows WebView2 user data directory is `%APPDATA%/<branded exe name>` (default `MaClaw.exe`).

---

<a id="模型与网络问题"></a>

## Model and network issues

| Symptom | What to check |
| --- | --- |
| Model connection fails | In **Settings → LLM Configuration**, click **Test and Save**; check the URL, model name and API Key |
| Request times out | Check `agent_response_timeout_sec`, `maclaw_llm_timeout_sec` and network quality |
| Can't access from a corporate network | Configure a proxy in **Settings → Proxy Settings** and use **Test Proxy** to verify status/latency/exit IP |
| Poor tool routing | Check `model_routes` in [Coding Settings](settings.md#编程设置); view `tool_route.log` |
| Replies are truncated | Check `maclaw_llm_context_length`, the maximum iteration count and task complexity |

---

<a id="权限与审批问题"></a>

## Permission and approval issues

| Symptom | What to check |
| --- | --- |
| Directory Access Confirmation keeps appearing | Choose **Allow This Directory** in the approval dialog, or adjust the working directory setting |
| Want fewer confirmations | Switch to **Workspace Trust**; use it only in trusted directories |
| A command was denied | View the specific command in the **Command Confirmation** dialog and allow it only after confirming it isn't destructive |
| Accidentally enabled Full Control | Switch back to **Ask** immediately and review audit records under **Security Policy** |

For permission modes, see [AI Assistant, Sessions and Approvals](chat.md#权限模式与审批).

---

<a id="数据与知识库问题"></a>

## Data and knowledge base issues

| Symptom | What to check |
| --- | --- |
| Knowledge base can't find a file | Check that import finished and whether sources are filtered; view the **Search / Quality** subpages |
| Semantic search returns nothing | Check the embedding model configuration under **AI Models** |
| Office file parsing fails | Check `office_read_engine`, `office_read_formats` and `office_read_fallback` |
| Memory isn't taking effect | Check entries in **Memory Management**; enable `memory_recall_log_enabled` to observe recall |
| Want to migrate data | Use **Settings → Export and Import** to migrate through your current Hub tenant |

---

<a id="什么时候联系管理员"></a>

## When to contact an administrator

The following usually require an administrator or deployer rather than a regular user changing settings:

- Hub / HubCenter is unreachable, or registration approval was rejected;
- Your account has no tenant, model service credits or invitation code;
- The [desktopd](../desktopd/index.md) node is unavailable or a cloud desktop container fails to start;
- Issues with [MaClawSrv](../maclawsrv/index.md) `/admin` initialization, credentials or sandbox policies.

---

<a id="提交问题前的检查清单"></a>

## Checklist before submitting an issue

1. Record the version, build number and Hub address from the **About** page;
2. Export **Error Logs** or package `maclaw_log_*.zip`, and check it for secrets;
3. Write down reproduction steps, expected results and actual results;
4. Note whether you used a proxy, a custom model or a multi-tenant environment;
5. Submit to <https://github.com/rapidai/maclaw/issues/new> or use **Send Feedback** in the app.

---

<a id="源码依据"></a>

## Source basis

- [guiapp/frontend/src/components/AboutPanel.tsx](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/guiapp/frontend/src/components/AboutPanel.tsx)
- [guiapp/app_wails_bindings.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/guiapp/app_wails_bindings.go)
- [guiapp/main.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/guiapp/main.go)
- [corelib/paths.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/corelib/paths.go)
