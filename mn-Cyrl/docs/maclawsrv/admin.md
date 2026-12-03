<!-- compat-anchors -->
<a id="maclawsrv-管理后台管理员"></a>

# MaClawSrv удирдлагын самбар (админ)

<!-- i18n-switcher -->
> **语言 / Language / 語言 / Хэл:** [简体中文](../../../zh-CN/docs/maclawsrv/admin.md) · [English](../../../en/docs/maclawsrv/admin.md) · [繁體中文](../../../zh-TW/docs/maclawsrv/admin.md) · [Монгол](admin.md)


[Нүүр хуудас руу буцах](../../README.md) · [MaClawSrv тойм](index.md) · [Тохиргооны дэлгэрэнгүй](configuration.md) · [Алдаа засах](troubleshooting.md)

> **Админ / Ажиллуулагчийн хэсэг.** Энэ нийтлэл `<үйлчилгээний хаяг>/admin` болон `/api/v1/admin/*`-д харгалзана.

---

<a id="首次初始化与登录"></a>

## Анхны тохиргоо ба нэвтрэлт

1. Төлөвийг асуух: `GET /api/v1/admin/bootstrap/status`;
2. Анхны тохиргоо: `POST /api/v1/admin/bootstrap/initialize`;
   - `role=owner` данс үүсгэх;
   - Нууц үг дор хаяж 10 тэмдэгт, bcrypt хадгалалттай;
   - `MACLAW_ADMIN_SETUP_TOKEN` тохируулсан бол эхлүүлэхэд заавал өгөх шаардлагатай;
3. Нэвтрэх аргууд:
   - owner / operator дансны нууц үг: `POST /api/v1/admin/auth/login`;
   - эсвэл хүсэлтийн толгой `X-MaClaw-Admin-Secret: <MACLAW_ADMIN_SECRET>` (root secret, автоматжуулалт болон онцгой тохиолдолд, хэрэглэгчийн нууц үг биш).

`reveal-admin-secret` нь owner сессээс нууц үгээ дахин оруулахыг шаардаж, аудит бүртгэнэ.

---

<a id="web-管理后台栏目"></a>

## Web удирдлагын самбарын хэсгүүд

`overview`, `sandbox`, `logs`, `config`, `clientConfig`, `aiModels`, `tenants`, `accounts`, `knowledge`, `database`, `ops`.

| Хэсэг | Түгээмэл үйлдэл |
| --- | --- |
| **overview** | Тойм, Dashboard, Insights, анхааруулга |
| **tenants / accounts** | Түрээслэгч болон хэрэглэгчийн CRUD, түр зогсоох/сэргээх, устгах шалгалт, архивлах төлөвлөгөө |
| **config / clientConfig / aiModels** | Үйлчилгээний тохиргоо, клиентийн тохиргоо, AI загвар |
| **knowledge / database** | Мэдлэгийн сан, өгөгдлийн сангийн зөвшөөрөл ба аудит |
| **sandbox** | Sandbox горим, суулгах бодлого, тайлан |
| **logs / ops** | Бүртгэл хайх/tail/download/ээлжлүүлэх, гүйцэтгэлийн төлөв, дэмжлэгийн багц, хуваарьт даалгавар |

---

<a id="租户用户与凭证"></a>

## Түрээслэгч, хэрэглэгч ба итгэмжлэл

<a id="租户与用户"></a>

### Түрээслэгч ба хэрэглэгч

- Түрээслэгч үүсгэх, төлөв болон хамаарлыг тохируулах;
- Түрээслэгчийн доор хэрэглэгч үүсгэх;
- Хэрэглэгч түр зогсоох/сэргээх;
- Устгахын өмнө delete-check хийх, retire-plan харах;
- Удирдлагын өгөгдөл экспорт/импортлох.

<a id="凭证"></a>

### Итгэмжлэл

- Сервер `api_key` / `api_secret` үүсгэнэ;
- `api_secret` зөвхөн үүсгэх үед бүтнээр харагдана;
- rotate-secret / rotate-key дэмжинэ;
- `expires_at` тохируулж, төлөвөөр шүүх боломжтой;
- Хугацаа дуусах анхааруулга анхдагчаар 7 хоног, хамгийн ихдээ 365 хоног.

> Итгэмжлэл хэрэглэгчид хамаарна, Instance-д биш. Солисны дараа бүх дуудагчийг синк хийхээ битгий мартаарай.

---

<a id="审计日志与诊断"></a>

## Аудит, бүртгэл ба оношлогоо

| Функц | Цэг / байршил |
| --- | --- |
| Аудитын үйл явдал | `GET /api/v1/admin/audit-events`, `resource_id`, `actor_type`, `since/until` дэмжинэ |
| Бүртгэлийн эх сурвалж ба хайлт | `/api/v1/admin/logs/*` |
| Дэмжлэгийн багц | `GET /api/v1/admin/support-bundle?download=true` (далдласан) |
| Бэлэн байдлын шалгалт | `GET /api/v1/admin/system/readiness` |
| Гүйцэтгэлийн оношлогоо | `/api/v1/admin/runtime/status|goroutines|profiles/{name}|gc` |
| Метрик | `GET /metrics` |
| Хуваарьт даалгавар | `/api/v1/admin/scheduler/tasks` CRUD + trigger / pause / resume |

