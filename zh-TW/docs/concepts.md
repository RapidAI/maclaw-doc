<!-- compat-anchors -->
<a id="组件关系与工作方式"></a>

# 元件關係與工作方式

<!-- i18n-switcher -->
> **语言 / Language / 語言 / Хэл:** [简体中文](../../zh-CN/docs/concepts.md) · [English](../../en/docs/concepts.md) · [繁體中文](concepts.md) · [Монгол](../../mn-Cyrl/docs/concepts.md)


[返回首頁](../README.md) · [快速上手](quickstart.md) · [術語表](common/glossary.md)

MaClaw 不是一個單獨的程式，而是一組可以**分開部署、組合使用**的元件。理解它們的分工後，就能判斷「這件事該在哪個介面做」。

---

<a id="一句话理解"></a>

## 一句話理解

```text
你的电脑/浏览器
   │
   ├─ MaClaw GUI ───────── 日常使用：对话、文件、知识库、技能、设置
   │       │
   │       └─（可选）连接 Hub ── 远程会话、设备注册、额度、管理后台
   │
   ├─ Hub ───────────────── 控制面：你是谁、哪台机器、有哪些会话与权限
   │       │
   │       └─ HubCenter ─── 入口中心：你该去哪个 Hub、市场上有什么能力
   │
   ├─ MaClawSrv ─────────── 多租户 REST 服务：/app 工作台 + /admin 后台 + API
   │       │
   │       └─ desktopd ──── 云端桌面节点：给每个用户跑一个 Chromium 桌面容器
   │
   └─ desktopd ──────────── 也可被 Hub 的桌面池直接调用
```

---

<a id="每个组件负责什么"></a>

## 每個元件負責什麼

| 元件 | 定位 | 它**做**什麼 | 它**不做**什麼 |
| --- | --- | --- | --- |
| **MaClaw GUI** | 本機桌面應用程式（Wails + React） | 託管 AI 對話、工具呼叫、核准彈窗、知識庫、技能、MCP、工作監控、設定 | 不負責雲端帳號體系的完整治理；裝置與工作階段的遠端控制面由 Hub 管理 |
| **Hub** | 工作控制中心（Web 服務） | 身分註冊、機器/SN、工作階段快取、遠端命令入口、額度與卡商店、管理後台、市集頁面 | 不在自身程序裡執行本機編碼 Agent；本機 PTY/CLI 仍由桌面端承載 |
| **HubCenter** | 入口探索與平台中心 | Hub 註冊與心跳、依電子郵件/網域解析入口、能力/專家/寵物市集、開發者社群、算力商店 | 不是統一驗證伺服器，不轉發即時工作階段，不簽發工作階段 viewer token |
| **desktopd** | Linux 雲端桌面節點（精靈程式） | 為每個 `tenant + user` 啟動獨立 Chromium 容器，提供截圖、看螢幕、鍵鼠接管、檔案/命令、MCP 介面 | 不是本機 Windows GUI 的替代品；本身沒有核准端點，也不做自動更新 |
| **MaClawSrv** | 多租戶 Agent REST 服務 | 透過 HTTP API 提供 Instance / Session / Message / Run、Skill、MCP、知識、記憶、管理後台與使用者工作台 | 原始碼中未提供 OpenAI 相容的 `/v1/chat/completions` 服務端點；`openai` 只是上游模型協定之一 |

> HubCenter 的一句總結：**Center 回答「使用者去哪」，Hub 回答「使用者是誰」。**

---

<a id="三种典型使用形态"></a>

## 三種典型使用形態

<a id="1-纯本地使用"></a>

### 1. 純本機使用

只安裝 [MaClaw GUI](gui/index.md)。帳號註冊、模型設定、對話和知識庫都在桌面端完成。適合個人辦公、寫作、程式碼輔助。

<a id="2-远程网页--团队协作"></a>

### 2. 遠端網頁 / 團隊協作

桌面 GUI + Hub（+ HubCenter）：

- 桌面端綁定 Hub 帳號與機器；
- 在 Hub 網頁查看裝置、工作階段、邀請碼、額度；
- 管理員在 Hub 後台管理使用者、租戶、模型服務卡；
- HubCenter 負責探索入口與展示市集內容。

