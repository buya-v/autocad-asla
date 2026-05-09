# 08 — Хувийн нууц, audit, export

## Хувийн нууцын зарчим

### Хадгалах өгөгдөл

Бот дараах өгөгдлийг хадгална:
- Telegram user ID, нэр (Telegram-оос гарч ирэхээр)
- Бот ба хэрэглэгчийн бүх мессеж (текст)
- Дуу хоолойн файл (анхны .ogg)
- Дуу хоолойн транскрипт (текст)
- Хэрэглэгчийн upload хийсэн файл (DXF, DWG, PDF, бусад)
- File-уудтай холбоотой мета мэдээлэл (хэрэглэгчийн өгсөн
  тайлбарууд)
- Audit log (interaction-уудын timestamp, event)

### Хадгалах хугацаа

- Идэвхтэй ярилцлага: хязгааргүй (платформ хөгжүүлэлт дуустал)
- Дууссан ярилцлага: 2 жил (платформын дараагийн phase-уудад
  reference болгож ашиглана)
- Audit log: 2 жил

2 жилийн дараа танай компани шийдвэр гаргана — устгах эсвэл
архивлах.

### Хэн юунд access авах вэ

| Хэн | Юунд access | Хэрхэн |
|-----|-----|-----|
| Танай компанийн боловсон хүчин (та + 1-2 хүн) | Бүх transcript, файл, log | Admin interface эсвэл шууд DB query |
| Танай компанийн softhouse | Conversation history (Claude API хэрэглэхэд) | API-аар automatic |
| Pilot компанийн менежмент | Юу ч access олохгүй | — |
| Pilot компанийн инженерүүд | Зөвхөн өөрийн ярилцлагын transcript | Telegram дотор `/transcript` команд |
| Гадаад хүн | Юу ч access олохгүй | — |

### Хэрэглэгчид өгөх privacy promise

Анхны танилцуулга мессежэнд:

> "Таны хариу зөвхөн платформын дизайнд хэрэглэгдэнэ. Танай
> компанийн менежментэд хувийн хариу мэдэгдэхгүй."

Энэ амлалтыг хатуу мөрдөнө:
- Pilot компанийн менежментэд хариуны summary-г хувь хүний
  түвшинд НЭГИЙГ Ч буцаахгүй
- Aggregate (бүх инженерүүдийн дундаж байдал) summary хийж
  буцаах эсэхийг танай компани, pilot компанитай тохиролцон
  тогтооно
- Тухайн ярилцлагад хэлсэн зүйлийг тэр инженерийн нэртэй холбоод
  гадагш гарахгүй

### Хэрэглэгчийн эрх

Хэрэглэгч дараах эрхтэй:
- `/transcript` команд — өөрийн ярилцлагын бүрэн transcript
  татан авах
- `/delete` команд — өөрийн бүх өгөгдлийг устгах хүсэлт
  (танай компанийн боловсон хүчин 7 өдрийн дотор гүйцэтгэнэ)
- `/pause` команд — цаашдын ярилцлагыг түр зогсоох
- `/quit` команд — ярилцлагаас гарах. Тухайн үед хадгалагдсан
  өгөгдөл үлдэнэ, гэхдээ цаашид мэссеж явахгүй

## Шифрлэлт

### Transit шифрлэлт

- Telegram → Bot: Telegram-ийн HTTPS дотор автомат
- Bot → Anthropic API: HTTPS
- Bot → Google STT: HTTPS

### Rest шифрлэлт

- PostgreSQL — Encrypted at rest (танай үйлдлийн систем эсвэл
  cloud provider түвшинд)
- Файлын storage — Encrypted at rest
- Backup — мөн encrypted

Phase 1-д application-level шифрлэлт хийхгүй (бот код доторх
шифрлэлт). Үйлдлийн системийн түвшний шифрлэлт хангалттай.

## Audit log

### Зорилго

1. Бот алдаа гаргавал debug хийх
2. Hallucination илрүүлэх (бот domain claim хийсэн эсэхийг
   шалгах)
3. Capability validation (softhouse-ийн чадварыг дэмжих
   evidence)
4. Privacy зөрчил гарвал retroactive шалгах

### Юуг log хийх вэ

Бүх interaction:
- User → Bot мессеж бүгд
- Bot → User мессеж бүгд
- Voice transcription event (анхны .ogg → text)
- File upload event
- Claude API request бүгд (system prompt, history, response)
- Claude API tool use бүгд
- STT API call бүгд
- Алдаа бүгд

### Format

JSON Lines (`.jsonl`) — нэг event = нэг мөр. Жишээ:

```json
{"ts":"2026-01-15T10:30:45Z","conv":"abc-123","event":"user_message","payload":{"type":"text","content":"Сайн байна уу"}}
{"ts":"2026-01-15T10:30:46Z","conv":"abc-123","event":"claude_request","payload":{"model":"claude-opus-4-7","messages":[...]}}
{"ts":"2026-01-15T10:30:48Z","conv":"abc-123","event":"claude_response","payload":{"content":"...","usage":{"input_tokens":1234,"output_tokens":567}}}
```

### Хадгалалтын стратеги

- Идэвхтэй log: PostgreSQL дотор jsonb багана эсвэл тусдаа log
  collection
- Архив log: Өдөр болгон файлд gzip хийн серверийн disk
- Backup: Танай компанийн backup стратеги дагана

## Transcript export

Танай компанийн боловсон хүчин transcript-ыг review хийхэд
зориулсан export форматууд:

### Хэлбэр 1 — Markdown файл (нэг ярилцлагад нэг файл)

```markdown
# Ярилцлага: <conversation_id>
- **Хэрэглэгч**: <Telegram user>
- **Эхэлсэн**: <timestamp>
- **Дууссан**: <timestamp>
- **Нийт мессежийн тоо**: <N>
- **Файл хавсаргасан**: <N>

## Ярилцлагын явц

### Топик 1: Танилцах

**Бот**: Таны үндсэн үүрэг юу вэ?

**Инженер**: [хариу]

...

## Хавсаргасан файлууд

- `<filename>` — <metadata>
- ...
```

### Хэлбэр 2 — JSON (структуртэй анализ)

```json
{
  "conversation_id": "...",
  "user": {...},
  "started_at": "...",
  "completed_at": "...",
  "topics": [
    {
      "id": "introduction",
      "messages": [...],
      "duration_seconds": 320
    },
    ...
  ],
  "files": [...],
  "metadata": {
    "total_messages": 87,
    "total_voice_messages": 12,
    "total_files": 4
  }
  }
```

### Хэлбэр 3 — Тагласан эссенс

Танай компани бүх transcript-ыг уншиж insight гаргаж эхэлсний
дараа useful pattern-уудыг tag-аар тэмдэглэх. Жишээ:

```
[input/architectural-drawing-format] DXF
[calculation/software-used] Audytor 7.0
[pain-point/time-consuming] Stояк схем зурах
[file-uploaded] FloorPlan_2025.dxf
```

Эдгээр tag-уудыг дараа нь pattern илрүүлэх, ОВ платформын
PRD бичихэд хэрэглэнэ.

## Транскрипт review процесс

Бот transcript цуглуулсны дараа танай компанийн анализ:

1. Бүх transcript-ыг markdown форматаар export
2. Танай компанийн боловсон хүчин уншиж:
   - Бот hallucination гаргасан эсэхийг шалгах
   - Бот зөв follow-up асуусан эсэхийг шалгах
   - Domain expert engineer-тэй хамт review хийх (хэрэв боломжтой)
3. Pattern илрүүлэх — олон ярилцлагад давтагдсан insight
4. ОВ платформын PRD draft-д ашиглах

Энэ процесс **бот хийдэггүй**. Бот зөвхөн цуглуулагч.

## Hallucination зөрчлийн шалгалт

Дараах signal-уудыг тусгайлан хайх:
- Бот ОВ домайны талаар factual claim хийсэн эсэх
- Бот хэрэглэгчтэй маргалдсан эсэх
- Бот хэрэглэгчийн хариунд буруу тайлбар нэмсэн эсэх
- Бот conditional follow-up жагсаалтаас гадуур domain-specific
  follow-up зохиосон эсэх

Зөрчил илэрвэл:
- System prompt-ыг засах
- Topic guide-ыг засах
- Дараагийн ярилцлагуудад хяналт өгөх

## Pilot компанитай гэрээний нөхцөл (танай компанийн ажил)

Энэ нь softhouse-ийн ажил биш — танай компанийн ажил. Гэхдээ
data handling-ийн архитектурт нөлөөлдөг учраас энд тэмдэглэж
байна:

- Өгөгдлийн ашиглалтын эрх (платформ хөгжүүлэх)
- Танай компанийн эзэмшил (transcript-ууд)
- Pilot компанийн нэрийг case study-д ашиглах эрх
- Хэрэглэгчийн хувийн нууцын баталгаа
- Гэрээний хугацаа дууссаны дараах өгөгдлийн хувь заяа

Эдгээр нь pilot гэрээний хавсралтаар тогтсон байх ёстой.
Softhouse-д энэ нь "given constraints"-аар өгөгдөнө.
