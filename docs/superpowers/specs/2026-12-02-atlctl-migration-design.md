# Переход atlassian-scout с mcp-atlassian на плагин atlctl — дизайн

Дата: 2026-12-02. Репозиторий: `atlassian-scout`. Ветка: `feature/atlctl-migration`.

## Цель и зачем это нужно

Сейчас `atlassian-scout` завязан на MCP-сервер `mcp-atlassian` (со всеми диалектами имён инструментов в Claude Code, Antigravity, Codex и Grok) и собственный Python-скрипт `scripts/atlassian-attachments.py`, который парсит креды из MCP-конфигов. Это даёт две проблемы:

1. Жёсткая зависимость от MCP-сервера и хрупкой маппинг-логики имён инструментов между харнесами.
2. Невозможность нормально работать с несколькими независимыми инстансами Jira и Confluence из одного конфига.

Для решения этих проблем разработан отдельный плагин и CLI `atlctl` (`https://github.com/zinin/atlctl`), который хранит профили и PAT-токены нескольких инстансов Data Center в одном конфиге, сам резолвит нужный инстанс и сам стримит вложения на диск в те же директории (`docs/jira-attachments/<KEY>/`, `docs/wiki-attachments/<pageId>-<slug>/`).

Задача этой работы — полностью перевести `atlassian-scout` на плагин `atlctl`, убрав `mcp-atlassian` и собственный Python-загрузчик вложений.

## Цели, не-цели и анти-цели

### Цели
- Все 4 скилла (`analyze-jira-ticket`, `analyze-wiki`, `investigate-bug`, `investigate-feature`) и оба шаблона скаутов (`scout-prompts.md`) работают с Jira и Confluence исключительно через плагин `atlctl` (скилл `atlctl:cli` и CLI `atlctl`).
- Полноценная поддержка нескольких инстансов Data Center: приём полных URL (включая `/x/`), опциональное указание профиля, сохранение выбранного профиля между `analyze-jira-ticket` и `investigate-*`, корректная работа с перекрёстными ссылками на вики из другого профиля/алиаса.
- Полное удаление упоминаний `mcp-atlassian` (и всех харнес-диалектов MCP), а также удаление `scripts/atlassian-attachments.py`, пакета `scripts/atlassian_attachments/` и `tests/`.
- Сохранение всех существующих гарантий `atlassian-scout`: защита основного контекста от сырых данных Jira/Wiki, строгий read-only контракт, защита от prompt injection, деградация `investigate-*` при недоступном `atlctl`, совместимость со всеми четырьмя харнесами (Claude Code, Antigravity CLI/App, Codex, Grok).

### Не-цели
- Поддержка Atlassian Cloud (если понадобится, сначала добавляется в `atlctl`, затем сюда).
- Обратная совместимость или fallback на `mcp-atlassian` и старый Python-загрузчик вложений.
- Изменение аналитической логики скиллов: гейты, состав скаутов, синтез, фальсификация/челленджеры, секции отчётов (кроме добавления строки инстанса в шапку `analyze-*`), outcomes и логика сохранения отчётов не меняются.
- Релизный коммит (бамп `version` в `plugin.json` и снятие `[Unreleased]` в `CHANGELOG.md` делаются отдельным релизным коммитом по конвенции репозитория).
- Доработки самого `atlctl`.

### Анти-цели
- **Неявная запись в Jira/Confluence или установка софта без спроса:** `atlctl` умеет писать и устанавливаться через `/atlctl:setup`, но `atlassian-scout` остаётся строго read-only и не запускает установку/настройку автоматически.
- **Тихое угадывание профиля при неоднозначности (`exit 3`):** лучше остановиться и показать ошибку `atlctl`, чем молча уйти в чужой инстанс.
- **Утечка сырых данных Jira/Wiki в основной контекст** в `analyze-jira-ticket` / `analyze-wiki` и **попадание вложений в контекст в виде base64**.
- **Обход `atlctl` через `curl`, Python, REST или чтение `config.yaml` / MCP-конфигов.**

## Ограничения

