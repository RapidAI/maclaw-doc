<!-- compat-anchors -->
<a id="desktopd-部署运维与排障"></a>

# desktopd байршуулалт, ажиллуулалт ба алдаа засах

<!-- i18n-switcher -->
> **语言 / Language / 語言 / Хэл:** [简体中文](../../../zh-CN/docs/desktopd/operations.md) · [English](../../../en/docs/desktopd/operations.md) · [繁體中文](../../../zh-TW/docs/desktopd/operations.md) · [Монгол](operations.md)


[Нүүр хуудас руу буцах](../../README.md) · [desktopd тойм](index.md) · [Тохиргооны дэлгэрэнгүй](configuration.md)

> **Админ / Ажиллуулагчийн хэсэг.** Энэ нийтлэлийн бүх командыг байршуулалтын хост дээр гүйцэтгэнэ.

---

<a id="部署"></a>

## Байршуулалт

<a id="前提条件"></a>

### Урьдчилсан нөхцөл

- Linux x86_64 / aarch64 хост;
- Docker болон systemd;
- Дүрсийн эх сурвалжид хандах боломжтой, эсвэл локалд `maclaw-gui:2` дүрс байна;
- Гадна зүгт зөвхөн шаардлагатай портыг ил болгох; API анхдагчаар `127.0.0.1:18081`-д холбогдоно.

<a id="常用部署方式"></a>

### Түгээмэл байршуулалтын арга

```sh
# Windows 运维机执行（可带目标主机别名）
deploy_desktopd.cmd [mypapers|maclaw|<host>]

# Linux / macOS
deploy/linux/rollout_desktop_gui2.sh

# 本地构建二进制
go build -o bin/desktopd ./desktopd/cmd/desktopd
```

Байршуулалтын скрипт дараахыг хийнэ: бинар суулгах, анхны удаа `DESKTOPD_TOKEN` үүсгэх, `.env` бичих, дүрс бүтээх/шалгах, `maclaw-desktopd` systemd үйлчилгээ бүртгэх. Анх үүсгэсэн token консольд хэвлэгдэхгүй.

> Үйлдвэрлэлд ажиллаж байгаа ширээнд өдөр тутмын бинар шинэчлэлт хийхэд байршуулалтын скрипт ашиглаж болохгүй: энэ нь systemd unit-ийг дахин бичиж, дүрсийг дахин бүтээх магадлалтай. Өдөр тутмын шинэчлэлтэд зөвхөн бинарыг сольж үйлчилгээг дахин асаана.

---

<a id="服务管理"></a>

## Үйлчилгээний удирдлага

```sh
# 启动 / 重启 / 停止
systemctl restart maclaw-desktopd
systemctl stop maclaw-desktopd

# 状态
systemctl status maclaw-desktopd

# 日志
journalctl -u maclaw-desktopd -f
tail -F <部署目录>/logs/desktopd.log
```

desktopd-ийг зогсоох нь одоо байгаа савыг автоматаар зогсоохгүй; сав ажиллаж үлдэнэ.

Ubuntu 18.04 / systemd 237 дээр `StandardOutput=append:`-ийн улмаас асаахгүй байвал systemd unit дэх `StandardOutput/Error=append:` хоёр мөрийг хасаад дараахыг гүйцэтгэнэ:

```sh
systemctl daemon-reload
systemctl restart maclaw-desktopd
```

---

<a id="管理面板"></a>

## Удирдлагын самбар

1. Локалаар `http://127.0.0.1:18081/admin`-ийг нээнэ;
2. Алсаас бол туннел ашиглана:

   ```sh
   ssh -L 18081:127.0.0.1:18081 <user>@<host>
   ```

3. Самбарын админ дансыг анх удаа тохируулна (анхдагчаар зөвхөн loopback);
4. Самбараас дараахыг хийх боломжтой:
   - `/admin/api/overview` төлөв болон савыг харах;
   - Нэмэлт API key нэмэх/устгах;
   - Гарах чиглэлийн прокси болон прокси token тохируулах;
   - HubLink төлөвийг харах, бүртгэл гүйцэтгэх.

