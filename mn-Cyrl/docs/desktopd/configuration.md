<!-- compat-anchors -->
<a id="desktopd-配置详解"></a>

# desktopd тохиргооны дэлгэрэнгүй

<!-- i18n-switcher -->
> **语言 / Language / 語言 / Хэл:** [简体中文](../../../zh-CN/docs/desktopd/configuration.md) · [English](../../../en/docs/desktopd/configuration.md) · [繁體中文](../../../zh-TW/docs/desktopd/configuration.md) · [Монгол](configuration.md)


[Нүүр хуудас руу буцах](../../README.md) · [desktopd тойм](index.md) · [Байршуулалт, ажиллуулалт ба алдаа засах](operations.md)

> **Админ / Ажиллуулагчийн хэсэг.** desktopd командлайн параметргүй; бүх тохиргоог орчны хувьсагчаар уншина. Байршуулалтын скрипт эдгээр хувьсагчийг `.env` файлд бичиж, systemd `EnvironmentFile`-ээр ачаална.

---

<a id="配置文件位置"></a>

## Тохиргооны файлын байршил

| Байршуулалтын арга | Тохиргооны файл | Эрх |
| --- | --- | --- |
| Ердийн байршуулалт | `/data/soft/maclaw_desktopd/.env` | 600 |
| Bot зангилааны runbook | `/etc/maclaw/desktopd.env` | 600 |
| Жишээ | `desktopd/deploy/desktopd.env.example` | — |

Формат нь цэвэр `KEY=VALUE`, YAML биш.

- Төлөвийн лавлах анхдагчаар `data` (байршуулах үед `<байршуулалтын лавлах>/state` руу заана);
- HubLink итгэмжлэл `<stateDir>/hub_link.json` дээр байна;
- `DESKTOPD_STATE_DIR=off` нь удирдлагын самбарыг бүрэн унтраана;
- Бинар өөрөө `flag` / `os.Args` параметргүй; байршуулалтын скриптийн байрлалын параметрүүд (`mypapers`, `maclaw`, `<host>`) desktopd параметр биш юм.

---

<a id="常用变量用户最可能接触"></a>

## Түгээмэл хувьсагчууд (хэрэглэгч хамгийн их тулгарах)

| Хувьсагч | Анхдагч утга | Үүрэг |
| --- | --- | --- |
| `DESKTOPD_TOKEN` | Байхгүй, **заавал** | `/v1/*` үндсэн Bearer key; тохируулаагүй бол шууд гарна |
| `DESKTOPD_ADDR` | Бинар `:18081`; байршуулалт `127.0.0.1:18081` | API сонсож байгаа хаяг; бинарыг шууд ажиллуулбал илэрхий зааж өгөх хэрэгтэй |
| `DESKTOPD_ADVERTISE_HOST` | Байршуулах үед хост нэрээр тогтооно | Гаднах API нэр; PUBLIC_URL байхгүй бол CDP/noVNC `https://<host>/v1/desktops/tunnel/...`-ээр өнгөрнө |
| `DESKTOPD_PUBLIC_URL` | Хоосон | Туннелийн нийтийн суурийг дарж бичих, жишээ нь `https://dockerd.example.com` |
| `DESKTOPD_PUBLISH_BIND` | `127.0.0.1` | Савны хөтөч/дэлгэцийн портыг нийтлэх холболт; `0.0.0.0` татгалзагдана |
| `DESKTOPD_INTRANET` | Унтраалттай | Дотоод сүлжээний ширээний горим: гадна хаягийг үл тоомсорлож, сесс URL Hub link-ээр өнгөрнө |
| `DESKTOPD_STATE_DIR` | `data` | Самбарын данс, нэмэлт key, HubLink төлөв; `off` самбарыг унтраана |
| `DESKTOPD_MAX_IDLE` | Хоосон (хэзээ ч цэвэрлэхгүй) | Идэвхгүй байдлын цэвэрлэх хугацаа, жишээ нь `24h`; `20m` санал болгоно |
| `DESKTOPD_LOG_FILE` | `logs/desktopd.log` | Өөрөө ээлжлүүлдэг бүртгэл; `off` зөвхөн stderr руу бичнэ |
| `DESKTOPD_LOG_MAX_BYTES` / `_MAX_FILES` | `32MiB` / `5` | Нэг файлын хэмжээ ба хадгалагдах хуулбарын тоо |
| `DESKTOPD_LOG_STDERR` | Асаалттай | stderr / journal руу зэрэг гаргах эсэх; `0` унтраана |
| `DESKTOPD_IMAGE_SOURCE` | `ghcr.io/rapidai/maclaw-gui:2` | Локал дүрс байхгүй үед татах эх сурвалж; `@sha256:`, `off` дэмжинэ |
| `DESKTOPD_IMAGE_PULL_TIMEOUT` | `30m` | Татах хугацаа (Go duration) |
| `DESKTOPD_ALLOW_REMOTE_SETUP` | Унтраалттай | `1` бол loopback бишээс нэг удаагийн самбар тохируулгыг зөвшөөрнө |

