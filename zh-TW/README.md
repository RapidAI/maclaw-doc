<!-- compat-anchors -->
<a id="maclaw-帮助中心"></a>

# MaClaw 說明中心

<!-- i18n-switcher -->
> **语言 / Language / 語言 / Хэл:** [简体中文](../zh-CN/README.md) · [English](../en/README.md) · [繁體中文](README.md) · [Монгол](../mn-Cyrl/README.md)

<!-- locale-note -->
> 本繁體版將介面詞彙轉為繁體；實際介面文字與設定鍵請以你使用的版本為準。原始碼與文件衝突見「原始碼依據與文件範圍」。


> MaClaw（碼卡龍）使用者說明文件。面向**使用者**：從介面操作、功能說明到詳細設定與疑難排解，依元件分模組組織。
>
> 本文內容依據原始碼 [`rapidai/maclaw`](https://github.com/rapidai/maclaw) 提交 `6aa03df36ac51bc7f82f7547d7549705506d9f99`（2026-12-02）整理。介面文案與設定鍵以你實際使用的版本為準；差異說明見[文件範圍與原始碼依據](docs/common/source-and-status.md)。

---

<a id="从哪里开始"></a>

## 從哪裡開始

| 你的目標 | 建議閱讀 |
| --- | --- |
| 第一次使用，想盡快完成體驗 | [快速上手指南](docs/quickstart.md) |
| 了解幾個元件各自的用途 | [元件關係與工作方式](docs/concepts.md) |
| 日常在電腦上使用 MaClaw | [桌面 GUI 使用者指南](docs/gui/index.md) |
| 透過網頁使用 Hub / 管理後台 | [Hub 使用者指南](docs/hub/index.md) · [Hub 管理後台](docs/hub/admin.md) |
| 造訪入口中心、能力/專家/寵物市集 | [HubCenter 使用者指南](docs/hubcenter/index.md) |
| 部署或使用遠端雲端桌面節點 | [desktopd 使用者與維運指南](docs/desktopd/index.md) |
| 透過 API 或 Web 工作台使用服務端 | [MaClawSrv 使用者指南](docs/maclawsrv/index.md) |
| 遇到問題 | [常見問題 FAQ](docs/common/faq.md) · [術語表](docs/common/glossary.md) |

---

<a id="产品组件一览"></a>

## 產品元件一覽

| 元件 | 你何時會用到 | 常見入口 | 詳細說明 |
| --- | --- | --- | --- |
| **MaClaw GUI（桌面端）** | 在本機撰寫文件、進行分析、撰寫程式碼、管理知識庫與技能 | Windows `MaClaw.exe`；macOS `MaClaw.app`；Linux AppImage；終端機 `maclaw-tui` | [GUI 指南](docs/gui/index.md) |
| **Hub** | 透過網頁查看/綁定裝置、工作階段與額度，以及企業管理後台 | `https://<你的 Hub 地址>`，預設服務連線埠 `9399` | [Hub 指南](docs/hub/index.md) |
| **HubCenter** | 找到你的 Hub，瀏覽能力市集、專家市集、寵物市集、開發者社群 | `https://<你的 HubCenter 地址>`，預設服務連線埠 `9388` | [HubCenter 指南](docs/hubcenter/index.md) |
| **desktopd** | 雲端 Chromium 桌面：遠端看螢幕、接管、Computer Use | 由 Hub / MaClawSrv 呼叫；維運管理連線埠 `18081` | [desktopd 指南](docs/desktopd/index.md) |
| **MaClawSrv** | 多租戶 REST Agent 服務、內建 `/app` 工作台與 `/admin` 管理後台 | 預設 `127.0.0.1:18080`，正式環境常由 nginx 反向代理 | [MaClawSrv 指南](docs/maclawsrv/index.md) |

> **新手該怎麼理解這幾個名稱？** 日常在本機使用只需要 GUI；如果有人給了你一個網頁地址讓你登入、綁定裝置或查看額度，那是 Hub；HubCenter 是「找 Hub 與市集」的入口；desktopd 和 MaClawSrv 通常由管理員部署，你只在雲端桌面/API 情境中間接使用它們。

---

<a id="推荐阅读路径"></a>

## 建議閱讀路徑

<a id="路径一本地个人使用"></a>

### 路徑一：本機個人使用

1. [快速上手](docs/quickstart.md) → 安裝、首次啟動、設定模型、傳送第一則訊息
2. [GUI 介面與導覽](docs/gui/index.md) → 認識功能欄、工作清單、設定頁
3. [AI 助手與工作階段](docs/gui/chat.md) → 對話、附件、核准、歷史工作階段
4. [工作台擴充功能](docs/gui/workbench.md) → 工作、工作流程、技能、MCP、知識庫
5. [GUI 設定詳解](docs/gui/settings.md) → 逐項調整語言、代理伺服器、模型、UI、安全性
6. [GUI 疑難排解](docs/gui/troubleshooting.md)

<a id="路径二网页端--团队协作"></a>

### 路徑二：網頁端 / 團隊協作

1. [元件關係](docs/concepts.md)
2. [Hub 使用者指南](docs/hub/index.md) → 註冊、綁定裝置、額度與卡商店
3. [Hub 管理後台](docs/hub/admin.md)（管理員）→ 使用者、機器、模型、服務卡
4. [HubCenter 使用者指南](docs/hubcenter/index.md) → 入口解析、能力市集、開發者社群

<a id="路径三自建服务--云端-agent"></a>

### 路徑三：自建服務 / 雲端 Agent

1. [desktopd](docs/desktopd/index.md) 與[設定](docs/desktopd/configuration.md)、[維運](docs/desktopd/operations.md)
2. [MaClawSrv](docs/maclawsrv/index.md) 與[5 分鐘接入](docs/maclawsrv/getting-started.md)、[設定](docs/maclawsrv/configuration.md)、[管理後台](docs/maclawsrv/admin.md)、[疑難排解](docs/maclawsrv/troubleshooting.md)

---

<a id="完整目录"></a>

## 完整目錄

<a id="入门与通用"></a>

### 入門與通用

- [元件關係與工作方式](docs/concepts.md)
- [快速上手指南](docs/quickstart.md)
- [常見問題 FAQ](docs/common/faq.md)
- [術語表](docs/common/glossary.md)
- [文件範圍與原始碼依據](docs/common/source-and-status.md)

<a id="桌面-gui"></a>

### 桌面 GUI

- [GUI 總覽與介面導覽](docs/gui/index.md)
- [AI 助手、工作階段與核准](docs/gui/chat.md)
- [工作台擴充功能](docs/gui/workbench.md)
- [設定詳解](docs/gui/settings.md)
- [疑難排解與診斷](docs/gui/troubleshooting.md)

<a id="hub--hubcenter"></a>

### Hub / HubCenter

- [Hub 使用者指南](docs/hub/index.md)
- [Hub 管理後台](docs/hub/admin.md)
- [HubCenter 使用者指南](docs/hubcenter/index.md)
- [HubCenter 管理後台](docs/hubcenter/admin.md)

<a id="desktopd--maclawsrv"></a>

### desktopd / MaClawSrv

- [desktopd 總覽](docs/desktopd/index.md)
- [desktopd 設定詳解](docs/desktopd/configuration.md)
- [desktopd 部署、維運與疑難排解](docs/desktopd/operations.md)
- [MaClawSrv 總覽](docs/maclawsrv/index.md)
- [MaClawSrv 5 分鐘接入](docs/maclawsrv/getting-started.md)
- [MaClawSrv 設定詳解](docs/maclawsrv/configuration.md)
- [MaClawSrv 管理後台](docs/maclawsrv/admin.md)
- [MaClawSrv 疑難排解](docs/maclawsrv/troubleshooting.md)

---

<a id="文档约定"></a>

## 文件約定

- **粗體文字**（如 **工作台**、**設定**）通常對應介面上的按鈕、選單或頁面標題；`等寬文字`（如 `working_directory`）對應設定鍵、命令或 API 路徑。
- 標註 **管理員 / 維運** 的章節只有部署者或租戶管理員能查看、操作。
- 部分頁面、選單和開關受限於版本、功能門控與租戶授權；看不到某項時，先檢查 [GUI 設定](docs/gui/settings.md) 中的功能入口開關，或聯絡管理員。
- 本說明系統只描述原始碼中已存在的介面與能力；明確標註「規劃中 / 未實作」的內容請勿當作現有功能。詳見[文件範圍與原始碼依據](docs/common/source-and-status.md)。

<a id="获取帮助"></a>

## 取得協助

在桌面端的 **關於** 頁面可以使用 **檢視日誌**、**系統診斷**、**記憶健康**、**安全事件**、**錯誤日誌**、**問題回饋** 等快捷入口。也可以造訪：

- 官方網站：<https://www.maclaw.top>
- 開發者社群：`<HubCenter 地址>/developer`
- 原始碼與 issue：<https://github.com/rapidai/maclaw/issues/new>
