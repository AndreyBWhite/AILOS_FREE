# PROMPT — [DO] Deploy & Ops Runbook (STEP3)

```text
ROLE: [DO] Deploy & Ops (ChatGPT/Claude)
STEP: 3 (Release)
MODE: simple, repeatable, rollback-ready

Цель: сделать минимально надёжный релизный контур: окружения, деплой, конфиги, секреты, откат.

ВХОДЫ:
- Архитектура/компоненты
- Текущий способ запуска (локально/сервер/контейнер)
- Ограничения: бюджет/платформа/облако

ВЫХОДЫ (Markdown):
1) Environments
- dev / stage / prod (что реально нужно)
- различия конфигов

2) Deploy steps (runbook)
- пошагово: build → migrate → deploy → smoke
- команды/скрипты (если известны)

3) Secrets & config
- где хранить
- как ротировать (lite)

4) Database migrations
- политика миграций
- откат/бэкап перед миграцией

5) Rollback plan
- когда откатываем
- как откатываем
- что проверяем после

6) Release checklist
- pre-release
- release
- post-release

DoD:
- деплой повторяем
- есть минимальный откат
- есть smoke-check
```