- **Только Jira и Confluence Data Center** (ограничение текущего `atlctl`).
- **Минимальная версия `atlctl`:** `0.1.0` (совпадает с минимумом в `atlctl/skills/cli/SKILL.md`).
- **Жёсткая зависимость от плагина `atlctl`:** пользователь устанавливает плагин `atlctl`, который предоставляет скиллы `atlctl:cli` и `/atlctl:setup` (и ставит бинарник `atlctl`).
- **4 поддерживаемых харнеса:** Claude Code, Google Antigravity (CLI и App), OpenAI Codex, Grok.
- **Язык файлов плагина:** все `SKILL.md`, `scout-prompts.md`, `README.md`, `CHANGELOG.md`, `plugin.json` — на английском (по конвенции репозитория). Отчёты `investigate-*` по-прежнему выдаются на языке пользователя.
- **Не трогать неотслеживаемые локальные файлы в `docs/`** (за исключением временных `docs/superpowers/` в процессе работы над веткой).

## Рассмотренные подходы

| Подход | Суть | Плюсы | Минусы |
|---|---|---|---|
| **1. Самодостаточные read-only CLI-шаблоны в `atlassian-scout`** | Вшить ~9 конкретных read-команд `atlctl`, коды возврата и правила sandbox прямо в шаблоны `atlassian-scout`; плагин `atlctl` рекомендовать только для `/atlctl:setup`. | Быстрее и дешевле по токенам в субагентах; субагенты не видят write-документацию; работает даже без установленного плагина `atlctl` при наличии бинарника. | Дублирование флагов, exit-кодов и правил песочницы между двумя плагинами; риск рассинхронизации при развитии `atlctl`. |
| **2. Тонкое делегирование на скилл `atlctl:cli` (выбран)** | Сделать плагин `atlctl` обязательной зависимостью и делегировать все детали CLI (`atlctl` синтаксис, флаги, exit-коды, резолв профилей, ретрай sandbox в Antigravity) скиллу `atlctl:cli`, оставив в `atlassian-scout` только сценарии анализа, мультиинстанс-оркестрацию и строгий read-only ограничитель. | Единый источник правды по `atlctl` — нулевое дублирование команд, флагов, exit-кодов и правил sandbox; улучшения `atlctl:cli` подхватываются автоматически. | Субагент читает `atlctl:cli` (лишний ход и токены); нужно явно фиксировать cross-harness обнаружение скилла `atlctl:cli` и жёсткий read-only override поверх него. |

**Выбор пользователя:** **Подход 2** — тонкое делегирование на плагин `atlctl` (`atlctl:cli` + рекомендация `/atlctl:setup`).

## Детальный дизайн

### 1. Граница ответственности между `atlassian-scout` и `atlctl`

**Делегируется в `atlctl:cli` (не дублируется в `atlassian-scout`):**
- Точный синтаксис подкоманд `atlctl`, флаги, справка `atlctl <cmd> --help` и формат вывода.
- Таблица кодов возврата (`0`, `1`, `2`, `3`, `4`, `5`, `6`, `7`, `8`, `10`) и 6 правил резолва профилей.
- Механика скачивания вложений на диск (директории по умолчанию `docs/jira-attachments/<KEY>/` и `docs/wiki-attachments/<pageId>-<slug>/`, пропуск неизменённых файлов, статус `rebuilt` для JPEG в Confluence, санитизация имён и защита от симлинков).
- Правило ретрая вне песочницы в Antigravity (`BypassSandbox: true`), если терминальный sandbox блокирует сеть, `PATH` или `~/.config/atlctl/config.yaml`.
- Базовые жёсткие правила `atlctl:cli` (запрет `curl`/REST/чтения `config.yaml`/MCP-конфигов, недоверенный контент).

**Остаётся зоной ответственности `atlassian-scout`:**
1. **Кросс-харнес обнаружение скилла `atlctl:cli` и передача пути субагентам:** в разных харнесах скилл `cli` плагина `atlctl` отображается по-разному:
   - **Claude Code:** `atlctl:cli` (вызывается/читается штатно; `general-purpose` субагенты видят скиллы установленных плагинов).
   - **Antigravity (CLI и App):** в `<skills>` отображается голым именем `cli` с путём `.../atlctl/skills/cli/SKILL.md` (`TypeName: "self"` субагенты наследуют `<skills>`).
   - **Codex CLI:** в `## Skills` / `### Available skills` отображается квалифицированным именем `atlctl:cli` с файловым путём (возможна компрессия корня в алиас вроде `r0/.../skills/cli/SKILL.md`; дочерние `spawn_agent` наследуют окружение и каталог скиллов).
   - **Grok Build:** отображается голым именем `cli` (или `atlctl:cli` при коллизии имён) из плагина `atlctl` (`inherit_skills: true` по умолчанию, но кастомная роль может отключить наследование).
   
   Поэтому во всех проверках и промптах ищем скилл однозначно по обеим формам (`atlctl:cli`, или `cli` плагина `atlctl` / по пути `.../atlctl/skills/cli/SKILL.md`). Если в каталоге скиллов родителя виден конкретный путь к `SKILL.md` (Antigravity, Codex, Grok), родитель подставляет его в плейсхолдер `{ATLCTL_CLI_SKILL_PATH}` при диспатче субагента (иначе `none` — субагент загружает `atlctl:cli` штатно), чтобы субагент гарантированно прочитал его даже при нестандартной роли.
