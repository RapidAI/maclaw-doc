# 桌面 GUI 总览与界面导航

<!-- i18n-switcher -->
> **语言 / Language / 語言 / Хэл:** [简体中文](index.md) · [English](../../../en/docs/gui/index.md) · [繁體中文](../../../zh-TW/docs/gui/index.md) · [Монгол](../../../mn-Cyrl/docs/gui/index.md)


[返回首页](../../README.md) · [快速上手](../quickstart.md) · [AI 助手与会话](chat.md) · [设置详解](settings.md) · [排障](troubleshooting.md)

MaClaw GUI 是你日常使用的桌面客户端。它基于 Wails v3（Go + React）构建，窗口标题默认显示 **码卡龙 8 MaClaw（企缘）**。

---

## 启动与退出

| 系统 | 启动方式 |
| --- | --- |
| Windows | 运行 `MaClaw.exe`；双击系统托盘图标可显示主窗口 |
| macOS | 打开 `MaClaw.app`；支持从系统打开文件事件 |
| Linux | 运行 `MaClaw-x86_64-u2404.AppImage` 或 `u2604` 版本 |

- 启动时会显示环境准备进度窗口，随后打开主窗口。
- 退出：点击窗口关闭按钮，或右键/左键托盘菜单中的 **退出程序**。
- 命令行可附带 `--help`、`--version`、`--quit`、`tui|ui`、`init`、`autostart`、`mcp` 等参数；`--quit` 用于关闭已运行的实例。

---

## 主窗口布局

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

| 区域 | 作用 | 折叠方式 |
| --- | --- | --- |
| 最左功能栏 | 在主要模块间切换，底部有系统菜单入口 | `Ctrl(Cmd) + Shift + B` |
| 中间任务列表 | 会话标签、任务管理、历史会话 | `Ctrl(Cmd) + B` |
| 右侧主内容 | 当前页面的具体内容 | — |
| 底部状态条 | 实时反馈与错误信息 | — |

> 折叠状态会保存在浏览器本地存储中（`maclaw:nav-rail-collapsed.v1`、`maclaw:task-pane-collapsed.v1`），下次启动保持不变。

---

## 功能栏导航

| 入口 | 点击后去哪里 | 说明 |
| --- | --- | --- |
| **工作台** | AI 助手页面 | 日常对话、附件、审批、结果预览；默认首页 |
| **任务** | 任务监控 | 后台任务、计划任务、直通任务、Bot 任务，带运行中数量角标 |
| **小程序** | 小程序页面 | 管理/运行小程序；入口可由 `show_app_entry` 隐藏 |
| **专业功能** | 弹出菜单：**AI 专家**、**工作流**、**工具** | 具体显示项由 `show_utilities_entry`、`show_workflow_entry`、`show_tools_entry` 控制 |
| **数字员工** | 工作台的数字员工视图 | 管理常用数字员工 |
| **扩展** | 弹出菜单：**技能**、**连接器（MCP）**、**插件** | 插件入口受版本授权控制 |
| **资料库** | 弹出菜单：**云盘/文档**、**知识库**、**LaTeX 模板** | 知识库会打开设置页对应标签 |
| **连接** | 弹出菜单：**IM**、**邮箱**、**GitHub**、**硬件** | 打开设置页对应集成标签 |
| **设置** | 设置页 | 30 个内容标签，见 [设置详解](settings.md) |

条件显示项：启用 Bot 时会出现 **Bot** 入口；租户开启推荐活动时会显示 **推荐** 入口。

### 底部系统菜单

在功能栏底部可以打开：

- **关于**：版本、构建号、身份卡、诊断快捷入口；
- **八卦**：社区内容；
- **排名**：在浏览器中打开外部排行榜页面（受 `show_hub_ranking` 控制）。

---

## 顶栏与窗口按钮

非工作台页面顶部会显示页面标题与窗口操作按钮；工作台以助手自身顶栏为主。侧边栏展开/收起按钮位于功能栏与任务列表交界处，悬停可以看到 **收起/展开任务列表**、**收起/展开功能栏** 提示。

---

## 系统托盘

Windows 托盘菜单包括：

| 菜单项 | 作用 |
| --- | --- |
| **显示主窗口 / 隐藏主窗口** | 切换主窗口可见性；双击托盘图标也可显示 |
| **桌面操控 (Computer Use)** | 子菜单：查看状态、**暂停桌面动作**、**继续桌面动作**、**停止桌面操控**、**复位控制状态** |
| **退出程序** | 退出应用 |

---

## 第二窗口：伴读

GUI 还有一个独立窗口 **伴读**（标题为 `<产品名> 伴读`，默认 1280×800，无边框，支持文件拖放）。可打开 PDF/Word/PPT 等文件，进行批注与对话标注。入口位于文件相关操作与浏览器扩展资源中。

---

## 主内容页面地图

| 导航目标 | 对应页面 | 主要用途 |
| --- | --- | --- |
| `ai` | AI 助手 / 工作台 | 对话、数字员工 |
| `remote` | 任务监控 / 远程会话 | 后台、计划、直通、Bot 任务 |
| `bots` | 桌面 Bot 工作区 | Bot 管理 |
| `settings` | 设置页 | 全部配置 |
| `tutorial` | 教程 | 应用内 Markdown 教程 |
| `gossip` | 社区广场 | 匿名内容 |
| `api-store` | API 商店 | 服务/能力接入 |
| `tools` | 工具配置 | Claude Code、Codex 等工具 |
| `projects` | 项目管理 | 项目目录与参数 |
| `apps` | 小程序 | 小程序页面 |
| `workflows` | 工作流 | 模板与任务 |
| `skills` | 技能 | 技能管理 |
| `files` | 资料库 | 云盘/文档 |
| `latex-templates` | LaTeX 模板库 | 模板浏览 |
| `mcp` | 连接器 | MCP 管理 |
| `plugins` | 插件 | 插件管理 |
| `about` | 关于 | 版本、身份、诊断 |
| `utilities` | 专业功能 | AI 专家/工具等 |

具体功能介绍见：

- [AI 助手、会话与审批](chat.md)
- [工作台扩展功能](workbench.md)
- [GUI 设置详解](settings.md)
- [GUI 排障与诊断](troubleshooting.md)

---

## 源码依据

- [guiapp/frontend/src/App.tsx](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/guiapp/frontend/src/App.tsx)
- [guiapp/frontend/src/components/layout/SidebarNavRail.tsx](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/guiapp/frontend/src/components/layout/SidebarNavRail.tsx)
- [guiapp/frontend/src/components/layout/SidebarNavRailPieces.tsx](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/guiapp/frontend/src/components/layout/SidebarNavRailPieces.tsx)
- [guiapp/tray_windows.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/guiapp/tray_windows.go)
- [guiapp/file_companion_window_wails3.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/guiapp/file_companion_window_wails3.go)
