# Mecorion Bigdata Machine Architecture v0.1

## 1. Назначение

**Mecorion Bigdata Machine** — это крупный внутренний слой платформы Mecorion, отвечающий за поиск, сбор, анализ, структурирование, индексирование и доставку данных и медиаконтента.

Главная задача системы — автоматизировать ручную работу по поиску информации, медиаобъектов, связей между сущностями, проверке прав, доставке разрешённого контента в хранилище Mecorion и записи данных в базу.

Система должна работать не только с музыкой, но и с разными типами субъектов:

* артисты;
* музыкальные группы;
* актёры;
* режиссёры;
* блогеры;
* тиктокеры;
* фильмы;
* сериалы;
* телешоу;
* музыкальные альбомы;
* треки;
* интервью;
* медиафрагменты;
* бренды;
* организации;
* другие публичные сущности.

Пример: при запросе **«Киану Ривз»** система должна определить, что речь идёт о конкретном человеке, найти его биографию, фильмографию, музыкальные проекты, телешоу, интервью, связи с другими людьми и проектами, а затем собрать структурированный JSON-профиль.

Этот JSON может быть передан в сервис доставки контента, который найдёт разрешённый контент, проверит права, доставит файлы в S3-хранилище Mecorion и создаст записи в базе данных.

Важный принцип: Mecorion работает только с легальным контентом. Система автоматизирует ручной труд, но не должна использоваться для пиратского скачивания, хранения или распространения контента.

---

## 2. Основные компоненты

На текущем этапе Mecorion Bigdata Machine делится на три крупных сервиса:

```text
Mecorion Bigdata Machine
├── BDSM — Big Data Search Machine
├── CSDM — Content Search and Delivery Machine
└── RCM — Rights & Compliance Machine
```

### 2.1. BDSM — Big Data Search Machine

**BDSM** — это сервис поиска и сбора информации о субъектах.

Он отвечает за:

* поиск сущности по запросу;
* определение типа сущности;
* устранение неоднозначности;
* сбор биографии;
* сбор хронологии;
* сбор связей;
* сбор внешних идентификаторов;
* сбор списков работ, релизов, фильмов, альбомов, треков и других объектов;
* построение структурированного JSON-профиля;
* оценку достоверности данных;
* подготовку данных для записи в БД или передачи в другие сервисы.

BDSM не должен заниматься скачиванием фильмов, музыки, видео или других медиафайлов. Его задача — собрать знания и структурировать данные.

### 2.2. CSDM — Content Search and Delivery Machine

**CSDM** — это сервис поиска, получения и доставки разрешённого медиаконтента.

Он получает от BDSM структурированное описание того, что нужно найти, например:

* фильм;
* альбом;
* трек;
* клип;
* интервью;
* постер;
* обложку;
* субтитры;
* аудиофайл;
* видеофайл;
* документ;
* другой медиаконтент.

После этого CSDM:

* ищет разрешённый источник контента;
* проверяет возможность получения контента;
* обращается к сервису проверки прав;
* скачивает или принимает файл от партнёра;
* проверяет файл;
* извлекает технические метаданные;
* загружает файл в S3-хранилище Mecorion;
* создаёт записи в базе данных;
* связывает объект с артистами, актёрами, фильмами, альбомами и другими сущностями.

### 2.3. RCM — Rights & Compliance Machine

**RCM** — это сервис проверки прав, лицензий и юридических ограничений.

Он отвечает за то, чтобы Mecorion работал только с разрешённым контентом.

RCM проверяет:

* есть ли у Mecorion право хранить файл;
* есть ли право транслировать файл пользователям;
* можно ли показывать контент в конкретной стране;
* можно ли транскодировать файл;
* можно ли использовать постер, обложку, субтитры;
* действует ли лицензия;
* кто является правообладателем;
* на каком основании контент разрешён;
* истёк ли срок договора;
* есть ли территориальные ограничения.

---

## 3. Общая схема работы

