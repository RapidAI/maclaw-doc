# GUI 设置详解

<!-- i18n-switcher -->
> **语言 / Language / 語言 / Хэл:** [简体中文](settings.md) · [English](../../../en/docs/gui/settings.md) · [繁體中文](../../../zh-TW/docs/gui/settings.md) · [Монгол](../../../mn-Cyrl/docs/gui/settings.md)


[返回首页](../../README.md) · [GUI 总览](index.md) · [AI 助手与会话](chat.md) · [排障](troubleshooting.md)

本文按界面分组解释 **设置** 页的每个标签、常见配置键与默认值。修改后一般点击页面内的 **保存** 或 **检测并保存** 生效；部分开关需要重启应用。

---

## 设置页总览

入口：功能栏 **设置**。设置页左侧分为 5 组，共 30 个内容标签。

| 分组 | 标签 |
| --- | --- |
| **基础设置** | 通用设置、代理设置、UI 配置、宠物、编程设置、LaTeX、PPT 风格、PDF 风格 |
| **AI 与模型** | 搜索引擎、大模型配置、缓存服务、AI 模型 |
| **数据与记忆** | 记忆管理、机器人技能目录、智能体编组、共享产出页、知识库、MIS数据、迁出与迁入 |
| **系统** | 服务兑换、Token 银行、安全策略、系统、资产管理 |
| **集成与接入** | 数字员工、IM、邮箱、GitHub & GitLab、云端 Agent、硬件接入 |

> 部分标签受授权/功能门控影响：未获得 Hub 桌面 Bot 权限时，**机器人技能目录**、**智能体编组**、**共享产出页** 可能隐藏；未配置 Hub 租户时 **云端 Agent** 可能隐藏。

---

## 配置存储位置

| 内容 | 位置 |
| --- | --- |
| 主配置 | `~/.maclaw/config.json` |
| 键值存储 | `~/.maclaw/config.db`（SQLite） |
| 日志 | `~/.maclaw/logs/maclaw.log`，超过 10 MB 轮转为 `maclaw.log.1` |
| 注册日志 | `~/.maclaw/logs/registration.log` |
| 工作目录 | 默认 `~/.maclaw/workspace`，可用 `working_directory` 修改 |
| 数据基准目录 | `data_dir` 可改变日志/数据/工作目录基准；`config.db` 始终在 `~/.maclaw` |
| 界面折叠状态 | 浏览器本地存储：`maclaw:nav-rail-collapsed.v1`、`maclaw:task-pane-collapsed.v1` |

---

## 基础设置

### 通用设置

| 配置键 | 默认值 | 作用 |
| --- | --- | --- |
| `language` | 随安装 | 界面语言：`English`、`简体中文`、`繁體中文`、`Монгол` |
| `show_app_entry` | 开 | 显示 **小程序** 入口 |
| `show_workflow_entry` | 开 | 显示 **工作流** 入口 |
| `show_utilities_entry` | 开 | 显示 **专业功能** 入口 |
| `survey_enabled` | 开 | 启用问卷 IM 拦截 |
| `recent_task_count` | `5` | 最近任务数量，范围 0–50；`0` 隐藏 |
| `working_directory` | 空 → `~/.maclaw/workspace` | Agent 默认工作目录 |
| `office_read_engine` | `officeread` | Office 文档解析引擎，可选 `legacy` / `dual` / `officeread` |
| `office_read_formats` | 全部 6 种 | `ppt`、`doc`、`xls`、`docx`、`xlsx`、`pptx` |
| `office_read_fallback` | 开 | 主引擎失败时回退 |
| `office_read_emit_markdown` | 关 | 是否输出 Markdown |
| `tray_task_completion_notify` | 开 | 任务完成时托盘气泡通知 |
| `skill_evolution_enabled` | 关 | 技能自进化 |
| `llm_trajectory_logging` | 关 | 记录 LLM 轨迹，排障时再开 |
| `log_detail_enabled` | 关 | 开启后记录详细日志；关闭只保留错误日志 |
| `memory_recall_log_enabled` | 关 | 记录记忆召回过程 |
| `gossip_auto_publish` | 开 | 自动发布到社区广场 |
| `show_hub_ranking` | 开 | 显示 Hub 排名入口 |
| `show_ai_trace_entry` | 关 | 显示 AI 追踪入口 |
| `show_token_usage` | 关 | 显示 Token 用量 |
| `pause_env_check` | 关 | 高级项中暂停启动环境检查 |