2. **Строгий read-only и clean-working-tree override поверх `atlctl:cli`:** поскольку `atlctl:cli` покрывает и запись, и выгрузку в произвольные файлы, каждый скилл и каждый шаблон субагента в `atlassian-scout` явно запрещает:
   - любые мутирующие команды `atlctl` (создание, изменение, удаление, переходы, перемещения, восстановление, добавление комментариев/меток/связей, загрузку вложений, правку конфига/профилей/алиасов) и передачу `--yes`/`-y`;
   - флаги `-o`/`--output` и `--dir` во всех скиллах и субагентах (`analyze-jira-ticket`, `analyze-wiki`, Recon в `investigate-*` и `Atlassian scout`) *(решение ассистента)*: `atlctl` не обрезает stdout свыше 100 KiB (только печатает подсказку в stderr), а субагенты как раз изолируют большой вывод; запрет `-o`/`--output`/`--dir` гарантирует, что на диск попадают только стандартные каталоги вложений (`docs/jira-attachments/<KEY>/`, `docs/wiki-attachments/<pageId>-<slug>/`) и никогда не срабатывают рекомендованные `ask`-правила из `atlctl`'s `safety.md`.
   - В `Atlassian scout` (и всех остальных скаутах/фальсификаторах/челленджерах `investigate-*`) дополнительно запрещено создание любых файлов, включая скачивание вложений (в соответствии с `READ-ONLY` блоком скаутов).
3. **Защита основного контекста:** в `analyze-jira-ticket` и `analyze-wiki` весь обмен с Jira/Confluence идёт внутри субагента; в основном контексте допустим только pre-flight `atlctl version --json` (одна короткая строка без данных Jira/Wiki). В `investigate-*` основной агент сам скачивает вложения в Recon (если они ещё не скачаны), при необходимости резолвит профиль для ручной сводки через `atlctl profile resolve`, и делегирует поиск `Atlassian scout`.
4. **Защита от prompt injection (`SECURITY`)** сохраняется во всех промптах (belt-and-suspenders поверх правила `atlctl:cli`).
5. **Очистка `${CLAUDE_PLUGIN_ROOT}`:** с удалением `scripts/atlassian-attachments.py` переменная `${CLAUDE_PLUGIN_ROOT}` больше не используется нигде в плагине и полностью убирается. `${CLAUDE_SKILL_DIR}` (с fallback-резолвом относительно пути `SKILL.md` в `<skills>`) остаётся только в `investigate-bug` и `investigate-feature` для чтения `references/scout-prompts.md`.

### 2. Pre-flight проверка и реакция на отсутствие `atlctl`

Проверяются **оба обязательных условия** (жёсткий стоп-гейт, выбор пользователя — Вариант B):
1. В сессии доступен скилл `cli` плагина `atlctl` (Claude Code / Codex: `atlctl:cli`; Antigravity: `cli` под `.../atlctl/skills/cli/SKILL.md` в `<skills>`; Grok: `cli` или `atlctl:cli` от плагина `atlctl`).
2. Вызов `atlctl version --json` успешен и возвращает версию `>= 0.1.0` (в Antigravity при блокировке песочницей — повтор с `BypassSandbox: true`, см. `atlctl:cli`). *(Примечание: `0.1.0-dev` удовлетворяет `>= 0.1.0` — проверять semver major.minor.patch, не отбрасывать pre-release суффикс сборки разработчика — решение ассистента.)*

Поведение при провале проверки:
- **`analyze-jira-ticket` и `analyze-wiki` (проверка выполняется до запуска субагента + страховка в самом промпте субагента):**
  - Если скилл плагина `atlctl` не виден -> **остановиться** и сообщить пользователю, что требуется зависимый плагин `atlctl` (`atlctl@zinin` / `https://github.com/zinin/atlctl`), который установит и настроит утилиту `atlctl` через `/atlctl:setup` (добавить краткую подсказку: если плагин уже установлен в Codex/Grok, проверить доверие `--trust` и бюджет списка скиллов).
  - Если плагин `atlctl` виден, но бинарник `atlctl` отсутствует или старее `0.1.0` -> **остановиться** и предложить запустить `/atlctl:setup`.
  - Никогда не запускать `/atlctl:setup` автоматически.
