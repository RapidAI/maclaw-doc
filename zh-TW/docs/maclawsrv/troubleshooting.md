<!-- compat-anchors -->
<a id="maclawsrv-排障"></a>

# MaClawSrv 疑難排解

<!-- i18n-switcher -->
> **语言 / Language / 語言 / Хэл:** [简体中文](../../../zh-CN/docs/maclawsrv/troubleshooting.md) · [English](../../../en/docs/maclawsrv/troubleshooting.md) · [繁體中文](troubleshooting.md) · [Монгол](../../../mn-Cyrl/docs/maclawsrv/troubleshooting.md)


[返回首頁](../../README.md) · [MaClawSrv 總覽](index.md) · [5 分鐘接入](getting-started.md) · [設定詳解](configuration.md)

---

<a id="先做健康检查"></a>

## 先做健康檢查

```sh
curl -fsS http://127.0.0.1:18080/health
curl -fsS http://127.0.0.1:18080/version
curl -fsS http://127.0.0.1:18080/readyz
curl -fsS http://127.0.0.1:18080/openapi.json | head
```

| 檢查 | 含義 |
| --- | --- |
| `/health` | 程序存活 |
| `/livez` | 存活探針 |
| `/readyz` | 就緒探針；`503` 表示 data root 不可寫入 |
| `/version` | 版本資訊 |
| `/metrics` | 執行指標 |
| `/openapi.json` | API 定義，欄位不確定時先看這裡 |

服務啟動後約 3 秒才監聽連線埠；剛重新啟動時立刻存取可能 connection refused。確認狀態：

```sh
systemctl show maclawsrv.service -p MainPID,ActiveState,NRestarts --no-page
```

---

<a id="服务管理"></a>

## 服務管理

```sh
# Linux
systemctl restart maclawsrv.service
systemctl status maclawsrv.service
journalctl -u maclawsrv.service -f

# Windows
sc.exe create MaClawSrv binPath= "C:\MaClaw\maclawsrv.exe" start= auto
sc.exe start MaClawSrv
sc.exe stop MaClawSrv
```

- `TimeoutStopSec` 安裝指令碼寫 45 秒，必須大於工作排空 20 秒 + HTTP 退出時間；
- Ctrl+C / SIGTERM / 服務 Stop 都會走優雅關閉：排空 + 15 秒 HTTP shutdown；
- macOS pkg 安裝到 `/usr/local/bin/maclawsrv`，launchd label `com.rapidai.maclaw.srv`，日誌 `/Library/Logs/MaClawSrv`。

日常更新只替換二進位檔並 `systemctl restart maclawsrv.service`，不要執行會重寫 `start.sh` 與 systemd 單元的部署指令碼。

---

<a id="常见错误"></a>

## 常見錯誤

| 症狀 | 排查方向 |
| --- | --- |
| `401 / 403` 使用者介面 | 檢查 `Authorization: Bearer <token>`、token 是否過期；重新用 `api_key/api_secret` 換 token |
| `401 / 403` 管理介面 | 檢查 `X-MaClaw-Admin-Secret` 或 owner/operator 登入態 |
| `config_validation.issues` | 依回傳問題修正設定；先用 `POST /api/v1/config/validate` |
| 模型呼叫失敗 | 檢查 `maclaw_llm_url`、`maclaw_llm_key`、`maclaw_llm_model`、`maclaw_llm_protocol` 與網路/代理伺服器 |
| 沒有 bash / SSH 工具 | 查看 `GET .../capabilities`，本機 bash 預設關閉 |
| 訊息發出後沒有結果 | 輪詢 `runs/{runId}` 與 `sessions/{sessionId}/messages`，或訂閱 SSE |
| SSE 中斷 | 使用 `Last-Event-ID` 續傳；收到 `done` 後再拉 messages |
| 長訊息逾時 | nginx `proxy_read_timeout` / `proxy_send_timeout` 設為 `1800s`，並與服務端寫入截止時間一致 |
| 知識圖片搜不到 | 需要共用多模態編碼器；目前不支援圖片對圖片檢索 |
| 啟動即退出 | 檢查 `MACLAW_ADMIN_SECRET` ≥24、`MACLAW_TOKEN_SECRET` ≥32，且不是開發預設值 |
| 非 loopback 存取被拒 | 設定 TLS，或明確設定 `MACLAW_ALLOW_INSECURE_HTTP=true`（不建議） |
| `/readyz` 503 | 資料目錄不可寫入，檢查 `MACLAW_DATA_ROOT` 權限 |

---

<a id="日志与诊断包"></a>

## 日誌與診斷套件

```sh
# 日志位置
<dataRoot>/logs/maclaw_srv.log
journalctl -u maclawsrv.service -f

# 诊断接口
curl -H "X-MaClaw-Admin-Secret: $ADMIN_SECRET" \
  http://127.0.0.1:18080/api/v1/admin/system/readiness

curl -H "X-MaClaw-Admin-Secret: $ADMIN_SECRET" \
  "http://127.0.0.1:18080/api/v1/admin/support-bundle?download=true"
```

管理後台還提供日誌來源列表、最近錯誤、搜尋、tail、download、rotate，以及執行階段 `goroutines` / `profiles` / `gc`。詳見[管理後台](admin.md#审计日志与诊断)與[設定詳解](configuration.md#服务级环境变量)。

---

<a id="安全提醒"></a>

## 安全提醒

- 診斷套件已去識別化，但仍要檢查是否含業務資料；
- 不要把 `/openapi.json` 中的範例密鑰當作真實設定；
- 輪替 `api_secret` 後同步更新呼叫方；
- 正式環境不要開啟 `MACLAW_ALLOW_INSECURE_HTTP`；
- Agent 的本機 bash、SSH 與桌面發布都需要明確授權，不要長期放寬。

---

<a id="源码依据"></a>

## 原始碼依據

- [MaClawSrv/README.md](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/MaClawSrv/README.md)
- [MaClawSrv/http_routes_ops.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/MaClawSrv/http_routes_ops.go)
- [docs/bot-message-timeout-ops-zh.md](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/docs/bot-message-timeout-ops-zh.md)
- [docs/desktop-gui-v2.md](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/docs/desktop-gui-v2.md)
