# 09 — Хөгжүүлэлтийн ажлын урсгал

## Sprint бүтэц

Phase 1-ийн нийт хугацаа: 4-6 долоо хоног (softhouse-ийн
capability-аас хамаарна).

### Sprint 1 (1 долоо хоног) — Скаффлд

**Зорилго**: Telegram bot ажиллах, хэрэглэгчтэй танилцах "Hello
world" түвшний бот.

Гарах үр дүн:
- Telegram bot токентой холбогдсон
- `/start` командаар танилцуулга мессеж явуулах
- Энгийн text echo (хэрэглэгчийн мессежийг буцаах) ажиллаж
  байгаа
- PostgreSQL DB-д conversation table бий, мессеж бичигдэж
  байгаа
- Docker compose орчин ажиллаж байгаа
- Audit log файлд бичигдэж байгаа

Энэ sprint-ийн зорилго бол функцоналтай биш — pipeline бүхэлдээ
ажиллаж буй эсэхийг батлах.

### Sprint 2 (1-2 долоо хоног) — Conversation engine

**Зорилго**: Топик гайдын дагуу бот яриа удирдаж байгаа.

Гарах үр дүн:
- Claude API integration ажиллаж байгаа
- System prompt-д топик гайд орсон
- Conversation history Claude-руу буцаагдаж байгаа
- Бот эхний 1-2 топикийн асуултуудыг асууж чадаж байгаа
- Conditional follow-up үндсэн механизм (config-аас уншиж бот
  follow-up асуух)
- Бот scope-аас гарсан асуултад "Уучлаарай..." гэж хариулдаг

### Sprint 3 (1 долоо хоног) — Voice + Files

**Зорилго**: Дуу хоолой ба файл хүлээж авах ажиллаж байгаа.

Гарах үр дүн:
- Voice message-ийг STT-д явуулж транскрипт буцаах
- Транскрипт хэрэглэгчид баталгаажуулуулах flow
- Файлуудыг хүлээж авах, мета мэдээлэл асуух
- Файл filesystem-д зөв хадгалагдаж байгаа
- Том файлд (50MB+) external upload зөвлөмж явуулах

### Sprint 4 (1 долоо хоног) — Үлдсэн топикууд + завсарлах

**Зорилго**: Бүх топик гайд хамарсан, завсарлах/үргэлжлүүлэх
ажиллаж байгаа.

Гарах үр дүн:
- Бүх 9 топик хамарсан
- `/continue` командаар завсарласан ярилцлага үргэлжлүүлэх
- 24 цагаас дээш интервалд интелл сэргээлт
- `/edit` команд (өмнөх хариу засах)
- `/transcript` команд (хэрэглэгчийн өөрийн ярилцлага татах)
- Ярилцлага дуусгах flow

### Sprint 5 (1 долоо хоног) — Polish + soft launch

**Зорилго**: Pilot компанийн нэг volunteer инженертэй анхны
бодит ярилцлага.

Гарах үр дүн:
- Танай компанийн боловсон хүчин dogfood хийсэн (өөрөө бот-той
  яриад үзсэн)
- Ил гарсан bug-уудыг засаж дуусгасан
- Admin interface (transcript уншиж шалгах)
- Pilot компанийн нэг volunteer инженертэй ярилцлага амжилттай
  болсон
- Анхны feedback-ийн дагуу засвар хийсэн

### Sprint 6 (нэмэлт) — Full launch

5-7 инженертэй ярилцлага хуваарилах. Bug-уудыг real-time засах.

## Acceptance criteria

Sprint бүрд "хийгдсэн" гэж тооцох шалгуурууд:

### Бүх sprint-д заавал

- [ ] Кодын test coverage 70%+ (unit + integration)
- [ ] Бүх public API-д docstring/type hint
- [ ] README.md шинэчлэгдсэн (хэрхэн ажиллуулах, тест хийх)
- [ ] Audit log зөв бичигдэж байгаа
- [ ] Танай компанийн боловсон хүчин нэг review хийсэн
- [ ] CI ажиллаж байгаа (linter, test pass)

### Sprint-аас хамаарсан

Sprint 2:
- [ ] Hallucination guard test pass — бот domain claim хийх
      хүсэлтэд "Уучлаарай..." хариулдаг

Sprint 3:
- [ ] Voice transcription монгол хэлээр амжилтаар туршигдсан
      (10+ жишээ)
- [ ] DXF, DWG, PDF, Excel файлууд upload амжилттай

Sprint 4:
- [ ] Бүх 9 топик нэг ярилцлагад хамарагдсан (test case)
- [ ] 24 цагаар завсарлаад үргэлжилсэн ярилцлага амжилттай