Командын мөр ширээний үйл явдлыг зөвхөн уншина:

```sh
maclawsrv runs list
maclawsrv runs tail
maclawsrv runs failures
maclawsrv runs find <关键词>
```

---

<a id="沙箱与审批"></a>

## Sandbox ба зөвшөөрөл

- Sandbox горим: `landlock` / `bwrap` / `nsjail` / `none`, анхдагчаар `auto`;
- Локал bash анхдагчаар унтраалттай, `trusted-single-user` нөхцөл шаардана;
- SSH / SSH файл дамжуулалтыг илэрхий асаах шаардлагатай;
- Өгөгдлийн санд бичих зөвшөөрөл: `POST /api/v1/admin/database/approvals`, нэг удаагийн, хурууны хээтэй холбогдсон, зөвхөн owner;
- MCP / Skill динамик чадвар нийтлэхэд owner ба `confirm=true` шаардлагатай;
- Ширээ нийтлэхэд мессеж дотор илэрхий урьдчилсан зөвшөөрөл шаардлагатай, үгүй бол `request_takeover` буцаана.

---

<a id="能力管理"></a>

## Чадварын удирдлага

| Чадвар | Удирдах агуулга |
| --- | --- |
| Skill | Хайх, суулгах, импорт/экспорт, баталгаажуулах, сайжруулах, байршуулах, устгах; хүрээ global / tenant / user |
| MCP | Server CRUD, start/stop, эрүүл мэнд шалгах, хэрэгслийн жагсаалт; асинхрон үйлдэлд `async=true` + `Idempotency-Key` |
| Мэдлэг | Импорт, хайлт, экспорт, хандалтын хүрээ; байгууллагын мэдлэгийн санг Hub-оос синк хийх боломжтой |
| IM / Төхөөрөмж | WeChat/QQ Bot QR холболт, төлөв/дахин асаалт, IM аудит ба CSV экспорт, төхөөрөмж хослуулах |
| Үүлэн Agent | `/api/v1/cloud-agents/{id}` CRUD/control/stop/resume/llm/git |
| Платформын интерфейс | `/api/platform/*`: виртуал ажилтан, source-user assistant жишээ/мэдлэг/тохиргооны холбоос, синк даалгавар |

Асинхрон даалгавар: `GET /api/v1/jobs`, `GET /api/v1/jobs/{jobId}`, `POST .../cancel`, `DELETE ...`.

---

<a id="api-分组速查"></a>

## API бүлгийн товч лавлалт

| Бүлэг | Цэгийн жишээ |
| --- | --- |
| Систем | `/health`, `/livez`, `/readyz`, `/version`, `/metrics`, `/openapi.json` |
| Баталгаажуулалт | `/api/v1/auth/token`, `/api/v1/me` |
| Хэрэглэгчийн тохиргоо | `/api/v1/config/schema`, `/api/v1/config` |
| Runtime | `/api/v1/instances/*`, `sessions/*`, `messages`, `runs/*` |
| Чадвар | `/api/v1/skills/*`, `/api/v1/mcp/*` |
| Удирдлага | `/api/v1/admin/*` |
| Платформ | `/api/platform/*`, `/api/v1/cloud-agents/*` |
| Gateway | `/api/im-gateway/v1/*`, `/api/device-gateway/v1/*` |

---

<a id="已知缺口不要当作现有功能"></a>

## Мэдэгдэж буй дутагдлууд (одоо байгаа функц гэж үзэж болохгүй)

Эх кодын баримт бичигт дараахыг төлөвлөгөөнд байгаа гэж тодорхой жагсаасан: бүрэн API key дахин илгээх/хугацаа дуусах бодлого, үйлчилгээний түвшний webhook/үйл явдлын захиалга (одоогоор зөвхөн run SSE байна), илүү баялаг метрик/анхааруулгын самбар, идэвхтэй/квот хэтэрсэн/идэвхгүй түрээслэгчийн шинжилгээ, зөөлөн устгалт/хаягдал сав, орчин хоорондын шилжүүлэг. Мэдлэгийн сангийн **зураг-зураг хайлт** нь нийтлэг мультимодал кодер тохируулахаас өмнө ажиллахгүй.

Дэлгэрэнгүйг [Эх кодын үндэс / Баримт бичгийн хүрээ](../common/source-and-status.md)-ээс үзнэ үү.

---

<a id="源码依据"></a>

## Эх кодын үндэс

- [MaClawSrv/admin_web/app.js](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/MaClawSrv/admin_web/app.js)
- [MaClawSrv/admin_auth.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/MaClawSrv/admin_auth.go)
- [MaClawSrv/http_routes_admin.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/MaClawSrv/http_routes_admin.go)
- [MaClawSrv/GAP_ANALYSIS.md](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/MaClawSrv/GAP_ANALYSIS.md)
