# 工作台扩展功能

<!-- i18n-switcher -->
> **语言 / Language / 語言 / Хэл:** [简体中文](workbench.md) · [English](../../../en/docs/gui/workbench.md) · [繁體中文](../../../zh-TW/docs/gui/workbench.md) · [Монгол](../../../mn-Cyrl/docs/gui/workbench.md)


[返回首页](../../README.md) · [GUI 总览](index.md) · [AI 助手与会话](chat.md) · [设置详解](settings.md)

除了对话，GUI 还提供任务、工作流、技能、连接器、知识库等模块。它们是功能栏 **专业功能**、**扩展**、**资料库**、**连接** 菜单后面的页面。

---

## 任务监控

入口：功能栏 **任务**。

任务监控包含四个标签：

| 标签 | 用途 |
| --- | --- |
| **后台** | 查看正在运行或已完成的后台任务 |
| **计划任务** | 创建、暂停、恢复、立即触发、删除定时任务 |
| **直通任务** | 使用 `/run` 直通命令模板；即使大模型不可用也可返回输出 |
| **Bot 任务** | 查看 Bot 产生的任务 |

适合场景：每天定时生成报表、批量处理文件、让任务在后台跑完后查看结果。

---

## 工作流

入口：**专业功能 → 工作流**。

工作流页面可以搜索模板，并跳回 AI 助手新建任务。每个工作流通常按“需求确认 → 方案设计 → 分步执行”推进，关键阶段会等待你确认。

内置模板覆盖商业计划、竞品分析、合同审查、论文写作、专利申请、PPT 设计、编程项目、运维变更等场景。具体模板数量与可见性随版本变化。

---

## 技能

入口：**扩展 → 技能**。

技能（Skill）像给 AI 装 App：安装后 Agent 获得新的工作能力。

常见操作：

- 在 **我的技能** 中查看已安装技能，启用/停用、编辑、备份；
- 在 **能力市场** 搜索并安装技能；
- **新建 Skill**：按技能定义编写步骤与参数；
- 使用导入/导出、批量修复/优化、经验审计等管理工具（视版本可见）。

源码内置技能包括：合同审查（`contract-review`）、文档脱敏（`doc-redact`）、PDF/Word 处理、PPT 生成、表格分析等。

> 技能与 MCP 的区别：技能更像“教 Agent 做一类事的操作说明”，MCP 更像“把外部系统能力接进来”。两者都可在 [设置](settings.md) 中管理。

---

## MCP

入口：**扩展 → 连接器（MCP）**。

MCP 页面有三个标签：

| 标签 | 用途 |
| --- | --- |
| **本地 (Stdio)** | 添加本机进程型 MCP Server |
| **远程 (HTTP)** | 添加 HTTP 型 MCP Server |
| **能力市场** | 发现并安装现成的连接器 |

常用操作：

1. 点击 **+ 添加** 或 **注册 MCP Server**，填写名称、启动命令或 URL；
2. 配置认证方式：`none`、`api_key`、`bearer`，可添加自定义 Header；
3. 使用 **导入 JSON** 批量导入已有配置；
4. 启用/停用、设置自动启动、执行健康检查；
5. 在对话中直接调用连接器提供的工具。

> 远程 MCP 的健康检查周期与超时可在配置中调整；新增 MCP 会在下次工具调用时生效。

---

## 插件

入口：**扩展 → 插件**。

插件页面用于安装与管理扩展包，具体可用项取决于版本与授权。看不到该入口时，说明 `plugins_enabled` 未开启。

---

## 小程序

入口：功能栏 **小程序**。

可以浏览、打开小程序；入口是否显示由设置中的 `show_app_entry` 控制。相关手册可从 Hub 的 `/maclaw-app-manual` 页面打开。

---

## 知识库

入口：**资料库 → 知识库**（打开设置页的知识库标签）。

知识库是 Agent 的“外脑”。设置页内的子页面包括：**总览**、**导入**、**导出**、**同步**、**企业数字资产**、**检索**、**来源**、**监控**、**质量**。

常见用法：

1. 在 **导入** 中选择文本、URL、目录或文件上传；
2. 建立文集、打标签，便于按来源检索；
3. 在 **检索** 中按关键词、来源、标签过滤；
4. 配置监控文件夹，让新增文档自动进入知识库；
5. 使用分享与加密同步，在设备/租户之间迁移知识；
6. 在 **质量** 中查看重复卡片、敏感内容与质量评分。

知识库与长期记忆的分工见 [组件关系](../concepts.md#知识库与记忆有什么区别)。

---

## 资料库 / 云盘与伴读

入口：**资料库 → 云盘/文档**。

资料库页面用于管理文档。打开 PDF/Word/PPT 时可以使用 **伴读** 窗口：拖入文件、做批注、与 AI 围绕文档对话。

---

## Bot / 数字员工 / 专家

| 入口 | 说明 |
| --- | --- |
| **数字员工** | AI 驱动的虚拟岗位；可绑定知识、IM 与工具，按角色执行任务 |
| **Bot**（条件显示） | 桌面 Bot 工作区，管理 Bot、技能目录、编组与共享产出页 |
| **专业功能 → AI 专家** | 论文润色、论文翻译、PPT 制作等专家策略；支持自定义专家包 |

相关设置标签：**机器人技能目录**、**智能体编组**、**共享产出页**、**数字员工**，见 [设置详解](settings.md#集成与接入)。

---

## 连接集成

入口：**连接**（弹出菜单）或 **设置 → IM / 邮箱 / GitHub & GitLab / 硬件接入**。

| 集成 | 能做什么 |
| --- | --- |
| **IM** | 绑定微信、QQ 机器人、Telegram、飞书/企微/钉钉等网关；手机发消息指挥 MaClaw |
| **邮箱** | 配置收件与发件账号，让 Agent 处理邮件 |
| **GitHub & GitLab** | 连接账号（支持自建 GitLab），用于技能搜索、更新检测、代码克隆 |
| **硬件** | 配对和管理硬件设备，如 ClawMate / ESP32 类设备 |

第三方设备网关默认监听 `127.0.0.1:18777`，供 IoT / 自研客户端接入；不要把它直接暴露到公网。

---

## 关于页快捷入口

在 **关于** 页面可以快速访问：

- 官方网站、开发者社区、代码仓库、问题反馈；
- 查看日志、系统诊断、记忆健康、安全事件、错误日志；
- 注册/清除注册、修改绑定联系方式、生成移动端登录二维码；
- 在线更新与故障报告。

诊断方法详见 [GUI 排障](troubleshooting.md)。

---

## 源码依据

- [guiapp/frontend/src/components/remote/RemoteSessionList.tsx](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/guiapp/frontend/src/components/remote/RemoteSessionList.tsx)
- [guiapp/frontend/src/components/pages/WorkflowsPage.tsx](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/guiapp/frontend/src/components/pages/WorkflowsPage.tsx)
- [guiapp/frontend/src/components/remote/SkillsManagementPanelView.tsx](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/guiapp/frontend/src/components/remote/SkillsManagementPanelView.tsx)
- [guiapp/frontend/src/components/remote/MCPManagementPanel.tsx](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/guiapp/frontend/src/components/remote/MCPManagementPanel.tsx)
- [guiapp/frontend/src/components/settings/KnowledgeSettingsPanel.tsx](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/guiapp/frontend/src/components/settings/KnowledgeSettingsPanel.tsx)
- [guiapp/frontend/src/components/AboutPanel.tsx](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/guiapp/frontend/src/components/AboutPanel.tsx)
