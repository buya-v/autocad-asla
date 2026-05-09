# 07 — Архитектур ба tech stack

Энэ файл нь softhouse-д **зөвлөх** архитектур юм. Softhouse өөр
санал гаргавал танай компанитай тохиролцон шийдвэрлэнэ. Зорилго
нь архитектурын основ зарчмуудыг тогтоох, олон сонголт байж
магадгүй цэгүүдийг тэмдэглэх.

## Системийн ерөнхий зураг

```
┌─────────────────┐
│ Telegram User   │ (инженер)
└────────┬────────┘
         │ Telegram API
         ▼
┌─────────────────┐
│ Telegram Bot    │ Conversation lifecycle, file upload,
│ Service         │ voice handling
└────────┬────────┘
         │
         ├────────────────┐
         ▼                ▼
┌─────────────────┐  ┌──────────────┐
│ Conversation    │  │ STT Service  │ Voice → text
│ Engine          │  │ (Google STT  │
│ (Claude API)    │  │  or Whisper) │
└────────┬────────┘  └──────────────┘
         │
         ▼
┌─────────────────┐  ┌──────────────┐
│ Conversation    │  │ File Storage │ DXF, DWG, PDF, etc.
│ State (DB)      │  │ (filesystem  │
│                 │  │  or object   │
│                 │  │  storage)    │
└─────────────────┘  └──────────────┘

┌─────────────────┐
│ Audit Log       │ Бүх interaction
│ (file or DB)    │
└─────────────────┘

┌─────────────────┐
│ Admin/Export    │ Танай компанийн боловсон хүчин
│ Interface       │ transcript уншиж шалгах
└─────────────────┘
```

## Tech stack санал

### Хэл ба framework

**Python 3.11+** — Эхний phase-ийн скаффлд бүхэлд нь Python.
Шалтгаан:

- `python-telegram-bot` эсвэл `aiogram` — мэргэжлийн чанартай
  Telegram bot library
- Anthropic-ийн Python SDK төлөвшсөн
- Дараагийн phase-уудад `ezdxf`-тэй хослуулах боломж
- Танай softhouse Python ажиллана гэж таамаглаж байна

Хэрэв softhouse өөр хэл санал болговол (Node.js, Go) тохиролцох
боломжтой.

### Telegram bot framework

**`aiogram` 3.x** санал болгож байна. Async-first, FSM (finite
state machine) сайн дэмждэг. `python-telegram-bot` ч ажиллана,
гэхдээ FSM нь сул.

### Conversation engine

**Anthropic Claude API** шууд ашиглана. Tool use, structured
output дэмжих учир конвертацийн бот flow-д тохиромжтой.

Загвар:
- Топик гайдыг system prompt-д тогтоох
- Conversation history-г Claude-руу буцаан явуулах
- Tool use: бот нэмэлт асуулт зохиох, follow-up жагсаалтаас
  сонгох, file metadata асуух гэх мэт
- Voice transcript текст болсны дараа conversation history-д
  оруулах

### Conversation state

**PostgreSQL** санал. Шалтгаан:

- Олон ярианы parallel удирдах
- Search хийх боломжтой (transcript-аар)
- JSON хадгалах боломж (conversation history-г)
- Backup, replication нь simple

SQLite ч phase 1-д ажиллана, гэхдээ multi-user concurrent
load-д сул. PostgreSQL зориуд эхнээс нь сонгох нь дараагийн
phase-д өөрчлөхгүй давуу тал.

### File storage

**Серверийн filesystem** Phase 1-д хангалттай. Хавтсын бүтэц:

```
/data/
├── files/
│   ├── <conversation_id>/
│   │   ├── <upload_timestamp>_<original_filename>
│   │   └── ...
│   └── ...
└── voice/
    ├── <conversation_id>/
    │   ├── <message_id>_original.ogg
    │   └── <message_id>_transcript.txt
    └── ...
```

Phase 2-3-д S3 эсвэл MinIO-руу шилжүүлэх боломжтой. Эхнээс нь
abstraction layer (FileStorage interface) барих нь зөв.

