<!-- compat-anchors -->
<a id="术语表"></a>

# 術語表

<!-- i18n-switcher -->
> **语言 / Language / 語言 / Хэл:** [简体中文](../../../zh-CN/docs/common/glossary.md) · [English](../../../en/docs/common/glossary.md) · [繁體中文](glossary.md) · [Монгол](../../../mn-Cyrl/docs/common/glossary.md)


[返回首頁](../../README.md) · [元件關係](../concepts.md) · [FAQ](faq.md)

| 術語 | 含義 | 相關頁面 |
| --- | --- | --- |
| **MaClaw / 碼卡龍** | 產品名稱；桌面端預設視窗標題為「碼卡龍 8 MaClaw（企緣）」 | [GUI 總覽](../gui/index.md) |
| **GUI / 工作台** | Wails + React 桌面客戶端；預設頁面是 AI 助手工作台 | [GUI 總覽](../gui/index.md) |
| **Hub** | 工作控制中心：身份、裝置、工作階段、額度、管理後台 | [Hub 使用者指南](../hub/index.md) |
| **HubCenter** | 入口探索與平台市集：Hub 註冊/心跳、電子郵件路由、能力/專家/寵物市集 | [HubCenter 使用者指南](../hubcenter/index.md) |
| **desktopd** | 雲端桌面節點精靈程式，為每個 `tenant + user` 啟動 Chromium 容器 | [desktopd 總覽](../desktopd/index.md) |
| **MaClawSrv** | 多租戶 REST Agent 服務，內建 `/app` 與 `/admin` | [MaClawSrv 總覽](../maclawsrv/index.md) |
| **Agent** | 能理解意圖、規劃步驟並呼叫工具完成任務的智慧體 | [AI 助手](../gui/chat.md) |
| **Tenant（租戶）** | 多租戶隔離的最上層單位，下面有 user | [MaClawSrv 總覽](../maclawsrv/index.md#数据模型) |
| **User（使用者）** | 租戶下的帳號；config / Skill / MCP 是 user 級共用資源 | [MaClawSrv 設定](../maclawsrv/configuration.md#用户配置用户级共享) |
| **Instance** | 使用者下的 Agent 執行個體；同一使用者可有多個，共用設定與記錄 | [5 分鐘接入](../maclawsrv/getting-started.md#步骤-4创建-instance) |
| **Session（工作階段）** | 一段對話脈絡，包含多則訊息 | [工作階段標籤與記錄](../gui/chat.md#会话标签与历史) |
| **Run（執行）** | 一則訊息觸發的 Agent 執行過程，可查詢狀態與 SSE 事件 | [5 分鐘接入](../maclawsrv/getting-started.md#步骤-6拿结果) |
| **Message（訊息）** | 工作階段中的單一使用者輸入或 Agent 輸出；聊天記錄以 messages 清單為準 | [5 分鐘接入](../maclawsrv/getting-started.md#步骤-6拿结果) |
| **Skill（技能）** | 教 Agent 做某類事的可重複使用定義，就像幫 AI 安裝 App | [技能](../gui/workbench.md#技能) |
| **MCP** | Model Context Protocol，將外部系統能力接入 Agent 的標準協定；分為 Stdio / HTTP | [MCP](../gui/workbench.md#mcp) |
| **Connector（連接器）** | GUI 中對 MCP 管理頁面的稱呼 | [MCP](../gui/workbench.md#mcp) |
| **工作流程** | 依階段推進的結構化工作範本，關鍵階段等待使用者確認 | [工作流程](../gui/workbench.md#工作流) |
| **知識庫（外腦）** | 使用者主動匯入的文件/網頁知識，強調來源與檢索 | [知識庫](../gui/workbench.md#知识库) |
| **長期記憶（內腦）** | 對話中自動累積的偏好/事實，強調生命週期管理 | [記憶管理](../gui/settings.md#记忆管理) |
| **Bot / 數位員工** | 依角色或職位執行任務的 AI 實體；可在 IM 中以「員工」身分協作 | [Bot / 數位員工 / 專家](../gui/workbench.md#bot--数字员工--专家) |
| **專家（Expert）** | 用角色提示詞與能力層級約束 Agent 的策略，例如論文潤飾、PPT 製作 | [Bot / 數位員工 / 專家](../gui/workbench.md#bot--数字员工--专家) |
| **核准 / 權限模式** | 控制 Agent 是否能讀取目錄、執行命令、存取網路；三種模式 Ask / Workspace / Full control | [權限模式與核准](../gui/chat.md#权限模式与审批) |
| **machine_token** | Hub 機器身分憑證，綁定至 `machine_id` | [Hub 使用者指南](../hub/index.md#设备绑定与注册) |
| **api_key / api_secret** | MaClawSrv 使用者憑證；secret 只在建立時完整回傳一次 | [5 分鐘接入](../maclawsrv/getting-started.md#步骤-1管理员创建-tenant--user--credential) |
| **Bearer token** | 呼叫使用者 API 的短期權杖，由 `api_key/api_secret` 換取 | [5 分鐘接入](../maclawsrv/getting-started.md#步骤-2换取用户-token) |
| **X-MaClaw-Admin-Secret** | 呼叫 MaClawSrv 管理 API 的 root secret | [管理後台](../maclawsrv/admin.md#首次初始化与登录) |
| **DESKTOPD_TOKEN** | desktopd `/v1/*` 主 Bearer key | [desktopd 設定](../desktopd/configuration.md#常用变量用户最可能接触) |
| **gate token** | 雲端桌面容器 CDP/noVNC 的畫面存取權杖，通常隨 URL 分發 | [desktopd 維運](../desktopd/operations.md#api-速查) |
| **enrollment code** | desktopd 連接 Hub 的一次性註冊碼，16 位十六進位、3 小時有效 | [HubLink 註冊](../desktopd/operations.md#hublink-注册) |
| **CDP / noVNC** | 瀏覽器偵錯協定與網頁版 VNC，用於遠端查看/操作雲端桌面 | [desktopd 總覽](../desktopd/index.md#用户能用它做什么) |
| **H.264 接管** | 透過 WebCodecs/MSE 觀看 H.264 螢幕串流並注入鍵盤滑鼠，失敗時回退至 noVNC | [desktopd 總覽](../desktopd/index.md#桌面容器规格) |
| **Computer Use** | AI 操作圖形介面的能力：截圖、點擊、輸入、捲動等 | [desktopd 總覽](../desktopd/index.md#用户能用它做什么) |
| **SSE** | Server-Sent Events；MaClawSrv 用 `runs/{runId}/events` 推送執行事件 | [5 分鐘接入](../maclawsrv/getting-started.md#步骤-6拿结果) |
| **launch token / access token** | `/app` 的短期入口權杖與滑動存取權杖（2 分鐘 / 15 分鐘） | [MaClawSrv 總覽](../maclawsrv/index.md#web-工作台-app) |
| **Credits / Token 銀行** | 平台點數與存入服務提供者 Token 額度換取點數的機制 | [Hub 使用者指南](../hub/index.md#额度卡商店与服务商) |
| **AG-UI / MIS數據** | Agent 動態 UI 與企業結構化資料服務，用於以自然語言驅動業務操作 | [設定詳解](../gui/settings.md#数据与记忆类) |
| **AppImage** | Linux 免安裝應用程式格式；依 Ubuntu 版本選擇 u2404 / u2604 | [快速上手](../quickstart.md#第一步安装并启动桌面端) |
| **WebView2** | Windows 桌面端使用的網頁渲染元件，使用者資料位於 `%APPDATA%/<品牌 exe 名>` | [GUI 疑難排解](../gui/troubleshooting.md#启动与环境问题) |
