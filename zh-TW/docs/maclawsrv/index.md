<!-- compat-anchors -->
<a id="maclawsrv-用户指南"></a>

# MaClawSrv 使用者指南

<!-- i18n-switcher -->
> **语言 / Language / 語言 / Хэл:** [简体中文](../../../zh-CN/docs/maclawsrv/index.md) · [English](../../../en/docs/maclawsrv/index.md) · [繁體中文](index.md) · [Монгол](../../../mn-Cyrl/docs/maclawsrv/index.md)


[返回首頁](../../README.md) · [5 分鐘接入](getting-started.md) · [設定詳解](configuration.md) · [管理後台](admin.md) · [疑難排解](troubleshooting.md)

MaClawSrv 是 MaClaw 的**多租戶 REST 服務入口**：把 Agent 能力以 HTTP API 提供給外部程式，同時內建 `/app` 使用者工作台與 `/admin` 管理後台。它與桌面 GUI 共用核心（Agent 迴圈、工具、技能、MCP、知識、記憶、編碼、ASR/TTS），但不附帶桌面 IDE 外殼。

---

<a id="谁会用到它"></a>

## 誰會用到它

- 想從自己的程式/網頁呼叫 MaClaw Agent 能力的開發者；
- 需要多租戶隔離、集中管理與稽核的團隊；
- 希望部署雲端 Agent、數位員工、雲端桌面能力的維運人員；
- 只想用瀏覽器開啟 `<服务地址>/app` 的使用者。

---

<a id="访问入口"></a>

## 存取入口

| 入口 | 路徑 | 說明 |
| --- | --- | --- |
| 使用者工作台 | `/app`、`/app/` | 欄目：**assistant**、**knowledge**、**skills**、**im**、**settings** |
| 管理後台 | `/admin`、`/admin/` | 欄目：overview、sandbox、logs、config、clientConfig、aiModels、tenants、accounts、knowledge、database、ops |
| 健康檢查 | `/health`、`/livez`、`/readyz` | `/readyz` 回傳 503 表示資料目錄不可寫入 |
| 版本 | `/version`、`/api/version` | 執行版本 |
| 指標 | `/metrics` | 執行指標 |
| API 定義 | `/openapi.json`、`/api/v1/openapi.json` | 欄位級別的權威來源 |

服務預設監聽 `127.0.0.1:18080`；正式環境通常由 nginx 將 443 反向代理到該連線埠。非 loopback 的明文 HTTP 會被拒絕，除非明確設定 `MACLAW_ALLOW_INSECURE_HTTP=true`，建議設定 TLS。

---

<a id="数据模型"></a>

## 資料模型

```text
tenant（租户）
  └── user（用户）
        ├── config（用户级配置）
        ├── memory / knowledge / skills / MCP（同用户共享）
        └── instance（Agent 实例）
              └── session（会话）
                    └── message / run（消息与运行）
```

要點：

- 資料依 `tenant → user` 隔離；
- 同一使用者下可有多個 Instance，它們共用設定、記憶、Skill、MCP 與記錄；
- **config、Skill、MCP 是 user 級資源，不是 Instance 私有資源**；
- 聊天優先使用 `POST /api/v1/instances/{instanceId}/messages`。

---

<a id="核心能力"></a>

## 核心能力

| 能力 | 說明 |
| --- | --- |
| 工作階段與執行 | Instance / Session / Message / Run CRUD；SSE 事件流支援 `Last-Event-ID` 續傳 |
| 工具與 MCP | MCP 搜尋/安裝/啟停/健康檢查/工具列表；動態能力發布需 owner 確認 |
| 技能 | 搜尋、安裝、匯入/匯出、校驗、改進、上傳、刪除；作用域 global / tenant / user |
| 記憶 | `GET/POST /api/v1/memory` 等；受保護的自我身分條目唯讀 |
| 知識庫 | 文字/檔案/圖片/URL/目錄/套件/分享匯入、搜尋、匯出、圖片資源與存取範圍 |
| 排程工作 | `MACLAW_ENABLE_SCHEDULER` 預設關閉；管理端可 CRUD / trigger / pause / resume |
| 桌面工具 | 可透過 desktopd 提供截圖、看螢幕與 Computer Use；能力以 `capabilities` 介面為準 |
| Bot / IM | bot-threads、bot-intake、bot-schedules；微信/QQ Bot 綁定與第三方 IM 閘道 |
| 雲端 Agent | `/api/v1/cloud-agents/*` 管理、控制、停止/恢復、LLM/Git 設定 |
| 管理維運 | 租戶/使用者/憑證、稽核、日誌、支援套件、Sandbox、執行階段診斷、Dashboard |

> **相容性提醒**：原始碼中 MaClawSrv 本身沒有 `/v1/chat/completions` 或 `/v1/models` 服務端點。`openai` 是它支援的**上游模型協定**之一，不代表它提供 OpenAI 相容 API。詳見[文件範圍與原始碼依據](../common/source-and-status.md)。

---

<a id="web-工作台-app"></a>

## Web 工作台 `/app`

`/app` 使用短期 launch token 換取 access token：

- launch token 有效期 2 分鐘；
- access token 滑動有效期 15 分鐘；
- 登入後可使用 assistant、knowledge、skills、im、settings 五個欄目。

這與桌面 [GUI](../gui/index.md) 是不同形態：GUI 是本機完整客戶端，`/app` 是服務端內建的輕量工作台。

---

<a id="与其他组件的关系"></a>

## 與其他元件的關係

- **Hub**：遠端工作階段控制平面；Hub 的 bot 系統會把訊息轉發到 MaClawSrv Instance 的 `/messages`；
- **HubCenter**：入口探索與市集，不參與 MaClawSrv 的工作階段；
- **desktopd**：MaClawSrv 的 `desktop` 工具透過它截圖/操作瀏覽器；
- **GUI**：共用核心能力，但設定與啟動方式獨立。

詳見[元件關係](../concepts.md)。

---

<a id="接下来读什么"></a>

## 接下來讀什麼

- 程式接入：[5 分鐘接入](getting-started.md)
- 設定模型、密鑰、資料目錄：[設定詳解](configuration.md)
- 管理租戶與憑證：[管理後台](admin.md)
- 健康檢查與常見錯誤：[疑難排解](troubleshooting.md)

---

<a id="源码依据"></a>

## 原始碼依據

- [MaClawSrv/README.md](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/MaClawSrv/README.md)
- [MaClawSrv/main.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/MaClawSrv/main.go)
- [MaClawSrv/openapi.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/MaClawSrv/openapi.go)
- [MaClawSrv/user_web/app.js](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/MaClawSrv/user_web/app.js)
