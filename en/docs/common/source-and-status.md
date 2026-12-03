<!-- compat-anchors -->
<a id="文档边界与源码依据"></a>

# Documentation Scope and Source Basis

<!-- i18n-switcher -->
> **语言 / Language / 語言 / Хэл:** [简体中文](../../../zh-CN/docs/common/source-and-status.md) · [English](source-and-status.md) · [繁體中文](../../../zh-TW/docs/common/source-and-status.md) · [Монгол](../../../mn-Cyrl/docs/common/source-and-status.md)


[Back to home](../../README.md) · [Component relationships](../concepts.md) · [FAQ](faq.md)

This help system is compiled from the source code rather than copied from marketing material or older docs. Understanding our sourcing rules and the known conflicts will help you avoid mistaking "planned" features for implemented ones.

---

<a id="取材范围与版本"></a>

## Scope and version

| Item | Value |
| --- | --- |
| Source repository | <https://github.com/rapidai/maclaw> |
| Source commit | `6aa03df36ac51bc7f82f7547d7549705506d9f99` (2026-12-02) |
| Primary sources | `guiapp/`、`hub/`、`hubcenter/`、`desktopd/`、`MaClawSrv/`、`corelib/`、`docs/`、`README.md`、`MaClawSrv/README.md` |
| Documentation perspective | End users, admins/operators (labeled separately) |

Every major page includes source links to that commit at the bottom. Source code takes priority for UI text, configuration keys and API paths; user manuals and architecture docs are used only when consistent with the source.

---

<a id="已知文档冲突"></a>

## Known documentation conflicts

| Topic | Conflict | How this doc handles it |
| --- | --- | --- |
| HubCenter default address | `docs/00-overview.md` says `https://hubs.maclaw.top`; `docs/05` says `https://hubs.mypapers.top`; the code's default list includes `hubs.mypapers.top`, `hubs.maclaw.top`, `hubs2.maclaw.top` | The code's default list takes precedence, with a note that the address provided by your administrator takes precedence |
| Hub PWA `/app` | `docs/07` says the PWA is mounted at Hub's `/app`; the current `hub/internal/httpapi/router.go` does not register an `/app` static page | Marked as planned content, not an existing feature |
| "Later" features | `docs/02`, `docs/03` and `docs/04` call invitations, approvals and control actions "later"; the source already has invitations, approvals and `session/input/interrupt/kill` routes | The source takes precedence |
| Ownership of remote desktop docs | `docs/01-desktop-remote-engine.md` and `docs/REMOTE_USAGE_AND_DEPLOYMENT.md` describe the old Windows PTY + Hub system at `D:/workprj/aicoder` | Explicitly noted that they are not `desktopd` manuals |
| MaClawSrv default listening address | The README says `127.0.0.1:18080`, the Chinese API manual says `:18080`, and deployment scripts default to `:18080` and may enable plaintext HTTP | State the default address and emphasize that TLS + `false` is recommended in production |
| Chinese GAP analysis | `MaClawSrv/GAP_ANALYSIS.zh-CN.md` has garbled text and still claims export/import, metrics and async jobs are missing, while the English version and README mark them as released | The English version, OpenAPI and README take precedence |
| Older user manual | `UserManual_CN.md` mentions Vibe Coding, Qoder, tri-state programming, etc.; the current `toolCatalog.ts` tools are claude/codex/opencode/codebuddy/iflow/kilo | The tools and navigation in the current source UI take precedence |
| Hub login methods | The architecture doc mentions OAuth; no standard OAuth login endpoint was found in the Hub/HubCenter source (Feishu/QQ/WeCom/DingTalk are IM bindings) | OAuth is not described as an existing login method |
| Brand links | `GitHubURL` in `brand_default.go` points to `nicedoc/maclaw`; `README.md` and the app code point to `rapidai/maclaw` | The help system consistently uses `rapidai/maclaw` |

---

<a id="明确未实现或受限的能力"></a>

## Capabilities explicitly not implemented or limited

Don't treat these as existing features in user guides:

- **MaClawSrv does not provide OpenAI-compatible server endpoints**: no `/v1/chat/completions` or `/v1/models`; `openai` is only one of the upstream protocols.
- **Image-to-image retrieval in the knowledge base is unavailable** unless a shared multimodal encoder is configured (explicitly noted in `openapi.go`).
- **Service-level webhooks / event subscriptions**: only run SSE is available for now.
- **Richer metrics/alerting dashboards, analyses of popular/over-quota/inactive tenants, soft delete/recycle bin and cross-environment migration**: listed as to-dos in the source GAP analysis.
- **desktopd has no self-update or uninstall script**: routine updates replace the binary and restart; use `systemctl stop` to stop it.
- **desktopd itself has no approval endpoint**: approvals belong to Hub / Digital Employees.
- **desktopd's sandbox is a Docker container, not a VM**: Firecracker and CRIU are out of scope for the current host implementation.
- **Excluded from phase 1 of the old remote engine**: the full mobile control loop, multi-tool support, advanced approval semantics and transcript archiving.
- **Pocket / PWA docs** are mostly early roadmaps; the current Hub router does not register `/app`.

---

<a id="版本核验方法"></a>

## How to verify your version

If the UI and the help docs disagree, verify in this order:

1. Open the desktop **About** page: check the version, build number, Hub address and Hub Center address;
2. Open Hub / HubCenter's `/version`, `/api/version` and `/healthz`;
3. Open MaClawSrv's `/openapi.json` to confirm fields and routes;
4. Check `~/.maclaw/logs/maclaw.log` or server logs for errors;
5. Check whether the feature is limited by tenant authorization or feature gating (e.g., the GUI's `show_*` toggles).

---

<a id="参考源码入口"></a>

## Source reference entry points

- [README.md](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/README.md)
- [UserManual_CN.md](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/UserManual_CN.md)
- [guiapp/frontend/src/config/settingsTabs.ts](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/guiapp/frontend/src/config/settingsTabs.ts)
- [hub/internal/httpapi/router.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/hub/internal/httpapi/router.go)
- [hubcenter/internal/httpapi/router.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/hubcenter/internal/httpapi/router.go)
- [desktopd/README.md](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/desktopd/README.md)
- [MaClawSrv/openapi.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/MaClawSrv/openapi.go)
- [docs/00-overview.md](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/docs/00-overview.md)

---

<a id="维护说明"></a>

## Maintenance notes

After a source update, sync this help system in the following order:

1. Re-check UI labels in `settingsTabs.ts` and the navigation components;
2. Re-check routes and fields in `router.go` and `openapi.go`;
3. Update the "Source commit" on this page and the source links on each page;
4. Run a link check to make sure relative links and anchors are valid.
