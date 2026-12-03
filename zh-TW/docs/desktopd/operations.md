<!-- compat-anchors -->
<a id="desktopd-部署运维与排障"></a>

# desktopd 部署、維運與疑難排解

<!-- i18n-switcher -->
> **语言 / Language / 語言 / Хэл:** [简体中文](../../../zh-CN/docs/desktopd/operations.md) · [English](../../../en/docs/desktopd/operations.md) · [繁體中文](operations.md) · [Монгол](../../../mn-Cyrl/docs/desktopd/operations.md)


[返回首頁](../../README.md) · [desktopd 總覽](index.md) · [設定詳解](configuration.md)

> **管理員 / 維運章節。** 本文命令均在部署主機上執行。

---

<a id="部署"></a>

## 部署

<a id="前提条件"></a>

### 前提條件

- Linux x86_64 / aarch64 主機；
- Docker 與 systemd；
- 至少能存取映像檔來源或本機已有 `maclaw-gui:2` 映像檔；
- 對外只暴露必要連接埠，API 預設綁定 `127.0.0.1:18081`。

<a id="常用部署方式"></a>

### 常用部署方式

```sh
# Windows 运维机执行（可带目标主机别名）
deploy_desktopd.cmd [mypapers|maclaw|<host>]

# Linux / macOS
deploy/linux/rollout_desktop_gui2.sh

# 本地构建二进制
go build -o bin/desktopd ./desktopd/cmd/desktopd
```

部署指令碼會：安裝二進位檔、首次產生 `DESKTOPD_TOKEN`、寫入 `.env`、建置/檢查映像檔、註冊 systemd 服務 `maclaw-desktopd`。首次產生的 token 不會列印到主控台。

> 已在正式環境執行的桌面不要用部署指令碼做日常二進位更新：它會重寫 systemd 單元並可能重建映像檔。日常更新只替換二進位檔後重新啟動服務。

---

<a id="服务管理"></a>

## 服務管理

```sh
# 启动 / 重启 / 停止
systemctl restart maclaw-desktopd
systemctl stop maclaw-desktopd

# 状态
systemctl status maclaw-desktopd

# 日志
journalctl -u maclaw-desktopd -f
tail -F <部署目录>/logs/desktopd.log
```

停止 desktopd 不會自動停止已有容器；容器仍可繼續執行。

Ubuntu 18.04 / systemd 237 若因 `StandardOutput=append:` 無法啟動，刪除 systemd 單元中的 `StandardOutput/Error=append:` 兩行後執行：

```sh
systemctl daemon-reload
systemctl restart maclaw-desktopd
```

---

<a id="管理面板"></a>

## 管理面板

1. 本機開啟 `http://127.0.0.1:18081/admin`；
2. 遠端時使用隧道：

   ```sh
   ssh -L 18081:127.0.0.1:18081 <user>@<host>
   ```

3. 首次初始化面板管理員帳號（預設只允許 loopback）；
4. 在面板中可以：
   - 查看 `/admin/api/overview` 狀態與容器；
   - 新增/刪除額外 API key；
   - 設定出網代理與代理 token；
   - 查看 HubLink 狀態並執行註冊。

---

<a id="hublink-注册"></a>

## HubLink 註冊

<a id="方式一环境变量自动注册"></a>

### 方式一：環境變數自動註冊

在 `.env` 中設定：

```dotenv
DESKTOPD_HUB_URL=https://hub.example.com
DESKTOPD_HUB_ENROLL_CODE=<16 位十六进制一次性码>
```

desktopd 首啟時用 enrollment code 換取 `node_id` / `node_secret` / `hub_url`，寫入 `<stateDir>/hub_link.json`（權限 0600）。註冊碼 3 小時有效，只能使用一次，且屬於發碼 Hub 的某個租戶。

註冊後 desktopd 會回報主機容量、桌面尺寸與內網位址：

- `POST /api/v1/edge/capacity`
- `POST /api/v1/edge/resources`
- `POST /api/v1/edge/direct-base`

<a id="方式二面板调用"></a>

### 方式二：面板呼叫

GUI 或管理面板可呼叫 `POST /v1/hub/link` 完成註冊/解綁，並用 `GET /v1/hub/link` 查看狀態。

<a id="方式三botnode-隧道"></a>

### 方式三：botnode 隧道

設定 `DESKTOPD_HUB_LINK=off` 後，desktopd 不直接連 Hub，由 botnode 建立出站隧道；Hub 記錄內部位址 `http://desktopd.<node id>.node.invalid`。

<a id="hub-侧配置"></a>

