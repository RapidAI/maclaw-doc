<!-- compat-anchors -->
<a id="hubcenter-管理后台管理员"></a>

# HubCenter 管理後台（管理員）

<!-- i18n-switcher -->
> **语言 / Language / 語言 / Хэл:** [简体中文](../../../zh-CN/docs/hubcenter/admin.md) · [English](../../../en/docs/hubcenter/admin.md) · [繁體中文](admin.md) · [Монгол](../../../mn-Cyrl/docs/hubcenter/admin.md)


[返回首頁](../../README.md) · [HubCenter 使用者指南](index.md) · [Hub 管理後台](../hub/admin.md)

> **管理員 / 維運章節。** 一般使用者只需使用首頁與市集頁面。

---

<a id="首次初始化与登录"></a>

## 首次初始化與登入

1. 開啟 `<HubCenter 地址>/admin`；
2. 首次設定：**管理員使用者名稱**、**管理員密碼**、**管理員電子郵件**，點擊 **儲存並初始化**；
3. 後續輸入管理員帳號密碼登入。

後台標題為 `MaClaw Hub Center Admin`，頁面提示預設發現入口為 `https://hubs.mypapers.top`（以部署設定為準）。

---

<a id="导航分组"></a>

## 導覽分組

| 分組 | 條目 |
| --- | --- |
| **總覽與路由** | 概覽、路由查詢、平台能力 |
| **節點與治理** | 節點註冊、節點列表與管理、策略、封鎖電子郵件與 IP、管理員安全 |
| **平台能力** | 能力目錄、能力市集、AI 專家市集、寵物市集、SkillMarket、開發者管理 |
| **內容與維運** | 訊息發布、吐槽牆、匿名內容管理、故障報告、失敗日誌、管理操作記錄 |
| **系統** | 兌換卡、算力商店、模型接入、LLM Service、Token 銀行、使用者管理、使用者排行、HA Cluster、伺服器設定 |

---

<a id="路由与节点管理"></a>

## 路由與節點管理

<a id="注册-hub"></a>

### 註冊 Hub

Hub 可以在啟動時自動註冊（`center.register_on_startup=true`），也可以在 Hub 後台手動觸發。Center 端需要：

- 查看註冊請求並透過 `GET /hub-registration/confirm` 郵件確認；
- 確認/停用/啟用/刪除 Hub；
- 修改 Hub 名稱、可見性與註冊策略；
- 設定 `Primary Corporate Email Domain` / `Corporate Email Domains`（逗號或換行分隔，第一個為主路由網域）。

<a id="路由诊断"></a>

### 路由診斷

- 依電子郵件、網域、手機號碼查詢使用者應被引導至哪個 Hub；
- 修復陳舊路由；
- 查看企業電子郵件網域列表與路由策略；
- API 範例：`/api/admin/routing/*`、`/api/entry/resolve`。

---

<a id="高可用与运维"></a>

## 高可用與維運

| 設定項 | 預設值 | 說明 |
| --- | --- | --- |
| `server.listen_host` / `port` | `0.0.0.0:9388` | 監聽位址 |
| `server.public_base_url` | `http://127.0.0.1:9388` | 對外位址 |
| `database.driver` / `dsn` | `sqlite` / `./data/maclaw-hubcenter.db` | 資料庫 |
| `database.max_open_conns` 寫入連線 | 強制 `1` | 否則設定校驗失敗 |
| `ha.enabled` | 關閉 | HA 開關 |
| `ha.node_id` / `secret` | `hc-1` / `change-me` | 節點身分與集群密鑰 |
| `ha.sync_interval_sec` | `180` | 同步間隔 |
| `database.auto_vacuum` | `incremental` | 自動 vacuum |
| `maintenance.window` | `03:00–05:00` | 維護時段 |
| `runtime.soft_memory_limit_mb` | `1536` | 軟記憶體上限，`-1` 停用 |

CLI 子命令：

```sh
maclaw-hubcenter admin reset
maclaw-hubcenter backup
maclaw-hubcenter restore
maclaw-hubcenter maintenance ha-prune
maclaw-hubcenter maintenance vacuum
maclaw-hubcenter maintenance compact
maclaw-hubcenter --compact-db
maclaw-hubcenter help
```

健康檢查：`/healthz`、`/api/admin/status`。

---

<a id="平台能力治理"></a>

## 平台能力治理

- **能力目錄 / 能力市集**：核准上架、評分與統計；
- **SkillMarket**：開發者帳戶、提交審核、兌換卡、退款、排行榜、安全掃描；
- **專家 / 寵物市集**：審核發布內容；
- **LLM 接入**：provider 陣列、序列、暫停/複製/探測/測試聊天、service group、驗證、用量與分類流量；
- **LLM 代理**：統一入口 `POST /api/llm/v1/chat/completions`，依 Hub 機器憑證驗證；
- **算力商店與支付**：`/api/cardstore/*`、支付寶回調與半人工確認；
- **Token 銀行**：存入、提領、分享與用量統計。

---

<a id="安全提示"></a>

## 安全提示

- 修改預設 `change-me` 集群密鑰；
- 對外暴露管理後台前設定 TLS 與 IP 白名單；
- 定期備份資料庫並檢查 HA 節點狀態；
- 審核市集上的技能與寵物包，避免惡意定義；
- 日誌與截圖中打馬賽克管理員電子郵件、密鑰與邀請碼。

---

<a id="源码依据"></a>

## 原始碼依據

- [hubcenter/configs/config.example.yaml](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/hubcenter/configs/config.example.yaml)
- [hubcenter/cmd/hubcenter/main.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/hubcenter/cmd/hubcenter/main.go)
- [hubcenter/internal/config/config.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/hubcenter/internal/config/config.go)
- [hubcenter/internal/httpapi/llm_routes.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/hubcenter/internal/httpapi/llm_routes.go)
