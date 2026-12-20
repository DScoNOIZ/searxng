# SearXNG fork with AI-assisted fixes

**English** | [Русский](#русский)

This is a personal fork of [SearXNG](https://github.com/searxng/searxng) by `DScoNOIZ`.
It is **not** the upstream project and is not endorsed by its maintainers. The
original upstream README is preserved as [README.upstream.rst](README.upstream.rst).

## What was changed

Everything here was produced entirely by an artificial intelligence agent under
human direction and review. Details, measurements and reasoning:
[FORK_NOTES.md](FORK_NOTES.md). Legal-tinged disclaimer: [DISCLAIMER.md](DISCLAIMER.md).

### 1. ResultContainer close race (code fix)

`searx/results.py` + `tests/unit/test_results.py`

- **Symptom:** `ERROR:searx: call to ResultContainer.add_unresponsive_engine after
  ResultContainer.close`, and a possible `RuntimeError: dictionary changed size
  during iteration`.
- **Cause:** after the search deadline, still-running engine threads are abandoned,
  while `close()` set `_closed` and iterated results **without** the lock.
- **Fix:** `close()` now takes the lock and is idempotent; result merging re-checks
  the closed state under the lock; the infobox append is guarded; late reports are
  logged at debug level instead of error.
- **Verified:** `python -m unittest tests.unit.test_results` -> 7 tests OK (2 new).

### 2. Memory retention (deployment tuning, no code change)

An awake instance with 122 engines held ~1 GB RSS while the process had only ~13 MB
of live data: glibc malloc arena heaps, not a leak (flat after 36 searches).

Same load protocol each time (restart -> `/healthz` 200 -> 12 searches `xargs -P4`):

| config | post-warm | post-load | settled (+20 s) |
|---|---|---|---|
| glibc + `MALLOC_ARENA_MAX=2` | 994 MB | 995 MB | - |
| `LD_PRELOAD=libjemalloc.so.2` | 756 MB | 402 MB | 172 MB |
| jemalloc + `MALLOC_CONF=retain:false,dirty_decay_ms:0` | 390 MB | 216 MB | **118 MB** |

Recipe (systemd user unit drop-in; jemalloc must exist on the system):

```ini
[Service]
Environment=LD_PRELOAD=/usr/lib/libjemalloc.so.2
Environment=MALLOC_CONF=retain:false,dirty_decay_ms:0
```

## Status and context

- Based on upstream `master` `d32e8c0` (2026-12-20), AGPL-3.0-or-later.
- We submitted these findings upstream and they were auto-closed by the project's
  AI-policy bot (issues #7070, #7071; PR #7072, label `invalid:slop`). SearXNG's
  [AI_POLICY.rst](https://github.com/searxng/searxng/blob/master/AI_POLICY.rst)
  requires a human main author for issues and PRs. We respect that; this fork keeps
  the material available for any human who wants to review or carry it forward.
- Related public project: [searxng-wake-proxy-zig](https://github.com/DScoNOIZ/searxng-wake-proxy-zig)
  (on-demand wake/idle proxy).

## License

AGPL-3.0-or-later, same as upstream SearXNG. See [LICENSE](LICENSE).

---

# Форк SearXNG с правками, сделанными ИИ

[English](#searxng-fork-with-ai-assisted-fixes) | **Русский**

Это личный форк [SearXNG](https://github.com/searxng/searxng) от `DScoNOIZ`.
Это **не** апстрим-проект, и его мейнтейнеры его не одобряли. Оригинальный
авторский README сохранён как [README.upstream.rst](README.upstream.rst).

## Что было доработано

Всё здесь сделано полностью искусственным интеллектом под руководством и проверкой
человека. Подробности, замеры и рассуждения: [FORK_NOTES.md](FORK_NOTES.md).
Отказ от ответственности: [DISCLAIMER.md](DISCLAIMER.md).

### 1. Гонка при закрытии ResultContainer (фикс в коде)

`searx/results.py` + `tests/unit/test_results.py`

- **Симптом:** `ERROR:searx: call to ResultContainer.add_unresponsive_engine after
  ResultContainer.close` и возможный `RuntimeError: dictionary changed size during
  iteration`.
- **Причина:** после дедлайна поиска ещё работающие потоки движков бросаются, а
  `close()` ставил `_closed` и обходил результаты **без** лока.
- **Исправление:** `close()` берёт лок и идемпотентен; слияние результатов
  перепроверяет состояние под локом; вставка infobox защищена; поздние сообщения
  пишутся в debug, а не в error.
- **Проверено:** `python -m unittest tests.unit.test_results` -> 7 тестов OK (2 новых).

### 2. Удержание памяти (настройка развёртывания, без правки кода)

Бодрствующий инстанс со 122 движками держал ~1 ГБ RSS при ~13 МБ живых данных:
кучи арен glibc, не утечка (после 36 поисков не растёт).

Одинаковый протокол каждый раз (рестарт -> `/healthz` 200 -> 12 поисков `xargs -P4`):

| конфигурация | после прогрева | после нагрузки | устоялось (+20 с) |
|---|---|---|---|
| glibc + `MALLOC_ARENA_MAX=2` | 994 МБ | 995 МБ | - |
| `LD_PRELOAD=libjemalloc.so.2` | 756 МБ | 402 МБ | 172 МБ |
| jemalloc + `MALLOC_CONF=retain:false,dirty_decay_ms:0` | 390 МБ | 216 МБ | **118 МБ** |

Рецепт (drop-in для пользовательского юнита systemd; jemalloc должен быть в системе):

```ini
[Service]
Environment=LD_PRELOAD=/usr/lib/libjemalloc.so.2
Environment=MALLOC_CONF=retain:false,dirty_decay_ms:0
```

## Статус и контекст

- Основано на апстриме `master` `d32e8c0` (2026-12-20), AGPL-3.0-or-later.
- Мы отправили находки в апстрим, и их бот по политике ИИ закрыл всё автоматически
  (issue #7070, #7071; PR #7072, метка `invalid:slop`). Их
  [AI_POLICY.rst](https://github.com/searxng/searxng/blob/master/AI_POLICY.rst)
  требует, чтобы основным автором issue и PR был человек. Мы это уважаем; этот форк
  просто хранит материалы для любого человека, который захочет их проверить или
  довести.
- Связанный публичный проект: [searxng-wake-proxy-zig](https://github.com/DScoNOIZ/searxng-wake-proxy-zig)
  (прокси пробуждения/сна по требованию).

## Лицензия

AGPL-3.0-or-later, как и у апстрима SearXNG. См. [LICENSE](LICENSE).
