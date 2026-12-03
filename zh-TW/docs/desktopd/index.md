<!-- compat-anchors -->
<a id="desktopd-总览"></a>

# desktopd 總覽

<!-- i18n-switcher -->
> **语言 / Language / 語言 / Хэл:** [简体中文](../../../zh-CN/docs/desktopd/index.md) · [English](../../../en/docs/desktopd/index.md) · [繁體中文](index.md) · [Монгол](../../../mn-Cyrl/docs/desktopd/index.md)


[返回首頁](../../README.md) · [設定詳解](configuration.md) · [部署、維運與疑難排解](operations.md) · [MaClawSrv](../maclawsrv/index.md)

> **面向使用者與維運的說明。** 一般使用者通常不會直接執行 desktopd；它多半由管理員部署，Hub 或 MaClawSrv 在需要「雲端桌面」時呼叫它。

---

<a id="desktopd-是什么"></a>

## desktopd 是什麼

desktopd 是一個 Linux 精靈程式：在裝有 Docker 的主機上，為每個 `tenant + user` 執行一個獨立的 **Chromium 桌面容器**。Hub 的桌面池與 MaClawSrv 透過 HTTP `/v1/*` API 呼叫它。

```text
Hub / MaClawSrv
      │  HTTP /v1/*（Bearer token）
      ▼
desktopd（Linux 守护进程，默认 18081）
      │  docker run / exec
      ▼
maclaw-desktop-<key> 容器
      │  desktop_supervisor.py
      ▼
Xvfb + XFCE + Chromium + noVNC + CDP gate
```

> **請勿混淆兩套「遠端」**：儲存庫中 `docs/01-desktop-remote-engine.md` 與 `docs/REMOTE_USAGE_AND_DEPLOYMENT.md` 描述的是早期 Windows 本機 GUI + PTY/ConPTY + Hub 同步方案（路徑仍是舊的 `D:/workprj/aicoder`），**不是**這裡的 Go `desktopd` 精靈程式。詳見[文件範圍與原始碼依據](../common/source-and-status.md)。

---

<a id="用户能用它做什么"></a>

## 使用者能用它做什麼

| 能力 | 說明 |
| --- | --- |
| 遠端桌面 | 為目前使用者啟動獨立桌面，回傳 CDP / noVNC 觀看位址 |
| 看螢幕與接管 | 截圖（PNG）、H.264/WebCodecs 觀看、鍵鼠接管；noVNC 作為回退 |
| Computer Use | 透過 `/v1/desktops/ctl` 或 `/mcp` 執行截圖、點擊、輸入、捲動、拖曳、視窗/剪貼簿/無障礙樹等操作 |
| 檔案與命令 | `/v1/desktops/file`、`/upload`、`/bash`、`/http`、`/install` |
| 工作階段管理 | `/view`、`/nudge`、`/ensure`、`/stop`、`/restart`、`/reset` |
| 狀態與健康 | `GET /v1/health`、`GET /v1/hub/link`、管理面板 `/admin/api/overview` |
| 管理面板 | 在 `/admin` 中查看容器、管理 API key、代理設定、HubLink 狀態 |

> desktopd **本身沒有核准端點**。危險動作的控制與核准由 Hub / 數位員工端策略處理；MCP 的人工接管預設開啟。

---

<a id="快速检查用户运维"></a>

## 快速檢查（使用者/維運）

```sh
# 健康检查（需要 Bearer token）
curl -H "Authorization: Bearer <DESKTOPD_TOKEN>" \
  http://<desktopd 主机>:18081/v1/health

# 服务状态
systemctl status maclaw-desktopd

# 日志
journalctl -u maclaw-desktopd -f
tail -F <部署目录>/logs/desktopd.log
```

健康回應包含 `ok`、`proxy`、`component`、`version`、`protocol_version`、`commit`、`built_at`、`version_info` 等欄位。

管理面板預設位於 `http://<desktopd 地址>:18081/admin`；由於部署時 API 綁定 `127.0.0.1`，遠端存取通常使用 SSH 隧道：

```sh
ssh -L 18081:127.0.0.1:18081 <user>@<host>
```

---

<a id="桌面容器规格"></a>

## 桌面容器規格

| 項目 | 預設值 |
| --- | --- |
| 映像檔 | `maclaw-gui:2`（公開映像檔 `ghcr.io/rapidai/maclaw-gui:2`） |
| 系統 | Debian 12 + XFCE、Thunar、終端機、Mousepad |
| 瀏覽器 | Chromium、fcitx5 拼音、Noto CJK 字型 |
| 遠端畫面 | noVNC；H.264/WebCodecs 預設開啟，可回退 |
| 螢幕 | `1440x900x24`，可用 `MACLAW_DESKTOP_GEOMETRY` 覆蓋 |
| 資源 | `3g` 記憶體 / `1.5` CPU / `1g` shm，純 CPU 軟體渲染 |
| 每使用者容器名稱 | `maclaw-desktop-<key>` |

---

<a id="与-hub-的连接方式"></a>

## 與 Hub 的連接方式

方式一：**desktopd HubLink（預設開啟）**

- 用一次性 enrollment code 換取 `node_id` / `node_secret` / `hub_url`；
- 憑證寫入狀態目錄的 `hub_link.json`，權限 0600；
- 註冊碼為 16 位十六進位，3 小時有效，只能使用一次；
- 內網 desktopd 不需要公開位址，Hub 可透過自撥隧道存取。

方式二：**botnode 隧道模式**

- 設定 `DESKTOPD_HUB_LINK=off`；
- 由 botnode 建立出站隧道，desktopd 自己不連 Hub；
- Hub 記錄內部位址 `http://desktopd.<node id>.node.invalid`。

詳見[部署、維運與疑難排解](operations.md#hublink-注册)。

---

<a id="新手常见问题"></a>

## 新手常見問題

- **需要自己安裝 desktopd 嗎？** 一般不需要；只有管理員在雲端桌面節點上部署。
- **desktopd 和 GUI 裡的桌面操控一樣嗎？** 不一樣。GUI 托盤裡的 **桌面操控 (Computer Use)** 是本機桌面控制；desktopd 則是 Docker 容器裡的雲端桌面。
- **雲端桌面打不開？** 先看 `/v1/health` 與容器狀態，再查 `logs/desktopd.log`。
- **token 外洩怎麼辦？** 依[權杖輪替](operations.md#令牌轮换)的順序處理。

---

<a id="源码依据"></a>

## 原始碼依據

- [desktopd/README.md](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/desktopd/README.md)
- [desktopd/cmd/desktopd/main.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/desktopd/cmd/desktopd/main.go)
- [desktopd/hublink.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/desktopd/hublink.go)
- [docs/desktop-gui-v2.md](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/docs/desktop-gui-v2.md)
