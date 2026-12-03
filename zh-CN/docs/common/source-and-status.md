# 文档边界与源码依据

<!-- i18n-switcher -->
> **语言 / Language / 語言 / Хэл:** [简体中文](source-and-status.md) · [English](../../../en/docs/common/source-and-status.md) · [繁體中文](../../../zh-TW/docs/common/source-and-status.md) · [Монгол](../../../mn-Cyrl/docs/common/source-and-status.md)


[返回首页](../../README.md) · [组件关系](../concepts.md) · [FAQ](faq.md)

本帮助系统依据源码整理，而不是照搬产品宣传或早期文档。了解本文的取材规则和已知冲突，可以避免把“规划中”误当作“已实现”。

---

## 取材范围与版本

| 项目 | 值 |
| --- | --- |
| 源码仓库 | <https://github.com/rapidai/maclaw> |
| 依据提交 | `6aa03df36ac51bc7f82f7547d7549705506d9f99`（2026-12-02） |
| 主要来源 | `guiapp/`、`hub/`、`hubcenter/`、`desktopd/`、`MaClawSrv/`、`corelib/`、`docs/`、`README.md`、`MaClawSrv/README.md` |
| 文档视角 | 最终用户、管理员/运维（已分别标注） |

每个主要页面底部都附有指向该提交的源码链接。界面文案、配置键和 API 路径优先取源码；用户手册与架构文档只在与源码一致时采用。

---

## 已知文档冲突

| 主题 | 冲突情况 | 本文处理 |
| --- | --- | --- |
| HubCenter 默认地址 | `docs/00-overview.md` 写 `https://hubs.maclaw.top`；`docs/05` 写 `https://hubs.mypapers.top`；代码默认列表含 `hubs.mypapers.top`、`hubs.maclaw.top`、`hubs2.maclaw.top` | 以代码默认列表为准，并提示以管理员提供地址为准 |
| Hub PWA `/app` | `docs/07` 说 PWA 挂在 Hub `/app`；当前 `hub/internal/httpapi/router.go` 未注册 `/app` 静态页 | 标注为规划内容，不作为现有功能 |
| “later”功能 | `docs/02`、`docs/03`、`docs/04` 称邀请、审批、控制动作为 later；源码中已有邀请、审批、`session/input/interrupt/kill` 路由 | 以源码为准 |
| 远程文档归属 | `docs/01-desktop-remote-engine.md`、`docs/REMOTE_USAGE_AND_DEPLOYMENT.md` 描述旧 Windows PTY + Hub 体系，路径为 `D:/workprj/aicoder` | 明确说明它们不是 `desktopd` 的操作手册 |
| MaClawSrv 默认监听 | README 写 `127.0.0.1:18080`，中文 API 手册写 `:18080`，部署脚本默认 `:18080` 且可能开启明文 HTTP | 说明默认地址，并强调生产建议 TLS + `false` |
| GAP 分析中文版 | `MaClawSrv/GAP_ANALYSIS.zh-CN.md` 存在乱码且仍称缺少导出/导入、metrics、异步 job，而英文版与 README 已标注上线 | 以英文版、OpenAPI 与 README 为准 |
| 旧版用户手册 | `UserManual_CN.md` 提到 Vibe Coding、Qoder、三态编程等；当前 `toolCatalog.ts` 的工具为 claude/codex/opencode/codebuddy/iflow/kilo | 以当前源码界面的工具与导航为准 |
| Hub 登录方式 | 架构文档提到 OAuth；Hub/HubCenter 源码中未发现标准 OAuth 登录端点（飞书/QQ/企微/钉钉是 IM 绑定） | 不把 OAuth 写成现有登录方式 |
| 品牌链接 | `brand_default.go` 的 `GitHubURL` 指向 `nicedoc/maclaw`；`README.md` 与 App 代码指向 `rapidai/maclaw` | 帮助系统统一使用 `rapidai/maclaw` |

---

## 明确未实现或受限的能力

不要在操作手册中把它们当作现有功能：

- **MaClawSrv 不提供 OpenAI 兼容服务端点**：没有 `/v1/chat/completions`、`/v1/models`；`openai` 只是上游协议之一。
- **知识库图片到图片检索不可用**，除非配置共享多模态编码器（`openapi.go` 有明确说明）。
- **服务级 webhook / 事件订阅**：目前只有 run SSE。
- **更丰富指标/告警面板、热门/超额/不活跃租户分析、软删除/回收站、跨环境迁移**：源码 GAP 分析列为待补。
- **desktopd 无自更新、无卸载脚本**：日常更新是替换二进制后重启；停止用 `systemctl stop`。
- **desktopd 本身没有审批端点**：审批属于 Hub / 数字员工侧。
- **desktopd 的沙箱是 Docker 容器，不是 VM**：Firecracker、CRIU 不在当前主机实现范围。
- **旧远程引擎第一阶段排除**：完整手机控制环、多工具支持、高级审批语义、逐字稿归档。
- **Pocket / PWA 相关文档**多为早期路线图，当前 Hub 路由未注册 `/app`。

---

## 版本核验方法

界面和帮助不一致时，按以下顺序核验：

1. 打开桌面端 **关于**：查看版本、构建号、Hub 地址、Hub Center 地址；
2. 打开 Hub / HubCenter 的 `/version`、`/api/version`、`/healthz`；
3. 打开 MaClawSrv 的 `/openapi.json`，确认字段与路由；
4. 查看 `~/.maclaw/logs/maclaw.log` 或服务端日志中的错误；
5. 确认功能是否受租户授权/功能门控限制（例如 GUI 的 `show_*` 开关）。

---

## 参考源码入口

- [README.md](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/README.md)
- [UserManual_CN.md](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/UserManual_CN.md)
- [guiapp/frontend/src/config/settingsTabs.ts](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/guiapp/frontend/src/config/settingsTabs.ts)
- [hub/internal/httpapi/router.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/hub/internal/httpapi/router.go)
- [hubcenter/internal/httpapi/router.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/hubcenter/internal/httpapi/router.go)
- [desktopd/README.md](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/desktopd/README.md)
- [MaClawSrv/openapi.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/MaClawSrv/openapi.go)
- [docs/00-overview.md](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/docs/00-overview.md)

---

## 维护说明

源码更新后，建议按以下顺序同步本帮助系统：

1. 重新核对 `settingsTabs.ts` 与导航组件中的界面标签；
2. 重新核对 `router.go`、`openapi.go` 中的路由与字段；
3. 更新本页的“依据提交”与各页源码链接；
4. 运行链接检查，确保相对链接与锚点有效。