- **`investigate-bug` и `investigate-feature` (проверка в Recon после прохождения Gates):**
  - Если не выполнено любое из двух условий (нет скилла плагина `atlctl` или бинарника `atlctl >= 0.1.0`) -> расследование **не прерывается**: пропускаем `Atlassian scout` (и скачивание вложений, если их ещё нет в `docs/jira-attachments/<KEY>/`) и фиксируем причину в отчёте (`What is missing` в `investigate-bug`, `Constraints and risks` в `investigate-feature`).

### 3. Мультиинстанс-оркестрация по скиллам

#### `skills/analyze-jira-ticket/SKILL.md`
- **Вход:** ключ задачи (`PROJ-123`) **или** полный URL задачи в Jira, плюс опциональное указание профиля (`--profile NAME` или словами в запросе, например «в профиле work»).
- **Промпт субагента:**
  - Параметризуется `{TARGET}` (ключ или полный URL verbatim), `{PROFILE}` (имя профиля, если пользователь указал, иначе `none`) и `{ATLCTL_CLI_SKILL_PATH}` (путь к `SKILL.md` скилла `cli` плагина `atlctl`, если виден в каталоге скиллов родителя, иначе `none`). Не подставлять сырой аргумент туда, где нужен канонический ключ (для URL ключ берётся из ответа `atlctl`).
  - В самом начале: загрузить и соблюдать скилл `cli` плагина `atlctl` (прочитать `{ATLCTL_CLI_SKILL_PATH}`, если передан, иначе найти `atlctl:cli` / `cli` плагина `atlctl` в сессии), строго в read-only режиме (чтение и скачивание вложений на шаге 4 в стандартную директорию; никаких write-команд, `--yes`, `-o`/`--output`/`--dir`, `curl`/REST и чтения конфигов). Страховка на случай недоступности `atlctl:cli` или `atlctl`.
  - **Step 1 (Read the ticket):** прочитать задачу через `atlctl` (передавая `{TARGET}` verbatim; `--profile` передавать только если `{PROFILE}` задан). Запросить **все непустые кастомные поля** (чтобы не терять `Epic Link`, acceptance criteria и т.д.) и комментарии (по умолчанию `atlctl` отдаёт последние 100; если в выводе указано, что более ранние комментарии опущены и дискуссия важна — дозапросить все комментарии). Извлечь метаданные, кастомные поля, описание, комментарии, подзадачи, связи, **внешние/удалённые ссылки (`External links`)** и список вложений.
  - **Фиксация резолвленного инстанса:** прочитать первую строку ответа `atlctl` (`[<profile> · <host>]` или `[<host>]`, если инстанс настроен без имени профиля). Запомнить `<profile>` (если есть) и `<host>` для шагов 3–5 и для шапки сводки.
  - **Ошибки на Step 1:** при `exit 3` (нет конфига/токена, права на файл, неоднозначный профиль), `4`, `5`, `7` — остановиться и вернуть пользователю текст ошибки `atlctl` без угадывания другого профиля.
  - **Step 2 (Identify Confluence links):** искать ссылки на Confluence/wiki в описании, всех комментариях **и в `External links` (remote links)** — включая `/pages/`, `/display/`, `/spaces/.../pages/`, `/x/` и любые URL, ведущие на Confluence/wiki.
  - **Step 3 (Read Confluence pages, до 5 страниц):** передавать каждый полный URL Confluence в `atlctl` **verbatim и БЕЗ принудительного `--profile` тикета** (в `atlctl` явный `--profile` с чужим хостом падает с `exit 3`, а без `--profile` сработает резолв по URL даже для вики из другого профиля или алиаса). `--profile <resolved_profile>` передавать только при fallback-поиске по заголовку (когда URL не распарсился/не открылся) и если `<profile>` известен. Если ссылка ведёт на ненастроенный хост (`exit 3`) или не открылась — кратко отметить это в `Linked Resources` и идти дальше, не угадывая профиль.
  - **Step 4 (Download attachments):** если у тикета есть вложения, скачать их на диск через `atlctl` (используя канонический ключ тикета и `--profile <resolved_profile>`, если `<profile>` известен; иначе — исходный URL тикета, если был передан URL). Назвать в сводке директорию (`docs/jira-attachments/<KEY>/`) и предупредить, что файлы остаются untracked в `git status`. Картинки смотреть напрямую, большие текстовые файлы семплировать (`head`/`grep`). При `exit 8` (частичный успех) или сбое отметить, что не скачалось, и продолжить.
  - **Step 5 (Check linked issues, до 3 критичных):** прочитать базовые поля критичных связанных задач (без комментариев и без лишних кастомных полей) через `atlctl` с `--profile <resolved_profile>` (если известен).
  - **Формат вывода:** сохраняется прежняя структура; в шапку сразу после `### <TICKET_KEY>: <summary>` добавляется строка `**Instance:** <profile> (<host>)` (или `**Instance:** <host>`, если `atlctl` вернул заголовок без имени профиля). В конце — прежний указатель следующего шага (`/atlassian-scout:investigate-bug` или `/atlassian-scout:investigate-feature`).

