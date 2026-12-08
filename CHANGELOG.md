_Created: 13-06-2026 · Last updated: 20-09-2026_

# Changelog

All notable changes to GRA are documented here.

This repository does not currently publish versioned release notes. Entries use
dated maintenance snapshots; keep upcoming work under [Unreleased] until it is
ready for a dated entry.

## [Unreleased]

### Fixed
- 2026-12-08 H8842 — `vn/gra-dev/pywork/updateByLine.py`: отказ на номер
  строки < 1 (раньше `0` молча правил ПОСЛЕДНЮЮ строку и выходил с кодом 0).

### Changed
- 2026-09-20 H5174 — docs/SUBWORKFLOW_MANUAL.md: новая секция §3.6 «gra-dev —
  the gra9 display prototype» (runbook крупнейшей файловой массы репо):
  entry point `vn/gra-dev/` → `sh redo.sh`, вся pywork-цепочка
  (redo_hw → redo_xml/xmllint → sqlite + webtc2 query_dump + graab), input-prep
  из gra9.zip, prerequisites (python3/xmllint/sqlite3 CLI), php/js-сторона
  (web/webtc{,1,2}, mobile1, transcoders; dal.php → web/sqlite/*.sqlite;
  XAMPP-раскладка cologne/gra/web, без MySQL), provenance-статус; +
  cheat-sheet, 3 строки symptom→cause→cure, §4 prerequisites. Раздел написан
  по фактическому коду (скрипты прочитаны); непроверенное помечено Unverified.
  Там же: строка CHANGELOG от 18-09 про tools/recall_vector.py/recall_index.py
  помечена misattributed — файлы живут в gasyoun/Uprava tools/ (коммит
  7ba6d566b — коммит Uprava, в GRA его нет); docs/KASSA_...18-09 перемещён в
  Uprava reports/ с redirect-стабом.
- 2026-09-19 H5148 — полная миграция transcoder на indic_transliteration 2.3.82:
  две байт-идентичные самописные FSM-копии (verbs01/transcoder.py,
  vn/grametaAB_multihw/transcoder.py, 411 строк каждая) заменены стаб-заглушками
  над единственным движком indic_translit_migration/transcoder_engine.py
  (без-состоянийные таблицы — через библиотечный SchemeMap; stateful slp1_deva —
  компактный порт FSM). XML-таблицы и API вызывающих скриптов не изменились.
  Верификация: difftest.py 429 977 случаев байт-в-байт + end-to-end revisek2.py
  (864 changes, байт-идентично). Отчёт:
  indic_translit_migration/H5148_transcoder_liquidation_report.md.

### Added
- 2026-09-19 ocr-pilot/ — H5146 OCR-пилот страницы 0587 Cologne-скана gra:
  пайплайн Хелльвига не существует (проверка web+GitHub; единственная
  публикация OCRopus-2009 без кода), заменён Sanskrit fine-tuned
  Qwen2.5-VL (GGUF Q4_K_M); CER 0.986 page-level (GT 506 симв., распознано
  16), run1↔run2 байт-идентичны; вердикт — OCR не заменяет ручную
  транскрипцию; систематика + дифф в [ocr-pilot/README.md](ocr-pilot/README.md).
- 2026-09-18 docs/KASSA_TOCHKA_VS_PARTNER_TCO_COMPARE_18-09-2026.md — TCO-сравнение
  онлайн-кассы 54-ФЗ: банк Точка (покупка комплекта / облачная подписка) против
  партнёрской аренды («Специальный тариф №1»); облачная подписка Точки исключена —
  факт 5 000–15 000 ₽/мес против заявленных «от 1 350». Конкурентный анализ 18-09:
  новый лидер DigitalKassa — 63 670 ₽/36 мес = 1 769 ₽/мес (−28% к аренде),
  нативная интеграция с Точкой; партнёрская аренда (2 457 ₽/мес) — запасной
  вариант (единственный письменный фикс цены 36 мес и безлимит чеков).
  Moved 20-09-2026: файл не по теме репо, перевезён в
  [gasyoun/Uprava reports/](https://github.com/gasyoun/Uprava/blob/main/reports/KASSA_TOCHKA_VS_PARTNER_TCO_COMPARE_18-09-2026.md);
  на старом пути — однострочный redirect-стаб.
- 2026-09-18 ~~tools/recall_vector.py + tools/recall_index.py (коммит 7ba6d566b)~~ —
  misattributed — fixed 20-09-2026: запись относится к репо
  [gasyoun/Uprava](https://github.com/gasyoun/Uprava), где оба файла реально живут
  (`tools/recall_vector.py`, `tools/recall_index.py`; коммит 7ba6d566b — коммит
  Uprava «recall: WAL + busy_timeout on vec DB, BM25 fallback when vector tier
  fails», в истории GRA его нет). Суть: починка гонки vec-БД: WAL + busy_timeout
  на подключении, деградация в BM25 вместо «database is locked» при
  недоступности векторного тира. В GRA таких файлов нет и не было.

## [1.0.0] - 2026-06-13

### Added
- Added this changelog so repository-level changes have a stable home.
- Recorded the current repository purpose: Grassmann, Hermann; Wörterbuch zum Rig-Veda.

### Recent Git History
- 2026-05-29 ai-wip: add .pre-commit-config.yaml (yaml-only)
- 2026-05-29 ai-wip: add CodeQL SAST workflow (php)
- 2026-05-29 ai-wip: add .github/dependabot.yml for GitHub Actions auto-updates
- 2026-05-29 fix(ci): smarter change-file validator + per-repo excludes

_Dr. Mārcis Gasūns_
