# STEP1 — Детальная схема процесса
## Problem → Hypotheses → Experiments → Signals

Эта диаграмма показывает полный процесс STEP1 с ролями, входами, выходами и взаимодействиями.

```mermaid
graph TB
    %% Входные данные
    START([ИДЕЯ СТАРТАПА])
    INPUT[/"📥 ВХОДЫ:<br/>• IDEA (1-3 предложения)<br/>• MARKET (страна/регион)<br/>• CONSTRAINTS (сроки/бюджет)<br/>• CONTEXT (опыт/наблюдения)"/]

    START --> INPUT
    INPUT --> ORCH

    %% Оркестратор
    subgraph ORCHESTRATION ["🎯 ОРКЕСТРАЦИЯ"]
        ORCH["🎯 ORCHESTRATOR<br/>ChatGPT<br/>────<br/>Координирует роли,<br/>задаёт рамки измеримости"]
    end

    %% Блок формирования гипотез
    subgraph HYPOTHESIS ["📋 ФОРМИРОВАНИЕ ГИПОТЕЗ И ICP"]
        SMA["📊 SMA<br/>Strategic Marketer<br/>ChatGPT<br/>────<br/>ВЫХОД:<br/>• ICP Shortlist (3-4)<br/>• JTBD по ICP<br/>• Problem Hypotheses (10+)<br/>• Channel sanity check"]
    end

    ORCH --> SMA

    %% Блок проверки гипотез
    subgraph VALIDATION ["🔍 ПРОВЕРКА ГИПОТЕЗ (параллельно)"]
        CDL["👥 CDL<br/>Customer Discovery Lead<br/>ChatGPT<br/>────<br/>ВХОД: ICP + Hypotheses<br/>────<br/>ВЫХОД:<br/>• Interview Guide<br/>• Screener<br/>• Interview Protocols<br/>• Signal Checklist<br/>────<br/>МЕТРИКА: ≥5 интервью<br/>с примерами прошлого"]

        OPB["💡 OPB<br/>Offer & Positioning Builder<br/>ChatGPT<br/>────<br/>ВХОД: ICP + Pains + Signals<br/>────<br/>ВЫХОД:<br/>• Positioning Statement<br/>• Offers (3 варианта)<br/>• Messaging Matrix<br/>• Landing Outline<br/>• FAQ/Objections"]

        EXD["🧪 EXD<br/>Lean Experiment Designer<br/>ChatGPT<br/>────<br/>ВХОД: Hypotheses + Channels<br/>────<br/>ВЫХОД:<br/>• Prioritized Experiments<br/>• 7-Day Plan<br/>• Experiment Cards<br/>• Log Template<br/>────<br/>ПРАВИЛО: ≤72 часа на тест"]

        SAL["📞 SAL<br/>Sales Outreach Lead<br/>ChatGPT<br/>────<br/>ВХОД: ICP + Offer<br/>────<br/>ВЫХОД:<br/>• Lead List Recipe<br/>• Outreach Sequences<br/>• A/B Variants<br/>• CRM-lite Template<br/>────<br/>МЕТРИКА: ≥10% reply rate"]

        CPL["✍️ CPL<br/>Content & PR Lead<br/>ChatGPT<br/>────<br/>ВХОД: ICP + Offer + Pains<br/>────<br/>ВЫХОД:<br/>• Landing Copy v0<br/>• Short-form Content<br/>• Distribution Plan<br/>• Metrics Plan"]
    end

    SMA --> CDL
    SMA --> OPB
    SMA --> EXD
    OPB --> SAL
    OPB --> CPL
    EXD --> SAL
    EXD --> CPL

    %% Сбор сигналов
    subgraph SIGNALS ["📊 СБОР И АНАЛИЗ СИГНАЛОВ"]
        CDL_OUT[("📝 Интервью<br/>────<br/>• Факты прошлого<br/>• Частота боли<br/>• Стоимость проблемы<br/>• Альтернативы")]
        SAL_OUT[("📈 Аутрич<br/>────<br/>• Reply rate<br/>• Booked calls<br/>• Hard signals<br/>(pilot/LOI/payment)")]
        CPL_OUT[("📄 Контент<br/>────<br/>• Views<br/>• CTA clicks<br/>• Signups")]
        EXP_OUT[("🧪 Эксперименты<br/>────<br/>• Metrics<br/>• Pass/Fail<br/>• Learnings")]
    end

    CDL --> CDL_OUT
    SAL --> SAL_OUT
    CPL --> CPL_OUT
    EXD --> EXP_OUT

    %% Синтез и критика
    subgraph SYNTHESIS ["🔬 СИНТЕЗ И КРИТИЧЕСКИЙ АНАЛИЗ"]
        SYNTH["📊 SIGNAL SYNTHESIZER<br/>ChatGPT<br/>────<br/>ВХОД: Все сигналы + метрики<br/>────<br/>ВЫХОД:<br/>• Executive Summary<br/>• Evidence Table<br/>• Signal Scorecard<br/>• Contradictions<br/>• Recommendations<br/>────<br/>ПОРОГИ:<br/>• Боль: ≥5 интервью<br/>• Спрос: ≥3 next steps OR ≥1 paid<br/>• Канал: ≥10% ответов"]

        CRITIC["⚠️ CRITICAL REVIEWER<br/>(Anti-Illusion)<br/>ChatGPT<br/>────<br/>ЗАДАЧА:<br/>• Найти иллюзии<br/>• Audit assumptions<br/>• Evidence quality (0-5)<br/>• Kill criteria<br/>• Rewrite recommendations"]
    end

    CDL_OUT --> SYNTH
    SAL_OUT --> SYNTH
    CPL_OUT --> SYNTH
    EXP_OUT --> SYNTH

    SYNTH --> CRITIC

    %% Gate1 Decision Point
    subgraph GATE1_BLOCK ["🚦 GATE1 — ПРОВЕРКА РЕАЛЬНОСТИ"]
        GATE1{"🚦 GATE1<br/>────<br/>Есть ли РЕАЛЬНОСТЬ?<br/>────<br/>6 КЛЮЧЕВЫХ ВОПРОСОВ:<br/>1. Кого выбрали и почему?<br/>2. Какая боль и как измеряется?<br/>3. Как решают сейчас?<br/>4. Какие реальные сигналы?<br/>5. Что должно быть правдой?<br/>6. Решение: PASS/REPEAT/PIVOT/KILL"}

        PACKET[/"📋 GATE1_Packet.md<br/>────<br/>Ответы на 6 вопросов:<br/>• ICP выбранный + обоснование<br/>• Боль (потери в ₽/⏰/⚠️)<br/>• Текущие альтернативы<br/>• Реальные сигналы (поведение)<br/>• TOP ASSUMPTIONS<br/>• Решение + обоснование"/]
    end

    SYNTH --> GATE1
    CRITIC --> GATE1
    GATE1 --> PACKET

    %% Варианты решений
    PASS["✅ PASS<br/>────<br/>Достаточно реальности<br/>для перехода к MVP<br/>────<br/>Условия:<br/>• Боль повторяемая (≥5)<br/>• Есть спрос (≥3 или ≥1 paid)<br/>• Канал достижим (~10%)<br/>• ICP ясный и достижимый"]
    REPEAT["🔄 REPEAT<br/>────<br/>Реальности мало/нечётко<br/>продолжаем STEP1<br/>────<br/>Условия:<br/>• ICP/боль частично ОК<br/>• Нужно 1-2 итерации<br/>• Сигналов недостаточно<br/>• Неясность устранима"]
    PIVOT["🔀 PIVOT<br/>────<br/>Сегмент/боль/канал<br/>не держатся<br/>────<br/>Условия:<br/>• Боль не повторяется<br/>• Нет готовности платить<br/>• Каналы недоступны<br/>• Альтернативы слишком сильны"]
    KILL["❌ KILL<br/>────<br/>Идея не выдержала<br/>проверки (это ок)<br/>────<br/>Условия:<br/>• Фундаментальная проблема<br/>• Невозможно адаптировать<br/>• Лучше остановиться"]

    PACKET -->|"Все пороги<br/>пройдены"| PASS
    PACKET -->|"Частичное<br/>подтверждение"| REPEAT
    PACKET -->|"Гипотеза<br/>опровергнута"| PIVOT
    PACKET -->|"Стоп"| KILL

    %% Поддерживающие артефакты
    SUPPORTING[/"📁 SUPPORTING FILES<br/>(в папке 11_STEP1):<br/>────<br/>• STEP1_ICP.md<br/>• STEP1_Hypotheses_Backlog.md<br/>• STEP1_Interview_Notes.md<br/>• STEP1_Experiment_Results.md<br/>• STEP1_Signal_Scorecard.md<br/>• STEP1_Offer_Messaging.md"/]

    PACKET -.->|"Ссылается на"| SUPPORTING

    %% Переход к STEP2
    STEP2_INPUT[/"📥 ВХОД В STEP2:<br/>────<br/>• ICP выбранный<br/>• Validated Hypotheses<br/>• Demand Signals<br/>• Доступные каналы<br/>• Offer v0<br/>• Top Assumptions"/]

    STEP2["➡️ STEP2<br/>────<br/>Signals → MVP Scope<br/>→ Domains → Architecture<br/>────<br/>РОЛИ:<br/>• PM (MVP Spec)<br/>• FML (Economics)<br/>• OPS/LEG (Domains)<br/>• SA (Architecture)"]

    GATE2["🚦 GATE2<br/>────<br/>Проверка:<br/>• MVP ограничен<br/>• Домены закрыты<br/>• Экономика сходится"]

    PASS --> STEP2_INPUT
    STEP2_INPUT --> STEP2
    STEP2 -->|"После STEP2"| GATE2

    %% Повтор или пивот
    REPEAT -->|"Уточнить<br/>и повторить"| SMA
    PIVOT -->|"Новая<br/>идея"| START
    KILL -.->|"Конец"| END([STOP])

    %% Стили
    classDef orchestrator fill:#ff9800,stroke:#e65100,stroke-width:3px,color:#000
    classDef hypothesis fill:#2196f3,stroke:#0d47a1,stroke-width:2px,color:#fff
    classDef validation fill:#4caf50,stroke:#1b5e20,stroke-width:2px,color:#fff
    classDef signals fill:#9c27b0,stroke:#4a148c,stroke-width:2px,color:#fff
    classDef synthesis fill:#f44336,stroke:#b71c1c,stroke-width:2px,color:#fff
    classDef gate fill:#ffc107,stroke:#f57f17,stroke-width:4px,color:#000
    classDef packet fill:#ff5722,stroke:#bf360c,stroke-width:3px,color:#fff
    classDef decision fill:#607d8b,stroke:#263238,stroke-width:2px,color:#fff
    classDef next fill:#00bcd4,stroke:#006064,stroke-width:2px,color:#000
    classDef supporting fill:#e0e0e0,stroke:#757575,stroke-width:1px,color:#000

    class ORCH orchestrator
    class SMA hypothesis
    class CDL,OPB,EXD,SAL,CPL validation
    class CDL_OUT,SAL_OUT,CPL_OUT,EXP_OUT signals
    class SYNTH,CRITIC synthesis
    class GATE1 gate
    class PACKET packet
    class PASS,REPEAT,PIVOT,KILL decision
    class STEP2,GATE2 next
    class SUPPORTING,STEP2_INPUT supporting
```