> 源码中不少开关的默认值逻辑是“未显式设为 `false` 即为开”。如果你在旧配置里看不到这些键，按“开”理解即可。

### 代理设置

| 配置键 | 说明 |
| --- | --- |
| `default_proxy_enabled` | 是否启用全局代理 |
| `default_proxy_protocol` | `http` / `https` / `socks5`，默认 `http` |
| `default_proxy_host` / `default_proxy_port` | 代理主机与端口 |
| `default_proxy_username` / `default_proxy_password` | 可选认证信息 |
| `default_proxy_bypass` | 绕过代理的地址列表 |
| `default_proxy_scope_maclaw` / `default_proxy_scope_agent` | 是否分别作用于 MaClaw 自身与 Agent 子进程 |

页面提供 **测试代理** 与 **保存** 按钮；测试会返回 HTTP 状态、延迟与出口 IP。代理密码属于敏感信息，分享截图前请打码。

### UI 配置

| 配置键 | 默认值 / 范围 | 作用 |
| --- | --- | --- |
| `ui_zoom_factor` | `0`（自动），可设 `0.5`–`2.0` | 界面缩放 |
| `chat_font_size` | `14`，范围 `12`–`24` | 对话字体大小 |
| `chat_font_family` / `coding_font_family` | 随系统 | 对话/代码字体 |
| `chat_bubbles_enabled` | 开 | 气泡式对话 |
| `preview_auto_open` | 开 | 自动打开结果预览 |
| `aiDarkSchemeId` / `aiLightSchemeId` | 随主题 | 深色/浅色配色方案 |

### 编程设置

| 配置键 | 作用 |
| --- | --- |
| `coding_quality_gate_enabled` | 编码质量门 |
| `acp_host_enabled` / `acp_host_mirror_ui` | ACP 主机与界面镜像 |
| `coding_route_pref` | 编码任务优先路由 |
| `model_routes` | 按场景指定模型路由 |
| `coding_checkpoint_sidecar_max_mb` | 编码检查点大小上限 |
| `llm_prompt_cache` | 提示词缓存 |

**宠物**、**LaTeX**、**PPT 风格**、**PDF 风格** 分别用于桌面宠物形象、LaTeX 编译环境、演示文稿与 PDF 版式风格，按界面提示选择即可。

---

## AI 与模型类

### 大模型配置

主要字段：

| 字段 | 说明 |
| --- | --- |
| **助手服务商** | 当前 Agent 使用的 LLM 服务商 |
| **服务商管理** | 新增、编辑、删除服务商 |
| **MaClaw 官方** | 使用官方提供的通道 |
| **检测并保存** | 测试连通性后保存 |
| **OAuth/SSO 登录** | 支持的服务商一键登录 |
| **API 协议** | 如 `openai` 兼容协议等 |
| **模型名称** | 实际调用的模型 ID |
| **连接配置** | URL、Key、超时等 |
| **Agent 运行调优** | 迭代次数、并发等运行参数 |

