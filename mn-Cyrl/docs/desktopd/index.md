<!-- compat-anchors -->
<a id="desktopd-总览"></a>

# desktopd тойм

<!-- i18n-switcher -->
> **语言 / Language / 語言 / Хэл:** [简体中文](../../../zh-CN/docs/desktopd/index.md) · [English](../../../en/docs/desktopd/index.md) · [繁體中文](../../../zh-TW/docs/desktopd/index.md) · [Монгол](index.md)


[Нүүр хуудас руу буцах](../../README.md) · [Тохиргооны дэлгэрэнгүй](configuration.md) · [Байршуулалт, ажиллуулалт ба алдаа засах](operations.md) · [MaClawSrv](../maclawsrv/index.md)

> **Хэрэглэгч болон ажиллуулагчид зориулсан тайлбар.** Энгийн хэрэглэгч desktopd-ийг шууд ажиллуулдаггүй; ихэвчлэн админ байршуулж, Hub эсвэл MaClawSrv "үүлэн ширээ" шаардлагатай үед дууддаг.

---

<a id="desktopd-是什么"></a>

## desktopd гэж юу вэ

desktopd бол Linux дэмон юм: Docker суулгасан хост дээр `tenant + user` бүрт тусдаа **Chromium ширээний сав** ажиллуулна. Hub-ийн ширээний сан болон MaClawSrv үүнийг HTTP `/v1/*` API-гаар дууддаг.

```text
Hub / MaClawSrv
      │  HTTP /v1/*（Bearer token）
      ▼
desktopd（Linux 守护进程，默认 18081）
      │  docker run / exec
      ▼
maclaw-desktop-<key> 容器
      │  desktop_supervisor.py
      ▼
Xvfb + XFCE + Chromium + noVNC + CDP gate
```

> **Хоёр өөр "алсын" системийг андуурч болохгүй**: репозитори дахь `docs/01-desktop-remote-engine.md` болон `docs/REMOTE_USAGE_AND_DEPLOYMENT.md` нь эртний Windows локаль GUI + PTY/ConPTY + Hub синк схемийг (хуучин `D:/workprj/aicoder` замтай) тайлбарласан, **энэ хэсэгт тайлбарласан Go `desktopd` дэмон биш юм**. Дэлгэрэнгүйг [Эх кодын үндэс / Баримт бичгийн хүрээ](../common/source-and-status.md)-ээс үзнэ үү.

---

<a id="用户能用它做什么"></a>

## Хэрэглэгч юу хийж болох вэ

| Чадвар | Тайлбар |
| --- | --- |
| Алсын ширээ | Одоогийн хэрэглэгчид тусдаа ширээ асааж, CDP / noVNC үзэх хаяг буцаана |
| Дэлгэц харах ба хяналт авах | Дэлгэцийн зураг (PNG), H.264/WebCodecs үзэлт, гар/хулганаар удирдах; noVNC нөөц болно |
| Computer Use | `/v1/desktops/ctl` эсвэл `/mcp`-ээр дэлгэц авах, дарах, бичих, гүйлгэх, чирэх, цонх/клипборд/хүртээмжийн мод дээр үйлдэл хийх |
| Файл ба команд | `/v1/desktops/file`, `/upload`, `/bash`, `/http`, `/install` |
| Сесс удирдлага | `/view`, `/nudge`, `/ensure`, `/stop`, `/restart`, `/reset` |
| Төлөв ба эрүүл мэнд | `GET /v1/health`, `GET /v1/hub/link`, удирдлагын самбар `/admin/api/overview` |
| Удирдлагын самбар | `/admin` дээр сав харах, API key удирдах, прокси тохиргоо, HubLink төлөв |

> desktopd **өөрөө зөвшөөрлийн цэггүй**. Аюултай үйлдлийг хянах, зөвшөөрөхөд Hub / дижитал ажилтны талын бодлого хариуцна; MCP дээр гараар хяналт авах нь анхдагчаар асаалттай.

---

<a id="快速检查用户运维"></a>

## Хурдан шалгалт (хэрэглэгч / ажиллуулагч)