---

<a id="hublink-与网络变量"></a>

## HubLink ба сүлжээний хувьсагчууд

| Хувьсагч | Анхдагч утга | Үүрэг |
| --- | --- | --- |
| `DESKTOPD_HUB_URL` / `DESKTOPD_HUB_ENROLL_CODE` | Хоосон | Анхны асаалтад Hub-д автоматаар бүртгүүлэх хос утга |
| `DESKTOPD_HUB_LINK` | Асаалттай | `off` бол HubLink маршрутыг хасаж, botnode туннелээр бүртгүүлнэ |
| `DESKTOPD_PROXY` | Унтраалттай | `1` бол дотоод гарах чиглэлийн forward proxy асаана |
| `DESKTOPD_PROXY_ADDR` | `:18082` | Прокси сонсож байгаа хаяг; хэрэглэгчдээс хүрэх боломжтой байх ёстой |
| `DESKTOPD_PROXY_TOKEN` | Хоосон → `DESKTOPD_TOKEN` руу буцна | Прокси key |
| `DESKTOPD_PROXY_TLS_CERT` / `_KEY` | Хоосон | Прокси TLS гэрчилгээ ба хувийн түлхүүр |
| `DESKTOPD_PROXY_DIRECT` | `xiaohongshu.com,xhscdn.com` | Шууд холболтын дагавар цагаан жагсаалт; `off` бүгд дээд прокси руу |
| `DESKTOPD_UPSTREAM_PROXY` | Хоосон | Шарласан дээд прокси URL |
| `DESKTOPD_UPSTREAM_PROXY_APPLY` | Унтраалттай | `1` бол dockerd drop-in бичиж docker дахин асаана |
| `DESKTOPD_UPSTREAM_PROXY_NO_PROXY` | Анхдагч жагсаалт | no-proxy жагсаалтыг дарж бичих |
| `DESKTOPD_DESKTOP_PROXY_URL` | Хоосон | Савны дотор шахах прокси URL; RFC1918 IP + порт байх ёстой |

---

<a id="其他代码读取的变量"></a>

## Код уншдаг бусад хувьсагч

Эдгээр хувьсагч README-ийн үндсэн хүснэгтэд байхгүй ч эх кодод уншигдана:

| Хувьсагч | Анхдагч утга | Үүрэг |
| --- | --- | --- |
| `DESKTOPD_SLEEP` | Унтраалттай | stage2 унталтыг асаана: 5 минут тогтмол идэвхгүй, эхлээд flush хийгээд савыг зогсооно; асаасан бол `MAX_IDLE`-ийг орлоно |
| `DESKTOPD_WORKSPACE_MAX_IDLE` | `24h` | Headless ажлын талбай цэвэрлэх |
| `DESKTOPD_TOOL_WORKSPACE` | Асаалттай | Хэрэгслийн ажлын талбайн шилжүүлэгч; `off` унтраана |
| `DESKTOPD_BOOT_WATCH` | Асаалттай | Сав дахин ассаны дараа дэлгэцийг сэргээнэ, 20 секунд тутамд шалгана |
| `DESKTOPD_COMPUTER_DIR` | Анхдагч лавлах | Хэрэглэгч бүрийн computer мета өгөгдлийн лавлах |
| `DESKTOPD_MCP` | Асаалттай | `off` үед `/mcp` 404 буцаана |
| `DESKTOPD_MCP_TAKEOVER` | Асаалттай | `off` үед хэн нэгэн үзэж байсан ч үйлдэл хийхийг зөвшөөрнө |
| `DESKTOPD_CPUS_FLOOR` / `DESKTOPD_BOT_CPUS_EACH` / `DESKTOPD_HOST_CPU_RESERVE` | `3` / `0.75` / `0.5` | Bot хуваалцсан ширээний CPU тооцоолол |
| `DESKTOPD_BOT_ACTIVE_MINUTES` | `30m` | Bot идэвхтэй цонх |