---

<a id="hublink-注册"></a>

## HubLink бүртгэл

<a id="方式一环境变量自动注册"></a>

### Арга 1: Орчны хувьсагчаар автоматаар бүртгүүлэх

`.env` дээр тохируулна:

```dotenv
DESKTOPD_HUB_URL=https://hub.example.com
DESKTOPD_HUB_ENROLL_CODE=<16 位十六进制一次性码>
```

desktopd анхны асаалтад enrollment code-оор `node_id` / `node_secret` / `hub_url` авч `<stateDir>/hub_link.json` руу (0600 эрхээр) бичнэ. Бүртгэлийн код 3 цаг хүчинтэй, нэг удаа ашиглагдана, мөн кодыг өгсөн Hub-ийн тодорхой түрээслэгчид хамаарна.

Бүртгүүлсний дараа desktopd хостын багтаамж, ширээний хэмжээ, дотоод хаягийг мэдээлнэ:

- `POST /api/v1/edge/capacity`
- `POST /api/v1/edge/resources`
- `POST /api/v1/edge/direct-base`

<a id="方式二面板调用"></a>

### Арга 2: Самбараас дуудах

GUI эсвэл удирдлагын самбар `POST /v1/hub/link`-ийг дуудаж бүртгэх/бүртгэлээс гаргах, `GET /v1/hub/link`-ээр төлөвийг харах боломжтой.

<a id="方式三botnode-隧道"></a>

### Арга 3: botnode туннел

`DESKTOPD_HUB_LINK=off` гэж тохируулсны дараа desktopd шууд Hub-д холбогдохгүй; гарах чиглэлийн туннелийг botnode үүсгэнэ. Hub дотоод хаягийг `http://desktopd.<node id>.node.invalid` хэлбэрээр бүртгэнэ.

<a id="hub-侧配置"></a>

### Hub талын тохиргоо

Hub админ `POST /api/admin/desktop-services`-ээр ширээний үйлчилгээг бүртгэх ба `access_token` дээр самбарын аль нэг API key-ийг бичнэ. Тохиргооны жишээг `desktopd/deploy/desktop_service.settings.example.json`-ээс үзнэ үү.

---

<a id="api-速查"></a>

## API товч лавлалт

Бүх `/v1/*` нь үндсэн `DESKTOPD_TOKEN` эсвэл самбарын олгосон нэмэлт key-ийг (Bearer) хүлээнэ.

| Бүлэг | Цэг |
| --- | --- |
| Эрүүл мэнд | `GET /v1/health`, `GET /v1/hub/link` |
| Сессний амьдралын мөчлөг | `POST /v1/desktops`, `/session`, `/view`, `/nudge`, `/ensure`, `/stop`, `/restart`, `/reset` |
| Дэлгэц ба үйлдэл | `POST /v1/desktops/app`, `/open`, `/ctl`, `GET\|POST /v1/desktops/screenshot` |
| Файл ба команд | `POST /v1/desktops/file`, `/upload`, `/bash`, `/http`, `/install` |
| Computer Use | `POST /mcp` (Streamable HTTP, дэлгэцийн gate token ашиглана) |
| Bot | `POST /v1/desktops/bot-release`, `/bot-prune` |
| Туннелийн дэлгэц | `/v1/desktops/tunnel/<userkey>/{cdp,vnc/...}`, `/v1/desktops/viewer/<ticket>/...` |
| Самбар | `/admin`, `/admin/api/*` |

> Туннел / CDP / noVNC нь desktopd API token ашигладаггүй; савны доторх gate Bearer-ийг шалгана. Token нь URL userinfo хэлбэрээр URL-ийн хамт тараагдана. Ийм URL-ийг нийтийн сувагт бүү хуулж тавиарай.

---

