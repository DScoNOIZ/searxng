# AI-assisted fixes for SearXNG

This branch (`ai-assisted-fixes`) is a curated set of fixes and findings produced by an
AI agent under human direction, on top of upstream SearXNG `master` (`d32e8c0`,
2026-12-20). Nothing here is written by the upstream maintainers, and the upstream
project has not endorsed it. See [DISCLAIMER.md](DISCLAIMER.md).

Why this branch exists: we sent the findings to searxng/searxng, and they were
auto-closed by the project's AI-policy bot (issues #7070, #7071; PR #7072, label
`invalid:slop`). SearXNG's [AI_POLICY.rst](https://github.com/searxng/searxng/blob/master/AI_POLICY.rst)
requires that a human be the main author of issues and PRs. We respect that, so the
material is published here instead, for any human who wants to review or carry it
forward themselves.

## 1. ResultContainer close race (code fix, commit `ba1a545`)

**Symptom**

```
ERROR:searx: call to ResultContainer.add_unresponsive_engine after ResultContainer.close
```

and a possible `RuntimeError: dictionary changed size during iteration`.

**Why it happens**

- After the search deadline, `Search.search_multiple_requests`
  (`searx/search/__init__.py:155-159`) abandons engine threads that are still running
  and records their timeout.
- The container is then closed (`searx/search/__init__.py:209`), but
  `ResultContainer.close()` set `_closed` and iterated `main_results_map` **without**
  holding `_lock` (`searx/results.py`).
- Abandoned threads later return and still call `extend()` / `_merge_main_result()`
  (which take `_lock`) and `add_unresponsive_engine()` / `add_timing()`.

**What changed**

- `close()` takes `_lock`, is idempotent, and sorts/scores under the lock.
- `_merge_main_result()` re-checks `_closed` under the lock before merging.
- The infobox append is guarded by the lock and skipped after close.
- Post-close `add_unresponsive_engine` / `add_timing` reports are logged at debug
  level instead of error: the timeout is already recorded by the search thread, and
  late results are discarded by design.

**Verification**

```
python -m unittest tests.unit.test_results -v
Ran 7 tests in 2.094s -- OK   # 2 new tests: post-close reports ignored, close idempotent
```

No behavior change for live searches.

## 2. Memory retention (deployment tuning, no code change)

**Observation**: awake RSS of ~1 GB on a 122-engine instance, while the process had
only ~13 MB of live allocated data. `smaps` showed 8-11 anonymous `rw-p` mappings of
64-128 MB, fully touched, each followed by a `PROT_NONE` guard: glibc malloc arena
heaps. `MALLOC_ARENA_MAX=2` did not help. RSS was flat after 36 searches, so this is
retention, not a leak.

**Measured** (same protocol: restart -> `/healthz` 200 -> 12 searches `xargs -P4` ->
`smaps_rollup`; "settled" = +20 s idle):

| config | post-warm | post-load | settled |
|---|---|---|---|
| glibc + `MALLOC_ARENA_MAX=2` | 994 MB | 995 MB | - |
| `LD_PRELOAD=libjemalloc.so.2` | 756 MB | 402 MB | 172 MB |
| jemalloc + `MALLOC_CONF=retain:false,dirty_decay_ms:0` | 390 MB | 216 MB | **118 MB** |

**Recipe** (systemd user unit drop-in, `jemalloc` must exist on the system):

```ini
[Service]
Environment=LD_PRELOAD=/usr/lib/libjemalloc.so.2
Environment=MALLOC_CONF=retain:false,dirty_decay_ms:0
```

Caveats: `transparent_hugepage=always` inflates RSS for both allocators; reducing
workers also helps; the exact library path differs by distribution.

## 3. What is deliberately NOT here

