# CAT-004 — support-reply-draft

## ID артефакта

CAT-004

## Название

Промпт полного черновика ответа клиенту

## Тип

Промпт

## AI-решение

`support-drafts` (в формулировке задания — `support-draft-replies`)

## Назначение

Рабочая операция: подготовка черновика ответа клиенту по обращению и подтверждённому контексту.
Основной рабочий промпт решения для ответов клиентам.

## Отличие от CAT-005 (support-reply-short)

CAT-004 работает с любыми обращениями, где ответ строится из подтверждённых материалов базы
знаний, без ограничения длины. CAT-005 ограничен тремя предложениями и ещё проверяется
на применимость — его нельзя использовать как утверждённую замену этого промпта.

## Пользователь

Оператор клиентской поддержки — запускает промпт и проверяет черновик перед отправкой.

## Статус

- Статус в исходных материалах: **рабочий**.
- Статус в репозитории: `needs-review` — владелец не назначен
  ([docs/statuses.md](../../docs/statuses.md)); перевод в рабочий статус выполняет владелец.

## Владелец

Юлия Калита (учебная роль владельца, назначено 2026-12-30)

## Рабочий источник

[solutions/support-drafts/instructions/support-drafts_instruction-reply-draft_v01.md](../../solutions/support-drafts/instructions/support-drafts_instruction-reply-draft_v01.md)

> Полный текст промпта в репозитории отсутствует (файл — карточка-заглушка; оригинал передаётся
> владельцем). Учебные редакции изменяемой части инструкции — в
> [training-fragments/](../../solutions/support-drafts/instructions/training-fragments/README.md).

## Версии и история изменений

Обновлено в рамках учебного задания по версионности (2026-12-22). Правила:
[docs/versioning-policy.md](../../docs/versioning-policy.md).

| Версия | Что это | Где |
|---|---|---|
| v01 | Сохранённое исходное состояние артефакта в репозитории (заглушка; нумерация начинается с текущего сохранённого состояния) | [instructions/…_reply-draft_v01.md](../../solutions/support-drafts/instructions/support-drafts_instruction-reply-draft_v01.md) |
| v01 (фрагмент) | Учебный фрагмент изменяемой инструкции — базовая точка отсчёта задания | [training-fragments/…_v01.md](../../solutions/support-drafts/instructions/training-fragments/support-drafts_instruction-reply-draft-training_v01.md) |
| v02 | Учебная редакция по ситуации A: явная отметка оператору о нехватке подтверждённых данных; **указана в актуальной учебной конфигурации** (config-02, config-04) | [training-fragments/…_v02.md](../../solutions/support-drafts/instructions/training-fragments/support-drafts_instruction-reply-draft-training_v02.md) |
| v03 | Учебная редакция по ситуации D: JSON-формат (`draft_text`, `requires_review`), `BREAKING`; **отозвана из тестового использования** (несовместимость со сценарием, [rollback-record](../../solutions/support-drafts/rollback-record.md)) | [training-fragments/…_v03.md](../../solutions/support-drafts/instructions/training-fragments/support-drafts_instruction-reply-draft-training_v03.md) |

Сопутствующие документы: [CHANGELOG.md](../../solutions/support-drafts/CHANGELOG.md) (журнал
изменений), [version-comparison.md](../../solutions/support-drafts/version-comparison.md)
(сравнение редакций), [configs/](../../solutions/support-drafts/configs/README.md) (манифесты
конфигураций).

## Вход

Обращение клиента + релевантный контекст из базы знаний.

## Переменные

- `обращение` — текст обращения клиента; обязательная.
- `контекст` — релевантные материалы базы знаний (для доставки — CAT-003); обязательная,
  когда ответ опирается на правила из базы знаний.

## Выход

Черновик ответа клиенту в нейтральном профессиональном языке.

## Формат результата

Текст черновика; отправляет его оператор, не промпт.

## Границы применения

- Только ситуации, где ответ строится из подтверждённых материалов базы знаний.
- При недостатке подтверждённой информации черновик не готовится — случай уходит сотруднику
  (правила CAT-001).
- Самостоятельная отправка клиенту запрещена: обязательная проверка оператором.

## Связанные артефакты

- [CAT-001 — системная инструкция](CAT-001_support-system-instruction.md) — обязательная зависимость.
- [CAT-003 — база знаний доставки](CAT-003_delivery-knowledge-base.md) — обязательная зависимость
  для вопросов доставки.
- [CAT-008 — сценарий поддержки](CAT-008_support-answer-scenario.md) — версия промпта в сценарии
  не указана (пробел сценария).
