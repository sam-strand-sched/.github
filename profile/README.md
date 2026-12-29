# Планировщик расписаний (sched)

Переиспользуемый планировщик: строгий протокол расписаний и движок вычисления
срабатываний (`next` / `between` / `prev`), независимый от языка и среды.

## Репозитории

| Репозиторий | Что внутри |
|---|---|
| [`sched`](https://github.com/sam-strand-sched/sched) | Rust: `sched-core` (ядро: правила, `next`/`prev`/`between`/`count`/`analyze`), `sched-store` (состояние), `sched-cli` (бинарник `schedd`: `validate`, `ipc`, `run`) |
| [`sched-python`](https://github.com/sam-strand-sched/sched-python) | Python-модуль `sched` (только stdlib): `plan` → `await next`, аналитика по правилу; работает через `schedd ipc` |
| [`sched-ui`](https://github.com/sam-strand-sched/sched-ui) | Vue-пикер расписаний (календарь, дни/времена, cron-режимы) и предпросмотр поверх WASM-ядра |

Дальше по плану: `sched-spec` (JSON Schema и conformance-векторы), `calendar`
(производственный, с переносами) и `rrule`. См. `docs/distribution.md` в `sched`.

В реестры (PyPI / npm / crates.io) ничего не публикуется — только git.

## Принципы

- Ядро (`sched-core`) — чистое вычисление: без БД, таймеров и сети.
- Временная модель — конфигурация экземпляра движка, а не аргумент вызова.
- JS/браузер получает ядро через WASM, а не через отдельную реализацию.
- Совместимость реализаций доказывают общие conformance-векторы.