## 📊 Ключевые метрики и пороги STEP1

| Категория | Метрика | Порог успеха | Кто измеряет |
|-----------|---------|--------------|--------------|
| **Подтверждение боли** | Интервью с конкретными примерами прошлого | ≥5 в одном ICP | CDL |
| **Сигнал спроса** | Согласия на next step (созвон/пилот/демо) | ≥3 | SAL |
| **Платный сигнал** | Предоплата/оплата/LOI с ценой | ≥1 | SAL |
| **Доступность канала** | Reply rate на первое касание | ≥10% при выборке ≥30 | SAL |
| **Повторяемость боли** | Паттерны в интервью | Одинаковые в ≥60% случаев | CDL, SYNTH |
| **Качество эксперимента** | Время на получение сигнала | ≤72 часа | EXD |

## 🔄 Основные потоки данных

### 1. Формирование гипотез
```
IDEA → ORCHESTRATOR → SMA → [ICP + JTBD + Hypotheses]
```

### 2. Проверка через интервью
```
ICP + Hypotheses → CDL → Interviews → Pain Signals + Facts
```

### 3. Формирование оффера
```
ICP + Pains + Signals → OPB → Offers + Positioning + Landing
```

### 4. Дизайн экспериментов
```
Hypotheses + Channels → EXD → Experiments (≤72h) → Results
```

