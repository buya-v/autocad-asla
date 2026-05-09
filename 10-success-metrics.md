# 10 — Амжилтын хэмжүүр

Phase 1-ийн амжилтыг хоёр түвшинд хэмжинэ:

1. **Бүтээгдэхүүний түвшин** — судалгааны бот сайн ажиллаж
   pilot-ийн зорилгод хүрсэн эсэх
2. **Capability validation түвшин** — softhouse Telegram bot
   хөгжүүлж чадсан эсэх

Эдгээр түвшний metrics нь нэг талаар хосолж, нөгөө талаас
зөрчилдөнө.

## Бүтээгдэхүүний түвшний metric

### Engagement metric

| Metric | Зорилтот утга | Хэрхэн хэмжих |
|---|---|---|
| Бот эхлүүлсэн инженерийн тоо | 5+ | DB query |
| Дуустал явсан ярилцлагын тоо | 4+ | DB query (status=completed) |
| Дунджаар нэг ярилцлагын урт | 45-90 минут | DB query |
| Дунджаар нэг ярилцлагын мессеж | 60+ | DB query |
| Voice message хувь | 30%+ | Audit log |
| Файл upload хийсэн ярилцлагын хувь | 80%+ | DB query |

### Content quality metric

| Metric | Зорилтот утга | Хэрхэн хэмжих |
|---|---|---|
| Цуглуулсан reference DXF/DWG файлын тоо | 5+ | File storage count |
| Транскрипт review-н дундаж insight оноо | 3.5+ / 5 | Гар үнэлгээ |
| Топик гайдын coverage хувь | 80%+ | Tagging analysis |
| Walk-through урт (нэг ярилцлагад) | 10+ минут | Transcript analysis |

Insight оноо нь subjective хэмжүүр. Танай компанийн боловсон
хүчин 5-шкалаар үнэлэх:
- 5 — "Шинэ insight, ОВ платформын дизайнд шууд нөлөөлөх"
- 4 — "Сонирхолтой, дараагийн PRD draft-д орох"
- 3 — "Хүлээгдсэн pattern-ийг батлах"
- 2 — "Шинэ зүйл бараг үгүй"
- 1 — "Хэрэглэх боломжгүй (бот алдаатай байсан)"

### Reliability metric

| Metric | Зорилтот утга |
|---|---|
| Uptime | 99%+ (Phase 1-ийн хугацаанд) |
| Дунджаар text response time | 5 секундээс бага |
| Voice transcription чанар | 90%+ зөв (хэрэглэгч "зөв" гэж баталгаажуулсан хувь) |
| Файл upload амжилт | 95%+ |
| Бот алдаа гаргасан тохиолдол | < 5 / нийт ярилцлагын |

## Capability validation түвшний metric

Эдгээр metric нь softhouse-ийн агентын чадварыг харуулна.

### Autonomy metric

| Metric | Зорилтот утга | Хэрхэн хэмжих |
|---|---|---|
| Pull request бүрд хүний intervention хувь | < 30% | Git history + review log |
| Iteration тоо нэг feature-д | < 5 | Git history |
| Architectural decision-уудыг softhouse өөрөө гаргасан хувь | 70%+ | ADR review |

"Хүний intervention" гэдэг нь танай (төсөл удирдагч)-ийн засвар.
Softhouse-аас гарсан pull request-д та юу засаж чадсан вэ.
Хэрэв 70%-аас илүү нь танай засвартай гарсан бол softhouse
autonomy сул.

### Quality metric

| Metric | Зорилтот утга |
|---|---|
| Test coverage | 70%+ |
| CI алдаа нэг pull request-д | < 2 |
| Production-д алдаа гарсан тоо | < 5 (Phase 1 хугацаанд) |
| Hallucination test pass rate | 95%+ |

### Capability evidence

Phase 1 дуусахад дараах нотлох зүйлс цуглуулсан байх ёстой:

- "Before" snapshot: Softhouse Phase 1 эхлэхийн өмнөх capability
- "After" snapshot: Phase 1 дуусахад capability ямар сайжирсан
- ADR жагсаалт: softhouse гаргасан архитектурын шийдвэрүүд
- Failure log: ямар зүйл softhouse чадаагүй, хүний оролцоо
  хэр шаардлагатай байсан
- Cost analysis: нэг ярилцлагын дундаж зардал, нийт зардал

## Хоорондын зөрчилдөөн ба тэдгээрийг шийдэх

### Зөрчилдөөн 1 — Reliability vs autonomy

Pilot компанийг найдвартай үйлчлэхийн тулд танай компанийн
оролцоо нэмэгдэх → autonomy буурна. Эсрэгээр autonomy өндөр
байлгахын тулд мониторинг суларвал reliability буурна.

**Шийдэл**: Production-д үнэхээр уналт болохгүй бол autonomy-г
тэргүүлнэ. Танай компанийн оролцоо ямар тохиолдолд орохыг хатуу
тогтоох (жишээ нь production crash, hallucination зөрчил).

### Зөрчилдөөн 2 — Quality vs speed

Sprint бүрд хатуу acceptance criteria → softhouse удаашрах.
Speed-д тэргүүлэхэд code quality буурна.

**Шийдэл**: Acceptance criteria-г Sprint 1-2 дунд бага зэрэг
зөөлрүүлэх (capability үргэлжилсэн дасгал). Sprint 3-аас хатуу.
Quality нь Phase 2-д аль хэдийнэ хатуу болсон байх ёстой.

### Зөрчилдөөн 3 — Insight depth vs coverage

Бот бүх 9 топикийг хамрахын тулд хурдан явах → нэг топикт гүн
ороход хязгаарлагдмал. Гүн орвол ярилцлага 2 цаг болж хэрэглэгч
ядарна.

**Шийдэл**: Topic guide-д "уг үндсэн асуулт" + "сонголтын follow-up"
ялгах. Хэрэв хэрэглэгч идэвхтэй ярьж байгаа бол гүн ороод
дараагийн топикийг товчилно. Хэрэв хэрэглэгч товч хариу өгч
байгаа бол бүх топикийг хамарна.

## Final report танай компанийн дотоод

Phase 1 дуусахад дараах document бичих:

### Phase 1 Final Report

1. **Summary** — Юу хийгдсэн, ямар үр дүн гарсан
2. **Pilot data summary** — Хэдэн ярилцлага, ямар инженерүүд,
   гол findings
3. **Bot performance** — Engagement, quality, reliability
   metrics
4. **Softhouse capability assessment** — Before/after, autonomy,
   quality, cost
5. **Lessons learned** — Юу амжилттай, юу амжилтгүй
6. **Phase 2 recommendations** — DXF generator-руу шилжихэд
   ямар capability дутуу, ямар нь бэлэн

Энэ document нь танай компанийн дотоод документ. Pilot компанид
энэ-ийн товч хувилбар (зөвхөн product-related metrics) явуулна.

## Pilot компанид өгөх товч (separate)

Pilot компанид зориулсан summary report:
- Цуглуулсан өгөгдөл (anonymized aggregate)
- Платформын дараагийн алхам
- Тэдний инженерүүдэд талархал

Хувийн ярилцлагын агуулга **орохгүй**. Privacy promise-ийг
хатуу мөрдөнө.
