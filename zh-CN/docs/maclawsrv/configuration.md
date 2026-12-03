# MaClawSrv 配置详解

<!-- i18n-switcher -->
> **语言 / Language / 語言 / Хэл:** [简体中文](configuration.md) · [English](../../../en/docs/maclawsrv/configuration.md) · [繁體中文](../../../zh-TW/docs/maclawsrv/configuration.md) · [Монгол](../../../mn-Cyrl/docs/maclawsrv/configuration.md)


[返回首页](../../README.md) · [MaClawSrv 总览](index.md) · [5 分钟接入](getting-started.md) · [管理后台](admin.md)

MaClawSrv 有两层配置：

- **服务级配置**：环境变量，由运维设置；
- **用户配置**：通过 `/api/v1/config` 读写，属于 user 级共享资源。

---

## 数据目录与布局

服务数据根由 `MACLAW_DATA_ROOT` 指定，默认 `~/.maclaw_srv`。

```text
<dataRoot>/
  state/                         # 状态与兼容文件
  admin_state.db                 # 管理端状态（SQLite, WAL）
  runtime_rate_limit.db          # 共享限流状态
  tenants/<tenantId>/users/<userId>/
    data/config.json
    config/app_config.json
    instances/<instanceId>/bootstrap.json
    workspace/
  knowledge/knowledge.db
  coding_runtime.db
  logs/maclaw_srv.log
```

> README 中提到的 `state/store.json` 是迁移前的兼容布局；当前默认 store backend 是 `sqlite`，新库会导入旧的 `store.json`。

---

## 服务级环境变量

| 变量 | 默认值 | 说明 |
| --- | --- | --- |
| `MACLAW_HTTP_ADDR` | `127.0.0.1:18080` | 监听地址 |
| `MACLAW_DATA_ROOT` | `~/.maclaw_srv` | 数据根目录 |
| `MACLAW_ADMIN_SECRET` | 无，**必填** | 管理接口 root secret，至少 24 字符 |
| `MACLAW_TOKEN_SECRET` | 无，**必填** | 用户 token 签名密钥，至少 32 字符 |
| `MACLAW_CREDENTIAL_PEPPER` | 空 | 如设置至少 16 字符 |
| `MACLAW_ADMIN_SETUP_TOKEN` | 空 | 仅首次创建 owner 使用，不是 Admin Secret |
| `MACLAW_ALLOW_INSECURE_HTTP` | `false` | 非 loopback 明文 HTTP 开关 |
| `MACLAW_TLS_CERT_FILE` / `MACLAW_TLS_KEY_FILE` | 空 | TLS 证书与私钥 |
| `MACLAW_ENABLE_SCHEDULER` | `false` | 普通定时任务总开关 |
| `MACLAW_ADMIN_WEB_DEFAULT_LOCALE` | `zh-CN` | 管理后台默认语言，可选 `en-US` |
| `MACLAW_SANDBOX_MODE` | `auto` | `landlock` / `bwrap` / `nsjail` / `none` |
| `MACLAW_SANDBOX_STRICT` | `false` | 严格沙箱 |
| `MACLAW_SANDBOX_INSTALL_POLICY` | `suggest` | 安装策略 |
| `MACLAW_SANDBOX_REPORT_RETENTION` | `20` | 报告保留数量 |
| `MACLAW_LOG_FILE` | `<dataRoot>/logs/maclaw_srv.log` | 日志文件 |
| `MACLAW_RUNTIME_RATE_LIMIT_RATE` | 未设置（关闭） | tokens/s 限流 |
| `MACLAW_RUNTIME_RATE_LIMIT_BURST` | 随配置 | 突发额度 |
| `MACLAW_RUNTIME_RATE_LIMIT_TENANT_LIMIT` | `1024` | 租户级限流 |
| `MACLAW_HUB_URL` | 空 | 模型下载镜像相关 |
| `MACLAW_DISABLE_MODEL_DOWNLOADS` | 空 | 禁用模型下载 |
| `MACLAW_EMBEDDING_MODEL_PATH` / `_DISABLED` | 空 | 嵌入模型 |
| `MACLAW_MODEL_MIRROR_URLS` | 空 | 模型镜像源 |
| `MACLAW_MODEL_SERVICE_SOCKET` / `_TIMEOUT_SEC` / `MACLAW_MODEL_IDLE_UNLOAD_SEC` | 随配置 | 本地 `model-serve` |
| `MACLAW_KNOWLEDGE_MAX_FILE_SIZE` | 随配置 | 知识文件大小上限 |

