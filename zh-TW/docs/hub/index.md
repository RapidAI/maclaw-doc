<!-- compat-anchors -->
<a id="hub-用户指南"></a>

# Hub 使用者指南

<!-- i18n-switcher -->
> **语言 / Language / 語言 / Хэл:** [简体中文](../../../zh-CN/docs/hub/index.md) · [English](../../../en/docs/hub/index.md) · [繁體中文](index.md) · [Монгол](../../../mn-Cyrl/docs/hub/index.md)


[返回首頁](../../README.md) · [元件關係](../concepts.md) · [Hub 管理後台](admin.md) · [HubCenter 使用者指南](../hubcenter/index.md)

Hub 是 MaClaw 的**工作控制中心**網頁服務：它負責「你是誰、哪台機器、有哪些工作階段與額度」，但本機編碼 Agent 仍在桌面端執行。

---

<a id="什么时候需要-hub"></a>

## 何時需要 Hub

- 管理員給了你一個 Hub 網頁位址，讓你註冊、登入、綁定裝置；
- 你要查看/管理工作階段、機器、邀請碼、Credits；
- 你要使用核准工作流程、知識分享、服務卡商店；
- 你是管理員，需要在後台管理使用者、租戶、模型服務與系統設定。

只做本機對話時不需要 Hub。請參見[元件關係](../concepts.md)。

---

<a id="访问地址与入口"></a>

## 存取位址與入口

| 項目 | 說明 |
| --- | --- |
| 預設服務連線埠 | `9399`（部署時設定 `server.public_base_url` 為外網位址） |
| 官網入口範例 | `https://hubs.maclaw.top`（以管理員提供的位址為準） |
| 公開首頁 | `/` |
| 健康檢查 | `/healthz`、`/healthz/ready`、`/version`、`/api/version` |
| TLS | 可開啟自簽憑證，也可關閉後由 nginx 反向代理 |

> 請勿直接把 `http://<公网 IP>:9399` 當作正式入口；正式環境應使用已設定 TLS 的 `public_base_url`。

---

<a id="用户可访问的页面"></a>

## 使用者可存取的頁面

| 路徑 | 頁面 | 你能做什麼 |
| --- | --- | --- |
| `/` | 公開落地頁 | 查看「MaClaw 碼卡龍」介紹，**進入管理後台**、**下載用戶端** |
| `/bind` | **MaClaw Binding Manager** | 標籤頁：**Bind Device** / **Query Binding** / **Unbind Device**；填寫 **Email**、**Invitation Code**、**Verification Code**；頻道可選 Email / Feishu / Both |
| `/get-credits` | **MaClaw Credits Center** | 選擇 **使用官方額度** 或 **使用自己的服務提供者** |
| `/card_store` | **MaClaw 商店** | 購買服務兌換卡、查看可購買卡種、**找回服務兌換碼**（圖形驗證碼 + 找回郵件） |
| `/connector` | 連接器頁面 | 查看/設定連接器（受嚴格 CSP 保護） |
| `/approval_workflow` | **Approval Workflow Designer** | **New** / **Validate** / **Save** / **Submit for Review**；節點類型 Trigger、Form、Approval、Condition Branch、Action、Notification、Sub-Process、Terminal |
| `/user-ranking` | **MaClaw 使用者排行榜** | 查看使用者排名 |
| `/hub/knowledge/shares/mine` | **Knowledge Shares** | 從 GUI 的 **Manage Shares** 開啟，使用臨時 viewer session 查看自己分享的知識 |
| `/maclaw-app-manual` | **MaClaw App Studio Manual / 應用工作室使用手冊** | 小程式/應用程式開發說明 |
| `/pet-pack-help` | **MaClaw 寵物角色表演包規範 3.0** | 寵物包規範 |
| `/admin` | Hub 管理後台 | 請見 [Hub 管理後台](admin.md) |

---

<a id="注册与登录"></a>

## 註冊與登入

管理員可以在後台將註冊驗證方式設定為 `email`、`phone` 或 `mixed`。

<a id="邮箱方式"></a>

