<!-- compat-anchors -->
<a id="maclawsrv-配置详解"></a>

# MaClawSrv тохиргооны дэлгэрэнгүй

<!-- i18n-switcher -->
> **语言 / Language / 語言 / Хэл:** [简体中文](../../../zh-CN/docs/maclawsrv/configuration.md) · [English](../../../en/docs/maclawsrv/configuration.md) · [繁體中文](../../../zh-TW/docs/maclawsrv/configuration.md) · [Монгол](configuration.md)


[Нүүр хуудас руу буцах](../../README.md) · [MaClawSrv тойм](index.md) · [5 минутын холболт](getting-started.md) · [Удирдлагын самбар](admin.md)

MaClawSrv хоёр түвшний тохиргоотой:

- **Үйлчилгээний түвшний тохиргоо**: орчны хувьсагч, ажиллуулагч тохируулна;
- **Хэрэглэгчийн тохиргоо**: `/api/v1/config`-ээр уншиж бичнэ, хэрэглэгчийн түвшинд хуваалцагдсан нөөц юм.

---

<a id="数据目录与布局"></a>

## Өгөгдлийн лавлах ба зохион байгуулалт

Үйлчилгээний өгөгдлийн үндсийг `MACLAW_DATA_ROOT` зааж өгнө, анхдагчаар `~/.maclaw_srv`.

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

> README-д дурдсан `state/store.json` нь шилжүүлгийн өмнөх нийцтэй зохион байгуулалт; одоогийн анхдагч store backend `sqlite` бөгөөд шинэ сан хуучин `store.json`-ийг импортолно.

---

<a id="服务级环境变量"></a>

## Үйлчилгээний түвшний орчны хувьсагчууд

| Хувьсагч | Анхдагч утга | Тайлбар |
| --- | --- | --- |
| `MACLAW_HTTP_ADDR` | `127.0.0.1:18080` | Сонсож байгаа хаяг |
| `MACLAW_DATA_ROOT` | `~/.maclaw_srv` | Өгөгдлийн үндсэн лавлах |
| `MACLAW_ADMIN_SECRET` | Байхгүй, **заавал** | Удирдлагын интерфейсийн root secret, дор хаяж 24 тэмдэгт |
| `MACLAW_TOKEN_SECRET` | Байхгүй, **заавал** | Хэрэглэгчийн token гарын үсэглэх түлхүүр, дор хаяж 32 тэмдэгт |
| `MACLAW_CREDENTIAL_PEPPER` | Хоосон | Тохируулсан бол дор хаяж 16 тэмдэгт |
| `MACLAW_ADMIN_SETUP_TOKEN` | Хоосон | Зөвхөн анхны owner үүсгэхэд; Admin Secret биш |
| `MACLAW_ALLOW_INSECURE_HTTP` | `false` | Loopback бишээс ил текст HTTP асах шилжүүлэгч |
| `MACLAW_TLS_CERT_FILE` / `MACLAW_TLS_KEY_FILE` | Хоосон | TLS гэрчилгээ ба хувийн түлхүүр |
| `MACLAW_ENABLE_SCHEDULER` | `false` | Энгийн хуваарьт даалгаврын ерөнхий шилжүүлэгч |
| `MACLAW_ADMIN_WEB_DEFAULT_LOCALE` | `zh-CN` | Удирдлагын самбарын анхдагч хэл; `en-US` сонгож болно |
| `MACLAW_SANDBOX_MODE` | `auto` | `landlock` / `bwrap` / `nsjail` / `none` |
| `MACLAW_SANDBOX_STRICT` | `false` | Хатуу sandbox |
| `MACLAW_SANDBOX_INSTALL_POLICY` | `suggest` | Суулгах бодлого |
| `MACLAW_SANDBOX_REPORT_RETENTION` | `20` | Тайлан хадгалах тоо |
| `MACLAW_LOG_FILE` | `<dataRoot>/logs/maclaw_srv.log` | Бүртгэлийн файл |
| `MACLAW_RUNTIME_RATE_LIMIT_RATE` | Тохируулаагүй (унтраалттай) | tokens/s хязгаарлалт |
| `MACLAW_RUNTIME_RATE_LIMIT_BURST` | Тохиргооноос хамаарна | Тэсрэлтийн квот |
| `MACLAW_RUNTIME_RATE_LIMIT_TENANT_LIMIT` | `1024` | Түрээслэгчийн түвшний хязгаарлалт |
| `MACLAW_HUB_URL` | Хоосон | Загвар татах тольтой холбоотой |
| `MACLAW_DISABLE_MODEL_DOWNLOADS` | Хоосон | Загвар таталтыг унтраах |
| `MACLAW_EMBEDDING_MODEL_PATH` / `_DISABLED` | Хоосон | Embedding загвар |
| `MACLAW_MODEL_MIRROR_URLS` | Хоосон | Загварын толийн эх сурвалж |
| `MACLAW_MODEL_SERVICE_SOCKET` / `_TIMEOUT_SEC` / `MACLAW_MODEL_IDLE_UNLOAD_SEC` | Тохиргооноос хамаарна | Локал `model-serve` |
| `MACLAW_KNOWLEDGE_MAX_FILE_SIZE` | Тохиргооноос хамаарна | Мэдлэгийн файлын хэмжээний дээд хязгаар |

> Аюулгүй байдлын хувьсагчуудад хөгжүүлэлтийн анхдагч утга ашиглаж болохгүй; байршуулалтын скрипт санамсаргүй түлхүүр үүсгэж `.env` (эрх 600) дээр бичнэ.