#### `skills/analyze-wiki/SKILL.md`
- **Вход:** `[--profile NAME] <page_identifier> [question]` (или имя профиля в свободной форме запроса). `<page_identifier>` — числовой ID, полный URL Confluence (любой DC-формат, включая `/pages/viewpage.action?...`, `/display/...`, `/spaces/.../pages/...`, `/x/<tiny>`), или `SPACE:Page Title`.
- **Парсинг аргументов (ключевое изменение):**
  - Извлечь опциональный `{PROFILE}` (из `--profile NAME` или текста запроса); если не задан — `none`.
  - **URL передаётся в `atlctl` целиком verbatim** — никогда не вырезать `page_id` и не отбрасывать хост, иначе сломается выбор инстанса и короткие ссылки `/x/`. Всё после URL — вопрос `{QUESTION}`.
  - Числовой ID и `SPACE:Title` — прежние правила выделения вопроса.
- **Промпт субагента:**
  - Параметризуется `{TARGET}` (числовой ID, `SPACE:Title` или полный URL verbatim), `{PROFILE}` (`NAME` или `none`), `{QUESTION}` (опционально) и `{ATLCTL_CLI_SKILL_PATH}` (путь к `SKILL.md` скилла `cli` плагина `atlctl`, если виден в каталоге скиллов родителя, иначе `none`).
  - В начале: загрузить и соблюдать скилл `cli` плагина `atlctl` (прочитать `{ATLCTL_CLI_SKILL_PATH}`, если передан, иначе найти `atlctl:cli` / `cli` плагина `atlctl` в сессии), строго в read-only режиме (чтение и скачивание вложений на шаге 5 в стандартную директорию; никаких write-команд, `--yes`, `-o`/`--output`/`--dir`, `curl`/REST и чтения конфигов). Страховка на случай недоступности `atlctl:cli` или `atlctl`.
  - **Step 1 (Fetch the page):** получить страницу через `atlctl` в Markdown-формате (по умолчанию), передавая `{TARGET}` verbatim и `--profile` только если `{PROFILE}` задан. Запомнить `<profile>` (если есть) и `<host>` из первой строки `[<profile> · <host>]` / `[<host>]`, а также числовой `PAGE_ID` и счётчик `Attachments` из метаданных ответа. При `exit 3` — остановиться и вернуть ошибку `atlctl` без угадывания профиля. При `exit 4` на `SPACE:Title` — попробовать поиск в Confluence через `atlctl` (с `--profile`, если задан).
  - **Фиксация профиля для шагов по числовому `PAGE_ID` (решение ассистента):** если на шаге 1 страница была открыта по URL из недефолтного профиля, последующие вызовы по числовому `PAGE_ID` (Step 2 — дочерние страницы, Step 4 — комментарии, Step 5 — вложения) не содержат хоста в цели и без `--profile <resolved_profile>` ушли бы в профиль текущей директории или `default_profile`. Поэтому на шагах 2, 4 и 5 **обязательно передаём `--profile <resolved_profile>`** (если `<profile>` присутствует в заголовке шага 1; если заголовке только `[<host>]` без имени профиля, для URL-совместимых команд можно передавать исходный URL или фиксировать ограничение).
  - **Step 2 (Read child pages, до 3):** как раньше, через `atlctl` с `--profile <resolved_profile>` (ориентируясь на `Children` в метаданных и содержание обзорной страницы).
  - **Step 3 (Follow internal links, до 3):** полные URL вики передавать verbatim **без** принудительного `--profile` (правило cross-instance, как в `analyze-jira-ticket`); относительные ссылки или ссылки по ID/пространству внутри той же вики — с `--profile <resolved_profile>`.
  - **Step 4 (Check comments):** получить комментарии страницы через `atlctl` с `--profile <resolved_profile>`.
  - **Step 5 (Download page attachments):** если `Attachments > 0` и вложения важны для сводки/вопроса, скачать их на диск через `atlctl` по `PAGE_ID` с `--profile <resolved_profile>`. Директория `docs/wiki-attachments/<pageId>-<slug>/` (untracked в `git status`) указывается в сводке.
  - **Step 6 (Answer the question):** без изменений.
  - **Формат вывода:** сохраняется прежняя структура; в шапку после `### <Page Title>` добавляется `**Instance:** <profile> (<host>)` (или `**Instance:** <host>`).

