# Disclaimer / Отказ от ответственности

> This is a plain-language disclaimer, not legal advice. The English text is the
> reference version; the Russian text is a courtesy translation. / Это отказ от
> ответственности простым языком, а не юридическая консультация. Основной является
> английская редакция; русский текст дан для удобства.

## English

### AI-generated changes under human control

The changes on this branch (`ai-assisted-fixes`) of the `DScoNOIZ/searxng` fork were
produced entirely by artificial intelligence systems under human direction, review,
and control. Upstream SearXNG is a separate project by its own authors; this branch
is not endorsed by them. No human or AI has guaranteed that the changes are correct,
complete, secure, or suitable for any particular purpose. Review, test, and verify
before relying on them.

### No warranty

THE CHANGES ARE PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED,
INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A
PARTICULAR PURPOSE, ACCURACY, SECURITY, AND FREEDOM FROM ERRORS. The upstream
SearXNG project provides its own software under AGPL-3.0-or-later, also without
warranty; see its LICENSE and documentation.

### Assumption of risk

This branch modifies search-result bookkeeping and documents allocator tuning. If you
deploy it, you are solely responsible for the configuration you choose, the data that
passes through your instance, and who can reach it. Keep backups and test in a
disposable environment first.

### Limitation of liability

TO THE MAXIMUM EXTENT PERMITTED BY APPLICABLE LAW, THE CONTRIBUTORS AND THE AI SYSTEMS
THAT GENERATED THESE CHANGES SHALL NOT BE LIABLE FOR ANY DIRECT, INDIRECT,
INCIDENTAL, SPECIAL, EXEMPLARY, CONSEQUENTIAL, OR PUNITIVE DAMAGES ARISING OUT OF OR
IN CONNECTION WITH THE USE OR INABILITY TO USE THE CHANGES, EVEN IF ADVISED OF THE
POSSIBILITY OF SUCH DAMAGE.

### No professional advice

Nothing in this branch is legal, security, or other professional advice. The notes
describe what was measured and changed, not what is safe or lawful on your system.

### Your responsibilities

- Read the diff (`git diff origin/master -- searx/results.py`) before deploying.
- Run the unit tests and your own integration checks.
- Respect SearXNG's license (AGPL-3.0-or-later) and its project policies.
- Do not use this material to bypass another project's contribution rules against
  its maintainers' will.

### License

The changes are distributed under the same license as upstream SearXNG:
AGPL-3.0-or-later. See LICENSE in this repository.

## Русский

### Изменения, сгенерированные ИИ под контролем человека

Изменения в ветке `ai-assisted-fixes` форка `DScoNOIZ/searxng` полностью сделаны
системами искусственного интеллекта под руководством, проверкой и контролем
человека. Апстрим SearXNG — отдельный проект с собственными авторами; эта ветка ими
не одобрена. Ни человек, ни ИИ не гарантирует корректность, полноту, безопасность
или пригодность изменений для конкретной цели. Проверяйте и тестируйте до
использования.

### Отсутствие гарантий

ИЗМЕНЕНИЯ ПРЕДОСТАВЛЯЮТСЯ «КАК ЕСТЬ» (AS IS), БЕЗ КАКИХ-ЛИБО ГАРАНТИЙ, ЯВНЫХ ИЛИ
ПОДРАЗУМЕВАЕМЫХ. Апстрим SearXNG предоставляет своё программное обеспечение по
лицензии AGPL-3.0-or-later, также без гарантий; см. его LICENSE и документацию.

### Принятие риска

Ветка меняет учёт результатов поиска и документирует настройку аллокатора. При
развёртывании вы единолично отвечаете за выбранную конфигурацию, данные,
проходящие через ваш инстанс, и за то, кто к нему имеет доступ. Держите резервные
копии и сначала тестируйте в одноразовой среде.

### Ограничение ответственности

В МАКСИМАЛЬНОЙ СТЕПЕНИ, ДОПУСТИМОЙ ПРИМЕНИМЫМ ПРАВОМ, УЧАСТНИКИ И СИСТЕМЫ ИИ,
СОЗДАВШИЕ ЭТИ ИЗМЕНЕНИЯ, НЕ НЕСУТ ОТВЕТСТВЕННОСТИ ЗА ЛЮБЫЕ ПРЯМЫЕ, КОСВЕННЫЕ,
СЛУЧАЙНЫЕ, ОСОБЫЕ, ШТРАФНЫЕ ИЛИ ПОСЛЕДУЮЩИЕ УБЫТКИ, ВОЗНИКШИЕ В СВЯЗИ С
ИСПОЛЬЗОВАНИЕМ ИЛИ НЕВОЗМОЖНОСТЬЮ ИСПОЛЬЗОВАНИЯ ИЗМЕНЕНИЙ, ДАЖЕ ЕСЛИ О
ВОЗМОЖНОСТИ ТАКИХ УБЫТКОВ БЫЛО ИЗВЕСТНО.

### Отсутствие профессиональных консультаций

Ничто в этой ветке не является юридической, охранной или иной профессиональной
консультацией. Заметки описывают, что было измерено и изменено, а не то, что
безопасно или законно на вашей системе.

### Ваши обязанности

- Прочитайте дифф (`git diff origin/master -- searx/results.py`) до развёртывания.
- Прогоните юнит-тесты и собственные интеграционные проверки.
- Соблюдайте лицензию SearXNG (AGPL-3.0-or-later) и правила его проекта.
- Не используйте этот материал, чтобы обойти правила вклада другого проекта
  против воли его мейнтейнеров.

### Лицензия

Изменения распространяются под той же лицензией, что и апстрим SearXNG:
AGPL-3.0-or-later. См. LICENSE в этом репозитории.