詳見 [Hub 使用者指南](hub/index.md) 與 [HubCenter 使用者指南](hubcenter/index.md)。

<a id="3-云端-agent--api-集成"></a>

### 3. 雲端 Agent / API 整合

MaClawSrv + desktopd：

- 第三方程式透過 REST API 呼叫 MaClawSrv，建立 Instance、Session、Run；
- 需要「看螢幕、點按鈕、操作瀏覽器」時，MaClawSrv 或 Hub 呼叫 desktopd 的桌面容器；
- 管理員透過 `/admin` 管理租戶、憑證、稽核、沙箱與排程工作。

詳見 [MaClawSrv 總覽](maclawsrv/index.md) 與 [desktopd 總覽](desktopd/index.md)。

---

<a id="身份与凭证别混用"></a>

## 身分與憑證：請勿混用

| 情境 | 你手裡的東西 | 用在哪裡 |
| --- | --- | --- |
| 桌面端帳號 | 電子郵件/手機號碼、邀請碼（如需） | GUI 註冊綁定、Hub 網頁登入 |
| Hub 機器憑證 | `machine_id` / `machine_token` | 桌面端與 Hub 通訊，不要發給別人 |
| Hub 管理後台 | 管理員帳號密碼 | `/admin` |
| MaClawSrv 使用者 | `api_key` + `api_secret` 換取 Bearer token | `/api/v1/*` 使用者介面 |
| MaClawSrv 管理員 | `X-MaClaw-Admin-Secret` 或 owner/operator 帳號 | `/api/v1/admin/*` 與 `/admin` |
| desktopd | `DESKTOPD_TOKEN`、面板簽發的額外 key | `/v1/*`；隧道/畫面另有 gate token |
| desktopd 註冊 Hub | 一次性 enrollment code | 首次建立 HubLink，過期且只能用一次 |

> **安全底線**：API secret 與本機 token 只在建立時完整顯示一次；分享日誌截圖前請打馬賽克 token。詳見各元件的「安全」小節。

---

<a id="数据放在哪里用户视角"></a>

## 資料放在哪裡（使用者視角）

| 資料 | 本機 GUI | MaClawSrv |
| --- | --- | --- |
| 主設定 | `~/.maclaw/config.json`，鍵值實際落在 `~/.maclaw/config.db` | 使用者設定在服務端依 `tenant → user` 儲存，經 `/api/v1/config` 讀寫 |
| 工作目錄 | 預設 `~/.maclaw/workspace`，可用 `working_directory` 修改 | `<数据根>/tenants/<tenant>/users/<user>/workspace` |
| 日誌 | `~/.maclaw/logs/maclaw.log` 等 | `<数据根>/logs/maclaw_srv.log` |
| 知識庫 / 記憶 | 本機知識庫與長期記憶，設定頁可遷移 | 服務端 knowledge 庫與使用者記憶，依使用者隔離 |

`data_dir` 可以改變本機日誌/資料/工作目錄的基準路徑；`config.db` 固定留在 `~/.maclaw`。詳見[GUI 設定詳解](gui/settings.md)與[MaClawSrv 設定](maclawsrv/configuration.md)。

---

<a id="知识库与记忆有什么区别"></a>

## 知識庫與記憶有什麼區別？

- **知識庫（外腦）**：你主動匯入的文件、網址、目錄。適合「查資料、引用來源」。入口：[GUI 工作台擴充功能](gui/workbench.md)、[GUI 設定 → 知識庫](gui/settings.md)。
- **長期記憶（內腦）**：對話中自動沉澱的偏好、事實、專案背景。適合「它越來越懂你」。入口：[GUI 設定 → 記憶管理](gui/settings.md)。
- 兩者會同時參與 Agent 的脈絡建立，但管理方式不同：知識強調來源與檢索，記憶強調生命週期（置頂、封存、壓縮、回收）。

---

<a id="接下来读什么"></a>

## 接下來讀什麼

- 想馬上開始：[快速上手指南](quickstart.md)
- 查詢某個名詞：[術語表](common/glossary.md)
- 發現文件說法與介面不一致：[文件範圍與原始碼依據](common/source-and-status.md)
