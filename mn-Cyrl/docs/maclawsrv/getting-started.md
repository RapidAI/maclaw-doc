<!-- compat-anchors -->
<a id="maclawsrv-5-分钟接入"></a>

# MaClawSrv 5 минутын холболт

<!-- i18n-switcher -->
> **语言 / Language / 語言 / Хэл:** [简体中文](../../../zh-CN/docs/maclawsrv/getting-started.md) · [English](../../../en/docs/maclawsrv/getting-started.md) · [繁體中文](../../../zh-TW/docs/maclawsrv/getting-started.md) · [Монгол](getting-started.md)


[Нүүр хуудас руу буцах](../../README.md) · [MaClawSrv тойм](index.md) · [Тохиргооны дэлгэрэнгүй](configuration.md) · [Алдаа засах](troubleshooting.md)

Энэ нийтлэл "эхний мессеж илгээх" хүртэлх хамгийн богино замыг харуулна; фронт-end, гуравдагч хэрэгсэл, гадны үйлчилгээ холбоход тохиромжтой. Талбар бүрийн бүрэн тайлбарт ажиллаж байгаа `GET /openapi.json`-ийг баримтална.

---

<a id="你需要先知道的四件事"></a>

## Эхлээд мэдэх дөрвөн зүйл

1. Удирдлагын интерфейс `X-MaClaw-Admin-Secret`, хэрэглэгчийн интерфейс Bearer token ашиглана.
2. Admin Web нь owner/operator дансны нууц үгээр нэвтрэх, эсвэл `MACLAW_ADMIN_SECRET`-ийг root secret болгон ашиглах боломжтой; `MACLAW_ADMIN_SETUP_TOKEN` зөвхөн анхны owner-ийг үүсгэхэд хэрэглэгдэнэ.
3. `config`, `skill`, `MCP` нь user түвшний хуваалцагдсан нөөц, Instance-ийн хувийн нөөц биш.
4. Чатын үндсэн нэвтрэх цэг `POST /api/v1/instances/{instanceId}/messages`.

---

<a id="步骤-1管理员创建-tenant--user--credential"></a>

## Алхам 1: Админ tenant / user / credential үүсгэх

Дараах цэгүүдэд админы түлхүүр шаардлагатай:

```http
POST /api/v1/admin/tenants
POST /api/v1/admin/tenants/{tenantId}/users
POST /api/v1/admin/tenants/{tenantId}/users/{userId}/credentials
```

Хүсэлтийн толгой хэсэг:

```http
X-MaClaw-Admin-Secret: <你的管理员密钥>
Content-Type: application/json
```

Талбарын нэр, бүтцийг `/openapi.json`-ээс үзнэ үү; credential үүсгэх үед `api_key` болон `api_secret` буцаана, **api_secret зөвхөн үүсгэх хариултад нэг удаа бүтнээр буцаагдана**.

---

<a id="步骤-2换取用户-token"></a>

## Алхам 2: Хэрэглэгчийн token авах

```sh
curl -sS -X POST http://127.0.0.1:18080/api/v1/auth/token \
  -H 'Content-Type: application/json' \
  -d '{
    "api_key": "ak_demo",
    "api_secret": "demo-secret"
  }'
```

Дараагийн хүсэлтүүдэд дараахыг нэмнэ үү:

```http
Authorization: Bearer <access_token>
```

Token анхдагчаар 12 цаг хүчинтэй.

---

<a id="步骤-3读取并补全用户配置"></a>

## Алхам 3: Хэрэглэгчийн тохиргоог уншиж нөхөх

```http
GET  /api/v1/config/schema
GET  /api/v1/config
POST /api/v1/config/validate
PUT  /api/v1/config
```

Хамгийн бага тохиргооны жишээ:

```json
{
  "maclaw_llm_url": "https://api.openai.com/v1",
  "maclaw_llm_key": "sk-xxx",
  "maclaw_llm_model": "gpt-5.4"
}
```

> Эхлээд `POST /api/v1/config/validate`-ийн асуудлыг хэрэглэгчид харуулж, дараа нь `PUT`-ийг гүйцэтгээрэй. Тохиргоог Instance түвшний тохиргоо гэж бүү үзээрэй.

