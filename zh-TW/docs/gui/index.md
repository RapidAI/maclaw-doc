<!-- compat-anchors -->
<a id="桌面-gui-总览与界面导航"></a>

# 桌面 GUI 總覽與介面導覽

<!-- i18n-switcher -->
> **语言 / Language / 語言 / Хэл:** [简体中文](../../../zh-CN/docs/gui/index.md) · [English](../../../en/docs/gui/index.md) · [繁體中文](index.md) · [Монгол](../../../mn-Cyrl/docs/gui/index.md)


[返回首頁](../../README.md) · [快速上手](../quickstart.md) · [AI 助手與工作階段](chat.md) · [設定詳解](settings.md) · [疑難排解](troubleshooting.md)

MaClaw GUI 是你日常使用的桌面客戶端。它基於 Wails v3（Go + React）建置，視窗標題預設顯示 **碼卡龍 8 MaClaw（企緣）**。

---

<a id="启动与退出"></a>

## 啟動與結束

| 系統 | 啟動方式 |
| --- | --- |
| Windows | 執行 `MaClaw.exe`；雙擊系統托盤圖示可顯示主視窗 |
| macOS | 開啟 `MaClaw.app`；支援從系統開啟檔案事件 |
| Linux | 執行 `MaClaw-x86_64-u2404.AppImage` 或 `u2604` 版本 |

- 啟動時會顯示環境準備進度視窗，隨後開啟主視窗。
- 結束：點擊視窗關閉按鈕，或右鍵/左鍵托盤選單中的 **結束程式**。
- 命令列可附帶 `--help`、`--version`、`--quit`、`tui|ui`、`init`、`autostart`、`mcp` 等參數；`--quit` 用於關閉已執行的執行個體。

---

<a id="主窗口布局"></a>

## 主視窗配置

```text
┌──────────────────────────────────────────────────────────┐
│ 顶栏：页面标题 + 窗口控制按钮                            │
├──────┬──────────────┬────────────────────────────────────┤
│ 功能 │ 中间任务列表  │ 主内容区（工作台 / 设置 / 各类页面）│
│ 栏   │ （会话/任务） │                                    │
├──────┴──────────────┴────────────────────────────────────┤
│ 底部状态条：运行反馈与错误信息                           │
└──────────────────────────────────────────────────────────┘
```

| 區域 | 作用 | 收合方式 |
| --- | --- | --- |
| 最左功能欄 | 在主要模組間切換，底部有系統選單入口 | `Ctrl(Cmd) + Shift + B` |
| 中間工作清單 | 工作階段標籤、工作管理、歷史工作階段 | `Ctrl(Cmd) + B` |
| 右側主要內容 | 目前頁面的具體內容 | — |
| 底部狀態列 | 即時回饋與錯誤訊息 | — |

> 收合狀態會儲存在瀏覽器本機儲存中（`maclaw:nav-rail-collapsed.v1`、`maclaw:task-pane-collapsed.v1`），下次啟動保持不變。

---

<a id="功能栏导航"></a>

## 功能欄導覽

| 入口 | 點擊後去哪裡 | 說明 |
| --- | --- | --- |
| **工作台** | AI 助手頁面 | 日常對話、附件、核准、結果預覽；預設首頁 |
| **工作** | 工作監控 | 背景工作、排程工作、直通工作、Bot 工作，附執行中數量角標 |
| **小程式** | 小程式頁面 | 管理/執行小程式；入口可由 `show_app_entry` 隱藏 |
| **專業功能** | 快顯選單：**AI 專家**、**工作流程**、**工具** | 具體顯示項目由 `show_utilities_entry`、`show_workflow_entry`、`show_tools_entry` 控制 |
| **數位員工** | 工作台的數位員工檢視 | 管理常用數位員工 |
| **擴充** | 快顯選單：**技能**、**連接器（MCP）**、**外掛** | 外掛入口受版本授權控制 |
| **資料庫** | 快顯選單：**雲端硬碟/文件**、**知識庫**、**LaTeX 範本** | 知識庫會開啟設定頁對應標籤 |
| **連接** | 快顯選單：**IM**、**電子郵件**、**GitHub**、**硬體** | 開啟設定頁對應整合標籤 |
| **設定** | 設定頁 | 30 個內容標籤，請見[設定詳解](settings.md) |