### 電子郵件方式

1. 在註冊/登入頁提交電子郵件請求（`POST /api/auth/email-request`）；
2. 開啟郵件中的確認連結（`POST /api/auth/email-confirm`）；
3. 也可使用 `email-poll` 等待確認結果；
4. 部分部署需要邀請碼，請向管理員索取。

<a id="手机号方式"></a>

### 手機號碼方式

- 簡訊驗證碼為 6 位，有效期 5 分鐘；
- 每天最多傳送 3 次（預設值由管理員設定）；
- 使用 `/api/enroll/sms/send-code`、`verify-and-start` 等端點完成驗證。

<a id="设备绑定与注册"></a>

### 裝置綁定與註冊

1. 在 `/bind` 選擇 **Bind Device**；
2. 填寫電子郵件、邀請碼或驗證碼；
3. 註冊成功後會得到 `email`、`sn`、`user_id`、`machine_id`、`machine_token`；
4. 在桌面端完成對應綁定後，機器與工作階段會出現在 Hub 中。

> `machine_token` 相當於機器身分憑證，請勿傳到群組聊天或貼到公開 issue。

Hub 的註冊模式有 `open`、`approval`、`manual` 三種；如果註冊後需要審核，請聯絡管理員在後台處理。

---

<a id="查看机器与会话"></a>

## 查看機器與工作階段

登入後可查看：

- **機器列表** `/api/machines`；
- **工作階段列表** `/api/sessions`，以及工作階段詳情；
- 遠端工作階段的啟動、輸入、中斷、終止操作由 Hub API 提供；
- WebSocket 通道 `/ws` 用於即時工作階段資料。

這些能力是 Hub 控制平面的一部分；真正執行命令的仍是桌面端或雲端節點。

---

<a id="额度卡商店与服务商"></a>

## 額度、卡商店與服務提供者

1. 開啟 `/get-credits`；
2. 選擇 **使用官方額度**：由平台分配 Credits；
3. 或選擇 **使用自己的服務提供者**：依頁面提示設定；
4. 需要購買服務時開啟 `/card_store`，選擇卡種並付款；
5. 兌換碼遺失可用 **找回服務兌換碼** 流程。

Credits 餘額、消費與兌換卡也可在桌面端 **設定 → 服務兌換 / Token 銀行 / 資產管理** 查看，詳見 [GUI 設定詳解](../gui/settings.md#系统类)。

---

<a id="审批工作流与知识分享"></a>

## 核准工作流程與知識分享

- `/approval_workflow` 提供視覺化流程設計：拖入 Trigger、Form、Approval 等節點，儲存後提交審核；
- `/hub/knowledge/shares/mine` 查看自己從 GUI 分享到 Hub 的知識，連結使用臨時 viewer session，過期需重新從桌面端開啟；
- Hub 後台還提供市集、能力上架核准等功能，請見 [Hub 管理後台](admin.md)。

---

<a id="常见问题"></a>

## 常見問題

- **看不到 `/app` PWA？** 原始碼中 Hub 路由未註冊 `/app` 靜態頁面，相關文件屬於規劃內容；目前以桌面端和這裡的頁面為準。詳見[文件範圍與原始碼依據](../common/source-and-status.md)。
- **登入方式和我想的不一樣？** 註冊方式由管理員設定（`email` / `phone` / `mixed`）。
- **註冊後一直待審核？** Hub 可能處於 `approval` 模式，需要管理員核准。
- **工作階段列表是空的？** 確認桌面端已綁定同一帳號，且機器註冊成功。

---

<a id="源码依据"></a>

## 原始碼依據

- [hub/internal/httpapi/router.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/hub/internal/httpapi/router.go)
- [hub/web/bind/index.html](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/hub/web/bind/index.html)
- [hub/web/get-credits/index.html](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/hub/web/get-credits/index.html)
- [hub/web/card_store/index.html](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/hub/web/card_store/index.html)
- [hub/internal/httpapi/registration_auth_handlers.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/hub/internal/httpapi/registration_auth_handlers.go)