- Our host-specific settings, engines, Tor egress, keys: never published.
- The on-demand wake proxy is a separate project:
  [searxng-wake-proxy-zig](https://github.com/DScoNOIZ/searxng-wake-proxy-zig).
- Upstream discussion #1892 and #3967 remain the upstream context for the memory work.

## How to use

```sh
git switch ai-assisted-fixes
python -m unittest tests.unit.test_results -v
git diff origin/master -- searx/results.py
```

---

# Правки для SearXNG, сделанные ИИ

Ветка `ai-assisted-fixes` в форке `DScoNOIZ/searxng`: набор правок и находок,
сделанных ИИ-агентом под руководством человека, поверх апстрима SearXNG `master`
(`d32e8c0`, 2026-12-20). Мейнтейнеры апстрима это не писали и не одобряли. См.
[DISCLAIMER.md](DISCLAIMER.md).

Почему ветка здесь: мы отправили находки в searxng/searxng, и их бот по политике ИИ
закрыл всё автоматически (issue #7070, #7071; PR #7072, метка `invalid:slop`).
Их [AI_POLICY.rst](https://github.com/searxng/searxng/blob/master/AI_POLICY.rst) требует,
чтобы основным автором issue и PR был человек. Мы это уважаем, поэтому материалы
опубликованы здесь — для любого человека, который захочет их проверить или довести.

## 1. Гонка при закрытии ResultContainer (фикс в коде, коммит `ba1a545`)

**Симптом**

```
ERROR:searx: call to ResultContainer.add_unresponsive_engine after ResultContainer.close
```

и возможный `RuntimeError: dictionary changed size during iteration`.

**Почему так**

- После дедлайна поиска `Search.search_multiple_requests`
  (`searx/search/__init__.py:155-159`) бросает ещё работающие потоки движков и
  записывает их таймаут.
- Затем контейнер закрывается (`searx/search/__init__.py:209`), но
  `ResultContainer.close()` ставил `_closed` и обходил `main_results_map` **без**
  лока `_lock` (`searx/results.py`).
- Брошенные потоки позже возвращаются и всё ещё вызывают `extend()` /
  `_merge_main_result()` (они берут лок) и `add_unresponsive_engine()` /
  `add_timing()`.

**Что изменено**

- `close()` берёт `_lock`, идемпотентен, сортировка и подсчёт очков под локом.
- `_merge_main_result()` перепроверяет `_closed` под локом перед слиянием.
- Вставка infobox под локом и не выполняется после закрытия.
- Сообщения после закрытия пишутся в debug, а не в error: таймаут уже записан
  потоком поиска, а поздние результаты отбрасываются по замыслу.

**Проверка**

```
python -m unittest tests.unit.test_results -v
Ran 7 tests -- OK   # 2 новых теста: отчёты после закрытия игнорируются, close идемпотентен
```

Для живых поисков поведение не меняется.

## 2. Удержание памяти (настройка развёртывания, без правки кода)

**Наблюдение**: бодрствующий RSS ~1 ГБ на инстансе со 122 движками, при этом живых
данных в процессе ~13 МБ. `smaps` показывал 8–11 анонимных `rw-p` отображений по
64–128 МБ, полностью занятых, каждое перед `PROT_NONE`-стражем: это кучи арен glibc.
`MALLOC_ARENA_MAX=2` не помог. После 36 поисков память не росла — это удержание,
а не утечка.

**Замерено** (одинаковый протокол: рестарт -> `/healthz` 200 -> 12 поисков `xargs -P4`
-> `smaps_rollup`; «устоялось» = +20 с простоя):

| конфигурация | после прогрева | после нагрузки | устоялось |
|---|---|---|---|
| glibc + `MALLOC_ARENA_MAX=2` | 994 МБ | 995 МБ | - |
| `LD_PRELOAD=libjemalloc.so.2` | 756 МБ | 402 МБ | 172 МБ |
| jemalloc + `MALLOC_CONF=retain:false,dirty_decay_ms:0` | 390 МБ | 216 МБ | **118 МБ** |

**Рецепт** (drop-in для пользовательского юнита systemd, jemalloc должен быть в системе):

```ini
[Service]
Environment=LD_PRELOAD=/usr/lib/libjemalloc.so.2
Environment=MALLOC_CONF=retain:false,dirty_decay_ms:0
```

Оговорки: `transparent_hugepage=always` раздувает RSS при обоих аллокаторах; меньшее
число воркеров тоже помогает; путь к библиотеке зависит от дистрибутива.

## 3. Чего здесь сознательно нет

- Наших локальных настроек, движков, Tor-маршрута и ключей: они не публикуются.
- Прокси пробуждения по требованию — это отдельный проект:
  [searxng-wake-proxy-zig](https://github.com/DScoNOIZ/searxng-wake-proxy-zig).
- Обсуждение #1892 и issue #3967 остаются апстрим-контекстом по памяти.

## Как пользоваться

```sh
git switch ai-assisted-fixes
python -m unittest tests.unit.test_results -v
git diff origin/master -- searx/results.py
```
