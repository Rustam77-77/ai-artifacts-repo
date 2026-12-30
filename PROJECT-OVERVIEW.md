# Краткое описание итогового проекта

> Проект: «Версионная командная среда ИИ-артефактов». Курс «Промпт-инжиниринг», модуль
> «Система ИИ-артефактов» (преподаватель — Матвей Ефимов). Автор: Юлия Калита. Дата: 2026-12-30.

**Выбранное ИИ-решение:** `support-drafts` («черновики ответов клиентской поддержке»,
в формулировках заданий — `support-draft-replies`) — рекомендуемое учебное решение модуля.
Оно готовит черновики ответов операторов на обращения клиентов по теме доставки на основе
подтверждённого корпуса знаний; ответы проверяет человек (DR-002).

**Где что находится:**

| Что | Где |
|---|---|
| Главная страница репозитория | [README.md](README.md) — карта, правила, навигация |
| Паспорт решения | [solutions/support-drafts/solution-passport.md](solutions/support-drafts/solution-passport.md) |
| Страница решения (навигация по материалам) | [solutions/support-drafts/page.md](solutions/support-drafts/page.md) |
| Инструкция по запуску (runbook) | [solutions/support-drafts/runbook.md](solutions/support-drafts/runbook.md) |
| Актуальная конфигурация | [solutions/support-drafts/configs/config-05-demo-run.yaml](solutions/support-drafts/configs/config-05-demo-run.yaml) (модель зафиксирована: GLM Flash, чат Cleo Code; история конфигураций — [configs/README.md](solutions/support-drafts/configs/README.md)) |
| Воспроизводимый запуск | фактические прогоны RUN-10 и RUN-11 со свидетельствами: [solutions/support-drafts/testing/README.md](solutions/support-drafts/testing/README.md); записи — [quality/test-runs.md](solutions/support-drafts/quality/test-runs.md) |
| Отчёт по качеству | [solutions/support-drafts/quality/quality-report.md](solutions/support-drafts/quality/quality-report.md) |
| План улучшений | [solutions/support-drafts/quality/quality-improvement-plan.md](solutions/support-drafts/quality/quality-improvement-plan.md) |
| Стандарт качества | [docs/quality-standard.md](docs/quality-standard.md) |
| История версий и решений | [CHANGELOG](solutions/support-drafts/CHANGELOG.md), [version-comparison](solutions/support-drafts/version-comparison.md), [rollback-record](solutions/support-drafts/rollback-record.md), [индекс decision records](decisions/README.md) |
| Проверка передачи проекта | [solutions/support-drafts/handover-check.md](solutions/support-drafts/handover-check.md) |

**Что сделано в итоговом проекте:** назначены владельцы значимых материалов (Юлия Калита);
созданы паспорт и runbook; зафиксирована конфигурация с известной моделью; выполнены два
фактических запуска сценария (RUN-10, RUN-11) с сохранением входа, пакета, дословного ответа
модели и проверки по критериям QC-01…QC-07; проведена проверка передачи проекта; обновлены
README и AGENTS.md. Смоделированные учебные прогоны (RUN-01…RUN-09) и фактические запуски
разделены явно.

**Нерешённые ограничения** (также в [handover-check.md](solutions/support-drafts/handover-check.md), раздел 5):

1. Фактические прогоны выполнены на одной модели (GLM Flash) и по одному случаю на конфигурацию —
   стабильность поведения не доказана; смоделированный набор RUN-01…RUN-09 сохраняет заключение
   «требуется доработка».
2. Проверка результатов прогонов — самопроверка того же ассистента, что генерировал ответы;
   независимая человеческая перепроверка по критериям не проводилась.
3. Исходные тексты системной инструкции (CAT-001), классификатора (CAT-006) и тестового корпуса
   обращений не перенесены (карточки-заглушки): этап классификации выполняется вручную, ролевые
   правила для запуска берутся из учебной редакции v02 промпта.
4. Сценарий поддерживает только тему «доставка» — корпуса знаний для payment/return/other нет;
   RAG не реализован, контекст подаётся вручную.
5. Задачи IMP-01, IMP-02, IMP-03, IMP-05 плана улучшений открыты (IMP-03/04/06 — частично).
6. Нормативные требования учтены как подходы (ГОСТы Р 59898-2021, Р 72664-2026,
   ИСО/МЭК 42001-2024, Р 59276-2020, Р 72514-2026; 152-ФЗ, 149-ФЗ — см. отчёт, раздел 7);
   заявления о полном юридическом соответствии или сертификации не делаются.
