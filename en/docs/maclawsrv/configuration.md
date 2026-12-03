<!-- compat-anchors -->
<a id="maclawsrv-配置详解"></a>

# MaClawSrv Configuration in Detail

<!-- i18n-switcher -->
> **语言 / Language / 語言 / Хэл:** [简体中文](../../../zh-CN/docs/maclawsrv/configuration.md) · [English](configuration.md) · [繁體中文](../../../zh-TW/docs/maclawsrv/configuration.md) · [Монгол](../../../mn-Cyrl/docs/maclawsrv/configuration.md)


[Back to home](../../README.md) · [MaClawSrv overview](index.md) · [Get started in 5 minutes](getting-started.md) · [Admin console](admin.md)

MaClawSrv has two configuration layers:

- **Service-level configuration**: environment variables, set by operators;
- **User configuration**: read/written through `/api/v1/config`, a user-level shared resource.

---

<a id="数据目录与布局"></a>

## Data directory and layout

The service data root is specified by `MACLAW_DATA_ROOT` and defaults to `~/.maclaw_srv`.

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

> The `state/store.json` mentioned in the README is the pre-migration compatibility layout; the current default store backend is `sqlite`, and new databases import the old `store.json`.

---

<a id="服务级环境变量"></a>

## Service-level environment variables

| Variable | Default | Description |
| --- | --- | --- |
| `MACLAW_HTTP_ADDR` | `127.0.0.1:18080` | Listening address |
| `MACLAW_DATA_ROOT` | `~/.maclaw_srv` | Data root directory |
| `MACLAW_ADMIN_SECRET` | None, **required** | Root secret for admin endpoints, at least 24 characters |
| `MACLAW_TOKEN_SECRET` | None, **required** | Signing key for user tokens, at least 32 characters |
| `MACLAW_CREDENTIAL_PEPPER` | Empty | At least 16 characters if set |
| `MACLAW_ADMIN_SETUP_TOKEN` | Empty | Only used to create the initial owner; not the Admin Secret |
| `MACLAW_ALLOW_INSECURE_HTTP` | `false` | Toggle for plaintext HTTP on non-loopback addresses |
| `MACLAW_TLS_CERT_FILE` / `MACLAW_TLS_KEY_FILE` | Empty | TLS certificate and private key |
| `MACLAW_ENABLE_SCHEDULER` | `false` | Master switch for regular scheduled tasks |
| `MACLAW_ADMIN_WEB_DEFAULT_LOCALE` | `zh-CN` | Default language of the admin console; `en-US` is also available |
| `MACLAW_SANDBOX_MODE` | `auto` | `landlock` / `bwrap` / `nsjail` / `none` |
| `MACLAW_SANDBOX_STRICT` | `false` | Strict sandbox |
| `MACLAW_SANDBOX_INSTALL_POLICY` | `suggest` | Installation policy |
| `MACLAW_SANDBOX_REPORT_RETENTION` | `20` | Number of reports retained |
| `MACLAW_LOG_FILE` | `<dataRoot>/logs/maclaw_srv.log` | Log file |
| `MACLAW_RUNTIME_RATE_LIMIT_RATE` | Not set (disabled) | Rate limit in tokens/s |
| `MACLAW_RUNTIME_RATE_LIMIT_BURST` | Depends on configuration | Burst allowance |
| `MACLAW_RUNTIME_RATE_LIMIT_TENANT_LIMIT` | `1024` | Tenant-level rate limit |
| `MACLAW_HUB_URL` | Empty | Related to model download mirrors |
| `MACLAW_DISABLE_MODEL_DOWNLOADS` | Empty | Disable model downloads |
| `MACLAW_EMBEDDING_MODEL_PATH` / `_DISABLED` | Empty | Embedding model |
| `MACLAW_MODEL_MIRROR_URLS` | Empty | Model mirror sources |
| `MACLAW_MODEL_SERVICE_SOCKET` / `_TIMEOUT_SEC` / `MACLAW_MODEL_IDLE_UNLOAD_SEC` | Depends on configuration | Local `model-serve` |
| `MACLAW_KNOWLEDGE_MAX_FILE_SIZE` | Depends on configuration | Maximum knowledge file size |

> Never use development defaults for security variables; deployment scripts generate random secrets and write them to `.env` (mode 600).

