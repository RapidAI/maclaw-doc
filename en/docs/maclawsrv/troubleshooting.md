<!-- compat-anchors -->
<a id="maclawsrv-排障"></a>

# MaClawSrv Troubleshooting

<!-- i18n-switcher -->
> **语言 / Language / 語言 / Хэл:** [简体中文](../../../zh-CN/docs/maclawsrv/troubleshooting.md) · [English](troubleshooting.md) · [繁體中文](../../../zh-TW/docs/maclawsrv/troubleshooting.md) · [Монгол](../../../mn-Cyrl/docs/maclawsrv/troubleshooting.md)


[Back to home](../../README.md) · [MaClawSrv overview](index.md) · [Get started in 5 minutes](getting-started.md) · [Configuration in detail](configuration.md)

---

<a id="先做健康检查"></a>

## Start with health checks

```sh
curl -fsS http://127.0.0.1:18080/health
curl -fsS http://127.0.0.1:18080/version
curl -fsS http://127.0.0.1:18080/readyz
curl -fsS http://127.0.0.1:18080/openapi.json | head
```

| Check | Meaning |
| --- | --- |
| `/health` | Process is alive |
| `/livez` | Liveness probe |
| `/readyz` | Readiness probe; `503` means the data root is not writable |
| `/version` | Version information |
| `/metrics` | Runtime metrics |
| `/openapi.json` | API definition; check this first when unsure about fields |

The service starts listening about 3 seconds after launch; accessing it immediately after a restart may return connection refused. Check status with:

```sh
systemctl show maclawsrv.service -p MainPID,ActiveState,NRestarts --no-page
```

---

<a id="服务管理"></a>

## Service management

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

- The install script sets `TimeoutStopSec` to 45 seconds, which must exceed the 20-second task drain plus HTTP shutdown time;
- Ctrl+C, SIGTERM and service Stop all trigger graceful shutdown: drain + 15-second HTTP shutdown;
- The macOS pkg installs to `/usr/local/bin/maclawsrv`, with launchd label `com.rapidai.maclaw.srv` and logs at `/Library/Logs/MaClawSrv`.

For routine updates, just replace the binary and run `systemctl restart maclawsrv.service`; don't run deployment scripts that rewrite `start.sh` and the systemd unit.

---

<a id="常见错误"></a>

## Common errors

| Symptom | What to check |
| --- | --- |
| `401 / 403` on user endpoints | Check `Authorization: Bearer <token>` and whether the token expired; exchange `api_key/api_secret` for a new token |
| `401 / 403` on admin endpoints | Check `X-MaClaw-Admin-Secret` or the owner/operator login session |
| `config_validation.issues` | Fix the configuration based on the reported issues; start with `POST /api/v1/config/validate` |
| Model calls fail | Check `maclaw_llm_url`, `maclaw_llm_key`, `maclaw_llm_model`, `maclaw_llm_protocol` and network/proxy |
| No bash / SSH tool | See `GET .../capabilities`; local bash is off by default |
| No result after sending a message | Poll `runs/{runId}` and `sessions/{sessionId}/messages`, or subscribe to SSE |
| SSE interrupted | Resume with `Last-Event-ID`; fetch messages after receiving `done` |
| Long message times out | Set nginx `proxy_read_timeout` / `proxy_send_timeout` to `1800s`, consistent with the server write deadline |
| Knowledge image search finds nothing | Requires a shared multimodal encoder; image-to-image retrieval is currently unsupported |
| Exits immediately on startup | Check that `MACLAW_ADMIN_SECRET` is ≥24 characters and `MACLAW_TOKEN_SECRET` is ≥32, and neither is a development default |
| Non-loopback access rejected | Configure TLS, or explicitly set `MACLAW_ALLOW_INSECURE_HTTP=true` (not recommended) |
| `/readyz` 503 | Data root is not writable; check `MACLAW_DATA_ROOT` permissions |

---

<a id="日志与诊断包"></a>

## Logs and support bundles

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

The admin console also offers log source lists, recent errors, search, tail, download and rotate, plus runtime `goroutines` / `profiles` / `gc`. See [Admin console](admin.md#审计日志与诊断) and [Configuration in detail](configuration.md#服务级环境变量).

---

<a id="安全提醒"></a>

## Security reminders

- Support bundles are redacted, but still check them for business data;
- Don't treat example keys in `/openapi.json` as real configuration;
- Update all callers after rotating `api_secret`;
- Don't enable `MACLAW_ALLOW_INSECURE_HTTP` in production;
- The Agent's local bash, SSH and desktop publishing all require explicit authorization; don't leave them relaxed long-term.

---

<a id="源码依据"></a>

## Source basis

- [MaClawSrv/README.md](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/MaClawSrv/README.md)
- [MaClawSrv/http_routes_ops.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/MaClawSrv/http_routes_ops.go)
- [docs/bot-message-timeout-ops-zh.md](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/docs/bot-message-timeout-ops-zh.md)
- [docs/desktop-gui-v2.md](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/docs/desktop-gui-v2.md)
