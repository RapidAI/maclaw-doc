<!-- compat-anchors -->
<a id="常见问题-faq"></a>

# 常見問題 FAQ

<!-- i18n-switcher -->
> **语言 / Language / 語言 / Хэл:** [简体中文](../../../zh-CN/docs/common/faq.md) · [English](../../../en/docs/common/faq.md) · [繁體中文](faq.md) · [Монгол](../../../mn-Cyrl/docs/common/faq.md)


[返回首頁](../../README.md) · [快速上手](../quickstart.md) · [術語表](glossary.md) · [文件範圍與原始碼依據](source-and-status.md)

---

<a id="入门与账号"></a>

## 入門與帳號

**Q：MaClaw 到底是什麼？我需要安裝哪些東西？**
A：日常使用只要安裝 [桌面 GUI](../gui/index.md) 即可。Hub、HubCenter、desktopd、MaClawSrv 分別用於遠端協作、入口探索、雲端桌面和 REST 服務等情境，彼此關係請見[元件關係](../concepts.md)。

**Q：第一次啟動需要做哪些事？**
A：依照[快速上手](../quickstart.md)：啟動 → 註冊帳號 → 選擇介面模式 → 設定 AI 模型 →（選用）綁定 IM → 傳送第一則訊息。

**Q：註冊需要邀請碼嗎？**
A：取決於部署方式。Hub 可設定為 `open`、`approval`、`manual`，部分情境需要電子郵件或邀請碼。請見[Hub 使用者指南](../hub/index.md#注册与登录)。

**Q：專業模式和簡潔模式有什麼差別？**
A：專業模式會顯示工作流程、工具、MCP 等進階入口；簡潔模式則專注於對話。入口的顯示與隱藏也可以在[一般設定](../gui/settings.md#通用设置)中調整。

---

<a id="模型与对话"></a>

## 模型與對話

**Q：模型連不上怎麼辦？**
A：在 **設定 → 大型語言模型設定** 點擊 **檢測並儲存**；檢查 URL、模型名稱、Key、代理伺服器與逾時設定。詳見[GUI 疑難排解](../gui/troubleshooting.md#模型与网络问题)。

**Q：可以使用自己的 API Key 嗎？**
A：可以。GUI 的 **大型語言模型設定** 支援服務提供者、API 協定、模型名稱與 Key；Hub 的 `/get-credits` 也可以選擇「使用自己的服務提供者」。

**Q：為什麼每次操作都要確認？**
A：這是 **請求授權 (Ask)** 模式的預期行為。可以在信任的工作區切換為 **工作區信任 (Workspace)**；**完全控制** 需要勾選風險確認，不建議日常使用。請見[權限模式與核准](../gui/chat.md#权限模式与审批)。

**Q：如何讓 AI 記住我的偏好？**
A：直接告訴它，或在 **設定 → 記憶管理** 中查看/置頂。知識庫與長期記憶的差別請見[元件關係](../concepts.md#知识库与记忆有什么区别)。

**Q：找不到歷史工作階段了？**
A：請查看中間工作清單裡的 **工作階段記錄** / **已隱藏工作階段**，必要時點選 **恢復顯示**。請見[工作階段標籤與記錄](../gui/chat.md#会话标签与历史)。

---

<a id="功能与扩展"></a>

## 功能與擴充

**Q：知識庫和資料庫有什麼不同？**
A：資料庫/雲端硬碟用於管理檔案；知識庫則將匯入的文件/網頁解析為可供檢索的知識。請見[工作台擴充功能](../gui/workbench.md#知识库)。

**Q：Skill 和 MCP 該怎麼選？**
A：Skill 是「教 Agent 做某一類事」的步驟說明；MCP 是「串接外部系統能力」的標準協定。兩者都在[工作台擴充功能](../gui/workbench.md#技能)中管理。

**Q：可以設定定時任務嗎？**
A：可以，在 **工作 → 排程工作** 中建立、暫停、恢復、觸發或刪除。服務端 MaClawSrv 的排程器預設關閉，需要管理員開啟。請見[工作監控](../gui/workbench.md#任务监控)。

**Q：伴讀視窗是做什麼用的？**
A：可獨立開啟 PDF/Word/PPT，支援拖放、註解與圍繞文件進行對話。請見 [GUI 總覽](../gui/index.md#第二窗口伴读)。

**Q：小程式/外掛入口不見了？**
A：入口受 `show_app_entry`、`plugins_enabled` 等開關控制，請見 [GUI 總覽](../gui/index.md#功能栏导航)。

---

<a id="hub--hubcenter"></a>

## Hub / HubCenter

**Q：Hub 和 HubCenter 哪個負責登入？**
A：Hub 負責身份、機器與工作階段；HubCenter 負責探索入口與市集，不負責統一驗證。請見[元件關係](../concepts.md#每个组件负责什么)。

**Q：為什麼網頁上沒有 `/app` PWA？**
A：目前原始碼的 Hub 路由未註冊 `/app` 靜態頁面，相關文件屬於規劃內容。請見[文件範圍與原始碼依據](source-and-status.md)。

**Q：被引導到錯誤的 Hub？**
A：HubCenter 依「明確綁定 → 企業電子郵件網域 → 空網域備援」解析入口，請聯絡管理員檢查路由。請見 [HubCenter 使用者指南](../hubcenter/index.md#入口是怎么被解析的)。

**Q：服務兌換卡怎麼用？**
A：在 Hub 的 `/card_store` 購買或找回兌換碼，在 `/get-credits` 查看額度；桌面端也可以在 **設定 → 服務兌換 / 資產管理** 查看。

---

<a id="desktopd--maclawsrv"></a>

## desktopd / MaClawSrv

**Q：我需要自己安裝 desktopd 嗎？**
A：一般不需要。它是維運部署的雲端桌面節點，由 Hub / MaClawSrv 呼叫。請見 [desktopd 總覽](../desktopd/index.md)。

**Q：desktopd 和 GUI 裡的「桌面操控」是同一回事嗎？**
A：不是。托盤裡的 **桌面操控 (Computer Use)** 是本機桌面控制；desktopd 則是 Docker 容器裡的雲端桌面。請見 [desktopd 總覽](../desktopd/index.md#新手常见问题)。

**Q：MaClawSrv 提供 OpenAI 相容 API 嗎？**
A：原始碼中沒有 `/v1/chat/completions` 服務端點；`openai` 只是上游模型協定之一。請見 [MaClawSrv 總覽](../maclawsrv/index.md#核心能力)。

**Q：透過 API 呼叫時為什麼 bash 工具無法使用？**
A：本機 bash 預設關閉，且需要 trusted-single-user 條件；先查看 `GET .../capabilities`。請見[5 分鐘接入](../maclawsrv/getting-started.md#步骤-4创建-instance)。

**Q：MaClawSrv 可以和 GUI 共用設定嗎？**
A：核心能力共用，但設定路徑與管理介面不同：GUI 使用 `~/.maclaw`，MaClawSrv 使用 `MACLAW_DATA_ROOT`，並依 `tenant → user` 隔離。請見[設定詳解](../maclawsrv/configuration.md#数据目录与布局)。

---

<a id="安全与隐私"></a>

## 安全與隱私

**Q：哪些資訊不能傳給別人？**
A：`machine_token`、`api_secret`、Bearer token、`DESKTOPD_TOKEN`、面板 key、Hub 註冊 `recovery_secret`、含 token 的隧道 URL。

**Q：如何檢視日誌？**
A：GUI 使用 **關於 → 檢視日誌**；檔案位於 `~/.maclaw/logs/maclaw.log`。服務端請見 [MaClawSrv 疑難排解](../maclawsrv/troubleshooting.md#日志与诊断包)，雲端桌面請見 [desktopd 維運](../desktopd/operations.md#故障排查)。

**Q：完全控制模式安全嗎？**
A：它會放寬檔案、命令與網際網路存取的確認。請只在信任的機器與信任的工作上使用，並在 **安全策略** 中查看稽核。請見[設定詳解](../gui/settings.md#安全策略)。

---

<a id="文档本身"></a>

## 文件本身

**Q：說明文件裡的功能我怎麼找不到？**
A：可能受限於版本、授權或功能門控；也可能是原始碼文件已過時。先閱讀[文件範圍與原始碼依據](source-and-status.md)，再到[關於頁](../gui/troubleshooting.md#内置诊断工具)核對版本。

**Q：哪裡可以查詢術語？**
A：[術語表](glossary.md)。
