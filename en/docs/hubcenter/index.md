<!-- compat-anchors -->
<a id="hubcenter-用户指南"></a>

# HubCenter User Guide

<!-- i18n-switcher -->
> **语言 / Language / 語言 / Хэл:** [简体中文](../../../zh-CN/docs/hubcenter/index.md) · [English](index.md) · [繁體中文](../../../zh-TW/docs/hubcenter/index.md) · [Монгол](../../../mn-Cyrl/docs/hubcenter/index.md)


[Back to home](../../README.md) · [Hub User Guide](../hub/index.md) · [HubCenter Admin Console](admin.md) · [Component relationships](../concepts.md)

HubCenter is MaClaw's **entry hub and platform marketplace**: it tells you "which Hub to go to" and offers capabilities, AI Experts, pets, a developer community and a compute marketplace.

> It is **not** a unified authentication server, nor does it relay live sessions or issue session tokens. Hub is what determines "who you are."

---

<a id="访问首页"></a>

## Accessing the home page

| Item | Description |
| --- | --- |
| Default service port | `9388` (example HA nodes: 9388 / 9389 / 9390) |
| Home page | `/`, titled `Hub Center · MaClaw deployment hub and control plane` |
| Health checks | `/healthz`、`/api/admin/status` |
| Example official entry | `https://hubs.maclaw.top` (use the address provided by your administrator) |

The home page includes **Platform Capabilities**, **About MaClaw**, **Quick Entry** and **Enter Admin Console**, plus "Self-hosted · Control plane · HA cluster" and "Hub Center feature description."

---

<a id="用户可访问的页面"></a>

## Pages available to users

| Path | Page | Purpose |
| --- | --- | --- |
| `/` | Home page | Platform capabilities, introduction and quick entries |
| `/admin` | **MaClaw Hub Center Admin** | Administrator entry; see [HubCenter Admin Console](admin.md) |
| `/skillhub`、`/skillmarket`、`/marketplace`、`/capabilitymarket` | **SkillHub / MaClaw Capability Market** | Search and browse capabilities/Skills |
| `/skillmarket/user` | **MaClaw SkillMarket** developer workbench | Register/log in, submit Skills and manage your account |
| `/expert-market` | **AI Expert Marketplace** | **Publish Your AI Expert**, **View Publishing Requirements →** |
| `/pet-store` | **MaClaw Pet Market** | Tabs: **Browse Market** / **Publish Pet Pack** / **My Publications** |
| `/gossip` | Community Plaza | Anonymous content |
| `/developer` | **MaClaw Developer Community** | Skill development, pet development, AI Expert development, third-party integration, marketplace & publishing, earning guide and development docs |
| `/developer/docs/` | Development docs | Development guides |
| `/compute-store` | **MaClaw LLM Compute Market** | Open compute credits for Hub tenants; enter the administrator email, Hub/tenant and payment method, and view pending orders |
| `/c/{code}` | Credit gift link landing page | Claim Credits via the link |

---

<a id="入口是怎么被解析的"></a>

## How entries are resolved

HubCenter stores each Hub's registration address and heartbeat status. When a user logs in, HubCenter decides which Hub to use in this priority order:

1. **Explicit user → Hub binding** (highest priority);
2. **Exact-match corporate email domain** `corporate_email_domain`;
3. **Hub with an empty domain** as fallback.

Related APIs: `POST /api/entry/resolve` and `/api/entry/resolve-domain`. If you're directed to the wrong Hub, contact your administrator to check routing; see [HubCenter Admin Console](admin.md#路由与节点管理).

---

<a id="能力市场与开发者路径"></a>

## Capability marketplace and developer paths

<a id="浏览与安装"></a>

### Browsing and installing

1. Open `/skillhub` or `/capabilitymarket`;
2. Search for the Skill/capability you need;
3. Check ratings, versions and sources;
4. Install it in your environment as prompted (on the desktop, manage it under [Extensions → Skills](../gui/workbench.md#技能)).

<a id="发布自己的技能"></a>

### Publishing your own Skills

The developer page gives this path:

```text
创建项目 → 本地验证 → 提交审核 → 市场上架 → Credits 结算
```

- `/skillmarket/user` provides registration, login, password recovery and submission entries;
- AI Experts and pet packs are published through `/expert-market` and `/pet-store` respectively;
- After submitting for review, earn Credits from downloads and transactions.

---

<a id="算力商店与-credits"></a>

## Compute shop and Credits

1. Open `/compute-store`;
2. Enter the **Administrator Email**, choose **Hub / Tenant** and a **Payment Method**;
3. After submitting, check the status under **Pending Orders**;
4. You can also claim gift credits with a `/c/{code}` link.

View your Credit balance in Hub's `/get-credits` or on the desktop under **Settings → Asset Management**.

---

<a id="常见问题"></a>

## Common questions

- **Can HubCenter log me in to Hub?** No. It only discovers the entry point; login/registration happens on Hub.
- **Where do marketplace Skills get installed?** Usually into the current desktop app's or service's Skills directory; check the [GUI Skills page](../gui/workbench.md#技能).
- **Why are there multiple default addresses?** The code default list includes `https://hubs.mypapers.top`, `https://hubs.maclaw.top` and `https://hubs2.maclaw.top`; the docs give inconsistent addresses, so use the one provided by your administrator. See [Documentation scope and source basis](../common/source-and-status.md).

---

<a id="源码依据"></a>

## Source basis

- [hubcenter/internal/httpapi/router.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/hubcenter/internal/httpapi/router.go)
- [hubcenter/web/home/index.html](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/hubcenter/web/home/index.html)
- [hubcenter/web/developer/index.html](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/hubcenter/web/developer/index.html)
- [hubcenter/web/compute-store/index.html](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/hubcenter/web/compute-store/index.html)
- [docs/05-hubcenter-architecture.md](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/docs/05-hubcenter-architecture.md)