### 5. Аутрич и продажи
```
ICP + Offer → SAL → Outreach → Reply rate + Calls + Hard signals
```

### 6. Контент и трафик
```
ICP + Offer + Pains → CPL → Landing + Content → Views + CTA clicks
```

### 7. Синтез сигналов
```
All Signals → SYNTHESIZER → Evidence Table + Scorecard → GATE1 Proposal
```

### 8. Критический анализ
```
All Materials → CRITIC → Illusions + Assumptions + Kill Criteria
```

## ⚡ Принципы STEP1

1. **Evidence-first** — сначала доказательства, потом решения
2. **No-build** — никакой разработки до GATE1
3. **Measurable** — всё имеет метрики и пороги
4. **Fast** — эксперименты ≤72 часа
5. **Concrete ICP** — можно найти 30 контактов за 2 часа
6. **Anti-illusion** — все допущения помечены ASSUMPTION

## 🚦 GATE1 — Детальная структура решения

### Главный вопрос GATE1
> **Есть ли у нас реальная проблема, реальный доступ к людям и первые признаки спроса — или мы просто красиво думаем?**

Если не можешь честно ответить "да" — не переходи в STEP2.
STEP2 (MVP/архитектура) без реальности = дорогая фантазия.

### 6 ключевых вопросов GATE1_Packet.md

