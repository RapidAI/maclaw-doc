<!-- compat-anchors -->
<a id="hubcenter-用户指南"></a>

# HubCenter 使用者指南

<!-- i18n-switcher -->
> **语言 / Language / 語言 / Хэл:** [简体中文](../../../zh-CN/docs/hubcenter/index.md) · [English](../../../en/docs/hubcenter/index.md) · [繁體中文](index.md) · [Монгол](../../../mn-Cyrl/docs/hubcenter/index.md)


[返回首頁](../../README.md) · [Hub 使用者指南](../hub/index.md) · [HubCenter 管理後台](admin.md) · [元件關係](../concepts.md)

HubCenter 是 MaClaw 的**入口中心與平台市集**：它告訴你「該去哪個 Hub」，並提供能力、AI 專家、寵物、開發者社群與算力市集。

> 它**不是**統一驗證伺服器，也不轉發即時工作階段、不簽發工作階段 token。真正判斷「你是誰」的是 Hub。

---

<a id="访问首页"></a>

## 存取首頁

| 項目 | 說明 |
| --- | --- |
| 預設服務連線埠 | `9388`（HA 範例節點：9388 / 9389 / 9390） |
| 首頁 | `/`，標題 `Hub Center · MaClaw deployment hub and control plane` |
| 健康檢查 | `/healthz`、`/api/admin/status` |
| 官方入口範例 | `https://hubs.maclaw.top`（以管理員提供的位址為準） |

首頁內容包括：**平台能力**、**MaClaw 簡介**、**快速入口**、**進入管理後台**，以及「自托管 · 控制平面 · 高可用集群」「Hub Center 功能描述」。

---

<a id="用户可访问的页面"></a>

## 使用者可存取的頁面

| 路徑 | 頁面 | 用途 |
| --- | --- | --- |
| `/` | 首頁 | 平台能力、簡介、快速入口 |
| `/admin` | **MaClaw Hub Center Admin / 節點中心管理後台** | 管理員入口，請見 [HubCenter 管理後台](admin.md) |
| `/skillhub`、`/skillmarket`、`/marketplace`、`/capabilitymarket` | **SkillHub / MaClaw Capability Market** | 搜尋、瀏覽能力/技能 |
| `/skillmarket/user` | **MaClaw SkillMarket** 開發者工作台 | 註冊/登入、提交技能、帳戶管理 |
| `/expert-market` | **AI 專家市集** | **發布你的 AI 專家**、**查看發布要求 →** |
| `/pet-store` | **MaClaw Pet Market** | 標籤頁：**瀏覽市集** / **發布寵物包** / **我的發布** |
| `/gossip` | 社群廣場 | 匿名內容 |
| `/developer` | **MaClaw 開發者社群** | Skill 開發、寵物開發、AI 專家開發、第三方接入、市集與發布、賺錢指南、開發文件 |
| `/developer/docs/` | 開發文件 | 開發指南 |
| `/compute-store` | **MaClaw LLM 算力市集** | 為 Hub 租戶開通算力信用點；填寫管理員電子郵件、Hub/租戶、付款方式，查看待處理訂單 |
| `/c/{code}` | 點數贈送連結落地頁 | 透過連結領取 Credits |

---

<a id="入口是怎么被解析的"></a>

## 入口是如何被解析的

HubCenter 保存各 Hub 的註冊位址與心跳狀態。使用者登入時，HubCenter 依以下優先順序決定去哪個 Hub：

1. **明確的使用者 → Hub 綁定**（最高優先順序）；
2. **完全相符的企業電子郵件網域** `corporate_email_domain`；
3. **空網域的 Hub** 兜底。

相關 API：`POST /api/entry/resolve`、`/api/entry/resolve-domain`。如果你被引導到錯誤的 Hub，請聯絡管理員檢查路由，參見 [HubCenter 管理後台](admin.md#路由与节点管理)。

---

<a id="能力市场与开发者路径"></a>

## 能力市集與開發者路徑

<a id="浏览与安装"></a>

### 瀏覽與安裝

1. 開啟 `/skillhub` 或 `/capabilitymarket`；
2. 搜尋需要的技能/能力；
3. 查看評分、版本與來源；
4. 依頁面提示安裝到你的環境（桌面端可在[擴充 → 技能](../gui/workbench.md#技能)管理）。

<a id="发布自己的技能"></a>

### 發布自己的技能

開發者頁面給出的路徑：

```text
创建项目 → 本地验证 → 提交审核 → 市场上架 → Credits 结算
```

- `/skillmarket/user` 提供註冊、登入、找回密碼與提交入口；
- AI 專家與寵物包分別透過 `/expert-market`、`/pet-store` 發布；
- 提交審核後按下載與交易獲得 Credits。

---

<a id="算力商店与-credits"></a>

## 算力商店與 Credits

1. 開啟 `/compute-store`；
2. 填寫 **管理員電子郵件**、選擇 **Hub / 租戶**、**付款方式**；
3. 提交訂單後在 **待處理訂單** 查看狀態；
4. 也可用 `/c/{code}` 連結領取贈送點數。

Credits 餘額在 Hub 的 `/get-credits` 和桌面端 **設定 → 資產管理** 中查看。

---

<a id="常见问题"></a>

## 常見問題

- **HubCenter 能幫我登入 Hub 嗎？** 不能。它只做入口探索；登入/註冊在 Hub 完成。
- **市集裡的技能裝到哪裡？** 通常安裝到目前桌面端或服務的技能目錄，在 [GUI 技能頁](../gui/workbench.md#技能) 查看。
- **為什麼預設位址有多個？** 程式碼預設清單包含 `https://hubs.mypapers.top`、`https://hubs.maclaw.top`、`https://hubs2.maclaw.top`；文件中的位址說法不一，以管理員提供的位址為準。詳見[文件範圍與原始碼依據](../common/source-and-status.md)。

---

<a id="源码依据"></a>

## 原始碼依據

- [hubcenter/internal/httpapi/router.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/hubcenter/internal/httpapi/router.go)
- [hubcenter/web/home/index.html](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/hubcenter/web/home/index.html)
- [hubcenter/web/developer/index.html](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/hubcenter/web/developer/index.html)
- [hubcenter/web/compute-store/index.html](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/hubcenter/web/compute-store/index.html)
- [docs/05-hubcenter-architecture.md](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/docs/05-hubcenter-architecture.md)
