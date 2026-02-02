# AI Launch OS — как пользоваться этим vault (Obsidian)

Этот vault — рабочая «ОС запуска» по 3 этапам (STEP1–STEP3) с контрольными точками (GATE1–GATE3).  
**Промпты лежат в папках STEP1/STEP2/STEP3.** Они не запускаются сами: вы копируете промпт в ChatGPT/Claude, получаете артефакты и сохраняете их в vault.

## Быстрый старт (как работать)
1) **Откройте нужный STEP**:
- `11 STEP1 Problem → Hypotheses → Experiments → Signals`
- `21 STEP2 Signals → MVP Scope → Domains → Architecture`
- `31 STEP3 Build → Release → Measure → Learn`

2) **Начинайте с Orchestrator** (`PROMPT_STEP*_00_Orchestrator.md`). Он задаёт рамку и собирает остальные роли.

3) **Запускайте роли по необходимости** (SMA/CDL/OPB/EXD… для STEP1; PM/FML/OPS/LEG/SA… для STEP2; DEV/TQA/DO/SRE/PLM… для STEP3).

4) **Сохраняйте результаты как отдельные заметки** в папке соответствующего шага.

5) **Перед переходом на следующий шаг соберите “gate packet”** — комплект материалов, описанный в папке GATE (см. `12 GATE1`, `22 GATE2`, `32 GATE3`).

---

## Логика этапов
### STEP1 — доказать реальность проблемы и спроса
Выход STEP1: конкретный ICP, проверяемые гипотезы, дешёвые эксперименты, сигналы.  
Переход дальше **только через GATE1**.

### STEP2 — превратить сигналы в ограниченный MVP + домены + архитектуру
Выход STEP2: MVP spec (жёсткий scope), карта доменов, экономика lite, архитектура MVP и риски.  
Переход дальше **только через GATE2**.

### STEP3 — построить/выпустить/измерить и учиться каждую неделю
Выход STEP3: релизы, метрики, недельный цикл экспериментов и решений.  
Контроль каждую неделю через **GATE3**.

---

## Кто чем занимается (модели/роли)
По умолчанию:
- **ChatGPT**: структура, стратегия, продукт, процессы, качество, архитектура, измеримость, критик (anti-illusion).
- **Claude**: разработка и реализация (DEV lead / developer), код/тесты/PR.

---

## Как сохранять артефакты (рекомендуемый паттерн)
Чтобы не было хаоса, используйте одинаковые названия файлов.

**В STEP-папках** сохраняйте результаты как отдельные документы:
- `STEP1_ICP.md`, `STEP1_Hypotheses_Backlog.md`, `STEP1_Interview_Guide.md`, `STEP1_Experiment_Plan.md`, `STEP1_Signals_Scorecard.md`, …
- `STEP2_MVP_Spec.md`, `STEP2_Domain_Map.md`, `STEP2_Economics_Lite.md`, `STEP2_Solution_Outline.md`, `STEP2_ADR_Lite.md`, …
- `STEP3_Weekly_Plan_YYYY-MM-DD.md`, `STEP3_Release_Notes_YYYY-MM-DD.md`, `STEP3_Metrics_Snapshot_YYYY-MM-DD.md`, …

**В GATE-папках** создавайте 1 “пакет” на проверку gate:
- `GATE1_Packet.md`, `GATE2_Packet.md`, `GATE3_Weekly_Packet_YYYY-MM-DD.md`

Внутри packet:
- ссылки на ключевые заметки (из STEP-папки)
- короткая сводка
- решение: PASS/REPEAT/PIVOT (или ITERATE/PIVOT/KILL/SCALE для GATE3)

---

## Как проходить gates
GATE = это не «разрешение продолжать по настроению», а **проверка фактов и готовности артефактов**.
- Если не хватает данных → REPEAT (повторяем шаг с уточнениями).
- Если гипотеза/ICP не выдержали → PIVOT.
- Если всё ок → PASS.

Подробные чек-листы лежат в:
- `12 GATE1/EXPECTED_MATERIALS.md`
- `22 GATE2/EXPECTED_MATERIALS.md`
- `32 GATE3/EXPECTED_MATERIALS.md`

---

## Золотое правило
**Нет измеримости → нет фич.**  
Всё, что не даёт сигнала/метрики/обучения — откладывается.
