# GUI 排障与诊断

<!-- i18n-switcher -->
> **语言 / Language / 語言 / Хэл:** [简体中文](troubleshooting.md) · [English](../../../en/docs/gui/troubleshooting.md) · [繁體中文](../../../zh-TW/docs/gui/troubleshooting.md) · [Монгол](../../../mn-Cyrl/docs/gui/troubleshooting.md)


[返回首页](../../README.md) · [GUI 总览](index.md) · [AI 助手与会话](chat.md) · [设置详解](settings.md) · [FAQ](../common/faq.md)

遇到问题时，优先使用应用内置的诊断入口，再按下面的清单排查。

---

## 内置诊断工具

打开 **关于** 页面（功能栏底部系统菜单），可以使用九个快捷入口：

| 入口 | 用途 |
| --- | --- |
| **官方网站** | 打开 <https://www.maclaw.top> |
| **开发者社区** | 打开 `<HubCenter 地址>/developer` |
| **查看日志 / 错误日志** | 读取 `maclaw.log` 最后 500 行 |
| **记忆健康** | 查看长期记忆状态 |
| **系统诊断** | 运行环境与组件状态 |
| **安全事件** | 查看安全审计记录 |
| **问题反馈** | 打开 issue 页面或生成问题报告 |
| **代码仓库** | 打开 <https://github.com/rapidai/maclaw> |

**关于** 页面还显示：版本、构建号、租户名称、Hub 注册名称、Hub 地址、Hub Center 地址、手机号、邮件、机器 ID。排障时提供这些信息能让问题更快定位，但**不要公开机器 ID 与 token 截图**。

---

## 日志文件位置

| 日志 | 路径 | 说明 |
| --- | --- | --- |
| 主日志 | `~/.maclaw/logs/maclaw.log` | 超过 10 MB 轮转为 `maclaw.log.1` |
| 注册日志 | `~/.maclaw/logs/registration.log` | 账号注册与绑定 |
| 记忆召回日志 | `~/.maclaw/logs/memory_recall.log` | 需开启 `memory_recall_log_enabled` |
| Bot 日志 | `~/.maclaw/logs/bots/<bot-id>.log` | 每个 Bot 一个文件 |
| 下载日志 | `~/.maclaw/logs/download.log` | 浏览器下载任务 |
| 工具路由日志 | `~/.maclaw/logs/tool_route.log` | 工具选择过程 |

- 详细日志默认关闭（`log_detail_enabled=false`），排障时可临时开启，解决后关闭以减少敏感信息落盘。
- 问题报告弹窗支持 `Ctrl + V` 粘贴截图；日志可打包为 `maclaw_log_<时间戳>.zip`。
- 问题反馈邮箱为 `znsoft@163.com`（源码中的 `mailto` 配置）。

---

## 启动与环境问题

| 症状 | 排查方向 |
| --- | --- |
| 启动窗口一直显示“环境准备中” | 检查 Node.js、Git、Python 状态；必要时调整 `pause_env_check` 后重启 |
| 窗口空白或界面错乱 | 检查前端缓存标记 `.maclaw-frontend-build.sha256`；清理 WebView2 profile 后重启（清理会丢失本地界面状态） |
| 更新后界面还是旧的 | 确认运行的是新版本；在 **关于** 页查看版本与构建号，必要时执行 **在线更新** |
| 端口/实例冲突 | 命令行 `maclaw-gui --quit` 关闭已有实例再启动 |
| Linux 找不到 WebKit | 使用与系统版本匹配的 AppImage（u2404 / u2604），CI 产物已捆绑 WebKit |

Windows WebView2 用户数据目录位于 `%APPDATA%/<品牌 exe 名>`（默认 `MaClaw.exe`）。

---

## 模型与网络问题

| 症状 | 排查方向 |
| --- | --- |
| 模型连接失败 | 在 **设置 → 大模型配置** 点击 **检测并保存**；检查 URL、模型名、API Key |
| 请求超时 | 检查 `agent_response_timeout_sec`、`maclaw_llm_timeout_sec` 与网络质量 |
| 公司网络无法访问 | 在 **设置 → 代理设置** 配置代理，使用 **测试代理** 验证状态/延迟/出口 IP |
| 工具路由不合理 | 检查 [编程设置](settings.md#编程设置) 的 `model_routes`；查看 `tool_route.log` |
| 回复被截断 | 检查 `maclaw_llm_context_length`、最大迭代次数与任务复杂度 |

---

## 权限与审批问题

| 症状 | 排查方向 |
| --- | --- |
| 一直弹目录越权确认 | 在审批弹窗选择 **允许该目录**；或调整工作目录设置 |
| 想减少确认次数 | 切到 **工作区信任 (Workspace)**；仅在可信目录使用 |
| 命令被拒绝 | 查看 **命令确认** 弹窗中的具体命令，确认无破坏性操作后再放行 |
| 误开了完全控制 | 立即切回 **请求授权 (Ask)**，并在 **安全策略** 查看审计记录 |

权限模式说明见 [AI 助手与会话](chat.md#权限模式与审批)。

---

## 数据与知识库问题

| 症状 | 排查方向 |
| --- | --- |
| 知识库检索不到文件 | 检查导入是否完成、来源是否被过滤；查看 **检索 / 质量** 子页 |
| 语义搜索无结果 | 检查 **AI 模型** 中的嵌入模型配置 |
| Office 文件解析异常 | 检查 `office_read_engine`、`office_read_formats`、`office_read_fallback` |
| 记忆没有生效 | 在 **记忆管理** 查看条目；开启 `memory_recall_log_enabled` 观察召回 |
| 想迁移数据 | 使用 **设置 → 迁出与迁入**，通过当前 Hub 租户迁移 |

---

## 什么时候联系管理员

以下情况通常需要管理员或部署者处理，而不是普通用户自己改配置：

- Hub / HubCenter 无法访问、注册审核未通过；
- 账号没有租户、模型服务额度或邀请码；
- [desktopd](../desktopd/index.md) 节点不可用、云桌面容器启动失败；
- [MaClawSrv](../maclawsrv/index.md) 的 `/admin` 初始化、凭证或沙箱策略问题。

---

## 提交问题前的检查清单

1. 记录 **关于** 页中的版本、构建号、Hub 地址；
2. 导出 **错误日志** 或打包 `maclaw_log_*.zip`，并检查是否含密钥；
3. 写下复现步骤、期望结果、实际结果；
4. 说明是否使用了代理、自定义模型或多租户环境；
5. 提交到 <https://github.com/rapidai/maclaw/issues/new> 或应用内 **问题反馈**。

---

## 源码依据

- [guiapp/frontend/src/components/AboutPanel.tsx](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/guiapp/frontend/src/components/AboutPanel.tsx)
- [guiapp/app_wails_bindings.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/guiapp/app_wails_bindings.go)
- [guiapp/main.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/guiapp/main.go)
- [corelib/paths.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/corelib/paths.go)
