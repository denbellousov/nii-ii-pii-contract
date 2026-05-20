# nii-ii-pii-contract

**Shared contract + fixtures** для PII pipeline между:
- **ФриРоут (gateway-side)** — `denbellousov/nii-ii-freeroute` (Bifrost Go plugin `bifrost/plugins/pii/`)
- **ФриВайб (BFF-side)** — `denbellousov/nii-ii-freevibe` (TypeScript runner в `apps/bff/src/modules/pii/`)

## Назначение

Single source of truth для:

1. **`CONTRACT.md`** — спецификация API, EntityType enum, priority ordering, fail-mode policy, NER sidecar архитектура. Версионируется `vN` (текущая v3).
2. **`fixtures/pii-fixtures.yaml`** — regex M2/M3 cross-validation cases. Прогоняются на обеих сторонах с CI assertion `identical entity-list per case`.
3. **`fixtures/ner-fixtures.yaml`** — M4 NER cases. Требуют живого sidecar для прогона (CI `--with-sidecar` flag).

## Как использовать

### Из ФриРоут (Go gateway)

```go
// bifrost/plugins/pii/tests/load_fixtures.go (TBD)
// Git submodule в bifrost/plugins/pii/contract/
go test ./bifrost/plugins/pii/... -run TestFixtures
```

### Из ФриВайб (TypeScript BFF)

```bash
# git submodule в apps/bff/test/contract/
cd apps/bff && pnpm test -- pii-fixtures.test.ts
```

### Как submodule

```bash
git submodule add https://github.com/denbellousov/nii-ii-pii-contract.git contract
git submodule update --init --recursive
```

Альтернатива — CI fetch (curl/wget с pinned commit). Submodule предпочтительнее для locked-version reproducibility.

## Структура

```
nii-ii-pii-contract/
├── CONTRACT.md                 # source-of-truth, mirror of bifrost/plugins/pii/CONTRACT.md
├── fixtures/
│   ├── pii-fixtures.yaml       # regex M2/M3 (≥60 cases)
│   └── ner-fixtures.yaml       # M4 NER (≥22 cases, requires_sidecar: true)
├── CHANGELOG.md                # история изменений contract'а
├── README.md
└── LICENSE
```

## Версионирование

- Major version bump (`v3 → v4`) — breaking change в EntityType enum, API контракте, schema fixtures.
- Minor (`v3.1`) — добавление новых fixtures, без слома API.
- Каждый release — git tag `vMAJOR.MINOR`.

## Owners

| Side | Maintainer | Review SLA |
|---|---|---|
| ФриРоут | gateway team | ≤ 1 рабочий день |
| ФриВайб | BFF team | ≤ 1 рабочий день |

Изменения через PR с обязательным review с обеих сторон.

## Текущая версия

**v3** (2026-05-20) — 15 EntityType классов (6 M2 + 5 M3 RU-domain + 4 NER), shared Python sidecar (Natasha slovnet + DatesExtractor) на Coolify internal network.

См. `CHANGELOG.md` для полной истории.
