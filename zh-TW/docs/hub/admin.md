<!-- compat-anchors -->
<a id="hub-管理后台管理员"></a>

# Hub 管理後台（管理員）

<!-- i18n-switcher -->
> **语言 / Language / 語言 / Хэл:** [简体中文](../../../zh-CN/docs/hub/admin.md) · [English](../../../en/docs/hub/admin.md) · [繁體中文](admin.md) · [Монгол](../../../mn-Cyrl/docs/hub/admin.md)


[返回首頁](../../README.md) · [Hub 使用者指南](index.md) · [HubCenter 管理後台](../hubcenter/admin.md)

> **管理員 / 維運章節。** 一般使用者不需要操作本頁面；如果你只是綁定裝置或查看額度，請回到 [Hub 使用者指南](index.md)。

---

<a id="首次初始化与登录"></a>

## 首次初始化與登入

1. 瀏覽器開啟 `<Hub 地址>/admin`；
2. 首次進入顯示 **First Setup**：
   - **Admin username**
   - **Admin password**
   - **Admin email**
   - 點擊 **Save and initialize**；
3. 後續在 **Admin Login** 頁面輸入管理員帳號密碼，點擊 **Sign In**。

後台標題為 `MaClaw Hub Admin Console`。

---

<a id="导航分组"></a>

## 導覽分組

左側導覽分為：

| 分組 | 主要條目 |
| --- | --- |
| **Overview / 總覽** | 概覽、節點中心 Hub Center、企業管理、控制台 |
| **Users & Org / 使用者與組織** | 使用者管理 Governance、邀請碼、使用者排行、推薦註冊 |
| **Devices & Channels / 裝置與頻道** | 機器管理、IM 外掛、裝置綁定 |
| **Capabilities / 能力** | 市集 Marketplace、能力市集、數位員工、寵物市集、算力商店、知識管理 |
| **Models & Commerce / 模型與計費** | 模型接入點 LLM EndPoint、模型服務 Model Services、服務卡、Token 銀行、使用統計 |
| **Ops & Settings / 維運與設定** | 系統設定、失敗日誌、故障報告、訊息發布、管理員安全、多機熱備 HA Cluster、封鎖電子郵件與 IP |

角色區別：

- **全域管理員**：可存取 **節點中心**、**控制台**；
- **租戶管理員**：可存取使用者治理、邀請碼、市集、知識、數位資產、IM、機器、模型服務、服務卡、使用統計等租戶級條目。

---

<a id="常用管理任务"></a>

## 常用管理工作

<a id="用户与租户"></a>

### 使用者與租戶

- 建立/編輯/停用租戶，設定企業電子郵件網域與可見性；
- 建立租戶管理員；
- 查看使用者列表、封鎖使用者、黑名單；
- 管理邀請碼與推薦註冊。

相關 API：`/api/admin/login/tenants`、租戶 CRUD、使用者與黑名單介面。

<a id="机器与会话"></a>

### 機器與工作階段

- 查看機器列表與工作階段列表；
- 偵錯工作階段狀態、查看失敗日誌；
- 遠端命令入口與 WebSocket 工作階段通道由 Hub 提供。

<a id="模型与计费"></a>

### 模型與計費

- 設定 LLM provider、測試連線；
- 管理 endpoint API keys、服務群組與模型服務；
- 建立服務卡，查看使用統計與存取日誌；
- 設定 `system-free` 額度與 class-head 策略（如版本可見）。

<a id="节点中心hub-center"></a>

### 節點中心（Hub Center）

在 **節點中心** 註冊 Hub：

- `Primary Corporate Email Domain` / `Corporate Email Domains`（中文：主企業電子郵件網域 / 企業電子郵件網域列表），多個用逗號或換行分隔，第一個作為主路由網域；
- 提交 `POST /api/admin/center/register` 後提示 **註冊已提交。請透過管理員電子郵件確認。**；
- 可在後台手動觸發註冊，或由 Hub 啟動時自動註冊；
- 註冊資訊包括 `installation_id`、`owner_email`、`recovery_secret`、`public_base_url`、企業電子郵件網域等。

