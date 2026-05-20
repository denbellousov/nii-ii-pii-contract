# nii-ii-pii-contract Changelog

Изменения PII pipeline contract'а между ФриРоут (gateway) и ФриВайб (BFF).

Формат — [Keep a Changelog](https://keepachangelog.com/ru/1.1.0/).

---

## [v3.0.0] — 2026-05-20

Initial release. Извлечён из `denbellousov/nii-ii-freeroute/bifrost/plugins/pii/CONTRACT.md` после M4 cutover.

### Содержимое

- **CONTRACT.md** — 15 EntityType классов (6 M2 + 5 M3 RU-domain + 4 NER).
- **fixtures/pii-fixtures.yaml** — 60+ regex M2/M3 cross-validation cases.
- **fixtures/ner-fixtures.yaml** — 22 NER M4 cases (PERSON/LOCATION/ORG/DATE, требуют sidecar).

### Архитектурные решения зафиксированы

- **Shared sidecar (Option A++)** — единый Python sidecar (Natasha slovnet + DatesExtractor) на Coolify internal network, обслуживает обе стороны для parity by construction.
- **Offset convention (F-21)** — sidecar возвращает Python codepoint offsets, consumers конвертируют в native (Go byte / JS UTF-16) с **mandatory defensive `slice == value` check**.
- **Priority ordering (F-20)** — `regex M2/M3 > NER M4`. Detereministic checksum побеждает probabilistic CRF.
- **Fail-mode policy (D-1)** — fail-closed для cross-border провайдеров (152-ФЗ enforcement), fail-loud для RU.
- **Strong-context checksum-fail policy** — INN/OGRN с full keyword («физического лица», «ОГРНИП») матчатся даже на checksum-fail (recall priority для enforcement).

### Maintainers

- ФриРоут (gateway): @denbellousov
- ФриВайб (BFF): @denbellousov

### Известные carve-out'ы (M4.1+)

- Encrypted-at-rest для `pii_audit.db` (gateway-side).
- CVE scan в CI обеих сторон.
- Retention policy для audit DB (152-ФЗ ст. 22.1).
- M5: `tokenize` mode с mapping store.
- M6: `PostLLMHook` re-scrub ответа модели.