```text
                         ┌────────────────────────┐
                         │  User / Admin / System  │
                         │  query: "Киану Ривз"    │
                         └───────────┬────────────┘
                                     │
                                     ▼
                         ┌────────────────────────┐
                         │ Query Gateway           │
                         │ нормализация запроса    │
                         └───────────┬────────────┘
                                     │
                                     ▼
┌────────────────────────────────────────────────────────────────┐
│ BDSM / Big Data Search Machine                                 │
│ Поиск информации о субъекте                                    │
├────────────────────────────────────────────────────────────────┤
│ 1. Entity Search                                                │
│ 2. Entity Disambiguation                                        │
│ 3. Source Connectors                                            │
│ 4. Metadata Extraction                                          │
│ 5. Relation Graph Builder                                       │
│ 6. Timeline Builder                                             │
│ 7. Confidence Scoring                                           │
│ 8. JSON Profile Builder                                         │
└───────────────────────────┬────────────────────────────────────┘
                            │
                            ▼
                 ┌──────────────────────┐
                 │ Subject Profile JSON  │
                 │ "Киану Ривз"          │
                 └──────────┬───────────┘
                            │
             ┌──────────────┴──────────────┐
             ▼                             ▼
┌────────────────────────┐      ┌────────────────────────┐
│ Mecorion DB             │      │ CSDM                   │
│ metadata/index/history  │      │ content search/delivery│
└────────────────────────┘      └───────────┬────────────┘
                                            │
                                            ▼
                                ┌────────────────────────┐
                                │ RCM                    │
                                │ rights/compliance check│
                                └───────────┬────────────┘
                                            │
                          ┌─────────────────┴─────────────────┐
                          ▼                                   ▼
              ┌──────────────────────┐            ┌──────────────────────┐
              │ Allowed content       │            │ Rejected/blocked      │
              │ download/import       │            │ no rights/no proof    │
              └──────────┬───────────┘            └──────────────────────┘
                         │
                         ▼
              ┌──────────────────────┐
              │ Mecorion S3 Storage   │
              │ media/object files    │
              └──────────┬───────────┘
                         │
                         ▼
              ┌──────────────────────┐
              │ Mecorion DB           │
              │ content records       │
              └──────────────────────┘
```

---

## 4. Принцип разделения ответственности

В системе важно не смешивать поиск информации, доставку файлов и юридическую проверку.

```text
BDSM отвечает на вопрос:
"Что это за субъект и с чем он связан?"

RCM отвечает на вопрос:
"Имеем ли мы право работать с этим контентом?"

CSDM отвечает на вопрос:
"Где получить разрешённый контент и как доставить его в хранилище?"
```

Краткая формула:

```text
BDSM создаёт знание.
RCM разрешает действие.
CSDM доставляет контент.
```

---

## 5. BDSM — Big Data Search Machine

### 5.1. Назначение

BDSM — это поисковый и аналитический сервис, который по запросу собирает структурированный профиль субъекта.

Примеры запросов:

```json
{
  "query": "КИНО",
  "entityType": "music_artist",
  "locale": "ru-RU"
}
```

```json
{
  "query": "Киану Ривз",
  "entityType": "person",
  "locale": "ru-RU"
}
```

```json
{
  "query": "Моргенштерн",
  "entityType": "music_artist",
  "locale": "ru-RU"
}
```

### 5.2. Основные задачи BDSM

BDSM должен уметь:

* принимать поисковый запрос;
* определять тип сущности;
* искать совпадения во внешних источниках;
* отличать похожие сущности друг от друга;
* собирать внешние идентификаторы;
* находить связанные сущности;
* строить хронологию;
* собирать биографию;
* собирать список работ;
* собирать медиа-упоминания;
* нормализовать данные;
* оценивать достоверность источников;
* формировать единый JSON.

### 5.3. Внутренние модули BDSM

```text
BDSM
├── Query Parser
│   └── разбирает запрос: "Киану Ривз", "КИНО", "Моргенштерн"
│
├── Entity Resolver
│   └── определяет сущность: человек, группа, фильм, бренд, канал
│
├── Disambiguation Engine
│   └── отличает "Кино" группу от слова "кино"
│
├── Source Connectors
│   ├── Wikidata
│   ├── Wikipedia
│   ├── MusicBrainz
│   ├── Discogs
│   ├── IMDb / TMDb
│   ├── YouTube metadata
│   ├── official websites
│   └── partner APIs
│
├── Metadata Normalizer
│   └── приводит разные форматы к единой структуре
│
├── Relation Graph Builder
│   └── строит связи: человек → фильм → роль → год
│
├── Timeline Builder
│   └── строит хронологию событий
│
├── Confidence Scoring
│   └── считает достоверность данных
│
└── Profile JSON Builder
    └── выдаёт единый JSON-профиль
```

### 5.4. Пример результата BDSM

Для запроса **«Киану Ривз»** BDSM должен вернуть не просто текст, а структурированный профиль:

```json
{
  "subject": {
    "id": "internal-generated-id",
    "type": "person",
    "canonicalName": "Keanu Reeves",
    "displayName": {
      "ru": "Киану Ривз",
      "en": "Keanu Reeves"
    },
    "description": "Actor, musician and producer",
    "biography": {
      "summary": "...",
      "sources": [
        {
          "type": "wikipedia",
          "url": "...",
          "confidence": 0.8
        }
      ]
    }
  },
  "externalIds": {
    "wikidata": "Q43416",
    "imdb": "nm0000206",
    "tmdb": "...",
    "musicbrainz": "..."
  },
  "relations": [
    {
      "type": "acted_in",
      "targetType": "movie",
      "title": "The Matrix",
      "year": 1999,
      "source": "tmdb",
      "confidence": 0.95
    },
    {
      "type": "member_of",
      "targetType": "music_group",
      "title": "Dogstar",
      "source": "wikidata",
      "confidence": 0.9
    }
  ],
  "timeline": [
    {
      "date": "1964-09-02",
      "type": "birth",
      "title": "Born"
    },
    {
      "date": "1999-03-31",
      "type": "movie_release",
      "title": "The Matrix"
    }
  ]
}
```

### 5.5. Статусы задач BDSM

```text
created
searching
resolving_entity
collecting_sources
normalizing
building_graph
completed
needs_review
failed
```

---

## 6. CSDM — Content Search and Delivery Machine

### 6.1. Назначение

CSDM — это сервис, который получает от BDSM структурированные цели и занимается поиском, получением, проверкой и доставкой разрешённого контента.

Он не должен самостоятельно решать, можно ли использовать контент. Для этого он обращается в RCM.

### 6.2. Основные задачи CSDM

CSDM должен уметь:

* принимать список объектов для поиска;
* искать разрешённые источники контента;
* работать с партнёрскими API;
* принимать файлы от правообладателей;
* скачивать разрешённые файлы;
* проверять целостность файлов;
* извлекать технические метаданные;
* загружать файлы в S3;
* создавать записи в БД;
* связывать файлы с субъектами;
* отслеживать статус доставки.

### 6.3. Внутренние модули CSDM

```text
CSDM
├── Content Request Parser
│   └── получает задачу: найти фильм, альбом, клип, интервью
│
├── Source Finder
│   └── ищет источники получения контента
│
├── Rights Check Adapter
│   └── спрашивает RCM, можно ли работать с контентом
│
├── Download / Ingest Worker
│   └── скачивает или принимает файл от партнёра
│
├── File Validator
│   └── проверяет формат, размер, hash, битрейт, длительность
│
├── Metadata Extractor
│   └── ffprobe, mediainfo, audio metadata, subtitles
│
├── S3 Uploader
│   └── кладёт объект в Mecorion S3
│
├── DB Writer
│   └── пишет записи в PostgreSQL
│
└── Job Tracker
    └── хранит статусы задач
```

### 6.4. Пример объектов в S3

```text
s3://mecorion-media/video/movies/the-matrix-1999/master/source.mkv
s3://mecorion-media/video/movies/the-matrix-1999/poster.jpg
s3://mecorion-media/video/movies/the-matrix-1999/subtitles/ru.vtt
s3://mecorion-media/video/movies/the-matrix-1999/subtitles/en.vtt
```

### 6.5. Статусы задач CSDM

```text
created
waiting_rights_check
rights_rejected
source_searching
ready_to_ingest
downloading
validating
uploading_to_s3
writing_database
completed
failed
```

---

## 7. RCM — Rights & Compliance Machine

### 7.1. Назначение

RCM — это сервис проверки прав и юридических ограничений.

Он должен защищать платформу от незаконного хранения и распространения контента.

### 7.2. Основные задачи RCM

RCM должен проверять:

* можно ли хранить файл;
* можно ли показывать файл пользователям;
* можно ли транскодировать файл;
* можно ли использовать постер или обложку;
* можно ли использовать субтитры;
* в каких странах разрешён показ;
* в какой период действует лицензия;
* кто является правообладателем;
* какой договор или разрешение подтверждает право;
* истёк ли срок лицензии;
* есть ли ограничения на тип использования.

### 7.3. Возможные статусы прав

```text
unknown
metadata_only
permission_requested
licensed
public_domain
creative_commons
partner_provided
blocked
expired
restricted_by_region
manual_review_required
```

### 7.4. Пример ответа RCM

```json
{
  "content": {
    "title": "The Matrix",
    "type": "movie",
    "year": 1999
  },
  "rights": {
    "status": "licensed",
    "territories": ["RU", "KZ", "AM"],
    "validFrom": "2026-01-01",
    "validUntil": "2027-01-01",
    "allowedActions": ["store", "stream", "transcode"],
    "source": "partner_contract",
    "contractId": "contract-123"
  }
}
```

Если прав нет, CSDM не должен скачивать и сохранять файл. В таком случае можно сохранить только метаданные, если это допустимо:

```text
title
description
external IDs
source references
status: metadata_only
```

---

## 8. Поток работы на примере «Киану Ривз»

```text
1. Админ вводит:
   "Киану Ривз"

2. BDSM:
   - определяет, что это person
   - находит Keanu Reeves
   - получает Wikidata ID
   - получает IMDb/TMDb ID
   - собирает биографию
   - собирает фильмографию
   - находит музыкальную группу Dogstar
   - собирает связи с фильмами, сериалами, играми, интервью
   - строит JSON-профиль

3. Mecorion показывает админу preview:
   - это тот Киану Ривз?
   - какие сущности импортировать?
   - фильмы?
   - музыка?
   - интервью?
   - телешоу?

4. Админ выбирает:
   импортировать фильмографию и музыку

5. CSDM получает список content targets:
   - The Matrix
   - John Wick
   - Speed
   - Dogstar albums

6. CSDM спрашивает RCM:
   есть ли права?

7. RCM отвечает:
   - The Matrix: нет прав → metadata_only
   - John Wick: licensed → можно доставить
   - Dogstar album: partner_provided → можно доставить
   - интервью с YouTube: проверить лицензию

8. CSDM:
   - доставляет разрешённый контент в S3
   - создаёт записи в БД
   - связывает файлы с Киану Ривзом

9. Пользователь Mecorion видит:
   - страницу Киану Ривза
   - биографию
   - фильмографию
   - доступный легальный контент
   - недоступный контент как metadata-only, если это разрешено
```

---

## 9. Возможный API

### 9.1. BDSM Discovery API

```http
POST /bigdata/discovery
```

Пример тела запроса:

```json
{
  "query": "Киану Ривз",
  "entityType": "person",
  "depth": "full",
  "locale": "ru-RU"
}
```

Пример ответа:

```json
{
  "jobId": "discovery-job-id",
  "status": "completed",
  "subjectProfile": {
    "type": "person",
    "canonicalName": "Keanu Reeves",
    "relations": [],
    "timeline": [],
    "externalIds": {}
  }
}
```

### 9.2. CSDM Delivery API

```http
POST /content/delivery/jobs
```

Пример тела запроса:

```json
{
  "source": "bigdata_discovery",
  "subjectId": "subject-id",
  "targets": [
    {
      "type": "movie",
      "title": "John Wick",
      "year": 2014,
      "externalIds": {
        "tmdb": "..."
      }
    }
  ],
  "rightsPolicy": "licensed_only"
}
```

Пример ответа:

```json
{
  "deliveryJobId": "delivery-job-id",
  "status": "waiting_rights_check"
}
```

---

## 10. Возможная структура БД

### 10.1. Bigdata schema

```text
bigdata.subjects
bigdata.subject_aliases
bigdata.subject_external_ids
bigdata.subject_relations
bigdata.metadata_sources
bigdata.metadata_claims
bigdata.discovery_jobs
```

Назначение:

* хранение субъектов;
* хранение алиасов;
* хранение внешних ID;
* хранение связей;
* хранение источников;
* хранение утверждений из разных источников;
* хранение задач поиска.

### 10.2. Content schema

```text
content.content_items
content.content_relations
content.media_assets
content.storage_objects
content.delivery_jobs
```

Назначение:

* хранение контентных объектов;
* связь контента с субъектами;
* хранение медиаактивов;
* хранение S3-объектов;
* хранение задач доставки.

### 10.3. Rights schema

```text
rights.rights_records
rights.licenses
rights.contracts
rights.restrictions
```

Назначение:

* хранение статусов прав;
* хранение лицензий;
* хранение договоров;
* хранение территориальных и временных ограничений.

---

## 11. Принцип metadata claims

BDSM не должен сразу создавать “официальную истину” в Mecorion.

Он должен собирать утверждения из источников.

Примеры:

```text
Wikidata утверждает: Киану Ривз актёр.
TMDb утверждает: Киану Ривз участвовал в The Matrix.
MusicBrainz утверждает: Киану Ривз связан с Dogstar.
IMDb утверждает: Киану Ривз играл такую-то роль.
```

Такие утверждения нужно хранить как `metadata_claims`.

После этого Mecorion может:

* принять утверждение;
* отклонить утверждение;
* отправить на ручную проверку;
* сравнить с другими источниками;
* повысить или понизить уровень доверия.

Пример claim:

```json
{
  "subject": "Keanu Reeves",
  "claimType": "acted_in",
  "target": "The Matrix",
  "source": "tmdb",
  "confidence": 0.95,
  "status": "accepted"
}
```

---

## 12. Источники данных