#### `skills/investigate-bug/SKILL.md` и `skills/investigate-feature/SKILL.md`
- **Гейты, Read-only contract, Synthesis, Falsification / Strength check, Report, Outcomes:** без функциональных изменений.
- **Pre-flight в Recon:** проверить оба условия — доступность скилла `cli` плагина `atlctl` и `atlctl version --json` (`>= 0.1.0`). Если не выполнено — пропустить `Atlassian scout` (и скачивание вложений, если их ещё нет в `docs/jira-attachments/<KEY>/`) и указать это в отчёте (`What is missing` / `Constraints and risks`).
- **Определение профиля инстанса (включая ручную сводку — решение ассистента):**
  1. Сначала извлечь `<profile>` из строки `**Instance:** <profile> (<host>)` сводки `analyze-jira-ticket` в диалоге (или из явного указания пользователя).
  2. Если сводка вставлена пользователем вручную (профиля нет), но известен `{TICKET_KEY}`: `atlctl jira search` и `atlctl wiki search` не принимают ключ задачи и сами не резолвят профиль по кэшу проектов (падают сразу на `cwd`/`default_profile`). Чтобы `Atlassian scout` не ушёл молча в другой инстанс:
     - если Recon запускает скачивание вложений `atlctl jira attachment download <KEY>`, забираем `<profile>` из первой строки его вывода `[<profile> · <host>]`;
     - иначе (вложения уже на диске или не скачивались) выполняем read-only проверку `atlctl profile resolve <KEY> --product jira` и забираем `<profile>` из ответа (при `exit 3` фиксируем неоднозначность/ошибку в отчёте и пропускаем `Atlassian scout`, не угадывая профиль).
  3. Только если ключ задачи вообще не известен (или `atlctl` вернул инстанс без имени профиля `[<host>]`), передаём в `Atlassian scout` `Profile: none` (поиск идёт по `cwd`/`default_profile`).
- **Скачивание вложений в Recon:**
  - Если `analyze-jira-ticket` уже скачал вложения — они уже в `docs/jira-attachments/<KEY>/`.
  - Иначе основной агент (никогда не скаут!) загружает и следует скиллу `atlctl:cli` и скачивает вложения тикета через `atlctl` (с `--profile <profile>`, если известен; без `--dir`, чтобы файлы легли в стандартный `docs/jira-attachments/<KEY>/`).
  - Сохраняются все прежние правила: предупредить пользователя о директории в `git status`; после появления вложений на диске предлагать запуск тестов строго по пути (не tree-wide runner); при сбое (`exit 3`/`8`/иной ошибке) зафиксировать в отчёте и продолжить без вложений, никогда не угадывая профиль и не прибегая к REST/MCP.
- **Передача в `Atlassian scout`:** заполнить новые плейсхолдеры `{PROFILE}` (имя профиля или `none`) и `{ATLCTL_CLI_SKILL_PATH}` (путь к `SKILL.md` скилла `cli` плагина `atlctl`, если виден в каталоге скиллов родителя, иначе `none`).

