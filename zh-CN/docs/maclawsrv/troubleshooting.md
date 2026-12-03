# MaClawSrv 排障

<!-- i18n-switcher -->
> **语言 / Language / 語言 / Хэл:** [简体中文](troubleshooting.md) · [English](../../../en/docs/maclawsrv/troubleshooting.md) · [繁體中文](../../../zh-TW/docs/maclawsrv/troubleshooting.md) · [Монгол](../../../mn-Cyrl/docs/maclawsrv/troubleshooting.md)


[返回首页](../../README.md) · [MaClawSrv 总览](index.md) · [5 分钟接入](getting-started.md) · [配置详解](configuration.md)

---

## 先做健康检查

```sh
curl -fsS http://127.0.0.1:18080/health
curl -fsS http://127.0.0.1:18080/version
curl -fsS http://127.0.0.1:18080/readyz
curl -fsS http://127.0.0.1:18080/openapi.json | head
```

| 检查 | 含义 |
| --- | --- |
| `/health` | 进程存活 |
| `/livez` | 存活探针 |
| `/readyz` | 就绪探针；`503` 表示 data root 不可写 |
| `/version` | 版本信息 |
| `/metrics` | 运行指标 |
| `/openapi.json` | API 定义，字段不确定时先看这里 |

服务启动后约 3 秒才监听端口；刚重启时立刻访问可能 connection refused。确认状态：

```sh
systemctl show maclawsrv.service -p MainPID,ActiveState,NRestarts --no-page
```

---

## 服务管理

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

- `TimeoutStopSec` 安装脚本写 45 秒，必须大于任务 drain 20 秒 + HTTP 退出时间；
- Ctrl+C / SIGTERM / 服务 Stop 都会走优雅关闭：drain + 15 秒 HTTP shutdown；
- macOS pkg 安装到 `/usr/local/bin/maclawsrv`，launchd label `com.rapidai.maclaw.srv`，日志 `/Library/Logs/MaClawSrv`。

日常更新只替换二进制并 `systemctl restart maclawsrv.service`，不要运行会重写 `start.sh` 和 systemd 单元的部署脚本。

---

## 常见错误

| 症状 | 排查方向 |
| --- | --- |
| `401 / 403` 用户接口 | 检查 `Authorization: Bearer <token>`、token 是否过期；重新用 `api_key/api_secret` 换 token |
| `401 / 403` 管理接口 | 检查 `X-MaClaw-Admin-Secret` 或 owner/operator 登录态 |
| `config_validation.issues` | 按返回问题修正配置；先用 `POST /api/v1/config/validate` |
| 模型调用失败 | 检查 `maclaw_llm_url`、`maclaw_llm_key`、`maclaw_llm_model`、`maclaw_llm_protocol` 与网络/代理 |
| 没有 bash / SSH 工具 | 看 `GET .../capabilities`，本地 bash 默认关闭 |
| 消息发出后没有结果 | 轮询 `runs/{runId}` 与 `sessions/{sessionId}/messages`，或订阅 SSE |
| SSE 中断 | 使用 `Last-Event-ID` 续传；收到 `done` 后再拉 messages |
| 长消息超时 | nginx `proxy_read_timeout` / `proxy_send_timeout` 设为 `1800s`，并与服务端写截止时间一致 |
| 知识图片搜不到 | 需要共享多模态编码器；当前不支持图片到图片检索 |
| 启动即退出 | 检查 `MACLAW_ADMIN_SECRET` ≥24、`MACLAW_TOKEN_SECRET` ≥32，且不是开发默认值 |
| 非 loopback 访问被拒 | 配置 TLS，或显式 `MACLAW_ALLOW_INSECURE_HTTP=true`（不推荐） |
| `/readyz` 503 | 数据目录不可写，检查 `MACLAW_DATA_ROOT` 权限 |

---

## 日志与诊断包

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

管理后台还提供日志源列表、最近错误、搜索、tail、download、rotate，以及运行时 `goroutines` / `profiles` / `gc`。详见 [管理后台](admin.md#审计日志与诊断) 与 [配置详解](configuration.md#服务级环境变量)。

---

## 安全提醒

- 诊断包已脱敏，但仍要检查是否含业务数据；
- 不要把 `/openapi.json` 中的示例密钥当作真实配置；
- 轮换 `api_secret` 后同步更新调用方；
- 生产环境不要开启 `MACLAW_ALLOW_INSECURE_HTTP`；
- Agent 的本地 bash、SSH 与桌面发布都需要显式授权，不要长期放宽。

---

## 源码依据

- [MaClawSrv/README.md](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/MaClawSrv/README.md)
- [MaClawSrv/http_routes_ops.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/MaClawSrv/http_routes_ops.go)
- [docs/bot-message-timeout-ops-zh.md](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/docs/bot-message-timeout-ops-zh.md)
- [docs/desktop-gui-v2.md](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/docs/desktop-gui-v2.md)