---

<a id="用户配置用户级共享"></a>

## User configuration (user-level shared)

Get the full schema through `/api/v1/config/schema` (`schema_version=maclaw.app-config/v1`). Common keys:

| Key | Purpose |
| --- | --- |
| `maclaw_llm_url` / `maclaw_llm_key` / `maclaw_llm_model` | Upstream model URL, key and model name |
| `maclaw_llm_protocol` | Upstream protocol, e.g. `openai` / `anthropic` |
| `maclaw_llm_context_length` / `maclaw_llm_timeout_sec` | Context length and timeout |
| `maclaw_llm_providers` / `maclaw_llm_current_provider` | Multiple providers and the current selection |
| `maclaw_agent_max_iterations` / `subagent_concurrency` | Agent iterations and concurrency |
| `web_search_providers` | Web search providers |
| `default_proxy_*` | Proxy configuration |
| `mcp_servers` / `local_mcp_servers` / `ssh_hosts` | MCP and SSH hosts |
| `skill_hub_urls` | Skill marketplace addresses |
| `vector_search_enabled` | Vector search, on by default |
| `asr_enabled` / `tts_enabled` / `tts_voice_id` | Speech recognition and synthesis |
| `knowledge_vision_llm` | Knowledge base vision model |
| `model_routes` | Model routing |
| `daily_llm_budget_usd` | Daily budget |
| `moa` | MoA sticky preset |
| `language` / `ui_mode` | Language and UI mode |
| `security_policy_mode` | Security policy mode |
| `semantic_tool_scope_routing` | Semantic tool scope routing |

Defaults are defined by the schema; the source explicitly enables `vector_search_enabled`, `asr_enabled`, `tts_enabled`, `ocr_enabled`, `knowledge_auto_recall_enabled`, `computer_use_enabled` and `shared_agent_loop_enabled` by default. The OCR tier defaults to `small`.

---

<a id="token-与凭证"></a>

## Tokens and credentials

- User credentials are created through the admin API and include `api_key` / `api_secret`;
- `api_secret` is returned only once in the creation response—save it immediately;
- Supports rotate-secret / rotate-key and setting `expires_at`;
- You can filter by `status/expired/expiring`; the expiration alert window defaults to 7 days and can be up to 365 days;
- User tokens have a 12-hour TTL; web access tokens have a 15-minute sliding validity and launch tokens last 2 minutes.

---

<a id="数据库与依赖"></a>

## Database and dependencies

- SQLite (`modernc.org/sqlite`), with no Redis dependency;
- Databases in use: `admin_state.db`, `runtime_rate_limit.db`, `knowledge/knowledge.db` and `coding_runtime.db`;
- Other state files: `scheduled_tasks.json`, `desktop-bot-specs.json`, `database_audit.jsonl`, `skill_source_control.json`, etc.

---

<a id="部署脚本相关变量"></a>

## Deployment-script variables

`deploy_maclawsrv.cmd [hub|mypapers|maclaw]` can override:

| Variable | Description |
| --- | --- |
| `REMOTE_HOST` / `REMOTE_PORT` / `REMOTE_USER` / `REMOTE_PASS` / `HOSTKEY` | Target host |
| `MACLAWSRV_DEPLOY_DIR` | Deployment directory, default `/data/soft/maclaw_srv` |
| `MACLAWSRV_BIND_ADDR` | Default `:18080` |
| `MACLAW_ALLOW_INSECURE_HTTP` | The script may default to true; use false + TLS in production |
| `MACLAW_ENABLE_SCHEDULER` | Whether to enable the scheduler |
| `MACLAW_ADMIN_WEB_DEFAULT_LOCALE` | Admin console language |

The script registers the systemd service `maclawsrv.service` (`Restart=always`, `RestartSec=3`) and falls back to `start.sh` when systemd is unavailable.

---

<a id="源码依据"></a>

## Source basis

- [MaClawSrv/main.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/MaClawSrv/main.go)
- [MaClawSrv/admin_service_config.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/MaClawSrv/admin_service_config.go)
- [corelib/config/app_config_schema.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/corelib/config/app_config_schema.go)
- [deploy_maclawsrv.cmd](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/deploy_maclawsrv.cmd)