條件顯示項目：啟用 Bot 時會出現 **Bot** 入口；租戶開啟推薦活動時會顯示 **推薦** 入口。

<a id="底部系统菜单"></a>

### 底部系統選單

在功能欄底部可以開啟：

- **關於**：版本、建置編號、身分卡、診斷快捷入口；
- **八卦**：社群內容；
- **排名**：在瀏覽器中開啟外部排行榜頁面（受 `show_hub_ranking` 控制）。

---

<a id="顶栏与窗口按钮"></a>

## 頂欄與視窗按鈕

非工作台頁面頂部會顯示頁面標題與視窗操作按鈕；工作台以助手自身頂欄為主。側邊欄展開/收起按鈕位於功能欄與工作清單交界處，懸停可以看到 **收起/展開工作清單**、**收起/展開功能欄** 提示。

---

<a id="系统托盘"></a>

## 系統托盤

Windows 托盤選單包括：

| 選單項目 | 作用 |
| --- | --- |
| **顯示主視窗 / 隱藏主視窗** | 切換主視窗可見性；雙擊托盤圖示也可顯示 |
| **桌面操控 (Computer Use)** | 子選單：查看狀態、**暫停桌面動作**、**繼續桌面動作**、**停止桌面操控**、**復位控制狀態** |
| **結束程式** | 結束應用程式 |

---

<a id="第二窗口伴读"></a>

## 第二視窗：伴讀

GUI 另有一個獨立視窗 **伴讀**（標題為 `<產品名> 伴讀`，預設 1280×800，無邊框，支援檔案拖放）。可開啟 PDF/Word/PPT 等檔案，進行註解與對話標註。入口位於檔案相關操作與瀏覽器擴充資源中。

---

<a id="主内容页面地图"></a>

## 主要內容頁面地圖

| 導覽目標 | 對應頁面 | 主要用途 |
| --- | --- | --- |
| `ai` | AI 助手 / 工作台 | 對話、數位員工 |
| `remote` | 工作監控 / 遠端工作階段 | 背景、排程、直通、Bot 工作 |
| `bots` | 桌面 Bot 工作區 | Bot 管理 |
| `settings` | 設定頁 | 全部設定 |
| `tutorial` | 教學 | 應用程式內 Markdown 教學 |
| `gossip` | 社群廣場 | 匿名內容 |
| `api-store` | API 商店 | 服務/能力接入 |
| `tools` | 工具設定 | Claude Code、Codex 等工具 |
| `projects` | 專案管理 | 專案目錄與參數 |
| `apps` | 小程式 | 小程式頁面 |
| `workflows` | 工作流程 | 範本與工作 |
| `skills` | 技能 | 技能管理 |
| `files` | 資料庫 | 雲端硬碟/文件 |
| `latex-templates` | LaTeX 範本庫 | 範本瀏覽 |
| `mcp` | 連接器 | MCP 管理 |
| `plugins` | 外掛 | 外掛管理 |
| `about` | 關於 | 版本、身分、診斷 |
| `utilities` | 專業功能 | AI 專家/工具等 |

具體功能介紹請見：

- [AI 助手、工作階段與核准](chat.md)
- [工作台擴充功能](workbench.md)
- [GUI 設定詳解](settings.md)
- [GUI 疑難排解與診斷](troubleshooting.md)

---

<a id="源码依据"></a>

## 原始碼依據

- [guiapp/frontend/src/App.tsx](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/guiapp/frontend/src/App.tsx)
- [guiapp/frontend/src/components/layout/SidebarNavRail.tsx](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/guiapp/frontend/src/components/layout/SidebarNavRail.tsx)
- [guiapp/frontend/src/components/layout/SidebarNavRailPieces.tsx](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/guiapp/frontend/src/components/layout/SidebarNavRailPieces.tsx)
- [guiapp/tray_windows.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/guiapp/tray_windows.go)
- [guiapp/file_companion_window_wails3.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/guiapp/file_companion_window_wails3.go)