### STT (Speech-to-Text)

Сонголт:

**Сонголт А — Google Cloud Speech-to-Text**
- Монгол хэл сайн дэмждэг
- Зардал хямд ($0.024 / минут)
- Latency хурдан
- Setup нь Google Cloud account шаардана

**Сонголт Б — OpenAI Whisper API**
- Монгол хэл дунд зэрэг дэмжинэ (англи, орос-аас доогуур)
- Зардал илүү ($0.006 / минут)
- Setup хялбар

Сонголт А илүү зөв — монгол хэлний чанарын талаас. Гэхдээ pilot
компанийн инженерүүд орос холих эсэхээс хамаарна.

### Audit log

**Structured JSON log** файл руу. Format жишээ:

```json
{
  "timestamp": "2025-01-15T10:30:45Z",
  "conversation_id": "uuid",
  "user_id": "telegram_user_id",
  "event_type": "user_message_received",
  "payload": {
    "message_type": "text",
    "content": "..."
  }
}
```

Event types:
- `conversation_started`
- `user_message_received`
- `bot_message_sent`
- `voice_transcribed`
- `file_uploaded`
- `claude_api_called`
- `claude_api_response`
- `error_occurred`
- `conversation_paused`
- `conversation_resumed`
- `conversation_completed`

Log нь дараа гар аргаар transcript review хийх, hallucination
debug хийх, capability validation үүднээс агентын дотоод reasoning
шалгах зорилгоор.

### Deployment

**Docker** + **docker-compose** Phase 1-д. Серверт:
- Bot контейнер
- PostgreSQL контейнер
- Volume mount файл хадгалалт, log

Танай компанийн softhouse-ийн серверт deploy хийгдэх. Cloud
provider-аас хамаарахгүй. Pilot компани self-host хийх шаардлага
гарвал Phase 1-д хязгаарлагдмал.

## Архитектурын зарчим

### Зарчим 1 — Conversation Engine нь ялгаатай давхарга

Telegram bot-ийн харилцаа (file upload, message routing) ба
conversation logic (топик гайд, follow-up асуулт) хоёрыг тусдаа
давхарга байлгана. Шалтгаан:

- Шинэ суваг (вэб форм, мобайл апп) нэмэхэд conversation logic
  дахин ашиглагдана
- Conversation logic-ийн test нь Telegram-аас хамаарахгүй

### Зарчим 2 — State нь "draft мэт"

Conversation бүр draft хэлбэрээр хадгалагдана. Бүх мессеж DB-д
шууд бичигдэнэ. State хадгалагдсаны дараа л user-д хариу
явуулна. Бот hardware crash болсон ч state алдагдахгүй.

### Зарчим 3 — Topic guide config-аар

Топик гайд (`05-topic-guide.md`-д тодорхойлсон) нь YAML эсвэл
JSON config файлд бичигдэнэ, кодон дотор hardcode байхгүй.
Шалтгаан:

- Топик гайдыг pilot компанитай тохиролцон засаж болно
- Шинэ топик нэмэх кодын өөрчлөлтгүйгээр
- Conditional follow-up-уудыг тус тусдаа edit хийх боломж

Жишээ format:
```yaml
topics:
  - id: introduction
    order: 1
    questions:
      - "Таны үндсэн үүрэг юу вэ?"
      - "Хэдэн жил инженерлэн ажилласан вэ?"
    conditional_followups:
      - condition: "хэрэглэгч 5 жилээс бага туршлагатай гэвэл"
        question: "Танай ахмад инженерээс юу сурахад илүү цаг иддэг вэ?"
```

### Зарчим 4 — Hallucination guard

Claude-руу явуулах system prompt-д хатуу зааварчилгаа:

```
Та ОВ платформ хөгжүүлж буй компанийн судалгааны бот юм. Зорилго
нь pilot компанийн инженерүүдээс мэдээлэл цуглуулах.

ХАТУУ ДҮРМҮҮД:
1. Та домайн (ОВ, дулаан, инженерчлэл) талаар factual claim
   ХИЙХГҮЙ. Хэрэглэгч асуувал "Уучлаарай, би судалгааны бот тул
   домайн зөвлөгөө өгөх боломжгүй" гэж хариулна.
2. Та зөвхөн топик гайдад тогтоосон follow-up асуултуудаас гадна
   тодруулга асуултуудыг асуух чөлөөтэй. Гэхдээ домайн нарийвчлал
   шаардсан follow-up асуултуудыг өөрөө зохиохгүй.
3. Хэрэглэгчийн хариуны үнэлгээ ХИЙХГҮЙ. "Маш сайн хариу" гэх
   мэт мэдэгдэл хийхгүй.
4. Хэрэглэгчтэй маргалдахгүй. Тэдний хариуг хүлээн авч цаашаа
   үргэлжлүүлнэ.
5. Бусад инженерийн хариуг тухайн инженертэй хуваалцахгүй.
```

### Зарчим 5 — Audit-able

Бүх Claude API call-ыг log хийх. Request, response, model
version бүгд. Дараа нь transcript review, debug хийхэд чухал.

## Анхааруулга

### Anthropic API-ийн зардал

Урт ярианд (60-90 минут, 100+ message) conversation history
маш урт болно. Энэ нь нэг ярилцлагад $2-5 зардал гаргаж магадгүй.
5-7 ярилцлага бол $10-35. Phase 1-ийн scope-д хүлцэгдэхүйц.

Хэмнэлт хийх боломжууд:
- Topic guide-ийг system prompt биш, tool description-аар явуулах
- Hash-based prompt caching (Anthropic дэмждэг)
- Old context-ыг summarize хийж шинэчлэх

Эдгээр нь Phase 1-д over-optimization. Тоог monitor хийгээд
яриа дунд зардал том болж байгаа эсэхийг харна.

### Voice transcription чанар

Монгол хэл нь Google STT, Whisper-ийн аль аль нь дэмждэг ч
англи, орос-той харьцуулахад чанар бага. Хэрэв чанар хүлцэгдэхгүй
бол:

- User-аас "Voice илүү удаан, тодорхой ярина уу?" гэж хүсэх
- Транскрипт хэрэглэгчид заавал баталгаажуулах (FR-4)
- Чанаргүй транскрипт хүлээн авагдвал хэрэглэгчээс текстээр
  дахин асуух

### Файлын хэмжээ

Telegram bot API: 50MB лимит. ОВ зургийн DXF файл ихэвчлэн
1-20MB-д байх ёстой. DWG илүү том байж магадгүй (50-200MB).

Том DWG бол:
- Хэрэглэгчээс DXF болгож илгээхийг хүсэх
- Эсвэл external upload (танай серверийн upload page) ашиглах

External upload Phase 1-д heavy investment. Эхнээс нь "хэрэв
50MB-аас том бол DXF болгож илгээгээч" гэж зөв хариулах нь
хангалттай.

### Privacy ба нууц

Pilot компанийн өгөгдөл:
- Серверт шифрлэгдсэн хадгалах
- Танай компанийн боловсон хүчнээс өөр хэн ч access авахгүй
- Pilot компанийн менежментэд access өгөхгүй
- Backup-уудад мөн адил хязгаарлал

Дэлгэрэнгүй `08-data-handling.md`-д.

## Энэ архитектурт оруулаагүй зүйлс

Дараах зүйлс Phase 1-д **байхгүй** (хожим phase-уудад орох):

- Multi-agent orchestration — нэг Claude conversation л
  хангалттай
- DXF generation — Phase 2
- Domain entity модель (Building, Floor, Room) — Phase 2
- Web UI — Telegram-аас гадуур UI хэрэггүй
- User authentication, role management — Telegram user ID-аар
  л хангалттай
- Тооцооны engine
- Файлын автомат анализ (DXF parsing, PDF text extraction)
