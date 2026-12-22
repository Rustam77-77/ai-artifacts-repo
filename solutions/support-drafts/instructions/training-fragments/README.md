# Учебные редакции промпта support-reply-draft

> Папка создана в рамках задания по версионности (учебная работа, 2026-12-22).
> Решение: `support-drafts` (в формулировке задания — `support-draft-replies`). Каталог: [CAT-004](../../../../catalog/entries/CAT-004_support-reply-draft.md).

## Почему редакции оформлены как «фрагмент»

Полный текст промпта `support-reply-draft.md` **не переносился в репозиторий**: рабочий файл
`../support-drafts_instruction-reply-draft_v01.md` — карточка-заглушка, оригинал передаётся
владельцем. Поэтому новые редакции оформлены здесь как **учебный фрагмент изменяемой инструкции**:
это текст, построенный по задокументированным описаниям артефакта (карточка и каталог CAT-004,
системная инструкция CAT-001, [DR-002](../../../../decisions/DR-002-human-review-support-replies.md)).

Эти файлы **не являются восстановлением неизвестного исходного текста промпта** — если и когда
владелец передаст оригинал, нумерация реального артефакта продолжится от него по
[правилам версионирования](../../../../docs/versioning-policy.md).

## Состав

| Файл | Версия | Что это |
|---|---|---|
| [support-drafts_instruction-reply-draft-training_v01.md](support-drafts_instruction-reply-draft-training_v01.md) | v01 | Базовое учебное состояние: точка отсчёта для этого задания (ситуация A ещё не учтена) |
| [support-drafts_instruction-reply-draft-training_v02.md](support-drafts_instruction-reply-draft-training_v02.md) | v02 | Редакция по ситуации A: явная отметка оператору о нехватке подтверждённых данных |
| [support-drafts_instruction-reply-draft-training_v03.md](support-drafts_instruction-reply-draft-training_v03.md) | v03 | Редакция по ситуации D: JSON-формат результата (`draft_text`, `requires_review`), `BREAKING` — отозвана из тестовой конфигурации |

## Справочные материалы по версиям

- Правила версионирования: [docs/versioning-policy.md](../../../../docs/versioning-policy.md)
- Журнал изменений: [../../CHANGELOG.md](../../CHANGELOG.md)
- Сравнение редакций: [../../version-comparison.md](../../version-comparison.md)
- Манифесты конфигураций: [../../configs/README.md](../../configs/README.md)
- Запись об откате редакции v03: [../../rollback-record.md](../../rollback-record.md)
