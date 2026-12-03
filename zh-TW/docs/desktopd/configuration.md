<!-- compat-anchors -->
<a id="desktopd-配置详解"></a>

# desktopd 設定詳解

<!-- i18n-switcher -->
> **语言 / Language / 語言 / Хэл:** [简体中文](../../../zh-CN/docs/desktopd/configuration.md) · [English](../../../en/docs/desktopd/configuration.md) · [繁體中文](configuration.md) · [Монгол](../../../mn-Cyrl/docs/desktopd/configuration.md)


[返回首頁](../../README.md) · [desktopd 總覽](index.md) · [部署、維運與疑難排解](operations.md)

> **管理員 / 維運章節。** desktopd 沒有命令列參數，全部設定透過環境變數讀入；部署指令碼把這些變數寫進 `.env` 檔案，由 systemd `EnvironmentFile` 載入。

---

<a id="配置文件位置"></a>

## 設定檔位置

| 部署方式 | 設定檔 | 權限 |
| --- | --- | --- |
| 常規部署 | `/data/soft/maclaw_desktopd/.env` | 600 |
| Bot 節點 runbook | `/etc/maclaw/desktopd.env` | 600 |
| 範例 | `desktopd/deploy/desktopd.env.example` | — |

格式是純 `KEY=VALUE`，不是 YAML。

- 狀態目錄預設為 `data`（部署時指向 `<部署目录>/state`）；
- HubLink 憑證在 `<stateDir>/hub_link.json`；
- `DESKTOPD_STATE_DIR=off` 完全停用管理面板；
- 二進位檔本身沒有 `flag` / `os.Args` 參數；部署指令碼的位置參數（`mypapers`、`maclaw`、`<host>`）不是 desktopd 參數。

---

<a id="常用变量用户最可能接触"></a>

## 常用變數（使用者最可能接觸）

| 變數 | 預設值 | 作用 |
| --- | --- | --- |
| `DESKTOPD_TOKEN` | 無，**必填** | `/v1/*` 主 Bearer key；未設定會直接結束 |
| `DESKTOPD_ADDR` | 二進位檔 `:18081`；部署寫 `127.0.0.1:18081` | API 監聽位址；直接執行二進位檔請明確設定 |
| `DESKTOPD_ADVERTISE_HOST` | 部署時設為主機名稱 | 對外 API 名稱；未設 PUBLIC_URL 時 CDP/noVNC 走 `https://<host>/v1/desktops/tunnel/...` |
| `DESKTOPD_PUBLIC_URL` | 空 | 覆蓋隧道公開基址，例如 `https://dockerd.example.com` |
| `DESKTOPD_PUBLISH_BIND` | `127.0.0.1` | 容器瀏覽器/螢幕連接埠發布綁定；`0.0.0.0` 會被拒絕 |
| `DESKTOPD_INTRANET` | 關 | 內網桌面模式：忽略對外位址，工作階段 URL 走 Hub link |
| `DESKTOPD_STATE_DIR` | `data` | 面板帳號、額外 key、HubLink 狀態；`off` 停用面板 |
| `DESKTOPD_MAX_IDLE` | 空（永不回收） | 閒置回收逾時，例如 `24h`；建議 `20m` |
| `DESKTOPD_LOG_FILE` | `logs/desktopd.log` | 自寫輪替日誌；`off` 只寫 stderr |
| `DESKTOPD_LOG_MAX_BYTES` / `_MAX_FILES` | `32MiB` / `5` | 單一檔案大小與保留份數 |
| `DESKTOPD_LOG_STDERR` | 開 | 是否同時輸出到 stderr / journal；`0` 關閉 |
| `DESKTOPD_IMAGE_SOURCE` | `ghcr.io/rapidai/maclaw-gui:2` | 缺少本機映像檔時的拉取來源；支援 `@sha256:`、`off` |
| `DESKTOPD_IMAGE_PULL_TIMEOUT` | `30m` | 拉取逾時（Go duration） |
| `DESKTOPD_ALLOW_REMOTE_SETUP` | 關 | `1` 允許非 loopback 的一次性面板初始化 |

---

<a id="hublink-与网络变量"></a>

## HubLink 與網路變數

| 變數 | 預設值 | 作用 |
| --- | --- | --- |
| `DESKTOPD_HUB_URL` / `DESKTOPD_HUB_ENROLL_CODE` | 空 | 首啟自動向 Hub 註冊的一對值 |
| `DESKTOPD_HUB_LINK` | 開 | `off` 移除 HubLink 路由，改由 botnode 隧道註冊 |
| `DESKTOPD_PROXY` | 關 | `1` 開啟內建出網正向代理 |
| `DESKTOPD_PROXY_ADDR` | `:18082` | 代理監聽位址；必須對消費者可達 |
| `DESKTOPD_PROXY_TOKEN` | 空 → 回退 `DESKTOPD_TOKEN` | 代理 key |
| `DESKTOPD_PROXY_TLS_CERT` / `_KEY` | 空 | 代理 TLS 憑證與私鑰 |
| `DESKTOPD_PROXY_DIRECT` | `xiaohongshu.com,xhscdn.com` | 直連後綴白名單；`off` 全走上游 |
| `DESKTOPD_UPSTREAM_PROXY` | 空 | 級聯上游代理 URL |
| `DESKTOPD_UPSTREAM_PROXY_APPLY` | 關 | `1` 寫入 dockerd drop-in 並重新啟動 docker |
| `DESKTOPD_UPSTREAM_PROXY_NO_PROXY` | 預設清單 | 覆蓋 no-proxy 清單 |
| `DESKTOPD_DESKTOP_PROXY_URL` | 空 | 注入容器的代理 URL，必須是 RFC1918 IP + 連線埠 |