---

<a id="用户配置用户级共享"></a>

## Хэрэглэгчийн тохиргоо (хэрэглэгчийн түвшинд хуваалцагдсан)

`/api/v1/config/schema`-аар бүтэн schema-г авна (`schema_version=maclaw.app-config/v1`). Түгээмэл түлхүүрүүд:

| Түлхүүр | Хэрэглээ |
| --- | --- |
| `maclaw_llm_url` / `maclaw_llm_key` / `maclaw_llm_model` | Дээд загварын URL, түлхүүр, загварын нэр |
| `maclaw_llm_protocol` | Дээд протокол, жишээ нь `openai` / `anthropic` |
| `maclaw_llm_context_length` / `maclaw_llm_timeout_sec` | Контекстийн урт ба timeout |
| `maclaw_llm_providers` / `maclaw_llm_current_provider` | Олон үйлчилгээ үзүүлэгч ба одоогийн сонголт |
| `maclaw_agent_max_iterations` / `subagent_concurrency` | Agent давталт ба зэрэгцээ |
| `web_search_providers` | Интернэт хайлтын үйлчилгээ үзүүлэгч |
| `default_proxy_*` | Прокси тохиргоо |
| `mcp_servers` / `local_mcp_servers` / `ssh_hosts` | MCP болон SSH хост |
| `skill_hub_urls` | Ур чадварын зах зээлийн хаяг |
| `vector_search_enabled` | Вектор хайлт, анхдагчаар асаалттай |
| `asr_enabled` / `tts_enabled` / `tts_voice_id` | Дуу таних ба синтез |
| `knowledge_vision_llm` | Мэдлэгийн сангийн харааны загвар |
| `model_routes` | Загварын маршрутизаци |
| `daily_llm_budget_usd` | Өдрийн төсөв |
| `moa` | MoA наалдамхай урьдчилж тохируулсан утга |
| `language` / `ui_mode` | Хэл ба интерфейсийн горим |
| `security_policy_mode` | Аюулгүй байдлын бодлогын горим |
| `semantic_tool_scope_routing` | Семантик хэрэгслийн хүрээний маршрутизаци |

Анхдагч утгыг schema баримтална; эх кодод илэрхий асаалттай байгаа нь `vector_search_enabled`, `asr_enabled`, `tts_enabled`, `ocr_enabled`, `knowledge_auto_recall_enabled`, `computer_use_enabled`, `shared_agent_loop_enabled`. OCR түвшин анхдагчаар `small`.

---

<a id="token-与凭证"></a>

## Токен ба итгэмжлэл

- Хэрэглэгчийн итгэмжлэлийг удирдлагын API-гаар үүсгэх бөгөөд `api_key` / `api_secret` агуулна;
- `api_secret` зөвхөн үүсгэх хариултад нэг удаа буцаана; нэн даруй хадгална уу;
- rotate-secret / rotate-key, `expires_at` тохируулахыг дэмжинэ;
- `status/expired/expiring` гэсэн утгаар шүүх боломжтой; хугацаа дуусах анхааруулгын цонх анхдагчаар 7 хоног, хамгийн ихдээ 365 хоног;
- Хэрэглэгчийн token TTL 12 цаг; Web access token гулсагч 15 минут, launch token 2 минут.

---

<a id="数据库与依赖"></a>

## Өгөгдлийн сан ба хамаарал

- SQLite (`modernc.org/sqlite`), Redis хамааралгүй;
- Олдсон өгөгдлийн сангууд: `admin_state.db`, `runtime_rate_limit.db`, `knowledge/knowledge.db`, `coding_runtime.db`;
- Бусад төлөвийн файлууд: `scheduled_tasks.json`, `desktop-bot-specs.json`, `database_audit.jsonl`, `skill_source_control.json` гэх мэт.

---

<a id="部署脚本相关变量"></a>

## Байршуулалтын скрипттэй холбоотой хувьсагчууд

`deploy_maclawsrv.cmd [hub|mypapers|maclaw]` дараахыг дарж бичих боломжтой:

| Хувьсагч | Тайлбар |
| --- | --- |
| `REMOTE_HOST` / `REMOTE_PORT` / `REMOTE_USER` / `REMOTE_PASS` / `HOSTKEY` | Зорилтот хост |
| `MACLAWSRV_DEPLOY_DIR` | Байршуулалтын лавлах, анхдагчаар `/data/soft/maclaw_srv` |
| `MACLAWSRV_BIND_ADDR` | Анхдагчаар `:18080` |
| `MACLAW_ALLOW_INSECURE_HTTP` | Скрипт анхдагчаар true байж болно; үйлдвэрлэлд false + TLS санал болгоно |
| `MACLAW_ENABLE_SCHEDULER` | Хуваарьлагч асах эсэх |
| `MACLAW_ADMIN_WEB_DEFAULT_LOCALE` | Самбарын хэл |

Скрипт `maclawsrv.service` systemd үйлчилгээг бүртгэнэ (`Restart=always`, `RestartSec=3`); systemd байхгүй бол `start.sh` руу буцна.

---

<a id="源码依据"></a>

## Эх кодын үндэс

- [MaClawSrv/main.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/MaClawSrv/main.go)
- [MaClawSrv/admin_service_config.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/MaClawSrv/admin_service_config.go)
- [corelib/config/app_config_schema.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/corelib/config/app_config_schema.go)
- [deploy_maclawsrv.cmd](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/deploy_maclawsrv.cmd)
