# 常见问题 FAQ

<!-- i18n-switcher -->
> **语言 / Language / 語言 / Хэл:** [简体中文](faq.md) · [English](../../../en/docs/common/faq.md) · [繁體中文](../../../zh-TW/docs/common/faq.md) · [Монгол](../../../mn-Cyrl/docs/common/faq.md)


[返回首页](../../README.md) · [快速上手](../quickstart.md) · [术语表](glossary.md) · [文档边界与源码依据](source-and-status.md)

---

## 入门与账号

**Q：MaClaw 到底是什么？我需要装哪些东西？**
A：日常使用只装 [桌面 GUI](../gui/index.md) 即可。Hub、HubCenter、desktopd、MaClawSrv 分别在远程协作、入口发现、云桌面和 REST 服务场景中使用，关系见 [组件关系](../concepts.md)。

**Q：第一次启动要做哪些事？**
A：按 [快速上手](../quickstart.md)：启动 → 注册账号 → 选择界面模式 → 配置 AI 模型 →（可选）绑定 IM → 发第一条消息。

**Q：注册需要邀请码吗？**
A：取决于部署。Hub 可配置为 `open`、`approval`、`manual`，部分场景需要邮箱或邀请码。见 [Hub 用户指南](../hub/index.md#注册与登录)。

**Q：专业模式和简洁模式有什么区别？**
A：专业模式暴露工作流、工具、MCP 等高级入口；简洁模式聚焦对话。入口显隐也可在 [通用设置](../gui/settings.md#通用设置) 里调整。

---

## 模型与对话

**Q：模型连不上怎么办？**
A：在 **设置 → 大模型配置** 点击 **检测并保存**；检查 URL、模型名、Key、代理与超时。详见 [GUI 排障](../gui/troubleshooting.md#模型与网络问题)。

**Q：可以用自己的 API Key 吗？**
A：可以。GUI 的 **大模型配置** 支持服务商、API 协议、模型名与 Key；Hub 的 `/get-credits` 也可选择“使用自己的服务商”。

**Q：为什么每次操作都要确认？**
A：这是 **请求授权 (Ask)** 模式的预期行为。可以在可信工作区切换为 **工作区信任 (Workspace)**；**完全控制** 需勾选风险确认，不建议日常使用。见 [权限模式与审批](../gui/chat.md#权限模式与审批)。

**Q：怎么让 AI 记住我的偏好？**
A：直接告诉它，或在 **设置 → 记忆管理** 中查看/置顶。知识库与长期记忆的区别见 [组件关系](../concepts.md#知识库与记忆有什么区别)。

**Q：历史会话找不到了？**
A：查看中间任务列表的 **历史会话** / **已隐藏会话**，必要时 **恢复显示**。见 [会话标签与历史](../gui/chat.md#会话标签与历史)。

---

## 功能与扩展

**Q：知识库和资料库有什么不同？**
A：资料库/云盘管文件；知识库把导入的文档/网页解析为可检索知识。见 [工作台扩展功能](../gui/workbench.md#知识库)。

**Q：Skill 和 MCP 怎么选？**
A：Skill 是“教 Agent 做一类事”的步骤说明；MCP 是“接外部系统能力”的标准协议。两者都在 [工作台扩展功能](../gui/workbench.md#技能) 中管理。

**Q：可以做定时任务吗？**
A：可以，在 **任务 → 计划任务** 创建、暂停、恢复、触发或删除。服务端 MaClawSrv 的调度器默认关闭，需要管理员开启。见 [任务监控](../gui/workbench.md#任务监控)。

**Q：伴读窗口是干什么的？**
A：独立打开 PDF/Word/PPT，支持拖放、批注与围绕文档对话。见 [GUI 总览](../gui/index.md#第二窗口伴读)。

**Q：小程序/插件入口不见了？**
A：入口受 `show_app_entry`、`plugins_enabled` 等开关控制，见 [GUI 总览](../gui/index.md#功能栏导航)。

---

## Hub / HubCenter

**Q：Hub 和 HubCenter 哪个负责登录？**
A：Hub 负责身份、机器与会话；HubCenter 负责发现入口与市场，不负责统一认证。见 [组件关系](../concepts.md#每个组件负责什么)。

**Q：为什么网页上没有 `/app` PWA？**
A：当前源码的 Hub 路由未注册 `/app` 静态页，相关文档属于规划内容。见 [文档边界与源码依据](source-and-status.md)。

**Q：被导向了错误的 Hub？**
A：HubCenter 按“显式绑定 → 企业邮箱域名 → 空域名兜底”解析入口，联系管理员检查路由。见 [HubCenter 用户指南](../hubcenter/index.md#入口是怎么被解析的)。

**Q：服务兑换卡怎么用？**
A：在 Hub 的 `/card_store` 购买或找回兑换码，在 `/get-credits` 查看额度；桌面端也可在 **设置 → 服务兑换 / 资产管理** 查看。

---

## desktopd / MaClawSrv

**Q：我需要自己装 desktopd 吗？**
A：一般不需要。它是运维部署的云桌面节点，由 Hub / MaClawSrv 调用。见 [desktopd 总览](../desktopd/index.md)。

**Q：desktopd 和 GUI 里的“桌面操控”是一回事吗？**
A：不是。托盘里的 **桌面操控 (Computer Use)** 是本地桌面控制；desktopd 是 Docker 容器里的云桌面。见 [desktopd 总览](../desktopd/index.md#新手常见问题)。

**Q：MaClawSrv 提供 OpenAI 兼容 API 吗？**
A：源码中没有 `/v1/chat/completions` 服务端点；`openai` 是上游模型协议之一。见 [MaClawSrv 总览](../maclawsrv/index.md#核心能力)。

**Q：通过 API 调用时为什么 bash 工具不可用？**
A：本地 bash 默认关闭，且需要 trusted-single-user 条件；先看 `GET .../capabilities`。见 [5 分钟接入](../maclawsrv/getting-started.md#步骤-4创建-instance)。

**Q：MaClawSrv 可以和 GUI 共用配置吗？**
A：核心能力共享，但配置路径与管理界面不同：GUI 用 `~/.maclaw`，MaClawSrv 用 `MACLAW_DATA_ROOT` 并按 `tenant → user` 隔离。见 [配置详解](../maclawsrv/configuration.md#数据目录与布局)。

---

## 安全与隐私

**Q：哪些信息不能发给别人？**
A：`machine_token`、`api_secret`、Bearer token、`DESKTOPD_TOKEN`、面板 key、Hub 注册 `recovery_secret`、含 token 的隧道 URL。

**Q：如何查看日志？**
A：GUI 用 **关于 → 查看日志**；文件在 `~/.maclaw/logs/maclaw.log`。服务端见 [MaClawSrv 排障](../maclawsrv/troubleshooting.md#日志与诊断包)，云桌面见 [desktopd 运维](../desktopd/operations.md#故障排查)。

**Q：完全控制模式安全吗？**
A：它会放宽文件、命令与互联网访问的确认。只在可信机器与可信任务上使用，并在 **安全策略** 查看审计。见 [设置详解](../gui/settings.md#安全策略)。

---

## 文档本身

**Q：帮助文档里的功能我怎么找不到？**
A：可能受版本、授权或功能门控影响；也可能是源码文档已过时。先看 [文档边界与源码依据](source-and-status.md)，再到 [关于页](../gui/troubleshooting.md#内置诊断工具) 核对版本。

**Q：哪里查术语？**
A：[术语表](glossary.md)。