Бусад түлхүүрийг [Тохиргооны дэлгэрэнгүй](configuration.md#用户配置用户级共享)-ээс үзнэ үү.

---

<a id="步骤-4创建-instance"></a>

## Алхам 4: Instance үүсгэх

```sh
curl -sS -X POST http://127.0.0.1:18080/api/v1/instances \
  -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "name": "primary-agent",
    "description": "demo"
  }'
```

Дараа нь чадваруудыг шалгана уу:

```http
GET /api/v1/instances/{instanceId}/capabilities
GET /api/v1/instances/{instanceId}/runtime-capabilities
```

`capabilities` дараахыг хэлж өгнө:

- session дэмждэг эсэх;
- ask-user дэмждэг эсэх;
- локал bash / SSH нээлттэй эсэх;
- одоо хэрэглэгчид харуулж болох хэрэгслүүд.

**Локал bash заавал ажиллана гэж бүү таамаглаарай.**

---

<a id="步骤-5发第一条消息"></a>

## Алхам 5: Эхний мессеж илгээх

```sh
curl -sS -X POST \
  "http://127.0.0.1:18080/api/v1/instances/$INSTANCE_ID/messages" \
  -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "title": "Demo",
    "content": "Please introduce your capabilities."
  }'
```

Амжилттай хариултад ихэвчлэн `session`, `run`, `message` байна.

Сонголтоор хүсэлтийн толгой хэсэг:

- `Idempotency-Key`: давхардсан илгээлтээс сэргийлэх;
- `Prefer: respond-async` эсвэл `async=true`: `202` буцаана, урт даалгаварт тохиромжтой.

---

<a id="步骤-6拿结果"></a>

## Алхам 6: Үр дүнг авах

<a id="方式-a轮询最稳妥"></a>

### Арга A: Санал авах (poll) — хамгийн найдвартай

```http
GET /api/v1/instances/{instanceId}/runs/{runId}
GET /api/v1/instances/{instanceId}/sessions/{sessionId}/messages
```

<a id="方式-bsse更实时"></a>

### Арга B: SSE (илүү бодит цагт)

```http
GET /api/v1/instances/{instanceId}/runs/{runId}/events
```

SSE нь `Last-Event-ID`-ээр үргэлжлүүлэхийг дэмжинэ. `done` үйл явдал хүлээж авсны дараа `messages`-ийг дахин татаж, эцсийн нийцтэй байдлыг хангаарай.

> Чатын түүхийг `messages` жагсаалтаар баримтална; зөвхөн `run`-ийн хариултад найдаж болохгүй.

---

<a id="其他常用接口"></a>

## Бусад түгээмэл цэгүүд

| Ангилал | Цэг |
| --- | --- |
| Хэн мөн | `GET /api/v1/me`, `POST /api/v1/auth/token` |
| Тохиргоо | `/api/v1/config/schema`, `/api/v1/config`, `/api/v1/config/validate|test` |
| Instance | CRUD, `capabilities`, `runtime-capabilities`, `stop`, `resume`, `summary` |
| Session | CRUD, `archive`, `restore`, `messages` |
| Run | `list`, `get`, `events`, `cancel`, `pause`, `resume`, `supplement` |
| Мэдлэг | `/api/v1/knowledge/import/*`, `/search`, `/export`, `/images/*` |
| Skill / MCP | Хайх, суулгах, асах-унтраах, эрүүл мэнд шалгах, импорт/экспорт гэх мэт |
| Job | `GET /api/v1/jobs`, `GET /api/v1/jobs/{jobId}`, `POST .../cancel` |
| Ажиллуулалт | `/health`, `/readyz`, `/version`, `/metrics`, `/openapi.json` |

Хуудаслалтын параметр: `limit` анхдагчаар 100, хамгийн ихдээ 500; `before` нь cursor болно.

---

<a id="命令行工具"></a>

## Командын мөрийн хэрэгсэл

```sh
# 本地开发启动
export MACLAW_ADMIN_SECRET="your-admin-secret-at-least-24-chars"
export MACLAW_TOKEN_SECRET="your-token-secret-at-least-32-chars"
go run ./MaClawSrv

# 子命令
maclawsrv model-serve
maclawsrv site-experience show|history|rollback <site> <version>
maclawsrv runs list|tail|failures|find

# CLI 配置远程服务
maclaw-cli srv setup <url> <user-api-token>
```

`runs` дэд команд нь зөвхөн ширээний гүйцэтгэлийн үйл явдлыг уншина; алдаа засахад тохиромжтой.

---

<a id="最常见的坑"></a>

## Түгээмэл алдаанууд

1. config-ийг Instance түвшний тохиргоо гэж үзэх;
2. Skill / MCP-ийг Instance-ийн хувийн нөөц гэж үзэх;
3. `capabilities` хараалгүйгээр bash / SSH ажиллана гэж таамаглах;
4. Зөвхөн `run`-ийн хариултыг хараад `messages` татахгүй байх;
5. `config_validation.issues`-ийг үл тоомсорлож, загвар дуудалт амжилтгүй болох;
6. `api_secret` эсвэл Bearer token-ийг нийтийн репозитори руу илгээх.

---

<a id="下一步"></a>

## Дараагийн алхам

- Загвар, прокси, sandbox тохируулах: [Тохиргооны дэлгэрэнгүй](configuration.md)
- Түрээслэгч болон итгэмжлэл удирдах: [Удирдлагын самбар](admin.md)
- Холболт амжилтгүй: [Алдаа засах](troubleshooting.md)

---

<a id="源码依据"></a>

## Эх кодын үндэс

- [MaClawSrv/QUICKSTART.zh-CN.md](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/MaClawSrv/QUICKSTART.zh-CN.md)
- [MaClawSrv/openapi.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/MaClawSrv/openapi.go)
- [MaClawSrv/main.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/MaClawSrv/main.go)