Для разных направлений можно использовать разные источники.

### 12.1. Универсальные источники

```text
Wikidata
Wikipedia
official websites
partner APIs
public registries
verified social profiles
```

### 12.2. Музыка

```text
MusicBrainz
Discogs
Genius
Spotify metadata
Apple Music metadata
YouTube Music metadata
official label APIs
```

### 12.3. Кино и сериалы

```text
TMDb
IMDb metadata
Wikidata
Wikipedia
official studio APIs
partner catalogs
```

### 12.4. Блогеры и тиктокеры

```text
YouTube metadata
TikTok metadata
Instagram metadata
Twitch metadata
VK metadata
Telegram public channels
official websites
verified profiles
```

### 12.5. Контент от партнёров

```text
partner FTP
partner S3
partner API
manual upload
contract-based delivery
licensed catalog feeds
```

---

## 13. MVP-этапы

### MVP-1: BDSM для музыкальных артистов

Цель:

* искать артиста;
* получать биографию;
* получать альбомы;
* получать треки;
* строить хронологию;
* собирать внешние ID.

Источники:

```text
MusicBrainz
Wikidata
Wikipedia
Discogs
Genius
```

### MVP-2: BDSM для актёров и режиссёров

Цель:

* искать человека;
* получать биографию;
* получать фильмографию;
* получать сериалы;
* получать роли;
* получать связи с проектами.

Источники:

```text
Wikidata
Wikipedia
TMDb
IMDb metadata
```

### MVP-3: CSDM для licensed audio

Цель:

* получать разрешённые аудиофайлы;
* загружать их в S3;
* извлекать длительность, битрейт, формат;
* создавать записи в БД;
* связывать треки с артистами и альбомами.

### MVP-4: CSDM для licensed video

Цель:

* получать разрешённые видеофайлы;
* загружать фильмы/сериалы/клипы в S3;
* извлекать технические метаданные;
* создавать записи в БД;
* связывать видео с субъектами.

### MVP-5: Единый subject graph

Цель:

* связать музыку, кино, блогеров, интервью, людей, группы, компании и медиаобъекты в один граф сущностей.

Пример:

```text
Keanu Reeves
├── acted_in → The Matrix
├── acted_in → John Wick
├── member_of → Dogstar
├── voiced_in → Cyberpunk 2077
└── appeared_in → interviews / shows / events
```

---

## 14. Ключевые принципы

### 14.1. Законность

Mecorion должен работать только с легальным контентом.

Запрещено:

* автоматически скачивать пиратский контент;
* обходить защиту;
* хранить контент без прав;
* распространять контент без лицензии;
* использовать сомнительные источники без проверки.

Разрешено:

* собирать метаданные;
* индексировать разрешённые данные;
* работать с открытыми API;
* получать контент от правообладателей;
* работать с public domain;
* работать с Creative Commons, если лицензия это позволяет;
* хранить licensed / partner-provided контент.

### 14.2. Разделение данных и файлов

Метаданные и медиафайлы должны обрабатываться отдельно.

```text
BDSM работает с метаданными.
CSDM работает с файлами.
RCM проверяет права.
```

### 14.3. Проверяемость

Каждое утверждение должно иметь источник.

Пример:

```text
source
source_url
external_id
confidence
collected_at
status
```

### 14.4. Ручная модерация

Автоматизация не должна сразу публиковать спорные данные.

Для сомнительных случаев нужен статус:

```text
manual_review_required
```

### 14.5. Масштабируемость

Система должна поддерживать добавление новых источников через connectors/adapters.

Пример:

```text
source_connectors/
├── wikidata
├── wikipedia
├── musicbrainz
├── discogs
├── tmdb
├── youtube
├── partner_api
└── custom_parser
```

---

## 15. Итоговая концепция

Mecorion Bigdata Machine — это не обычный парсер и не простой поисковик.

Это система, которая:

```text
1. Понимает, что именно ищет пользователь или админ.
2. Находит правильную сущность.
3. Собирает данные из разных источников.
4. Проверяет и нормализует информацию.
5. Строит связи между людьми, проектами и контентом.
6. Формирует JSON-профиль.
7. Проверяет права на медиаобъекты.
8. Доставляет разрешённый контент в S3.
9. Создаёт записи в БД.
10. Делает контент доступным внутри Mecorion.
```

Краткая архитектурная формула:

```text
BDSM → knowledge discovery
RCM → rights validation
CSDM → legal content delivery
Mecorion DB + S3 → storage and platform access
```

Итоговая цель — создать автоматизированную фабрику поиска, проверки, доставки и индексирования контента для всей экосистемы Mecorion.