#### `skills/investigate-bug/references/scout-prompts.md` и `skills/investigate-feature/references/scout-prompts.md`
- В обоих файлах меняется **только** секция `## Atlassian scout` (плюс проверка, что `<common block>` и остальные скауты не содержат упоминаний MCP — уже не содержат).
- Содержимое `## Atlassian scout`:
  - Проверка доступности: загрузить и соблюдать скилл `cli` плагина `atlctl` (прочитать `{ATLCTL_CLI_SKILL_PATH}`, если передан, иначе найти `atlctl:cli` / `cli` плагина `atlctl` в сессии) и проверить доступность CLI `atlctl`. Если скилл плагина `atlctl` или CLI `atlctl` недоступны — сразу вернуть `NOT FOUND: atlctl unavailable` и остановиться.
  - Строгий read-only режим: только поиск в Jira/Confluence и чтение найденных страниц/задач; никаких write-команд, `--yes`, скачивания вложений и записи файлов через `-o`/`--output`/`--dir` (соблюдая `READ-ONLY` из `<common block>`).
  - Профиль: `Profile: {PROFILE}`. Если задано имя профиля — передавать `--profile {PROFILE}` во все поисковые запросы (`jira search`, `wiki search`) и чтения по ключу/ID; полные URL из результатов передавать verbatim без принудительного `--profile`, если их хост отличается.
  - **Обработка `exit 3` по продуктам (решение ассистента):** если профиль в `atlctl` настроен только для одного продукта (например, есть `jira`, но нет `confluence` → `exit 3` с `missing_product` / сообщением об отсутствии URL продукта в профиле), **не прерывать скаут и не терять находки второго продукта** — записать отсутствие этого продукта в `NOT FOUND` и вернуть собранные `FINDINGS` (не пытаясь угадать другой профиль). При прочих ошибках `exit 3` (нет конфига, нет токена, неизвестный/неоднозначный профиль) вернуть `NOT FOUND: atlctl profile/config error — <message>` и остановиться без угадывания профиля.
  - Поисковые цели (`Error text`, `Terms`, исключение `{TICKET_KEY}` для bug; parent epic, sibling/rejected/duplicate тикеты, вики со стандартами/требованиями/решениями для feature) и формат вывода (`<common block>`) сохраняются без изменений.

### 4. Удаление файлов и обновление документации / манифестов

- **Удалить из репозитория:**
  - `scripts/atlassian-attachments.py`
  - `scripts/atlassian_attachments/` (весь пакет)
  - `tests/` (весь каталог — все 6 тестовых модулей покрывают только `atlassian_attachments`)
