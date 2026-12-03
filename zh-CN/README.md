# MaClaw 帮助中心

<!-- i18n-switcher -->
> **语言 / Language / 語言 / Хэл:** [简体中文](README.md) · [English](../en/README.md) · [繁體中文](../zh-TW/README.md) · [Монгол](../mn-Cyrl/README.md)


> MaClaw（码卡龙）用户帮助文档。面向**使用者**：从界面操作、功能说明到详细设置与排障，按组件分模块组织。
>
> 本文内容依据源码 [`rapidai/maclaw`](https://github.com/rapidai/maclaw) 提交 `6aa03df36ac51bc7f82f7547d7549705506d9f99`（2026-12-02）整理。界面文案与配置键以你实际使用的版本为准；差异说明见 [文档边界与源码依据](docs/common/source-and-status.md)。

---

## 从哪里开始

| 你的目标 | 推荐阅读 |
| --- | --- |
| 第一次使用，想尽快跑通 | [快速上手指南](docs/quickstart.md) |
| 搞清楚几个组件分别是什么 | [组件关系与工作方式](docs/concepts.md) |
| 日常在电脑上使用 MaClaw | [桌面 GUI 用户指南](docs/gui/index.md) |
| 打开网页使用 Hub / 管理后台 | [Hub 用户指南](docs/hub/index.md) · [Hub 管理后台](docs/hub/admin.md) |
| 访问入口中心、能力/专家/宠物市场 | [HubCenter 用户指南](docs/hubcenter/index.md) |
| 部署或使用远程云桌面节点 | [desktopd 用户与运维指南](docs/desktopd/index.md) |
| 通过 API 或 Web 工作台使用服务端 | [MaClawSrv 用户指南](docs/maclawsrv/index.md) |
| 遇到问题 | [常见问题 FAQ](docs/common/faq.md) · [术语表](docs/common/glossary.md) |

---

## 产品组件一览

| 组件 | 你什么时候会用到 | 常见入口 | 详细说明 |
| --- | --- | --- | --- |
| **MaClaw GUI（桌面端）** | 本地写文档、做分析、写代码、管理知识库与技能 | Windows `MaClaw.exe`；macOS `MaClaw.app`；Linux AppImage；终端 `maclaw-tui` | [GUI 指南](docs/gui/index.md) |
| **Hub** | 网页端查看/绑定设备、会话与额度，企业管理后台 | `https://<你的 Hub 地址>`，默认服务端口 `9399` | [Hub 指南](docs/hub/index.md) |
| **HubCenter** | 找到你的 Hub，浏览能力市场、专家市场、宠物市场、开发者社区 | `https://<你的 HubCenter 地址>`，默认服务端口 `9388` | [HubCenter 指南](docs/hubcenter/index.md) |
| **desktopd** | 云端 Chromium 桌面：远程看屏、接管、Computer Use | 由 Hub / MaClawSrv 调用；运维管理端口 `18081` | [desktopd 指南](docs/desktopd/index.md) |
| **MaClawSrv** | 多租户 REST Agent 服务、内置 `/app` 工作台与 `/admin` 管理后台 | 默认 `127.0.0.1:18080`，生产环境常由 nginx 反代 | [MaClawSrv 指南](docs/maclawsrv/index.md) |

> **小白怎么看这几个名字？** 日常本地使用只需要 GUI；如果有人给了你一个网页地址让你登录、绑定设备或看额度，那是 Hub；HubCenter 是“找 Hub 和市场”的入口；desktopd 和 MaClawSrv 通常由管理员部署，你只在云端桌面/API 场景中间接使用它们。

---

## 推荐阅读路径

### 路径一：本地个人使用

1. [快速上手](docs/quickstart.md) → 安装、首次启动、配置模型、发第一条消息
2. [GUI 界面与导航](docs/gui/index.md) → 认识功能栏、任务列表、设置页
3. [AI 助手与会话](docs/gui/chat.md) → 对话、附件、审批、历史会话
4. [工作台扩展功能](docs/gui/workbench.md) → 任务、工作流、技能、MCP、知识库
5. [GUI 设置详解](docs/gui/settings.md) → 逐项调整语言、代理、模型、UI、安全
6. [GUI 排障](docs/gui/troubleshooting.md)

### 路径二：网页端 / 团队协作

1. [组件关系](docs/concepts.md)
2. [Hub 用户指南](docs/hub/index.md) → 注册、绑定设备、额度与卡商店
3. [Hub 管理后台](docs/hub/admin.md)（管理员）→ 用户、机器、模型、服务卡
4. [HubCenter 用户指南](docs/hubcenter/index.md) → 入口解析、能力市场、开发者社区

### 路径三：自建服务 / 云端 Agent

1. [desktopd](docs/desktopd/index.md) 与 [配置](docs/desktopd/configuration.md)、[运维](docs/desktopd/operations.md)
2. [MaClawSrv](docs/maclawsrv/index.md) 与 [5 分钟接入](docs/maclawsrv/getting-started.md)、[配置](docs/maclawsrv/configuration.md)、[管理后台](docs/maclawsrv/admin.md)、[排障](docs/maclawsrv/troubleshooting.md)

---

## 完整目录

### 入门与通用

- [组件关系与工作方式](docs/concepts.md)
- [快速上手指南](docs/quickstart.md)
- [常见问题 FAQ](docs/common/faq.md)
- [术语表](docs/common/glossary.md)
- [文档边界与源码依据](docs/common/source-and-status.md)

### 桌面 GUI

- [GUI 总览与界面导航](docs/gui/index.md)
- [AI 助手、会话与审批](docs/gui/chat.md)
- [工作台扩展功能](docs/gui/workbench.md)
- [设置详解](docs/gui/settings.md)
- [排障与诊断](docs/gui/troubleshooting.md)

### Hub / HubCenter

- [Hub 用户指南](docs/hub/index.md)
- [Hub 管理后台](docs/hub/admin.md)
- [HubCenter 用户指南](docs/hubcenter/index.md)
- [HubCenter 管理后台](docs/hubcenter/admin.md)

### desktopd / MaClawSrv

- [desktopd 总览](docs/desktopd/index.md)
- [desktopd 配置详解](docs/desktopd/configuration.md)
- [desktopd 部署、运维与排障](docs/desktopd/operations.md)
- [MaClawSrv 总览](docs/maclawsrv/index.md)
- [MaClawSrv 5 分钟接入](docs/maclawsrv/getting-started.md)
- [MaClawSrv 配置详解](docs/maclawsrv/configuration.md)
- [MaClawSrv 管理后台](docs/maclawsrv/admin.md)
- [MaClawSrv 排障](docs/maclawsrv/troubleshooting.md)

---

## 文档约定

- **加粗文字**（如 **工作台**、**设置**）通常对应界面上的按钮、菜单或页面标题；`等宽文字`（如 `working_directory`）对应配置键、命令或 API 路径。
- 标注 **管理员 / 运维** 的章节只有部署者或租户管理员能看到、操作。
- 部分页面、菜单和开关受版本、功能门控与租户授权影响；看不到某项时，先检查 [GUI 设置](docs/gui/settings.md) 中的功能入口开关，或联系管理员。
- 本帮助系统只描述源码中已存在的界面与能力；明确标注“规划中 / 未落地”的内容不要当作现有功能。详见 [文档边界与源码依据](docs/common/source-and-status.md)。

## 获取帮助

在桌面的 **关于** 页面可以使用 **查看日志**、**系统诊断**、**记忆健康**、**安全事件**、**错误日志**、**问题反馈** 等快捷入口。也可以访问：

- 官方网站：<https://www.maclaw.top>
- 开发者社区：`<HubCenter 地址>/developer`
- 源码与 issue：<https://github.com/rapidai/maclaw/issues/new>