```sh
# 健康检查（需要 Bearer token）
curl -H "Authorization: Bearer <DESKTOPD_TOKEN>" \
  http://<desktopd 主机>:18081/v1/health

# 服务状态
systemctl status maclaw-desktopd

# 日志
journalctl -u maclaw-desktopd -f
tail -F <部署目录>/logs/desktopd.log
```

Эрүүл мэндийн хариултад `ok`, `proxy`, `component`, `version`, `protocol_version`, `commit`, `built_at`, `version_info` зэрэг талбарууд байна.

Удирдлагын самбар анхдагчаар `http://<desktopd хаяг>:18081/admin` дээр байна; API нь байршуулалтын үед `127.0.0.1`-д холбогддог тул алсын хандалтад ихэвчлэн SSH tunnel ашиглана:

```sh
ssh -L 18081:127.0.0.1:18081 <user>@<host>
```

---

<a id="桌面容器规格"></a>

## Ширээний савны техникийн үзүүлэлт

| Зүйл | Анхдагч утга |
| --- | --- |
| Дүрс | `maclaw-gui:2` (нийтийн дүрс `ghcr.io/rapidai/maclaw-gui:2`) |
| Систем | Debian 12 + XFCE, Thunar, терминал, Mousepad |
| Хөтөч | Chromium, fcitx5 pinyin, Noto CJK фонт |
| Алсын дэлгэц | noVNC; H.264/WebCodecs анхдагчаар асаалттай, буцах боломжтой |
| Дэлгэц | `1440x900x24`, `MACLAW_DESKTOP_GEOMETRY`-ээр дарж бичих боломжтой |
| Нөөц | `3g` санах ой / `1.5` CPU / `1g` shm, зөвхөн CPU программ рендеринг |
| Хэрэглэгч бүрийн савны нэр | `maclaw-desktop-<key>` |

---

<a id="与-hub-的连接方式"></a>

## Hub-тэй холбогдох арга

Арга 1: **desktopd HubLink (анхдагчаар асаалттай)**

- Нэг удаагийн enrollment code-оор `node_id` / `node_secret` / `hub_url` авах;
- Итгэмжлэл нь төлөвийн лавлах дахь `hub_link.json` дээр 0600 эрхээр бичигдэнэ;
- Бүртгэлийн код 16 орны hexadecimal, 3 цаг хүчинтэй, нэг удаа л ашиглахад тохиромжтой;
- Дотоод сүлжээн дэх desktopd нийтийн хаяг шаардлагагүй; Hub өөрөө тийшээ tunnel үүсгэж хандана.

Арга 2: **botnode tunnel горим**

- `DESKTOPD_HUB_LINK=off` гэж тохируулах;
- Гарах чиглэлийн туннелийг botnode үүсгэх; desktopd өөрөө Hub-д холбогдохгүй;
- Hub дотоод хаягийг `http://desktopd.<node id>.node.invalid` хэлбэрээр бүртгэнэ.

Дэлгэрэнгүйг [Байршуулалт, ажиллуулалт ба алдаа засах](operations.md#hublink-注册)-аас үзнэ үү.

---

<a id="新手常见问题"></a>

## Шинэ хэрэглэгчийн түгээмэл асуулт

- **desktopd-ийг өөрөө суулгах шаардлагатай юу?** Ихэвчлэн үгүй; зөвхөн админ үүлэн ширээний зангилаа дээр байршуулна.
- **desktopd ба GUI дахь ширээний удирдлага адилхан уу?** Үгүй. GUI tray дээрх **Ширээний удирдлага (Computer Use)** нь локал ширээний хяналт; desktopd бол Docker саванд ажилладаг үүлэн ширээ юм.
- **Үүлэн ширээ нээгдэхгүй байна уу?** Эхлээд `/v1/health` болон савны төлөвийг, дараа нь `logs/desktopd.log`-ийг шалгана уу.
- **Token алдагдсан бол яах вэ?** [Токен солих](operations.md#令牌轮换)-ын дарааллаар арчилна уу.

---

<a id="源码依据"></a>

## Эх кодын үндэс

- [desktopd/README.md](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/desktopd/README.md)
- [desktopd/cmd/desktopd/main.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/desktopd/cmd/desktopd/main.go)
- [desktopd/hublink.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/desktopd/hublink.go)
- [docs/desktop-gui-v2.md](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/docs/desktop-gui-v2.md)