<a id="令牌轮换"></a>

## Токен солих

Санал болгож буй дараалал:

1. Ширээний удирдлагын самбарт шинэ API key **нэмэх**;
2. Hub дэх desktop service тохиргоог өөрчилж, шинэ key руу шилжүүлэх;
3. `/v1/health` болон сесс үүсгэх хэвийн ажиллагааг шалгах;
4. Самбар руу буцаж хуучин key-ийг **устгах**;
5. Үндсэн token солих шаардлагатай бол `.env` дэх `DESKTOPD_TOKEN`-ийг өөрчлөөд үйлчилгээг дахин асааж, бүх хэрэглэгчийг шинэчлэх.

---

<a id="故障排查"></a>

## Алдаа засах

| Шинж тэмдэг | Шалгах арга |
| --- | --- |
| Асаах үед порт ачаалагдсан гэж алдаа гарна | `DESKTOPD_ADDR` болон одоогийн процессыг шалгах; анхдагч `127.0.0.1:18081` байх ёстой |
| `/v1/*` 401 буцаана | `.env` дэх token болон Hub тохиргооны `access_token` таарамжтай эсэхийг шалгах |
| Савны дүрс байхгүй | `DESKTOPD_IMAGE_SOURCE`, сүлжээ, `DESKTOPD_IMAGE_PULL_TIMEOUT`-ийг шалгах |
| noVNC хар дэлгэц | supervisor, Xvfb, Chromium төлөвийг шалгах; H.264 ажиллахгүй бол автоматаар noVNC руу буцна |
| H.264 харагдахгүй байна | Сав дээр `MACLAW_DESKTOP_H264=off` тохируулаагүй эсэх, хөтөч WebCodecs/MSE дэмждэг эсэхийг баталгаажуулах |
| Самбарыг алсаас анх тохируулж чадахгүй | Анхдагчаар зөвхөн loopback; SSH туннел ашиглах эсвэл `DESKTOPD_ALLOW_REMOTE_SETUP=1` илэрхий тохируулах |
| Бүртгэлд token гарсан | Хуваалцахаасаа өмнө `sed -E 's/desktop:[0-9a-f]{16,}@/desktop:<redacted>@/g'`-ээр далдлаарай |
| HubLink бүртгэл амжилтгүй | Бүртгэлийн код хугацаа дууссан/ашиглагдсан эсэх, Hub хаяг хүрэх боломжтой эсэх, төлөвийн лавлах бичих боломжтой эсэхийг шалгах |
| Түрээслэгч хоорондын хүсэлт татгалзагдана | Бүртгүүлсний дараа `guardDesktopTenant` ийм хүсэлтийг татгалзана; дуудагчийн хэн болохыг баталгаажуулах |

---

<a id="安全边界"></a>

## Аюулгүй байдлын хил

- Ширээ бол Docker сав, **VM биш**; баримт бичигт Firecracker / CRIU одоогийн хостод байхгүй гэж тодорхой заасан;
- `allow_bash` / `install`-ийг зөвхөн админ асаана; `/mcp` дээр `desktop_install` хориглоно;
- MCP гараар хяналт авах анхдагчаар асаалттай (`DESKTOPD_MCP_TAKEOVER`);
- Прокси хэзээ ч loopback, хувийн сүлжээ, үүлэн metadata хаяг руу дамжуулахгүй;
- Бүртгэлийн код болон node secret бүртгэлд бичигдэхгүй; HubLink итгэмжлэлийн файл 0600 эрхтэй.

---

<a id="源码依据"></a>

## Эх кодын үндэс

- [desktopd/remote_deploy.sh](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/desktopd/remote_deploy.sh)
- [desktopd/http.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/desktopd/http.go)
- [desktopd/hublink.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/desktopd/hublink.go)
- [deploy_desktopd.cmd](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/deploy_desktopd.cmd)
- [docs/desktop-gui-v2.md](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/docs/desktop-gui-v2.md)
