<!-- compat-anchors -->
<a id="hub-用户指南"></a>

# Hub User Guide

<!-- i18n-switcher -->
> **语言 / Language / 語言 / Хэл:** [简体中文](../../../zh-CN/docs/hub/index.md) · [English](index.md) · [繁體中文](../../../zh-TW/docs/hub/index.md) · [Монгол](../../../mn-Cyrl/docs/hub/index.md)


[Back to home](../../README.md) · [Component relationships](../concepts.md) · [Hub Admin Console](admin.md) · [HubCenter User Guide](../hubcenter/index.md)

Hub is MaClaw's **work control plane** web service: it handles "who you are, which machine you're on, and what sessions and credits you have," but the local coding Agent still runs on the desktop.

---

<a id="什么时候需要-hub"></a>

## When you need Hub

- An administrator gave you a Hub web address to register, log in and bind a device;
- You want to view/manage sessions, machines, invitation codes and Credits;
- You want to use approval workflows, knowledge sharing or the card shop;
- You're an administrator who needs to manage users, tenants, model services and system settings in the console.

You don't need Hub for local-only chat. See [Component relationships](../concepts.md).

---

<a id="访问地址与入口"></a>

## Access addresses and entry points

| Item | Description |
| --- | --- |
| Default service port | `9399` (set `server.public_base_url` to the external address at deployment) |
| Example official entry | `https://hubs.maclaw.top` (use the address provided by your administrator) |
| Public home page | `/` |
| Health checks | `/healthz`、`/healthz/ready`、`/version`、`/api/version` |
| TLS | Self-signed certificates can be enabled, or TLS can be disabled and terminated by nginx |

> Don't treat `http://<public IP>:9399` as the official entry point; in production, use a `public_base_url` with TLS configured.

---

<a id="用户可访问的页面"></a>

## Pages available to users

| Path | Page | What you can do |
| --- | --- | --- |
| `/` | Public landing page | See the "MaClaw" introduction, **Enter Admin Console** and **Download Client** |
| `/bind` | **MaClaw Binding Manager** | Tabs: **Bind Device** / **Query Binding** / **Unbind Device**; enter **Email**, **Invitation Code** and **Verification Code**; channels: Email / Feishu / Both |
| `/get-credits` | **MaClaw Credits Center** | Choose **Use Official Credits** or **Use Your Own Provider** |
| `/card_store` | **MaClaw Store** | Buy service redemption cards, see available card types and **Recover Service Redemption Code** (CAPTCHA + recovery email) |
| `/connector` | Connector page | View/configure connectors (protected by strict CSP) |
| `/approval_workflow` | **Approval Workflow Designer** | **New** / **Validate** / **Save** / **Submit for Review**; node types: Trigger, Form, Approval, Condition Branch, Action, Notification, Sub-Process, Terminal |
| `/user-ranking` | **MaClaw User Ranking** | View user rankings |
| `/hub/knowledge/shares/mine` | **Knowledge Shares** | Opened from **Manage Shares** in the GUI; uses a temporary viewer session to view your shared knowledge |
| `/maclaw-app-manual` | **MaClaw App Studio Manual** | Mini-program/app development guide |
| `/pet-pack-help` | **MaClaw Pet Role Performance Pack Specification 3.0** | Pet pack specification |
| `/admin` | Hub admin console | See [Hub Admin Console](admin.md) |

---

<a id="注册与登录"></a>

## Registration and login

Administrators can configure the registration authentication method in the console as `email`, `phone` or `mixed`.

<a id="邮箱方式"></a>

### Email method

1. Submit an email request on the registration/login page (`POST /api/auth/email-request`);
2. Open the confirmation link in the email (`POST /api/auth/email-confirm`);
3. You can also use `email-poll` to wait for the confirmation result;
4. Some deployments require an invitation code; ask your administrator for one.

<a id="手机号方式"></a>

### Phone number method

- The SMS verification code is 6 digits and valid for 5 minutes;
- At most 3 sends per day (the default is configured by the administrator);
- Use endpoints such as `/api/enroll/sms/send-code` and `verify-and-start` to complete verification.

<a id="设备绑定与注册"></a>

### Device binding and registration

1. Select **Bind Device** at `/bind`;
2. Enter your email, invitation code or verification code;
3. After successful registration you'll receive `email`, `sn`, `user_id`, `machine_id` and `machine_token`;
4. Once you complete the corresponding binding in the desktop app, the machine and sessions appear in Hub.

> `machine_token` is a machine identity credential—don't post it in group chats or public issues.

Hub supports three registration modes: `open`, `approval` and `manual`. If approval is required after registration, ask your administrator to handle it in the console.

---

<a id="查看机器与会话"></a>

## Viewing machines and sessions

After logging in you can view:

- **Machine list** `/api/machines`;
- **Session list** `/api/sessions` and session details;
- Hub API provides start, input, interrupt and terminate operations for remote sessions;
- The WebSocket channel `/ws` carries real-time session data.

These capabilities are part of Hub's control plane; commands are still executed by the desktop app or a cloud node.

---

<a id="额度卡商店与服务商"></a>

## Credits, card shop and providers

1. Open `/get-credits`;
2. Choose **Use Official Credits**: Credits are allocated by the platform;
3. Or choose **Use Your Own Provider** and follow the on-screen instructions;
4. To buy service, open `/card_store`, pick a card type and pay;
5. If you lose a redemption code, use the **Recover Service Redemption Code** flow.

Credit balance, spending and redemption cards are also available on the desktop under **Settings → Service Redemption / Token Bank / Asset Management**; see [GUI settings in detail](../gui/settings.md#系统类).

---

<a id="审批工作流与知识分享"></a>

## Approval workflows and knowledge sharing

- `/approval_workflow` provides visual workflow design: drag in nodes such as Trigger, Form and Approval, save, then submit for review;
- `/hub/knowledge/shares/mine` shows knowledge you shared from the GUI to Hub; links use a temporary viewer session and must be reopened from the desktop after expiry;
- The Hub console also offers marketplace and capability listing approvals; see [Hub Admin Console](admin.md).

---

<a id="常见问题"></a>

## Common questions

- **Don't see the `/app` PWA?** The Hub router in the source does not register an `/app` static page, so the related docs describe planned content; the desktop app and the pages here are authoritative. See [Documentation scope and source basis](../common/source-and-status.md).
- **The login method isn't what I expected?** The registration method is configured by the administrator (`email` / `phone` / `mixed`).
- **Still pending approval after registering?** Hub may be in `approval` mode and require administrator approval.
- **The session list is empty?** Confirm the desktop app is bound to the same account and that the machine was registered successfully.

---

<a id="源码依据"></a>

## Source basis

- [hub/internal/httpapi/router.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/hub/internal/httpapi/router.go)
- [hub/web/bind/index.html](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/hub/web/bind/index.html)
- [hub/web/get-credits/index.html](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/hub/web/get-credits/index.html)
- [hub/web/card_store/index.html](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/hub/web/card_store/index.html)
- [hub/internal/httpapi/registration_auth_handlers.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/hub/internal/httpapi/registration_auth_handlers.go)
