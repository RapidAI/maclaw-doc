# AI 助手、会话与审批

<!-- i18n-switcher -->
> **语言 / Language / 語言 / Хэл:** [简体中文](chat.md) · [English](../../../en/docs/gui/chat.md) · [繁體中文](../../../zh-TW/docs/gui/chat.md) · [Монгол](../../../mn-Cyrl/docs/gui/chat.md)


[返回首页](../../README.md) · [GUI 总览](index.md) · [工作台扩展功能](workbench.md) · [设置详解](settings.md)

**工作台**是 MaClaw GUI 的默认页面，也是你与 AI 交互的主界面。

---

## 开始一次对话

1. 在功能栏点击 **工作台**。
2. 中间任务列表中可以：
   - 选择已有会话标签继续对话；
   - 新建标签开始一个独立任务；
   - 在欢迎页选择话题、角色或快捷任务作为起点。
3. 在输入框输入需求并发送：
   - `Enter`：发送；
   - `Shift + Enter` 或 `Ctrl(Cmd) + Enter`：换行。
4. 需要文件时，用输入框的附件功能选择本地文件；支持图片与常见办公文档。
5. 支持语音输入与 TTS 朗读（取决于设置与设备授权）。

### 适合直接对话的任务

- 总结文档、生成报告、做竞品分析；
- 审查合同、整理会议纪要、写邮件；
- 写代码、解释代码、生成测试用例；
- 让 Agent 调用工具完成多步骤任务。

> Agent 执行多步骤任务时，会逐步展示工具调用与结果；不要在它运行时重复发送相同需求。

---

## 结果预览

对话结果支持 Markdown、LaTeX、Mermaid 图、代码与 diff，以及 PDF、DOCX、XLSX、PPTX 预览。

代码预览面板快捷键：

| 快捷键 | 作用 |
| --- | --- |
| `Alt + Z` | 自动换行 |
| `Alt + ↑` / `Alt + ↓` | 跳到上一个/下一个 diff 变更 |
| `Ctrl(Cmd) + =` / `+` / `-` / `0` | 放大 / 缩小 / 重置缩放 |
| `Ctrl(Cmd) + Tab` | 切换打开的文件 |
| `Ctrl(Cmd) + W` | 关闭当前文件 |
| `Ctrl(Cmd) + F` | 查找 |
| `Ctrl(Cmd) + G` | 跳转到指定行 |
| `F3` / `Shift + F3` | 下一个 / 上一个匹配 |

---

## 会话标签与历史

| 操作 | 方法 |
| --- | --- |
| 重命名会话 | 选中标签后按 `F2` |
| 查看历史会话 | 中间任务列表的 **历史会话** 区域 |
| 隐藏会话 | 在会话上下文菜单中选择隐藏；会出现在 **已隐藏会话** |
| 恢复显示 | 在 **已隐藏会话** 中选择 **恢复显示**；区分本地隐藏与服务端隐藏 |
| 查看运行状态 | 任务列表角标显示运行中任务数量 |

会话内容会进入历史与全文检索；长期沉淀的信息由 [记忆管理](settings.md#记忆管理) 管理。

---

## 权限模式与审批

Agent 可能需要访问目录、执行命令、访问互联网或调用工具。输入区附近提供三档权限菜单：

| 模式 | 含义 |
| --- | --- |
| **请求授权 (Ask)** | 遇到敏感动作时逐次弹窗确认 |
| **工作区信任 (Workspace)** | 对已信任工作区减少重复确认 |
| **完全控制 (Full control)** | 放宽确认；切换时必须勾选风险确认：**文件操作**、**终端命令**、**访问互联网** |

切换到完全控制会写入全局 `subagent_full_access`。请只在明确了解风险的机器上开启。

### 审批弹窗

可能出现的弹窗类型：

- **目录越权确认**：Agent 想访问工作区以外的目录；
- **命令确认**：Agent 想执行终端命令；
- **远程命令确认**：命令将在远程/云桌面执行；
- **调用确认**：Agent 想调用某个工具或服务。

按钮含义：

| 按钮 | 效果 |
| --- | --- |
| **拒绝** | 拒绝本次动作 |
| **仅这一次** | 只放行当前动作 |
| **允许该目录** | 放行该目录相关的后续动作 |
| **以后允许** | 记住允许规则 |
| **完全访问** | 大范围放行，谨慎使用 |

按 `Esc` 等同于 **拒绝**。审批规则与安全策略可在 **设置 → 安全策略** 查看，详见 [设置详解](settings.md#安全策略)。

---

## 工具与编程助手

工具路由支持以下内置工具（在 **专业功能 → 工具** 中配置）：

| 配置页标签 | 工具 |
| --- | --- |
| Claude Code | `claude` |
| OpenAI Codex | `codex` |
| OpenCode | `opencode` |
| CodeBuddy | `codebuddy` |
| iFlow CLI | `iflow` |
| Kilo Code | `kilo` |

这些工具与 MaClaw Agent 的关系是：**工具是可被 Agent 调用的能力后端**，不是必须手动打开的外部程序。MCP 连接器见 [工作台扩展功能](workbench.md#mcp)。

---

## 快捷键汇总

| 快捷键 | 作用 |
| --- | --- |
| `Enter` | 发送消息 |
| `Shift + Enter` / `Ctrl(Cmd) + Enter` | 换行 |
| `Ctrl(Cmd) + B` | 收起/展开任务列表 |
| `Ctrl(Cmd) + Shift + B` | 收起/展开功能栏 |
| `F2` | 重命名会话标签 |
| `Esc` | 关闭弹窗或拒绝审批 |
| `Ctrl + V` | 在问题报告弹窗中粘贴截图 |
| 代码预览 `Alt + Z` | 自动换行 |
| 代码预览 `Alt + ↑/↓` | 上/下一个 diff 变更 |
| 代码预览 `Ctrl(Cmd) + F` / `G` | 查找 / 跳行 |
| 代码预览 `F3` / `Shift + F3` | 下一个 / 上一个匹配 |

---

## 常见问题

- **它说没有权限读文件？** 检查权限模式与工作目录设置，必要时在审批弹窗选择 **允许该目录**。
- **发送后没有反应？** 查看底部状态条与 [错误日志](troubleshooting.md)；确认模型配置已通过 **检测并保存**。
- **如何让它记住我的偏好？** 直接告诉它，或在 [记忆管理](settings.md#记忆管理) 中手动添加/置顶。
- **如何把会话交给别人？** 使用 [共享产出页](workbench.md#bot--数字员工--专家) 或导出文档；不要直接复制含密钥的日志。

---

## 源码依据

- [guiapp/frontend/src/components/ai/AIAssistantPanel.tsx](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/guiapp/frontend/src/components/ai/AIAssistantPanel.tsx)
- [guiapp/frontend/src/components/ai/AssistantPermissionModeMenu.tsx](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/guiapp/frontend/src/components/ai/AssistantPermissionModeMenu.tsx)
- [guiapp/frontend/src/components/ai/ScopeApprovalDialog.tsx](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/guiapp/frontend/src/components/ai/ScopeApprovalDialog.tsx)
- [guiapp/frontend/src/components/ai/assistantInputShortcuts.ts](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/guiapp/frontend/src/components/ai/assistantInputShortcuts.ts)
- [guiapp/frontend/src/config/toolCatalog.ts](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/guiapp/frontend/src/config/toolCatalog.ts)
