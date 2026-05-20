# PII Plugin — контракт API и реализационный план

**Текущая версия контракта:** **v3** (с 2026-05-20, ФриРоут v0.7.0+)
**Предыдущие версии:** v2 (2026-05-19, M3 RU-domain), v1 (M2 spike)
**Стороны:** ФриРоут (имплементация) ↔ ФриВайб BFF (клиент)

## История версий

- **v3** (2026-05-20) — M4 NER: 4 новых класса (PERSON, LOCATION, ORG, DATE)
  через shared Python sidecar (Natasha slovnet + DatesExtractor). Option A++
  (shared deployment): gateway-side Bifrost вызывает тот же container
  `pii-sidecar:62086` на Coolify internal network, что и ФриВайб BFF.
  Identical Natasha checkpoint → cross-validation parity by construction.
- **v2** (2026-05-19) — M3 hardening: 5 новых RU-domain классов (INN_10,
  INN_12, OGRN, BIK, ACCOUNT_RU, OMS_POLICY) с ФНС/ЦБ checksum + strict
  context-keyword + negative-context для PASSPORT/PHONE.
- **v1** (2026-05-19) — M2 baseline: 6 классов с regex-only detection
  (PHONE, EMAIL, PASSPORT, SNILS, IBAN, CARD_PAN). Поддерживается до
  2026-06-23 (2 недели после v2 cutover) с deprecation warning в audit.

> Этот документ — финальная спецификация API, согласованная по результатам
> переписки:
>
> - входящий запрос: `letter-to-freeroute-pii-pipeline-2026-05-19.md`
> - ответ ФриРоут: `letter-from-freeroute-pii-pipeline-2026-05-19.md`
> - ACK ФриВайб: `letter-to-freeroute-pii-ack-2026-05-19.md`

---

## 1. Область применения

Pre-provider санитизация персональных данных в запросах к зарубежным LLM-провайдерам (OpenAI, Anthropic, Google, OpenRouter, Bedrock и др.) для соответствия 152-ФЗ. Срабатывает на уровне `LLMPlugin.PreLLMHook` в Bifrost-pipeline'е, до отправки запроса в провайдера.

### 1.1. EntityType enum (v2)

| Класс | Введён | Контекст | Checksum | Source-of-truth |
|---|---|---|---|---|
| **M2 baseline (v1+):** | | | | |
| `PHONE` | v1 | optional | — | RU `+7/8/7 + 10 digits`, E.164 |
| `EMAIL` | v1 | — | — | RFC 5322 simplified |
| `PASSPORT` | v1 | optional + negative | — | 4+6 digits с keyword «паспорт» |
| `SNILS` | v1 | optional | ПФР 9-2 mod 101 | 11 digits XXX-XXX-XXX XX |
| `IBAN` | v1 | — | length-only | ISO 13616 |
| `CARD_PAN` | v1 | — | Luhn | 13-19 digits |
| **M3 RU-domain (v2):** | | | | |
| `INN_10` | v2 | **required** «ИНН» | ФНС weighted-sum | 10 digits юрлица |
| `INN_12` | v2 | **required** «ИНН» | ФНС double-check | 12 digits физлица |
| `OGRN` | v2 | **required** «ОГРН[ИП]» | first12 mod 11 mod 10 | 13 digits |
| `BIK` | v2 | **required** «БИК» | prefix `04` | 9 digits |
| `ACCOUNT_RU` | v2 | **required** «р/с»/«счёт»/«корр-счёт» | prefix whitelist | 20 digits |
| `OMS_POLICY` | v2 | **required** «полис ОМС»/«ОМС» | not-all-same | 16 digits |
| **M4 NER (v3, 2026-05-20):** | | | | |
| `PERSON` | v3 | NER (slovnet PER) | — | ФИО (Natasha) — confidence 0.85 |
| `LOCATION` | v3 | NER (slovnet LOC) | — | адрес/город — confidence 0.85 |
| `ORG` | v3 | NER (slovnet ORG) | — | название организации — confidence 0.75 |
| `DATE` | v3 | DatesExtractor | — | даты в любом формате — confidence 0.92 |

**Priority overlap-resolution (v3):**

```
PERSON (80) > LOCATION/ORG/DATE (75) > INN_10/12/OGRN/BIK/ACC_RU/OMS (70)
  > PASSPORT (60) > SNILS (50) > CARD_PAN (40) > IBAN (30) > PHONE (20) > EMAIL (10)
```