侧边栏还提供服务商/模型快速切换。配置不生效时先用 **检测并保存**，再查 [代理设置](#代理设置) 与 [日志排障](troubleshooting.md)。

### 缓存服务 / AI 模型

- **缓存服务**：对 OpenAI 兼容 LLM 请求做本地缓存，降低重复请求成本。
- **AI 模型**：向量搜索与嵌入模型管理；影响知识库语义检索。图片到图片检索需要共享多模态编码器，未配置时不可用。
- **搜索引擎**：配置联网搜索提供方。

---

## 数据与记忆类

### 记忆管理

查看、编辑、管理长期记忆。常见操作：

- 置顶重要记忆，使其不被自动淘汰；
- 归档不常用记忆；
- 使用 LLM 驱动的去重、语义合并与压缩；
- 基于 LRU 的垃圾回收；自我认知类记忆不会被淘汰。

记忆检索综合时效性、重要性与相关性；开启 `memory_recall_log_enabled` 可记录召回过程用于排障。

### 知识库

九个子页面：**总览 / 导入 / 导出 / 同步 / 企业数字资产 / 检索 / 来源 / 监控 / 质量**。详细使用方法见 [工作台扩展功能](workbench.md#知识库)。

### MIS数据 / 迁出与迁入

- **MIS数据**：连接企业结构化数据服务；通过 Agent 业务操作而非裸 SQL 访问数据。
- **迁出与迁入**：通过当前 Hub 租户迁移记忆与本地知识库。

**机器人技能目录**、**智能体编组**、**共享产出页** 与 Bot/数字员工协作相关，见 [工作台扩展功能](workbench.md#bot--数字员工--专家)。

---

## 系统类

### 安全策略

用于设置安全策略模式与查看审计日志。与此直接相关的对话权限模式见 [AI 助手与会话](chat.md#权限模式与审批)。

> **完全控制** 会放宽文件、命令与互联网访问的确认，切换时需勾选三项风险确认。生产或共享电脑上建议保持 **请求授权**。

### 系统

| 配置键 | 默认值 / 范围 | 作用 |
| --- | --- | --- |
| `heartbeat_interval_sec` | 随版本 | 心跳间隔 |
| `screen_dim_timeout_min` | 随版本 | 熄屏超时 |
| `agent_response_timeout_sec` | `600`（240–600） | Agent 响应超时 |
| `skill_runner_timeout_sec` | `600`（240–14400） | 技能运行超时 |
| `maclaw_llm_timeout_sec` | `600` | LLM 调用超时 |
| `workstation_mode` | 随版本 | 工作站模式 |
| `audio_input_device_id` / `audio_output_device_id` | 随系统 | 音频设备 |
| `data_dir` | 空 | 数据基准目录 |
| `system_cleanup` | — | 系统清理入口 |

**服务兑换** 用于查看 Credits 并兑换服务码；**Token 银行** 可存入服务商 Token 额度换取积分；**资产管理** 查看余额、消费、充值与兑换卡。

---

## 集成与接入

| 标签 | 用途 |
| --- | --- |
| **数字员工** | 常用数字员工管理 |
| **IM** | QQ 机器人、Telegram Bot、微信等通道配置 |
| **邮箱** | 收件/发件账号 |
| **GitHub & GitLab** | 账号连接，用于技能搜索、更新检测、代码克隆 |
| **云端 Agent** | 选择公有/私有 MaClawSrv，安装自己的服务 |
| **硬件接入** | 配对硬件设备 |

这些页面的具体使用流程见 [连接集成](workbench.md#连接集成)。

---

## 源码依据

- [guiapp/frontend/src/config/settingsTabs.ts](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/guiapp/frontend/src/config/settingsTabs.ts)
- [guiapp/frontend/src/components/settings/GeneralSettingsPanel.tsx](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/guiapp/frontend/src/components/settings/GeneralSettingsPanel.tsx)
- [guiapp/frontend/src/components/settings/ProxySettingsPanel.tsx](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/guiapp/frontend/src/components/settings/ProxySettingsPanel.tsx)
- [guiapp/frontend/src/components/settings/UISettingsPanel.tsx](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/guiapp/frontend/src/components/settings/UISettingsPanel.tsx)
- [guiapp/frontend/src/components/settings/SystemSettingsPanel.tsx](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/guiapp/frontend/src/components/settings/SystemSettingsPanel.tsx)
- [corelib/app_config.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/corelib/app_config.go)
