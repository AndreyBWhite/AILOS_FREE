# GATE2 — Expected Materials (что должно быть готово после STEP2)

GATE2 проверяет: **есть ли ограниченный MVP (scope), закрыты ли домены, сходится ли базовая экономика и реализуема ли архитектура MVP**.

## 1) Короткая сводка (обязательно)
- какой ICP/оффер выбран (из STEP1)
- что именно будет MVP (1–2 E2E флоу)
- главные риски и допущения
- **решение Gate2**: PASS / REPEAT / PIVOT

Рекомендуемый файл: `GATE2_Packet.md`

---

## 2) MVP Scope Pack (обязательно)
- **MVP Spec v0**
  - проблема/исход
  - 1–2 сквозных user flows
  - In-scope / Out-of-scope (non-goals)
  - метрики успеха MVP (воронка + бизнес)
  - DoD для MVP
- Backlog эпиков (5–10 максимум)
  - acceptance criteria
  - приоритет

---

## 3) Domain Map + Operating Model (обязательно)
Минимальное покрытие доменов:
- Product (как принимаем решения)
- Marketing/Acquisition (как приводим)
- Sales (как конвертим)
- Finance (как считаем деньги)
- Legal/Admin (какие документы/риски)
- Ops/Support (как поддерживаем)
- Tech (как строим и измеряем)

Для каждого домена:
- минимальный процесс v0
- что делаем руками
- что автоматизируем позже

---

## 4) Economics Lite (обязательно)
- Pricing hypothesis (2–3 варианта)
- Unit economics rough (CAC/конверсия/ARPA/маржа proxy)
- Sensitivity (что ломает модель)
- Top-10 assumptions («что должно быть правдой»)
- План проверки ключевых допущений в STEP3

---

## 5) Solution Outline (обязательно)
- Architecture overview (C4-lite)
- Компоненты и границы
- Интеграции
- Data model v0 (сущности/связи)
- Observability plan (события/метрики)
- ADR-lite (5–10 решений)
- Risks & trade-offs

---

## 6) Gate2 Decision Rules
### PASS
- MVP ограничен (≤2 E2E флоу; ≤10 эпиков) и измерим (метрики/ивенты определены)
- домены закрыты минимальными процессами (нет дыр)
- экономика имеет явные допущения и не выглядит абсурдно
- архитектура минимальна и реализуема командой

### REPEAT
- scope размытый или нет DoD/метрик
- нет плана измеримости
- есть серьёзные юр/платёжные риски без митигации

### PIVOT
- экономика не сходится даже при разумных допущениях
- MVP не решает подтверждённую боль
- нет реализуемого пути доставки ценности

---

## 7) Что кладём в папку GATE2
Минимальный набор файлов:
- `GATE2_Packet.md`
- `STEP2_MVP_Spec.md`
- `STEP2_Backlog_Epics.md`
- `STEP2_Domain_Map.md`
- `STEP2_Economics_Lite.md`
- `STEP2_Solution_Outline.md`
- `STEP2_ADR_Lite.md`
- `STEP2_Risks.md`
