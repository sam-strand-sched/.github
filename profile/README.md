# Планировщик расписаний (sched)

Переиспользуемый планировщик: строгий протокол расписаний и движок вычисления
срабатываний (`next` / `between` / `prev`), независимый от языка и среды.

## Репозитории

| Репозиторий | Что внутри |
|---|---|
| [`sched`](https://github.com/sam-strand-sched/sched) | Rust: `sched-core` (ядро: правила, `next`/`prev`/`between`/`count`/`analyze`), `sched-store` (состояние), `sched-cli` (бинарник `schedd`: `validate`, `ipc`, `run`) |
| [`sched-python`](https://github.com/sam-strand-sched/sched-python) | Python-модуль `sched` (только stdlib): `plan` → `await next`, аналитика по правилу; работает через `schedd ipc` |

Дальше по плану: `sched-ui` (Vue-пикер), `sched-wasm` (ядро для браузера).
См. `docs/distribution.md` в `sched`.

В реестры (PyPI / npm / crates.io) ничего не публикуется — только git.

## Принципы

- Ядро (`sched-core`) — чистое вычисление: без БД, таймеров и сети.
- Временная модель — конфигурация экземпляра движка, а не аргумент вызова.
- JS/браузер получает ядро через WASM, а не через отдельную реализацию.
- Совместимость реализаций доказывают общие conformance-векторы.
