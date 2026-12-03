<!-- compat-anchors -->
<a id="桌面-gui-总览与界面导航"></a>

# Desktop GUI overview and navigation

<!-- i18n-switcher -->
> **语言 / Language / 語言 / Хэл:** [简体中文](../../../zh-CN/docs/gui/index.md) · [English](index.md) · [繁體中文](../../../zh-TW/docs/gui/index.md) · [Монгол](../../../mn-Cyrl/docs/gui/index.md)


[Back to home](../../README.md) · [Quick Start](../quickstart.md) · [AI Assistant and Sessions](chat.md) · [Settings in detail](settings.md) · [Troubleshooting](troubleshooting.md)

MaClaw GUI is the desktop client you use every day. It's built on Wails v3 (Go + React), and the window title defaults to **码卡龙 8 MaClaw（企缘）**.

---

<a id="启动与退出"></a>

## Launch and exit

| OS | How to launch |
| --- | --- |
| Windows | Run `MaClaw.exe`; double-clicking the system tray icon shows the main window |
| macOS | Open `MaClaw.app`; supports system file-open events |
| Linux | Run `MaClaw-x86_64-u2404.AppImage` or the `u2604` build |

- A "Preparing Environment" progress window appears at launch, then the main window opens.
- To exit, click the window's close button, or choose **Exit** in the tray menu (right- or left-click).
- The command line accepts `--help`, `--version`, `--quit`, `tui|ui`, `init`, `autostart`, `mcp` and other arguments; `--quit` closes an already running instance.

---

<a id="主窗口布局"></a>

## Main window layout

```text
┌──────────────────────────────────────────────────────────┐
│ 顶栏：页面标题 + 窗口控制按钮                            │
├──────┬──────────────┬────────────────────────────────────┤
│ 功能 │ 中间任务列表  │ 主内容区（工作台 / 设置 / 各类页面）│
│ 栏   │ （会话/任务） │                                    │
├──────┴──────────────┴────────────────────────────────────┤
│ 底部状态条：运行反馈与错误信息                           │
└──────────────────────────────────────────────────────────┘
```

| Area | Purpose | Collapse shortcut |
| --- | --- | --- |
| Leftmost nav rail | Switches between main modules; system menu at the bottom | `Ctrl(Cmd) + Shift + B` |
| Central task list | Session tabs, task management, session history | `Ctrl(Cmd) + B` |
| Main content on the right | Content of the current page | — |
| Bottom status bar | Live feedback and error messages | — |

> Collapse state is saved in browser local storage (`maclaw:nav-rail-collapsed.v1`, `maclaw:task-pane-collapsed.v1`) and persists across restarts.

---

<a id="功能栏导航"></a>

## Nav rail navigation

| Entry | Where it takes you | Notes |
| --- | --- | --- |
| **Workbench** | AI assistant page | Everyday chat, attachments, approvals and result previews; the default home page |
| **Tasks** | Task Monitor | Background, scheduled, passthrough and Bot tasks, with a badge showing the number running |
| **Mini Programs** | Mini Programs page | Manage/run mini programs; the entry can be hidden with `show_app_entry` |
| **Professional Features** | Pop-up menu: **AI Experts**, **Workflows**, **Tools** | Visible items are controlled by `show_utilities_entry`, `show_workflow_entry` and `show_tools_entry` |
| **Digital Employees** | The Digital Employees view in the Workbench | Manage frequently used Digital Employees |
| **Extensions** | Pop-up menu: **Skills**, **Connectors (MCP)**, **Plugins** | Plugin availability depends on version authorization |
| **Library** | Pop-up menu: **Cloud Drive / Documents**, **Knowledge Base**, **LaTeX Templates** | Knowledge Base opens the corresponding Settings tab |
| **Connections** | Pop-up menu: **IM**, **Email**, **GitHub**, **Hardware** | Opens the corresponding integration tab in Settings |
| **Settings** | Settings page | 30 content tabs; see [Settings in detail](settings.md) |

Conditional entries: a **Bot** entry appears when Bots are enabled; a **Recommendations** entry appears when your tenant enables referral campaigns.

<a id="底部系统菜单"></a>

### Bottom system menu

At the bottom of the nav rail you can open:

- **About**: version, build number, identity card and diagnostic shortcuts;
- **Gossip**: community content;
- **Rankings**: opens an external leaderboard page in your browser (controlled by `show_hub_ranking`).

---

<a id="顶栏与窗口按钮"></a>

## Top bar and window buttons

Pages other than the Workbench show a page title and window controls at the top; the Workbench uses the assistant's own top bar. The sidebar expand/collapse button sits at the boundary between the nav rail and the task list; hover over it to see the **Collapse/Expand Task List** and **Collapse/Expand Nav Rail** tooltips.

---

<a id="系统托盘"></a>

## System tray

The Windows tray menu includes:

| Menu item | Purpose |
| --- | --- |
| **Show Main Window / Hide Main Window** | Toggles main window visibility; double-clicking the tray icon also shows it |
| **Computer Use** | Submenu: Check Status, **Pause Desktop Actions**, **Resume Desktop Actions**, **Stop Computer Use**, **Reset Control State** |
| **Exit** | Quits the app |

---

<a id="第二窗口伴读"></a>

## Second window: Reading companion

The GUI also has a separate **Reading Companion** window (titled `<product name> 伴读`, 1280×800 by default, borderless, with file drag-and-drop support). It opens PDF/Word/PPT files for annotation and document-based chat. Find it in file-related actions and browser extension resources.

---

<a id="主内容页面地图"></a>

## Main content page map

| Navigation target | Page | Main use |
| --- | --- | --- |
| `ai` | AI assistant / Workbench | Chat, Digital Employees |
| `remote` | Task monitor / Remote sessions | Background, scheduled, passthrough and Bot tasks |
| `bots` | Desktop Bot workspace | Bot management |
| `settings` | Settings page | All configuration |
| `tutorial` | Tutorial | In-app Markdown tutorial |
| `gossip` | Community Plaza | Anonymous content |
| `api-store` | API Store | Service/capability integration |
| `tools` | Tool configuration | Claude Code, Codex and other tools |
| `projects` | Project management | Project directories and parameters |
| `apps` | Mini Programs | Mini Programs page |
| `workflows` | Workflows | Templates and tasks |
| `skills` | Skills | Skill management |
| `files` | Library | Cloud Drive / Documents |
| `latex-templates` | LaTeX template library | Browse templates |
| `mcp` | Connectors | MCP management |
| `plugins` | Plugins | Plugin management |
| `about` | About | Version, identity, diagnostics |
| `utilities` | Professional Features | AI Experts/Tools, etc. |

For feature details, see:

- [AI Assistant, Sessions and Approvals](chat.md)
- [Workbench extensions](workbench.md)
- [GUI settings in detail](settings.md)
- [GUI troubleshooting and diagnostics](troubleshooting.md)

---

<a id="源码依据"></a>

## Source basis

- [guiapp/frontend/src/App.tsx](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/guiapp/frontend/src/App.tsx)
- [guiapp/frontend/src/components/layout/SidebarNavRail.tsx](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/guiapp/frontend/src/components/layout/SidebarNavRail.tsx)
- [guiapp/frontend/src/components/layout/SidebarNavRailPieces.tsx](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/guiapp/frontend/src/components/layout/SidebarNavRailPieces.tsx)
- [guiapp/tray_windows.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/guiapp/tray_windows.go)
- [guiapp/file_companion_window_wails3.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/guiapp/file_companion_window_wails3.go)