> 安全变量禁止使用开发默认值；部署脚本会生成随机密钥写入 `.env`（权限 600）。

---

## 用户配置（用户级共享）

通过 `/api/v1/config/schema` 获取完整 schema（`schema_version=maclaw.app-config/v1`）。常用键：

| 键 | 用途 |
| --- | --- |
| `maclaw_llm_url` / `maclaw_llm_key` / `maclaw_llm_model` | 上游模型 URL、密钥、模型名 |
| `maclaw_llm_protocol` | 上游协议，如 `openai` / `anthropic` |
| `maclaw_llm_context_length` / `maclaw_llm_timeout_sec` | 上下文长度与超时 |
| `maclaw_llm_providers` / `maclaw_llm_current_provider` | 多服务商与当前选择 |
| `maclaw_agent_max_iterations` / `subagent_concurrency` | Agent 迭代与并发 |
| `web_search_providers` | 联网搜索提供方 |
| `default_proxy_*` | 代理配置 |
| `mcp_servers` / `local_mcp_servers` / `ssh_hosts` | MCP 与 SSH 主机 |
| `skill_hub_urls` | 技能市场地址 |
| `vector_search_enabled` | 向量检索，默认开 |
| `asr_enabled` / `tts_enabled` / `tts_voice_id` | 语音识别与合成 |
| `knowledge_vision_llm` | 知识库视觉模型 |
| `model_routes` | 模型路由 |
| `daily_llm_budget_usd` | 每日预算 |
| `moa` | MoA 粘性预设 |
| `language` / `ui_mode` | 语言与界面模式 |
| `security_policy_mode` | 安全策略模式 |
| `semantic_tool_scope_routing` | 语义工具范围路由 |

默认值以 schema 为准；源码中明确默认开启的包括 `vector_search_enabled`、`asr_enabled`、`tts_enabled`、`ocr_enabled`、`knowledge_auto_recall_enabled`、`computer_use_enabled`、`shared_agent_loop_enabled`。OCR 档位默认 `small`。

---

## Token 与凭证

- 用户凭证通过管理 API 创建，包含 `api_key` / `api_secret`；
- `api_secret` 只在创建响应返回一次，请立即保存；
- 支持 rotate-secret / rotate-key、设置 `expires_at`；
- 可按 `status/expired/expiring` 过滤，到期告警窗口默认 7 天、最大 365 天；
- 用户 token TTL 12 小时；Web access token 滑动 15 分钟，launch token 2 分钟。

---

## 数据库与依赖

- SQLite（`modernc.org/sqlite`），无 Redis 依赖；
- 已见数据库：`admin_state.db`、`runtime_rate_limit.db`、`knowledge/knowledge.db`、`coding_runtime.db`；
- 其他状态文件：`scheduled_tasks.json`、`desktop-bot-specs.json`、`database_audit.jsonl`、`skill_source_control.json` 等。

---

## 部署脚本相关变量

`deploy_maclawsrv.cmd [hub|mypapers|maclaw]` 可覆盖：

| 变量 | 说明 |
| --- | --- |
| `REMOTE_HOST` / `REMOTE_PORT` / `REMOTE_USER` / `REMOTE_PASS` / `HOSTKEY` | 目标主机 |
| `MACLAWSRV_DEPLOY_DIR` | 部署目录，默认 `/data/soft/maclaw_srv` |
| `MACLAWSRV_BIND_ADDR` | 默认 `:18080` |
| `MACLAW_ALLOW_INSECURE_HTTP` | 脚本默认可能为 true，生产建议 false + TLS |
| `MACLAW_ENABLE_SCHEDULER` | 是否启用调度器 |
| `MACLAW_ADMIN_WEB_DEFAULT_LOCALE` | 后台语言 |

脚本会注册 systemd 服务 `maclawsrv.service`（`Restart=always`、`RestartSec=3`），无 systemd 时回退 `start.sh`。

---

## 源码依据

- [MaClawSrv/main.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/MaClawSrv/main.go)
- [MaClawSrv/admin_service_config.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/MaClawSrv/admin_service_config.go)
- [corelib/config/app_config_schema.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/corelib/config/app_config_schema.go)
- [deploy_maclawsrv.cmd](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/deploy_maclawsrv.cmd)