---

<a id="部署脚本专用变量"></a>

## Байршуулалтын скриптийн тусгай хувьсагчууд

Эдгээрийг `deploy_desktopd.cmd` / байршуулалтын скрипт ашиглана; desktopd бинар руу орохгүй:

| Хувьсагч | Анхдагч утга | Үүрэг |
| --- | --- | --- |
| `DESKTOPD_IMAGE` | `maclaw-gui:2` | Зорилтот дүрс |
| `DESKTOPD_IMAGE_FROM` | `build` | `build` / `pull` / `auto` |
| `DESKTOPD_BASE_IMAGE` / `DESKTOPD_APT_MIRROR` | Орчноос хамаарна | Бүтээх эх сурвалж ба дүрсийн эх сурвалж |
| `DESKTOPD_SKIP_IMAGE_BUILD` | `0` | `1` хост дээр бүтээхийг алгасана |
| `DESKTOPD_PORT` | `18081` | Байршуулалтын порт |
| `DESKTOPD_BIND_ADDR` / `DESKTOPD_DEPLOY_DIR` | Скриптээс хамаарна | Холбох хаяг ба байршуулалтын лавлах |
| `DESKTOPD_REDROID_IMAGE*` | Скриптээс хамаарна | Сонголтоор Android савны дүрс |

---

<a id="示例-env占位符不要直接用于生产"></a>

## `.env` жишээ (орлуулагч утга, үйлдвэрлэлд шууд ашиглаж болохгүй)

```dotenv
DESKTOPD_TOKEN=replace-with-a-long-random-token
DESKTOPD_ADDR=127.0.0.1:18081
DESKTOPD_ADVERTISE_HOST=desktop.example.com
DESKTOPD_PUBLISH_BIND=127.0.0.1
DESKTOPD_STATE_DIR=/data/soft/maclaw_desktopd/state
DESKTOPD_MAX_IDLE=24h
DESKTOPD_LOG_FILE=/data/soft/maclaw_desktopd/logs/desktopd.log
DESKTOPD_IMAGE_SOURCE=ghcr.io/rapidai/maclaw-gui:2
DESKTOPD_IMAGE_PULL_TIMEOUT=30m
```

---

<a id="安全提示"></a>

## Аюулгүй байдлын зөвлөгөө

- `.env` эрхийг 600 хэвээр байлгах; нөөцийн лавлахад 700 санал болгоно;
- Үндсэн token, прокси key, gate token бие биенээсээ өөр байх ёстой бөгөөд гадагш алдагдахгүй байх;
- Прокси key ил текст HTTP Basic-ээр дамжих нь нийтийн сүлжээнд харагдана; TLS ашиглах эсвэл эх IP-ийг хязгаарлахыг зөвлөж байна;
- Самбарын анхны тохируулга анхдагчаар зөвхөн loopback-ийг зөвшөөрнө; тодорхой хэрэгцээ байхаас л `DESKTOPD_ALLOW_REMOTE_SETUP=1` тохируулах;
- Бүртгэл хуваалцахаасаа өмнө `desktop:<token>@` хэлбэрийн URL userinfo-ийг regex-ээр далдлаарай.

---

<a id="源码依据"></a>

## Эх кодын үндэс

- [desktopd/deploy/desktopd.env.example](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/desktopd/deploy/desktopd.env.example)
- [desktopd/cmd/desktopd/main.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/desktopd/cmd/desktopd/main.go)
- [desktopd/admin.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/desktopd/admin.go)
- [desktopd/mcp.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/desktopd/mcp.go)