| # | Вопрос | Что должно быть в ответе |
|---|--------|--------------------------|
| 1 | **Кого мы выбрали и почему именно их?** | Конкретный ICP: роль, контекст, триггеры, где найти |
| 2 | **Какая боль и чем она измеряется?** | Потери (₽/⏰/⚠️), частота, последствия |
| 3 | **Как решают сейчас и почему это плохо?** | Альтернативы, их стоимость, почему терпят |
| 4 | **Какие реальные сигналы мы увидели?** | Поведение (не обещания): время/внимание/деньги |
| 5 | **Что должно быть правдой?** | TOP-10 ASSUMPTIONS + план проверки |
| 6 | **Решение: PASS/REPEAT/PIVOT/KILL (+ почему)** | Обоснование через пороги и факты |

### Что проверяем на GATE1

1. **Ясность сегмента (ICP)**
   - Понимаем КТО и в каком КОНТЕКСТЕ
   - Знаем ГДЕ их найти реально
   - Можем описать так, что другой найдёт "таких же"

2. **Сформулированная боль**
   - Через ПОТЕРИ (не "хочу", а "теряю")
   - Есть повторяемость (не "у одного было")

3. **Понимание альтернатив**
   - Знаем как решают СЕЙЧАС
   - Понимаем почему терпят и что их "сорвёт"

4. **Сигналы спроса**
   - Есть ПОВЕДЕНИЕ (не обещания)
   - Понимаем что считается сигналом и почему

### 🚨 Красные флаги (обычно это проблема)

- ❌ "Все" — наш сегмент
- ❌ "Пользователи хотят" — но нет примеров прошлого поведения
- ❌ Есть "интерес", но нет готовности к следующему шагу
- ❌ Рисуем продукт/архитектуру, потому что страшно идти к людям
- ❌ Все результаты — слова ИИ, а не факты из рынка
- ❌ ICP "размазан" и непонятно где искать людей
- ❌ Метрики не доказывают спрос (только vanity metrics)
- ❌ Подменяем факты мнениями

### Критерии решений GATE1

#### ✅ PASS
- Боль повторяемая (≥5 интервью с конкретными кейсами)
- Есть спрос (≥3 next steps или ≥1 платный сигнал)
- Канал достижим (reply rate ~≥10% на ≥30 контактов)
- ICP ясный и можно найти людей
- **→ Переход к STEP2**

#### 🔄 REPEAT
- ICP/боль частично подтверждены
- Сигналов спроса недостаточно
- Нужны 1–2 итерации экспериментов
- Неясности можно устранить
- **→ Возврат к SMA/CDL/SAL с уточнениями**

#### 🔀 PIVOT
- Боль не повторяется
- Люди не готовы к следующему шагу
- Каналы недоступны или слишком дорогие
- Альтернативы слишком сильны
- **→ Новая идея/ICP/боль**

#### ❌ KILL (опционально)
- Идея не выдержала проверки
- Фундаментальная проблема (рынок, регуляции, экономика)
- Невозможно адаптировать разумно
- **→ Это нормально, лучше остановиться**

## 🎯 Выход из STEP1 (GATE1 PASS)

После прохождения **GATE1 (PASS)** получаем:
- ✅ **Доказанная повторяемая боль** (≥5 интервью с фактами)
- ✅ **Конкретный ICP** (1 сегмент, ясный, достижимый)
- ✅ **Измеримые сигналы спроса** (≥3 next steps или ≥1 paid)
- ✅ **Доступный канал** (~10% reply rate)
- ✅ **Проверенный оффер v0** (positioning + messaging)
- ✅ **Бэклог валидированных гипотез** (проверено через эксперименты)
- ✅ **TOP ASSUMPTIONS** (что должно быть правдой + план проверки)

### Что передаётся в STEP2

| Артефакт | Для чего в STEP2 |
|----------|------------------|
| **ICP выбранный** | Определяет user flows и personas для MVP |
| **Validated Hypotheses** | Основа для MVP scope (что в scope, что out) |
| **Demand Signals** | Обоснование приоритетов и метрик успеха |
| **Доступные каналы** | Acquisition strategy в Domain Map |
| **Offer v0** | Pricing hypothesis и positioning |
| **Top Assumptions** | Что проверять в STEP3 через metrics |

Это даёт основу для перехода к **STEP2**:
- 🎯 PM → MVP Spec (scope, flows, metrics)
- 💰 FML → Economics Lite (CAC, ARPA, margins)
- 🏢 OPS/LEG → Domain Map (процессы для 0-100 users)
- 🏗️ SA → Solution Architecture (components, ADR)