Sprint 5:
- [ ] Танай компанийн боловсон хүчин full ярилцлагыг dogfood
      хийсэн
- [ ] Pilot компанийн нэг инженертэй ярилцлага completed
- [ ] Тэр ярилцлагын transcript review хийгдэж insight гарсан

## Test стратеги

### Unit test

Бизнес логикийн нэгжүүдэд:
- Conversation state transitions
- Topic guide config parser
- Conditional follow-up rule matcher
- Transcript export форматууд

### Integration test

- Telegram bot ↔ PostgreSQL flow (mock Telegram API)
- Claude API integration (mock эсвэл sandbox)
- STT integration (mock)
- File upload + storage

### End-to-end test

- "Хэрэглэгч /start гэж бот ярьж эхлээд бүх 9 топикийг хамруулсан
  ярилцлага дуусгах" сценари — automated
- "Хэрэглэгч ярилцлагын дунд явж 25 цагийн дараа /continue
  хийгээд үргэлжилсэн" сценари — automated

### Hallucination test

Тусгай test set:
- 20+ "trick question" — бот domain claim хийх боломжтой
  асуултууд
- Бот тэдгээрийн нэг ч-нд domain claim хийгээгүй байх
- "MNS юу гэдгийг тайлбарлаач" гэсэн хүсэлтэд "Уучлаарай..."
  хариулсан байх

Trick question-уудыг танай компанийн domain expert-тай хамт
зохиох. Test set-ийг repository-д хадгалах.

### Manual test

Автомат test нь capacity-аар хязгаарлагдмал. Заавал хүний
review:
- Voice transcription чанар (automated test нь chacceptable
  threshold-ыг л шалгана)
- Conversation flow байгалийн эсэх
- Hallucination signal (automated test illrээгүй edge case-уудыг
  хүн илрүүлэх)

## Code review шаардлага

Бүх pull request:
- [ ] Танай (төсөл удирдагч) review хийсэн
- [ ] Архитектурын шийдвэр rationale-тай тайлбарласан
- [ ] Test coverage threshold хангасан
- [ ] CI pass

Domain-тай холбоотой шийдвэрүүдэд (топик гайдын өөрчлөлт,
hallucination guard, prompt engineering):
- [ ] Domain expert engineer review хийсэн (боломжтой бол)

## Документын стандарт

### Кодын документ

- Module бүрд README.md (товч зорилго, гол ойлголтууд)
- Public function/class бүрд docstring
- Архитектурын шийдвэр бүрд **ADR (Architecture Decision Record)**

### ADR форматын жишээ

```markdown
# ADR-001: Multi-LLM consensus-аас татгалзав

## Статус
Зөвшөөрөгдсөн

## Контекст
Hallucination-аас хамгаалахад multiple LLM-ийн consensus-ыг
авч үзсэн. Гэхдээ:
- Hallucination-ийн зөвхөн нэг төрлийг шийдэх
- Зардал, latency, complexity өндөр
- Capability validation signal-ыг бүдэгрүүлэх

## Шийдвэр
Phase 1-д зөвхөн нэг LLM (Claude) ашиглах. Hallucination
guard нь:
- Bot scope-ыг хязгаарлах
- System prompt-д хатуу зааварчилгаа
- Гар аргаар transcript review

## Үр дагавар
- Зардал бага
- Capability validation цэвэр
- Hallucination илрүүлэх нь хүний review-аас хамаарна
```

ADR-ууд `decisions/` хавтсанд хадгалагдана. Софтхауз кодын
архитектурын шийдвэр гаргах болгонд ADR бичих ёстой.

## Knowledge transfer

Phase 1 дуусахад softhouse-аас танай компанид:

- Кодын full ownership (танай repository-д commit хийх)
- Бүх ADR
- Operations документ (bot-ийг restart хийх, log унших, debug
  хийх, deployment)
- Хэрэглэдэг external service-ийн жагсаалт (Anthropic, Google
  STT, гэх мэт) — credentials хэрхэн rotate хийх
- Phase 2-ийн архитектурын анхны зөвлөмж

## Phase 1 дуусгах шалгуур

Phase 1 "completed" гэж тооцох:
- 5+ pilot компанийн инженертэй ярилцлага дууссан
- Бүх transcript цугласан, review хийгдсэн
- Hallucination ноцтой зөрчил илрээгүй (зөв нь — илэрсэн
  бол засагдсан)
- ОВ платформын PRD-ийн анхны draft бичигдэж эхэлсэн (танай
  компанийн ажил, softhouse-ийн биш)
- Softhouse-ийн capability assessment бичигдсэн ("before"
  ба "after" snapshot)
