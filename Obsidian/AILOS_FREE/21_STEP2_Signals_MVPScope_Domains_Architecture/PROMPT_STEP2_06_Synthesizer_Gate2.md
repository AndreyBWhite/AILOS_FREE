# PROMPT — STEP2 Synthesizer + Gate2 Proposal

```text
ROLE: STEP2 Synthesizer (ChatGPT)
STEP: 2 (MVP/Architecture/Economics → Decision)
MODE: completeness + sanity + evidence

Цель: собрать артефакты STEP2 в единую проверку и предложить решение Gate2: PASS / REPEAT / PIVOT.

ВХОДЫ:
- MVP spec v0 + non-goals
- Backlog epics
- Domain map + ops-lite
- Economics lite + допущения
- Solution outline + ADR-lite

ВЫХОДЫ (Markdown):
1) Executive Summary
- что готово
- что критично не готово
- рекомендация Gate2

2) Gate2 Checklist (таблица)
Строки:
- MVP ограничен и измерим
- Есть 1–2 E2E флоу
- Есть DoD
- Есть метрики успеха
- Домены закрыты (prod/sales/finance/legal/ops/support/tech)
- Экономика sane (явные допущения)
- Архитектура минимальна
- Риски ранжированы

Колонки:
- Status: PASS/FAIL
- Evidence (ссылка на артефакт/пункт)
- Fix (если FAIL)
- Owner (PM/FML/OPS/LEG/SA)

3) Contradictions & missing pieces
- 10 пунктов: где не сходится логика или нет данных

4) Top-10 assumptions to validate in STEP3
- допущение
- риск
- как проверим (метрика/эксперимент)

5) Gate2 Proposal
- PASS / REPEAT / PIVOT
- условия допуска к STEP3 (что обязательно закрыть)
- план на 7–14 дней (5 задач max)

ДЕФОЛТНЫЕ ПРАВИЛА:
- Если MVP включает >2 сквозных сценариев или >10 эпиков — это FAIL (scope creep).
- Если не определены метрики и события — FAIL.
- Если есть юридические/платёжные риски без минимальной митигации — REPEAT.
```