### Hub 端設定

Hub 管理員使用 `POST /api/admin/desktop-services` 登記桌面服務，`access_token` 填寫面板中任一 API key。設定範例見 `desktopd/deploy/desktop_service.settings.example.json`。

---

<a id="api-速查"></a>

## API 速查

全部 `/v1/*` 接受主 `DESKTOPD_TOKEN` 或面板簽發的額外 key（Bearer）。

| 分組 | 端點 |
| --- | --- |
| 健康 | `GET /v1/health`、`GET /v1/hub/link` |
| 工作階段生命週期 | `POST /v1/desktops`、`/session`、`/view`、`/nudge`、`/ensure`、`/stop`、`/restart`、`/reset` |
| 畫面與操作 | `POST /v1/desktops/app`、`/open`、`/ctl`，`GET\|POST /v1/desktops/screenshot` |
| 檔案與命令 | `POST /v1/desktops/file`、`/upload`、`/bash`、`/http`、`/install` |
| 電腦使用 | `POST /mcp`（Streamable HTTP，使用螢幕 gate token） |
| Bot | `POST /v1/desktops/bot-release`、`/bot-prune` |
| 隧道畫面 | `/v1/desktops/tunnel/<userkey>/{cdp,vnc/...}`、`/v1/desktops/viewer/<ticket>/...` |
| 面板 | `/admin`、`/admin/api/*` |

> 隧道 / CDP / noVNC 不使用 desktopd API token，而由容器內 gate 校驗 Bearer；token 以 URL userinfo 形式隨 URL 分發。請勿將這類 URL 貼到公開管道。

---

<a id="令牌轮换"></a>

## 權杖輪替

建議順序：

1. 在桌面管理面板 **新增** 一個 API key；
2. 修改 Hub 的 desktop service 設定，改用新 key；
3. 驗證 `/v1/health` 與工作階段建立正常；
4. 回到面板 **刪除** 舊 key；
5. 如需更換主 token，修改 `.env` 中的 `DESKTOPD_TOKEN` 並重新啟動服務，同時更新所有消費者。

---

<a id="故障排查"></a>

## 故障排除

| 症狀 | 排查 |
| --- | --- |
| 啟動時回報連接埠佔用 | 檢查 `DESKTOPD_ADDR` 與既有程序；預設應為 `127.0.0.1:18081` |
| `/v1/*` 回傳 401 | 核對 `.env` 的 token 與 Hub 設定中的 `access_token` 是否一致 |
| 容器映像檔缺失 | 檢查 `DESKTOPD_IMAGE_SOURCE`、網路與 `DESKTOPD_IMAGE_PULL_TIMEOUT` |
| noVNC 黑屏 | 檢查 supervisor、Xvfb、Chromium 狀態；H.264 不可用時會自動回退 noVNC |
| 看不到 H.264 | 確認容器未設定 `MACLAW_DESKTOP_H264=off`，瀏覽器支援 WebCodecs/MSE |
| 面板無法遠端初始化 | 預設只允許 loopback；使用 SSH 隧道，或明確設定 `DESKTOPD_ALLOW_REMOTE_SETUP=1` |
| token 出現在日誌裡 | 用 `sed -E 's/desktop:[0-9a-f]{16,}@/desktop:<redacted>@/g'` 打馬賽克後再分享 |
| HubLink 註冊失敗 | 檢查註冊碼是否過期/已用、Hub URL 是否可達、狀態目錄是否可寫 |
| 跨租戶請求被拒絕 | 註冊後 `guardDesktopTenant` 會拒絕跨租戶請求，確認呼叫方身分 |

---

<a id="安全边界"></a>

## 安全邊界

- 桌面是 Docker 容器，**不是 VM**；文件明確說明 Firecracker / CRIU 不在目前主機範圍內；
- `allow_bash` / `install` 僅管理員開啟，`/mcp` 不允許 `desktop_install`；
- MCP 人工接管預設開啟（`DESKTOPD_MCP_TAKEOVER`）；
- 代理永不轉發到 loopback、私網與雲端 metadata 位址；
- 註冊碼與 node secret 不寫入日誌；HubLink 憑證檔案權限 0600。

---

<a id="源码依据"></a>

## 原始碼依據

- [desktopd/remote_deploy.sh](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/desktopd/remote_deploy.sh)
- [desktopd/http.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/desktopd/http.go)
- [desktopd/hublink.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/desktopd/hublink.go)
- [deploy_desktopd.cmd](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/deploy_desktopd.cmd)
- [docs/desktop-gui-v2.md](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/docs/desktop-gui-v2.md)