NER выше M3 regex-классов чтобы PERSON «съел» бы случайный 10-digit ИНН
если оба сматчатся на одном span'е. ML-сигнал с context-encoder'ом
сильнее regex surface'а.

### 1.2. Что отложено

- **M5:** `tokenize` mode + mapping store с restoration.
- **M6-M7:** `PostLLMHook` re-scrub, `showReplacementChains` admin-feature.
- **M5+:** отдельный sidecar deployment на gateway-side (defence-in-depth
  изоляция). Сейчас Option A++ shared-sidecar обоснован однонаправленным
  trust boundary (gateway+BFF на одном VPS, internal docker-сеть).

### 1.3. Migration v1 → v2 → v3

| Аспект | v1 | v2 | v3 |
|---|---|---|---|
| Header | `X-PII-Pipeline-Version: v1` | `…v2` | `…v3` |
| Classes count | 6 | 11 | **15** |
| NER detection | — | — | Python sidecar (Natasha) |
| Gateway sidecar | — | — | `http://pii-sidecar:62086` (shared with BFF) |
| Cross-validation | regex parity | regex parity | regex + NER parity by container-identity |

**Grace period для v1/v2:**
- v1 → v2: до **2026-06-23**
- v2 → v3: до **2026-07-20** (NER opt-in; v2 без NER остаётся валидной)

После grace — `X-PII-Pipeline-Version: vN` отвергается HTTP 426 Upgrade Required. До этого — принимаем с deprecation warning в audit-log.

---

## 2. API контракт

### 2.1. Request body extension (clients → gateway)

К существующему OpenAI-совместимому payload BFF может добавить блок `privacy`:

```json
{
  "model": "openrouter/anthropic/claude-sonnet-4.6",
  "messages": [...],
  "metadata": {
    "team": "platform-backend",
    "user": "u-1234"
  },
  "privacy": {
    "mode": "redact",
    "allowCrossBorder": false,
    "showReplacementChains": false
  }
}
```

| Поле | Тип | Default | Семантика |
|---|---|---|---|
| `privacy.mode` | `"redact" \| "substitute" \| "tokenize"` | `redact` | M2: только `redact`; `substitute`/`tokenize` falls back to `redact` |
| `privacy.allowCrossBorder` | bool | `false` (secure default) | Если `true` — санитизация пропускается (audit-log фиксирует override) |
| `privacy.showReplacementChains` | bool | `false` | M2: игнорируется; M7: вернёт массив `replacementChains[]` в response |
| `privacy.providerClass` | (server-resolved) | — | **Игнорируется в payload.** Резолвится gateway'ем через `provider-trust-class.yaml` |
| `metadata.team` | string | — | Tenant id для audit isolation. Также читается из VK metadata (server-side, надёжнее) |
| `metadata.user` | string | — | User id для audit |

### 2.2. Required header

```
X-PII-Pipeline-Version: v1
```

Совместимость:

- `v1` ↔ server `v1`: обрабатываем.
- `v2` ↔ server `v1`: server возвращает `426 Upgrade Required` с `{"error":"pii pipeline version mismatch, server=v1 client=v2"}`.
- `v1` ↔ server `v2`: server обрабатывает с warning в audit-log (`pipeline_version_mismatch`).
- Header отсутствует: trust client = `v1` (legacy compat).

### 2.3. Response semantics

- M2: response не модифицируется. Если санитизация была применена — response пришёл от LLM на основе `[REDACTED_*]` placeholder'ов и эти placeholder'ы могут быть в ответе (если модель их повторила). Это **ожидаемо** на M2.
- M6+: добавится `PostLLMHook` который re-scrub ответ и/или восстановит токенизированные сущности.

### 2.4. Error responses

Plugin **не возвращает ошибки** клиенту в M2 (design: PII pipeline не должен ломать прод-инференс). Все ошибки санитизации → audit-log + warning в gateway-логах, request проходит без модификации.

---

## 3. Provider trust resolution

`bifrost/plugins/pii/config/provider-trust-class.yaml`:

```yaml
version: 1
trust_classes:
  ru:
    description: "Российские провайдеры, ПДн не покидают РФ"
    providers: []   # На M2 пусто. При подключении GigaChat / YandexGPT → добавить сюда после review с ФриВайб.
  external:
    description: "Зарубежные провайдеры, требуют санитизации"
    providers:
      - openai
      - anthropic
      - openrouter
      - vertex
      - bedrock
      - fal
      - groq
      - cohere
      - mistral
      - azure
      - ollama
```