---

<a id="其他代码读取的变量"></a>

## 其他程式碼讀取的變數

這些變數未在 README 主表中列出，但在原始碼中讀取：

| 變數 | 預設值 | 作用 |
| --- | --- | --- |
| `DESKTOPD_SLEEP` | 關 | 開啟 stage2 睡眠：固定 5 分鐘閒置，先 flush 再停容器；開啟後取代 `MAX_IDLE` |
| `DESKTOPD_WORKSPACE_MAX_IDLE` | `24h` | headless 工作區回收 |
| `DESKTOPD_TOOL_WORKSPACE` | 開 | 工具工作區開關；`off` 關閉 |
| `DESKTOPD_BOOT_WATCH` | 開 | 容器重新啟動後恢復畫面，20 秒輪詢 |
| `DESKTOPD_COMPUTER_DIR` | 預設目錄 | 每位使用者的 computer 元資訊目錄 |
| `DESKTOPD_MCP` | 開 | `off` 時 `/mcp` 回傳 404 |
| `DESKTOPD_MCP_TAKEOVER` | 開 | `off` 允許有人觀看時仍可操作 |
| `DESKTOPD_CPUS_FLOOR` / `DESKTOPD_BOT_CPUS_EACH` / `DESKTOPD_HOST_CPU_RESERVE` | `3` / `0.75` / `0.5` | bot 共享桌面的 CPU 計算 |
| `DESKTOPD_BOT_ACTIVE_MINUTES` | `30m` | bot 活躍視窗 |

---

<a id="部署脚本专用变量"></a>

## 部署指令碼專用變數

這些變數由 `deploy_desktopd.cmd` / 部署指令碼使用，不進入 desktopd 二進位檔：

| 變數 | 預設值 | 作用 |
| --- | --- | --- |
| `DESKTOPD_IMAGE` | `maclaw-gui:2` | 目標映像檔 |
| `DESKTOPD_IMAGE_FROM` | `build` | `build` / `pull` / `auto` |
| `DESKTOPD_BASE_IMAGE` / `DESKTOPD_APT_MIRROR` | 依環境 | 建置來源與映像檔來源 |
| `DESKTOPD_SKIP_IMAGE_BUILD` | `0` | `1` 略過主機構建 |
| `DESKTOPD_PORT` | `18081` | 部署連接埠 |
| `DESKTOPD_BIND_ADDR` / `DESKTOPD_DEPLOY_DIR` | 依指令碼 | 綁定位址與部署目錄 |
| `DESKTOPD_REDROID_IMAGE*` | 依指令碼 | 選用的 Android 容器映像檔 |

---

<a id="示例-env占位符不要直接用于生产"></a>

## 範例 `.env`（佔位符，請勿直接用於正式環境）

```dotenv
DESKTOPD_TOKEN=replace-with-a-long-random-token
DESKTOPD_ADDR=127.0.0.1:18081
DESKTOPD_ADVERTISE_HOST=desktop.example.com
DESKTOPD_PUBLISH_BIND=127.0.0.1
DESKTOPD_STATE_DIR=/data/soft/maclaw_desktopd/state
DESKTOPD_MAX_IDLE=24h
DESKTOPD_LOG_FILE=/data/soft/maclaw_desktopd/logs/desktopd.log
DESKTOPD_IMAGE_SOURCE=ghcr.io/rapidai/maclaw-gui:2
DESKTOPD_IMAGE_PULL_TIMEOUT=30m
```

---

<a id="安全提示"></a>

## 安全提示

- `.env` 權限保持 600；備份目錄建議 700；
- 主 token、代理 key、gate token 不得相同且不得外洩；
- 代理 key 走明文 HTTP Basic 時公開網路可見，建議使用 TLS 或限制來源 IP；
- 面板首次 setup 預設只允許 loopback，除非明確需要才設 `DESKTOPD_ALLOW_REMOTE_SETUP=1`；
- 分享日誌前用正則表示式打馬賽克 `desktop:<token>@` 一類 URL userinfo。

---

<a id="源码依据"></a>

## 原始碼依據

- [desktopd/deploy/desktopd.env.example](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/desktopd/deploy/desktopd.env.example)
- [desktopd/cmd/desktopd/main.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/desktopd/cmd/desktopd/main.go)
- [desktopd/admin.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/desktopd/admin.go)
- [desktopd/mcp.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/desktopd/mcp.go)