- **`README.md`:**
  - Обновить описание (Jira и Confluence **Data Center** через `atlctl`, без MCP, поддержка нескольких инстансов).
  - Обновить раздел `Features` (упомянуть URL и опциональный профиль в `analyze-jira-ticket` и `analyze-wiki`).
  - Сократить раздел `Attachments`: описать, что скачивание делегируется `atlctl`, файлы попадают в `docs/jira-attachments/<KEY>/` и `docs/wiki-attachments/<pageId>-<slug>/` (untracked в `git status`), содержимое никогда не идёт в контекст как base64. Убрать всю документацию про Python-скрипт, его флаги и цепочки MCP-конфигов.
  - Обновить `Install` для всех 4 харнесов (убрать `agy mcp add`, `mcp_config.json`, `config.toml`, `grok --trust` для `.mcp.json`; вместо этого — установка обоих плагинов `atlctl` и `atlassian-scout`, затем `/atlctl:setup`):
    - **Claude Code:** `/plugin marketplace add zinin/agent-plugins`, `/plugin install atlctl@zinin`, `/plugin install atlassian-scout@zinin`, затем `/atlctl:setup`.
    - **Antigravity (CLI and App):** `agy plugin install https://github.com/zinin/atlctl`, `agy plugin install https://github.com/zinin/atlassian-scout` (или локальные чекауты), затем `/atlctl:setup`.
    - **Codex:** `codex plugin marketplace add zinin/agent-plugins`, `codex plugin add atlctl@zinin`, `codex plugin add atlassian-scout@zinin`, затем `/atlctl:setup`.
    - **Grok:** `grok plugin marketplace add zinin/agent-plugins`, `grok plugin install atlctl --trust`, `grok plugin install atlassian-scout --trust` (или напрямую `zinin/atlctl` / `zinin/atlassian-scout`), затем `/atlctl:setup`.
  - Обновить `Dependencies`:
    - **Required:** плагин [atlctl](https://github.com/zinin/atlctl) (устанавливает `atlctl >= 0.1.0` и настраивает профили через `/atlctl:setup`). Явно указать: **Data Center only** (Atlassian Cloud пока не поддерживается).
    - **Recommended (Security / Read-Only):** настройка `read_only: true` для инстансов и/или host command permissions по рецептам из `atlctl` (`skills/cli/references/safety.md`) как второй рубеж обороны поверх read-only инструкций скиллов. Сохранить заметку про `--add-dir` / `/add-dir` / project folders в Antigravity для соседних репозиториев.
    - **Recommended:** `superpowers` (без изменений).
    - Убрать зависимость от Python 3.
  - В `See also` добавить ссылку на [atlctl](https://github.com/zinin/atlctl).
- **`.claude-plugin/plugin.json` и `.antigravity-plugin/plugin.json`:**
  - `version` не менять (остаётся `0.7.0` до релизного коммита — решение ассистента по конвенции репозитория).
  - Добавить ключевые слова `"atlctl"`, `"data-center"` (при необходимости слегка уточнить `description`, сохраняя валидность под `agy plugin validate --strict`).
- **`CHANGELOG.md`:**
  - Добавить секцию `## [Unreleased]` с `### Changed` (полный переход с `mcp-atlassian` на плагин `atlctl`, мультиинстанс, Data Center only, обновлённый формат аргументов/шапки сводки) и `### Removed` (`mcp-atlassian`, `scripts/atlassian-attachments.py`, `scripts/atlassian_attachments/`, `tests/`).

## Решения, принятые ассистентом (на проверку пользователю)

1. **Запрет `-o`/`--output` и `--dir` во всех скиллах и субагентах `atlassian-scout`:** `atlctl` не обрезает stdout свыше 100 KiB, а запрет `-o`/`--output`/`--dir` сохраняет гарантию чистого рабочего дерева (на диск попадают только стандартные каталоги вложений `docs/*-attachments/`) и не вызывает `ask`-запросов из рекомендованных правил `atlctl`'s `safety.md`.
2. **Резолв профиля при ручной сводке в `investigate-bug` / `investigate-feature`:** поскольку `atlctl jira search` / `wiki search` не используют кэш ключей проектов, при отсутствии профиля в сводке и наличии `{TICKET_KEY}` Recon берёт `<profile>` из вывода `attachment download` или делает read-only `atlctl profile resolve <KEY> --product jira` до запуска `Atlassian scout` (а при `exit 3` пропускает скаут вместо тихого ухода в `cwd`/`default_profile`).
3. **Попродуктовая деградация в `Atlassian scout` на `missing_product` (`exit 3`):** если у валидного профиля настроен только один продукт (например, Jira без Confluence), скаут сохраняет `FINDINGS` настроенного продукта и отмечает отсутствующий в `NOT FOUND`, не прерывая работу и не угадывая другой профиль.
4. **Передача `{ATLCTL_CLI_SKILL_PATH}` от родителя субагенту:** когда каталог скиллов родителя содержит путь к `SKILL.md` плагина `atlctl` (Antigravity, Codex, Grok), родитель подставляет его субагенту плейсхолдером, чтобы защититься от кастомных ролей с `inherit_skills = false`.
5. **Pre-flight проверка в основном контексте `analyze-*` и semver с суффиксом:** проверять доступность скилла `atlctl:cli` и `atlctl version --json >= 0.1.0` (допуская dev-сборки вроде `0.1.0-dev`) до запуска субагента, чтобы не тратить ход субагента при не установленном `atlctl` (со страховкой и внутри субагента).
6. **Формат строки инстанса и кейс без имени профиля:** добавлять `**Instance:** <profile> (<host>)`, а если `atlctl` вернул `[<host>]` без имени профиля — `**Instance:** <host>` (без передачи пустого `--profile`).
7. **Фиксация `--profile` на шагах 2, 4, 5 в `analyze-wiki`:** передавать резолвленный `--profile` при обращении к дочерним страницам, комментариям и вложениям по числовому `PAGE_ID`, чтобы вызов после URL из недефолтного профиля не ушёл в другой инстанс.
8. **Версия в `plugin.json`:** оставить `0.7.0` и записать изменения в `CHANGELOG.md` под `## [Unreleased]`, следуя конвенции предыдущего PR (#4).

## Что остаётся на усмотрение исполнителя

- Точные формулировки английского текста в `SKILL.md`, `scout-prompts.md`, `README.md`, `CHANGELOG.md` (в стиле существующих файлов репозитория).
- Решение, оставлять ли `__pycache__/` и `*.pyc` в `.gitignore` (можно оставить, вреда нет).
- Порядок коммитов при реализации (например: удаление Python-загрузчика и тестов -> обновление `analyze-*` -> обновление `investigate-*` -> обновление документации и манифестов).
- Набор проверочных команд перед завершением: поиск остаточных упоминаний MCP / Python-загрузчика по отслеживаемым файлам (кроме исторических секций `CHANGELOG.md`), проверка `git status` и `agy plugin validate --strict` (если `agy` доступен в окружении).