**Правила изменений:**

- Owner: команда ФриРоут.
- Read-доступ: GitHub repo (public для тех, у кого есть pull access).
- Изменения: через PR с обязательным review с обеих сторон (ФриВайб = `pii-policy-reviewer` GitHub team).
- SLA на review со стороны ФриВайб: ≤ 1 рабочий день.

---

## 4. Audit-лог

### 4.1. Schema

SQLite-таблица `pii_sanitization_events` в `pii_audit.db` (отдельный файл, не `config.db`/`logs.db`):

| Поле | Тип | Назначение |
|---|---|---|
| `id` | INTEGER PK | autoincrement |
| `ts` | INTEGER | unix nanoseconds |
| `request_id` | TEXT | `X-Request-ID` или Bifrost `gen-*` |
| `tenant_id` | TEXT | `metadata.team` (либо из VK metadata) |
| `provider_name` | TEXT | resolved provider |
| `trust_class` | TEXT | `ru` \| `external` |
| `mode` | TEXT | `redact` \| `substitute` \| `tokenize` |
| `sanitized` | INTEGER 0/1 | флаг «была ли модификация» |
| `counts_json` | TEXT | `{"PHONE":2,"EMAIL":1}` (агрегированные count'ы по типам) |
| `latency_ns` | INTEGER | время работы плагина |
| `error` | TEXT | если был — текст |
| `pipeline_version` | TEXT | `v1` etc. |

### 4.2. Что **НЕ** пишем

- Raw matched text (только counts по типам).
- Raw request body или response body.
- Полный VK string (только `tenant_id` от governance plugin).

Это сознательное ограничение: даже audit-store не должен содержать PII.

---

## 5. NER Sidecar архитектура (v3)

### 5.1. Deployment model — Option A++ (shared sidecar)

```
                                                  ┌─────────────────────┐
                                                  │ pii-sidecar:62086   │
                                                  │ Natasha slovnet NER │
                                                  │ + DatesExtractor    │
                                                  └──────────┬──────────┘
                                                             │
                              ┌──────────────────────────────┼────────┐
                              │       Coolify internal network         │
   ┌──────────────────┐       │                              │         │       ┌─────────────────┐
   │ ФриВайб BFF      │───────┤ POST /detect                 │         │───────│ ФриРоут Bifrost │
   │ apps/bff         │       │  (regex-first, NER second)   │         │       │ plugins/pii     │
   └──────────────────┘       │                              ▼         │       └─────────────────┘
                              └────────────────────────────────────────┘
```

**Обоснование shared deployment:**
- Identical Natasha checkpoint → результат NER идентичен с обеих сторон по построению.
- Один Coolify Application — один источник правды для версионирования NER модели.
- 152-ФЗ residency сохраняется — sidecar на тот же Saint Petersburg Beget VPS.
- Latency на internal docker DNS — sub-millisecond round-trip.

**Trade-off:** если ФриВайб redeploy'ит свой compose stack — sidecar
рестартует, gateway-side ловит ~2-5 сек 5xx. Mitigation: `SidecarClient`
на gateway-side имеет graceful-fallback — на error/timeout возвращает
regex-only matches (audit-log пишет `ner_fallback=true`).

### 5.2. HTTP контракт `POST /detect`

**Request:**
```json
{
  "text": "Иванов из Москвы родился 12.03.1985"
}
```

Опционально:
- `Authorization: Bearer <SIDECAR_TOKEN>` — defence-in-depth bearer, если ENV var настроена.
- `X-Request-ID: <id>` — propagated в sidecar logs для tracing.

**Response (HTTP 200):**
```json
{
  "count": 3,
  "byType": {"PERSON": 1, "LOCATION": 1, "DATE": 1},
  "entities": [
    {"type":"PERSON","value":"Иванов","start":0,"end":6,"confidence":0.85},
    {"type":"LOCATION","value":"Москвы","start":10,"end":16,"confidence":0.85},
    {"type":"DATE","value":"12.03.1985","start":25,"end":35,"confidence":0.92}
  ],
  "version": "v3"
}
```

**Errors:**
- `400 Bad Request` — пустой или невалидный JSON.
- `401 Unauthorized` — если `PII_SIDECAR_TOKEN` настроен, токен не совпал.
- `413 Request Too Large` — text > 50 000 chars.
- `500 Internal Server Error` — Natasha-pipeline крашнулся (gateway fallback).

### 5.2.1. Offset convention (F-21, v0.7.4 / 2026-05-20)

**Sidecar `/detect` возвращает `start` и `end` как индексы Unicode codepoint'ов** (Python `str` semantics — char-indexed). Каждый consumer ОБЯЗАН конвертировать в своё native string index space:

| Consumer | Language | Native indexing | Conversion strategy |
|---|---|---|---|
| Gateway | Go | byte (UTF-8) | `for i := range text` iterates by rune, `i` = byte offset → pre-compute `runeStart[codepoint] = byteOffset` map (`MatchesFromSidecar()`). |
| BFF | TypeScript/JS | UTF-16 code unit | `Array.from(text)` → codepoint array, accumulate `codePointAt().length` → `cpToU16[codepoint] = u16Offset` (`remapCodepointOffsets()`). |
| Future Mobile | Swift/Kotlin/etc. | depends | document conversion strategy when added. |

**Defensive check (MANDATORY на каждом consumer'е):**

После конвертации offset'ов, consumer ОБЯЗАН проверить: `text[converted_start:converted_end] == value`. Если не совпадает — entity дропается без сообщения об ошибке (safer than redacting wrong byte range).

**Rationale:** sidecar contract или версия `natasha` могут поменять offset semantics. Defensive check catch'ит это **до** того как corrupted text уйдёт в LLM-провайдера. Trade-off: lossy recall (skip entity) vs unsafe redact (corrupt UTF-8).

**Historical:** v0.7.0..v0.7.2 имели **silent UTF-8 corruption** на Cyrillic из-за интерпретации codepoint offsets как byte offsets. v0.7.3 hotfix добавил конвертацию, v0.7.4 — defensive check. См. также BFF `remapCodepointOffsets()` (commit `841ac53` в `denbellousov/nii-ii-freevibe`) для зеркального fix codepoint→UTF-16 (срабатывает на non-BMP — emoji).

### 5.3. Cross-validation parity-by-construction

Gateway Go-клиент (`plugins/pii/sidecar_client.go`) и BFF TypeScript-клиент
(`apps/bff/src/modules/pii/sidecar.ts`) делают **байт-идентичный** POST
к одному и тому же sidecar. Поэтому fixture-driven cross-validation
(`pii-fixtures.yaml`) выдаёт идентичные результаты — никаких регекс-разниц
быть не может; единственный источник недетерминизма — само Natasha
которое детерминировано (seed-free CRF inference).

### 5.4. Performance budget

| Метрика | Цель | Реальное (single-vCPU Coolify VPS) |
|---|---|---|
| Cold-start | ≤ 3 s | ~2 s (Natasha embeddings load) |
| p50 latency | ≤ 50 ms | ~30 ms (500-char text) |
| p95 latency | ≤ 200 ms | ~150 ms (2 KB text) |
| Memory steady | ≤ 400 MB | ~280 MB |
| Throughput | ≥ 50 RPS | ~80 RPS (2 uvicorn workers) |

### 5.5. Configuration reference (gateway plugin)

`config_plugins.config_json` (новые поля для v3):

```json
{
  "enable_ner": true,
  "sidecar_url": "http://pii-sidecar:62086",
  "sidecar_timeout_ms": 500,
  "ner_min_confidence": 0.0
}
```

| Поле | Тип | Default | Назначение |
|---|---|---|---|
| `enable_ner` | bool | `false` | M3-only baseline. `true` включает sidecar. |
| `sidecar_url` | string | `""` | Empty = NER disabled (M3-only режим). |
| `sidecar_timeout_ms` | int | `500` | Per-request timeout. После — fallback regex-only. |
| `ner_min_confidence` | float | `0.0` | Threshold. 0.85+ отрежет low-F1 ORG. |

---

## 5a. Extractability — реализация E1–E7

См. `letter-from-freeroute-pii-pipeline-2026-05-19.md` §5 для полной таблицы. Сжатая версия:

| # | Гарантия | Как достигается |
|---|---|---|
| E1 | Изолированный Go-модуль | `bifrost/plugins/pii/go.mod` (отдельный модуль, как `semanticcache`) |
| E2 | Ноль упоминаний в `core/` | `grep -r 'pii' bifrost/core/ --include='*.go'` → 0 hits |
| E3 | Отдельная БД | M2-3: SQLite-файл `pii_audit.db`. M4+: PG schema `pii_mapping_store` |
| E4 | Diff удаления = 0 LOC в `core/` | Plugin загружается через config; `core/` неприкосновенен |
| E5 | Feature-flag | `plugins[].enabled` в config + hot-reload через `PUT /api/config` |
| E6 | Runbook | `bifrost/plugins/pii/runbooks/pii-pipeline-disable.md` (≤ 30 мин откат) |
| E7 | Quarterly drill | Первый — после M2 deploy. Trackin: chat-notes обеих сторон |

---

## 6. Configuration reference

`config.plugins[]` запись:

```json
{
  "name": "pii",
  "type": "builtin",
  "enabled": true,
  "config": {
    "default_mode": "redact",
    "allow_cross_border_default": false,
    "header_version": "v1",
    "audit_store_path": "/app/bifrost-data/pii_audit.db",
    "enabled_entities": null,
    "provider_trust_classes": {
      "openrouter": "external",
      "openai": "external",
      "anthropic": "external"
    }
  }
}
```

`null` для `enabled_entities` = все 6 классов активны (PHONE / EMAIL / PASSPORT / SNILS / IBAN / CARD_PAN).

---

## 7. Метрики

В M2 plugin держит локальные atomic-счётчики:

- `total_requests` — все вызовы `PreLLMHook`.
- `sanitized_requests` — сколько запросов были модифицированы.
- `err_count` — внутренние ошибки plugin'а.

Эти метрики дампятся в `Cleanup()`. На M4+ будут exported через `telemetry` plugin (Prometheus).

---

## 8. Testing

### 8.1. Unit-тесты

`bifrost/plugins/pii/detectors_test.go` — 8 групп:

1. Safe text (no false positives).
2. Phone detection (4 формата + 1 negative).
3. Email detection (3 valid + 2 negative).
4. Passport detection (3 valid + 1 known FP).
5. SNILS validation (5 cases).
6. IBAN detection.
7. Luhn-validation (Stripe test PANs).
8. Card PAN detection.
9. SanitizeText end-to-end + filter by enabled types.
10. ResolvePolicy (3 сценария: ru, external, allowCrossBorder).

Запуск:

```bash
cd bifrost/plugins/pii
go test -v ./...
```

### 8.2. Smoke-test на стейдже

```bash
VK='sk-bf-d054113d-...'
curl -X POST -H "Authorization: Bearer $VK" \
  -H "X-PII-Pipeline-Version: v1" \
  'https://freeroute.aiopt.ru/v1/chat/completions' \
  -d '{
    "model":"openrouter/deepseek/deepseek-chat-v3.1",
    "messages":[{"role":"user","content":"Мой телефон +7 495 123 45 67 и email denis@example.com"}],
    "max_tokens":50,
    "privacy":{"mode":"redact"}
  }'

# Expected: audit-log в pii_audit.db содержит запись с counts={"PHONE":1,"EMAIL":1},
# модели ушёл текст "Мой телефон [REDACTED_PHONE] и email [REDACTED_EMAIL]".
```

### 8.3. Cross-validation с BFF

ФриВайб BFF имплементирует те же regex в `apps/bff/src/modules/pii/preview.ts`. На каждый release — cross-check одного и того же тест-набора с обеих сторон.

---

## 9. Open questions (для M3+)

Из ACK письма ФриВайб §4:

1. **Telegram-бот** проходит через тот же PII pipeline? **Ответ:** да — gateway/policy одинаковые. На M2 нет специфики, на M3+ при подключении document upload через бота — добавим UX preview как в чате.
2. **VibeAPI ключи (`sk-bf-*` напрямую)** — pipeline применяется? **Ответ:** да — это тот же `/v1/*` endpoint, тот же plugin. Single source of policy.
3. **PDF-экспорт ответа** с `[[TOKEN:...]]` — оставлять as-is или restore? **Тентативно:** as-is (admin видит token-форму, знает что это значит). Финальное решение на M7.

---

## 10. Версионирование контракта

| Версия | Дата | Изменения |
|---|---|---|
| **v1** | 2026-05-19 | Первая версия, M2 spike. Согласована тройным письмом (request + reply + ack). |

Следующая мажорная версия (v2) — при добавлении `substitute`/`tokenize` modes (M5).
