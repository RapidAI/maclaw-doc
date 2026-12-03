<!-- compat-anchors -->
<a id="maclawsrv-排障"></a>

# MaClawSrv алдаа засах

<!-- i18n-switcher -->
> **语言 / Language / 語言 / Хэл:** [简体中文](../../../zh-CN/docs/maclawsrv/troubleshooting.md) · [English](../../../en/docs/maclawsrv/troubleshooting.md) · [繁體中文](../../../zh-TW/docs/maclawsrv/troubleshooting.md) · [Монгол](troubleshooting.md)


[Нүүр хуудас руу буцах](../../README.md) · [MaClawSrv тойм](index.md) · [5 минутын холболт](getting-started.md) · [Тохиргооны дэлгэрэнгүй](configuration.md)

---

<a id="先做健康检查"></a>

## Эхлээд эрүүл мэндийн шалгалт хийх

```sh
curl -fsS http://127.0.0.1:18080/health
curl -fsS http://127.0.0.1:18080/version
curl -fsS http://127.0.0.1:18080/readyz
curl -fsS http://127.0.0.1:18080/openapi.json | head
```

| Шалгалт | Утга |
| --- | --- |
| `/health` | Процесс амьд байна |
| `/livez` | Амьд байгаа шалгагч |
| `/readyz` | Бэлэн байдлын шалгагч; `503` нь data root бичих боломжгүй гэсэн үг |
| `/version` | Хувилбарын мэдээлэл |
| `/metrics` | Ажиллуулалтын үзүүлэлт |
| `/openapi.json` | API тодорхойлолт; талбар тодорхойгүй бол эхлээд эндээс харах |

Үйлчилгээ ассаны дараа портыг сонсоход ойролцоогоор 3 секунд зарцуулна; дахин асаасны даруйд хандвал connection refused гарч болно. Төлөвийг баталгаажуулах:

```sh
systemctl show maclawsrv.service -p MainPID,ActiveState,NRestarts --no-page
```

---

<a id="服务管理"></a>

## Үйлчилгээний удирдлага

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

- `TimeoutStopSec`-ийг суулгах скрипт 45 секунд бичдэг; даалгавар drain 20 секунд + HTTP гарах хугацаанаас их байх ёстой;
- Ctrl+C / SIGTERM / үйлчилгээний Stop бүгд зөөлөн хаалтаар өнгөрнө: drain + 15 секунд HTTP унтралт;
- macOS pkg нь `/usr/local/bin/maclawsrv` дээр суулгана, launchd label `com.rapidai.maclaw.srv`, бүртгэл `/Library/Logs/MaClawSrv`.

Өдөр тутмын шинэчлэлтэд зөвхөн бинарыг сольж `systemctl restart maclawsrv.service` хийх; `start.sh` болон systemd unit-ийг дахин бичдэг байршуулалтын скрипт ажиллуулж болохгүй.

---

<a id="常见错误"></a>

## Түгээмэл алдаа

| Шинж тэмдэг | Шалгах зүйл |
| --- | --- |
| Хэрэглэгчийн интерфейс `401 / 403` буцаана | `Authorization: Bearer <token>` болон token хугацаа дууссан эсэхийг шалгах; `api_key/api_secret`-ээр дахин token авах |
| Удирдлагын интерфейс `401 / 403` буцаана | `X-MaClaw-Admin-Secret` эсвэл owner/operator нэвтрэлтийн төлөвийг шалгах |
| `config_validation.issues` | Буцаасан асуудлын дагуу тохиргоо засах; эхлээд `POST /api/v1/config/validate` ашиглах |
| Загвар дуудалт амжилтгүй | `maclaw_llm_url`, `maclaw_llm_key`, `maclaw_llm_model`, `maclaw_llm_protocol` болон сүлжээ/прокси шалгах |
| bash / SSH хэрэгсэл байхгүй | `GET .../capabilities`-ийг харах; локал bash анхдагчаар унтраалттай |
| Мессеж илгээсний дараа үр дүнгүй | `runs/{runId}` болон `sessions/{sessionId}/messages`-ийг санал авах, эсвэл SSE захиалах |
| SSE тасарсан | `Last-Event-ID`-ээр үргэлжлүүлэх; `done` хүлээж авсны дараа messages дахин татах |
| Урт мессеж timeout болно | nginx `proxy_read_timeout` / `proxy_send_timeout`-ийг `1800s` болгож, серверийн бичих хугацаатай нийцүүлэх |
| Зургийн мэдлэг хайгдахгүй | Нийтлэг мультимодал кодер шаардлагатай; одоогоор зураг-зураг хайлт дэмжигдэхгүй |
| Эхлээд л гарч алга болно | `MACLAW_ADMIN_SECRET` ≥24, `MACLAW_TOKEN_SECRET` ≥32, хөгжүүлэлтийн анхдагч биш эсэхийг шалгах |
| Loopback биш хандалт татгалзагдана | TLS тохируулах, эсвэл `MACLAW_ALLOW_INSECURE_HTTP=true` илэрхий тохируулах (санал болгохгүй) |
| `/readyz` 503 | Өгөгдлийн лавлах бичих боломжгүй; `MACLAW_DATA_ROOT` эрхийг шалгах |

---

<a id="日志与诊断包"></a>

## Бүртгэл ба оношлогооны багц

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

Удирдлагын самбар нь бүртгэлийн эх сурвалжийн жагсаалт, сүүлийн алдаа, хайлт, tail, download, rotate, мөн гүйцэтгэлийн `goroutines` / `profiles` / `gc`-ийг санал болгоно. Дэлгэрэнгүйг [Удирдлагын самбар](admin.md#审计日志与诊断) ба [Тохиргооны дэлгэрэнгүй](configuration.md#服务级环境变量)-ээс үзнэ үү.

---

<a id="安全提醒"></a>

## Аюулгүй байдлын сануулга

- Оношлогооны багц далдлагдсан ч бизнесийн өгөгдөл агуулсан эсэхийг шалгах;
- `/openapi.json` дахь жишээ түлхүүрийг бодит тохиргоо гэж бүү ашиглаарай;
- `api_secret` солиход дуудагчдыг синк хийх;
- Үйлдвэрлэлд `MACLAW_ALLOW_INSECURE_HTTP`-ийг асааж болохгүй;
- Agent-ийн локал bash, SSH болон ширээ нийтлэх нь илэрхий зөвшөөрөл шаарддаг; удаан хугацаанд сулруулж болохгүй.

---

<a id="源码依据"></a>

## Эх кодын үндэс

- [MaClawSrv/README.md](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/MaClawSrv/README.md)
- [MaClawSrv/http_routes_ops.go](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/MaClawSrv/http_routes_ops.go)
- [docs/bot-message-timeout-ops-zh.md](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/docs/bot-message-timeout-ops-zh.md)
- [docs/desktop-gui-v2.md](https://github.com/rapidai/maclaw/blob/6aa03df36ac51bc7f82f7547d7549705506d9f99/docs/desktop-gui-v2.md)