<a id="其他"></a>

### 其他

- 數位資產開關（預設關閉，可由環境變數開啟）；
- 電子郵件（SMTP）設定；
- 故障報告、訊息發布、吐槽牆；
- 多機熱備與節點註冊；
- 備份/還原與遷移。

---

<a id="部署与配置速查"></a>

## 部署與設定速查

設定檔：`hub/configs/config.yaml`（由 `config.example.yaml` 複製），命令列可用 `--config` 指定。

| 設定項 | 預設值 | 說明 |
| --- | --- | --- |
| `server.listen_host` / `port` | `0.0.0.0:9399` | 監聽位址 |
| `server.public_base_url` | `https://hub.example.com` | 對外位址，必須設定正確 |
| `tls.enabled` / `cert` / `key` | 範例開啟；程式碼預設關閉、自動產生憑證 | TLS 設定 |
| `database.driver` / `dsn` | `sqlite` / `./data/maclaw-hub.db` | 資料庫 |
| `database.wal` / `busy_timeout_ms` | `true` / `10000` | SQLite 參數 |
| `identity.enrollment_mode` | `open` | `open` / `approval` / `manual` |
| `identity.allow_self_enroll` | `true` | 是否允許自助註冊 |
| `center.enabled` | `true` | 是否連接 HubCenter |
| `center.base_url(s)` | `https://hubs.mypapers.top`、`https://hubs.maclaw.top`、`https://hubs2.maclaw.top` | 程式碼預設清單 |
| `center.heartbeat_interval_sec` | `30` | 心跳間隔 |
| `hub.name` / `visibility` | `MaClaw Hub` / `private` | Hub 名稱與可見性 |
| `mail.*` | SMTP 參數 | 郵件傳送 |
| `logging.level` / `dir` | `info` / `./data/logs` | 日誌 |
| `backup.*` | 關閉；`./data/backups`；保留 7/30 天 | 備份策略 |
| `replica.node_id` / `shared_secret` / `peers` | `hub-a` / 空 | 多副本 |

常用環境變數：`MACLAW_HUB_CA_FILE`、`MACLAW_HUB_TLS_INSECURE`、`MACLAW_HUB_ALLOW_HTTP`、`MACLAW_DESKTOP_API_TOKEN`、`MACLAW_HUB_BOT_FILES_DIR` 等。

---

<a id="启动与维护命令"></a>

## 啟動與維護命令

```sh
# 开发运行
go run ./cmd/hub
go run ./cmd/hub --config ./configs/config.yaml

# Windows 一键脚本（自动复制示例配置）
run.cmd

# Linux 构建
go build -o maclaw-hub ./cmd/hub
./start.sh

# CLI 子命令
maclaw-hub admin reset
maclaw-hub backup
maclaw-hub restore
maclaw-hub tenant
maclaw-hub help
```

健康檢查：`/healthz`、`/healthz/ready`、`/version`、`/api/version`、`/api/admin/status`。偵錯時 Hub 還會在 `127.0.0.1:6060` 暴露 pprof。

---

<a id="安全提示"></a>

## 安全提示

- 管理員密碼與 `recovery_secret` 不要重複使用；
- 註冊模式從 `open` 收緊到 `approval` 可減少垃圾帳號；
- 定期備份資料庫，並驗證還原流程；
- 對外只暴露必要連接埠，TLS 終止建議放在反向代理；
- 查看日誌/截圖時打馬賽克 `machine_token`、API key 與驗證碼。

---

<a id="源码依据"></a>

## 原始碼依據

- [hub/web/admin/admin.js](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/hub/web/admin/admin.js)
- [hub/configs/config.example.yaml](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/hub/configs/config.example.yaml)
- [hub/cmd/hub/main.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/hub/cmd/hub/main.go)
- [docs/03-hub-auth-and-admin.md](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/docs/03-hub-auth-and-admin.md)
