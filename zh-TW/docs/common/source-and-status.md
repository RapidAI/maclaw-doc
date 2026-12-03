<!-- compat-anchors -->
<a id="文档边界与源码依据"></a>

# 文件範圍與原始碼依據

<!-- i18n-switcher -->
> **语言 / Language / 語言 / Хэл:** [简体中文](../../../zh-CN/docs/common/source-and-status.md) · [English](../../../en/docs/common/source-and-status.md) · [繁體中文](source-and-status.md) · [Монгол](../../../mn-Cyrl/docs/common/source-and-status.md)


[返回首頁](../../README.md) · [元件關係](../concepts.md) · [FAQ](faq.md)

本說明系統依據原始碼整理，而不是照抄產品宣傳或早期文件。了解本文的取材規則與已知衝突，可以避免把「規劃中」誤當成「已實作」。

---

<a id="取材范围与版本"></a>

## 取材範圍與版本

| 項目 | 值 |
| --- | --- |
| 原始碼儲存庫 | <https://github.com/rapidai/maclaw> |
| 依據提交 | `6aa03df36ac51bc7f82f7547d7549705506d9f99`（2026-12-02） |
| 主要來源 | `guiapp/`、`hub/`、`hubcenter/`、`desktopd/`、`MaClawSrv/`、`corelib/`、`docs/`、`README.md`、`MaClawSrv/README.md` |
| 文件視角 | 一般使用者、管理員/維運（已分別標註） |

每個主要頁面底部都附有指向該提交的原始碼連結。介面文案、設定鍵與 API 路徑以原始碼為優先；使用者手冊與架構文件只在與原始碼一致時採用。

---

<a id="已知文档冲突"></a>

## 已知文件衝突

| 主題 | 衝突情況 | 本文處理 |
| --- | --- | --- |
| HubCenter 預設地址 | `docs/00-overview.md` 寫 `https://hubs.maclaw.top`；`docs/05` 寫 `https://hubs.mypapers.top`；程式碼預設清單含 `hubs.mypapers.top`、`hubs.maclaw.top`、`hubs2.maclaw.top` | 以程式碼預設清單為準，並提醒以管理員提供的地址為準 |
| Hub PWA `/app` | `docs/07` 說 PWA 掛在 Hub `/app`；目前 `hub/internal/httpapi/router.go` 未註冊 `/app` 靜態頁面 | 標註為規劃內容，不視為現有功能 |
| 「later」功能 | `docs/02`、`docs/03`、`docs/04` 稱邀請、核准、控制動作為 later；原始碼中已有邀請、核准、`session/input/interrupt/kill` 路由 | 以原始碼為準 |
| 遠端文件歸屬 | `docs/01-desktop-remote-engine.md`、`docs/REMOTE_USAGE_AND_DEPLOYMENT.md` 描述舊版 Windows PTY + Hub 體系，路徑為 `D:/workprj/aicoder` | 明確說明它們不是 `desktopd` 的操作手冊 |
| MaClawSrv 預設監聽 | README 寫 `127.0.0.1:18080`，中文 API 手冊寫 `:18080`，部署指令碼預設 `:18080` 且可能開啟明文 HTTP | 說明預設地址，並強調正式環境建議 TLS + `false` |
| GAP 分析中文版 | `MaClawSrv/GAP_ANALYSIS.zh-CN.md` 存在亂碼且仍稱缺少匯出/匯入、metrics、非同步 job，而英文版與 README 已標註上線 | 以英文版、OpenAPI 與 README 為準 |
| 舊版使用者手冊 | `UserManual_CN.md` 提及 Vibe Coding、Qoder、三態程式設計等；目前 `toolCatalog.ts` 的工具為 claude/codex/opencode/codebuddy/iflow/kilo | 以目前原始碼介面的工具與導覽為準 |
| Hub 登入方式 | 架構文件提及 OAuth；Hub/HubCenter 原始碼中未發現標準 OAuth 登入端點（飛書/QQ/企微/釘釘是 IM 綁定） | 不將 OAuth 寫成現有登入方式 |
| 品牌連結 | `brand_default.go` 的 `GitHubURL` 指向 `nicedoc/maclaw`；`README.md` 與 App 程式碼指向 `rapidai/maclaw` | 說明系統統一使用 `rapidai/maclaw` |

---

<a id="明确未实现或受限的能力"></a>

## 明確未實作或受限的能力

請勿在操作手冊中把它們當作現有功能：

- **MaClawSrv 不提供 OpenAI 相容服務端點**：沒有 `/v1/chat/completions`、`/v1/models`；`openai` 只是上游協定之一。
- **知識庫的圖片對圖片檢索不可用**，除非設定共用多模態編碼器（`openapi.go` 有明確說明）。
- **服務層級 webhook / 事件訂閱**：目前只有 run SSE。
- **更豐富的指標/警示面板、熱門/超額/不活躍租戶分析、軟刪除/回收桶、跨環境遷移**：原始碼 GAP 分析列為待補。
- **desktopd 無自動更新、無解除安裝指令碼**：日常更新是替換二進位檔後重新啟動；停止使用 `systemctl stop`。
- **desktopd 本身沒有核准端點**：核准屬於 Hub / 數位員工端。
- **desktopd 的沙箱是 Docker 容器，不是 VM**：Firecracker、CRIU 不在目前主機實作範圍。
- **舊遠端引擎第一階段排除**：完整手機控制迴路、多工具支援、進階核准語意、逐字稿封存。
- **Pocket / PWA 相關文件**多為早期路線圖，目前 Hub 路由未註冊 `/app`。

---

<a id="版本核验方法"></a>

## 版本核對方法

介面與說明不一致時，請依下列順序核對：

1. 開啟桌面端的 **關於**：查看版本、建置編號、Hub 地址、Hub Center 地址；
2. 開啟 Hub / HubCenter 的 `/version`、`/api/version`、`/healthz`；
3. 開啟 MaClawSrv 的 `/openapi.json`，確認欄位與路由；
4. 查看 `~/.maclaw/logs/maclaw.log` 或服務端日誌中的錯誤；
5. 確認功能是否受租戶授權/功能門控限制（例如 GUI 的 `show_*` 開關）。

---

<a id="参考源码入口"></a>

## 參考原始碼入口

- [README.md](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/README.md)
- [UserManual_CN.md](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/UserManual_CN.md)
- [guiapp/frontend/src/config/settingsTabs.ts](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/guiapp/frontend/src/config/settingsTabs.ts)
- [hub/internal/httpapi/router.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/hub/internal/httpapi/router.go)
- [hubcenter/internal/httpapi/router.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/hubcenter/internal/httpapi/router.go)
- [desktopd/README.md](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/desktopd/README.md)
- [MaClawSrv/openapi.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/MaClawSrv/openapi.go)
- [docs/00-overview.md](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/docs/00-overview.md)

---

<a id="维护说明"></a>

## 維護說明

原始碼更新後，建議依下列順序同步本說明系統：

1. 重新核對 `settingsTabs.ts` 與導覽元件中的介面標籤；
2. 重新核對 `router.go`、`openapi.go` 中的路由與欄位；
3. 更新本頁的「依據提交」與各頁原始碼連結；
4. 執行連結檢查，確保相對連結與錨點有效。
