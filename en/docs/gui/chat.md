<!-- compat-anchors -->
<a id="ai-助手会话与审批"></a>

# AI Assistant, Sessions and Approvals

<!-- i18n-switcher -->
> **语言 / Language / 語言 / Хэл:** [简体中文](../../../zh-CN/docs/gui/chat.md) · [English](chat.md) · [繁體中文](../../../zh-TW/docs/gui/chat.md) · [Монгол](../../../mn-Cyrl/docs/gui/chat.md)


[Back to home](../../README.md) · [GUI overview](index.md) · [Workbench extensions](workbench.md) · [Settings in detail](settings.md)

The **Workbench** is the default page of MaClaw GUI and the main interface for interacting with AI.

---

<a id="开始一次对话"></a>

## Starting a conversation

1. Click **Workbench** in the nav rail.
2. In the central task list you can:
   - Select an existing session tab to continue;
   - Create a new tab to start a separate task;
   - Pick a topic, role or quick task on the welcome page as a starting point.
3. Type your request in the input box and send it:
   - `Enter`: send;
   - `Shift + Enter` or `Ctrl(Cmd) + Enter`: new line.
4. To attach files, use the attachment feature in the input box to select local files; images and common office documents are supported.
5. Voice input and TTS playback are supported (depending on settings and device permissions).

<a id="适合直接对话的任务"></a>

### Tasks that work well in chat

- Summarizing documents, generating reports, doing competitor analysis;
- Reviewing contracts, organizing meeting notes, writing emails;
- Writing code, explaining code, generating test cases;
- Having the Agent call tools to complete multi-step tasks.

> While the Agent works on a multi-step task, it shows tool calls and results step by step; don't resend the same request while it's running.

---

<a id="结果预览"></a>

## Result previews

Chat results support Markdown, LaTeX, Mermaid diagrams, code and diffs, as well as PDF, DOCX, XLSX and PPTX previews.

Keyboard shortcuts in the code preview panel:

| Shortcut | Action |
| --- | --- |
| `Alt + Z` | Word wrap |
| `Alt + ↑` / `Alt + ↓` | Go to previous/next diff change |
| `Ctrl(Cmd) + =` / `+` / `-` / `0` | Zoom in / out / reset zoom |
| `Ctrl(Cmd) + Tab` | Switch between open files |
| `Ctrl(Cmd) + W` | Close the current file |
| `Ctrl(Cmd) + F` | Find |
| `Ctrl(Cmd) + G` | Go to a specific line |
| `F3` / `Shift + F3` | Next / previous match |

---

<a id="会话标签与历史"></a>

## Session tabs and history

| Action | How |
| --- | --- |
| Rename a session | Select the tab and press `F2` |
| View session history | The **Session History** area of the central task list |
| Hide a session | Choose Hide in the session context menu; it appears under **Hidden Sessions** |
| Restore visibility | Choose **Restore** in **Hidden Sessions**; local hides and server-side hides are distinct |
| View running status | A badge on the task list shows the number of running tasks |

Session content enters history and full-text search; information accumulated over time is managed by [Memory Management](settings.md#记忆管理).

---

<a id="权限模式与审批"></a>

## Permission modes and approvals

The Agent may need to access directories, run commands, reach the internet or call tools. A permission menu near the input area offers three modes:

| Mode | Meaning |
| --- | --- |
| **Ask** | Prompts for confirmation each time a sensitive action occurs |
| **Workspace Trust** | Reduces repeated confirmations in a trusted workspace |
| **Full Control** | Relaxes confirmations; switching requires acknowledging the risks: **File Operations**, **Terminal Commands**, **Internet Access** |

Switching to Full Control writes the global `subagent_full_access` setting. Enable it only on machines where you understand the risks.

<a id="审批弹窗"></a>

### Approval dialogs

Dialog types you may see:

- **Directory Access Confirmation**: the Agent wants to access a directory outside the workspace;
- **Command Confirmation**: the Agent wants to run a terminal command;
- **Remote Command Confirmation**: the command will run on a remote/cloud desktop;
- **Tool Call Confirmation**: the Agent wants to call a tool or service.

What the buttons mean:

| Button | Effect |
| --- | --- |
| **Deny** | Rejects this action |
| **Only This Time** | Allows only the current action |
| **Allow This Directory** | Allows later actions related to this directory |
| **Allow from Now On** | Remembers the allow rule |
| **Full Access** | Allows broadly; use with caution |

Pressing `Esc` is the same as **Deny**. You can review approval rules and security policies under **Settings → Security Policy**; see [Settings in detail](settings.md#安全策略).

---

<a id="工具与编程助手"></a>

## Tools and coding assistants

Tool routing supports these built-in tools (configured under **Professional Features → Tools**):

| Configuration tab | Tool |
| --- | --- |
| Claude Code | `claude` |
| OpenAI Codex | `codex` |
| OpenCode | `opencode` |
| CodeBuddy | `codebuddy` |
| iFlow CLI | `iflow` |
| Kilo Code | `kilo` |

These tools relate to the MaClaw Agent as follows: **they are capability backends the Agent can call**, not external programs you must open manually. For MCP connectors, see [Workbench extensions](workbench.md#mcp).

---

<a id="快捷键汇总"></a>

## Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| `Enter` | Send a message |
| `Shift + Enter` / `Ctrl(Cmd) + Enter` | New line |
| `Ctrl(Cmd) + B` | Collapse/expand the task list |
| `Ctrl(Cmd) + Shift + B` | Collapse/expand the nav rail |
| `F2` | Rename a session tab |
| `Esc` | Close a dialog or deny an approval |
| `Ctrl + V` | Paste a screenshot in the issue report dialog |
| Code preview `Alt + Z` | Word wrap |
| Code preview `Alt + ↑/↓` | Previous/next diff change |
| Code preview `Ctrl(Cmd) + F` / `G` | Find / go to line |
| Code preview `F3` / `Shift + F3` | Next / previous match |

---

<a id="常见问题"></a>

## Common questions

- **It says it doesn't have permission to read a file?** Check the permission mode and working directory settings; if needed, choose **Allow This Directory** in the approval dialog.
- **No response after sending?** Check the bottom status bar and [Error Logs](troubleshooting.md); confirm the model configuration passed **Test and Save**.
- **How do I make it remember my preferences?** Just tell it, or add/pin them manually in [Memory Management](settings.md#记忆管理).
- **How do I hand a session to someone else?** Use the [Shared Output Page](workbench.md#bot--数字员工--专家) or export the document; don't copy logs containing secrets.

---

<a id="源码依据"></a>

## Source basis

- [guiapp/frontend/src/components/ai/AIAssistantPanel.tsx](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/guiapp/frontend/src/components/ai/AIAssistantPanel.tsx)
- [guiapp/frontend/src/components/ai/AssistantPermissionModeMenu.tsx](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/guiapp/frontend/src/components/ai/AssistantPermissionModeMenu.tsx)
- [guiapp/frontend/src/components/ai/ScopeApprovalDialog.tsx](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/guiapp/frontend/src/components/ai/ScopeApprovalDialog.tsx)
- [guiapp/frontend/src/components/ai/assistantInputShortcuts.ts](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/guiapp/frontend/src/components/ai/assistantInputShortcuts.ts)
- [guiapp/frontend/src/config/toolCatalog.ts](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/guiapp/frontend/src/config/toolCatalog.ts)
