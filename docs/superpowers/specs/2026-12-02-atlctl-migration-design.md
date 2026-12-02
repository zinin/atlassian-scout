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
- Полноценная поддержка нескольких инстансов Data Center: приём полных URL (включая `/x/`), опциональное указание профиля, сохранение выбранного профиля между `analyze-jira-ticket` и `investigate-*`, корректная работа с перекрёстными ссылками на вики из другого профиля/алиаса и попродуктовая деградация.
- Полное удаление упоминаний `mcp-atlassian` (и всех харнес-диалектов MCP), а также удаление `scripts/atlassian-attachments.py`, пакета `scripts/atlassian_attachments/` и `tests/`.
- Сохранение всех ключевых гарантий `atlassian-scout`: защита основного контекста от сырых данных Jira/Wiki, строгий read-only контракт, защита от prompt- и shell-инъекций, деградация `investigate-*` при недоступном `atlctl`, совместимость со всеми четырьмя харнесами (Claude Code, Antigravity CLI/App, Codex, Grok).

### Не-цели
- Поддержка Atlassian Cloud (если понадобится, сначала добавляется в `atlctl`, затем сюда).
- Обратная совместимость или fallback на `mcp-atlassian` и старый Python-загрузчик вложений.
- Изменение аналитической логики скиллов: гейты, состав скаутов, синтез, фальсификация/челленджеры, секции отчётов (кроме добавления строки инстанса в шапку `analyze-*`), outcomes и логика сохранения отчётов не меняются.
- Релизный коммит (бамп `version` в `plugin.json` — ориентировочно до `0.8.0` — и снятие `[Unreleased]` в `CHANGELOG.md` делаются отдельным релизным коммитом по конвенции репозитория).
- Доработки самого `atlctl` (например, одноразовый флаг `--read-only` на уровне CLI — хорошая идея на будущее, но вне рамок этой задачи).

### Анти-цели
- **Неявная запись в Jira/Confluence или установка софта без спроса:** `atlctl` умеет писать и устанавливаться через скилл `setup`, но `atlassian-scout` остаётся строго read-only и никогда не запускает установку/настройку автоматически.
- **Тихое угадывание профиля при неоднозначности (`exit 3`):** лучше остановиться и показать ошибку `atlctl`, чем молча уйти в чужой инстанс.
- **Утечка сырых данных Jira/Wiki в основной контекст** в `analyze-jira-ticket` / `analyze-wiki`, **загрязнение основного контекста write-документацией `atlctl:cli`**, **попадание вложений в контекст в виде base64** и **выполнение произвольного shell-кода через неэкранированные строки из тикета/ви́ки**.
- **Обход `atlctl` через `curl`, Python, REST или чтение `config.yaml` / MCP-конфигов.**

## Ограничения

- **Только Jira и Confluence Data Center** (ограничение текущего `atlctl`).
- **Минимальная версия `atlctl`:** `0.1.0` (совпадает с минимумом в `atlctl/skills/cli/SKILL.md`).
- **Жёсткая зависимость от плагина `atlctl`:** пользователь устанавливает плагин `atlctl` (`atlctl@zinin` / `https://github.com/zinin/atlctl`), который предоставляет скиллы `cli` и `setup` (и ставит бинарник `atlctl`).
- **4 поддерживаемых харнеса:** Claude Code, Google Antigravity (CLI и App), OpenAI Codex, Grok.
- **Язык файлов плагина:** все `SKILL.md`, `scout-prompts.md`, `README.md`, `CHANGELOG.md`, `plugin.json` — на английском (по конвенции репозитория). Отчёты `investigate-*` по-прежнему выдаются на языке пользователя.
- **Не трогать неотслеживаемые локальные файлы в `docs/`** (за исключением временных `docs/superpowers/` в процессе работы над веткой).

## Рассмотренные подходы

| Подход | Суть | Плюсы | Минусы |
|---|---|---|---|
| **1. Самодостаточные read-only CLI-шаблоны в `atlassian-scout`** | Вшить ~9 конкретных read-команд `atlctl`, коды возврата и правила sandbox прямо в шаблоны `atlassian-scout`; плагин `atlctl` рекомендовать только для установки (`setup`). | Быстрее и дешевле по токенам в субагентах; субагенты не видят write-документацию; работает даже без установленного плагина `atlctl` при наличии бинарника. | Дублирование флагов, exit-кодов и правил песочницы между двумя плагинами; риск рассинхронизации при развитии `atlctl`. |
| **2. Тонкое делегирование на скилл `atlctl:cli` с контрактом потребителя (выбран)** | Сделать плагин `atlctl` обязательной зависимостью и делегировать синтаксис команд, флаги и базовые правила скиллу `atlctl:cli` в субагентах, оставив в `atlassian-scout` блок приоритетов над `atlctl:cli`, правила экранирования shell-аргументов, мультиинстанс-оркестрацию и явный список поведенческих гарантий `atlctl 0.1.0`, на которые мы опираемся. В главном контексте `investigate-*` не загружать весь `atlctl:cli` ради 1–2 команд (`attachment download` / `profile resolve`), а опираться на `--help`. | Единый источник правды по синтаксису `atlctl`; улучшения `atlctl:cli` подхватываются автоматически; главный контекст `investigate-*` не засоряется write-документацией. | Субагент читает `atlctl:cli` (лишний ход и токены); жёсткая зависимость от видимости скилла в харнесе; read-only в субагентах опирается на инструкции поверх скилла с write-командами. |

**Выбор пользователя:** **Подход 2** — тонкое делегирование на скилл `atlctl:cli` с жёстким двойным pre-flight гейтом (Вариант B) и без загрузки `atlctl:cli` в главный контекст `investigate-*`.

## Детальный дизайн

### 1. Граница ответственности и контракт потребителя

**Делегируется в `atlctl:cli` (в субагентах):**
- Точный синтаксис подкоманд `atlctl`, флаги, справка `atlctl <cmd> --help` и формат вывода.
- Таблица кодов возврата и 6 правил резолва профилей.
- Механика скачивания вложений на диск (директории по умолчанию `docs/jira-attachments/<KEY>/` и `docs/wiki-attachments/<pageId>-<slug>/`, пропуск неизменённых файлов, статус `rebuilt` для JPEG в Confluence, санитизация имён и защита от симлинков).
- Базовые жёсткие правила `atlctl:cli` (запрет `curl`/REST/чтения `config.yaml`/MCP-конфигов, недоверенный контент).

**Явно принадлежит `atlassian-scout`:**

1. **Кросс-харнес обнаружение скилла `atlctl:cli` и передача пути субагентам:**
   - **Claude Code:** `atlctl:cli` (вызывается/читается штатно; `general-purpose` субагенты видят скиллы установленных плагинов — проверяется в смоук-матрице).
   - **Antigravity (CLI и App):** в `<skills>` отображается голым именем `cli` с путём `.../atlctl/skills/cli/SKILL.md` (`TypeName: "self"` субагенты наследуют `<skills>`).
   - **Codex CLI:** в `## Skills` / `### Available skills` отображается квалифицированным именем `atlctl:cli` с файловым путём (возможна компрессия корня в алиас вроде `r0/.../skills/cli/SKILL.md`; дочерние `spawn_agent` наследуют каталог скиллов).
   - **Grok Build:** отображается голым именем `cli` (или `atlctl:cli` при коллизии имён) из плагина `atlctl` (`inherit_skills: true` по умолчанию, но кастомная роль может отключить наследование).
   
   Во всех проверках и промптах ищем скилл по обеим формам (`atlctl:cli`, или `cli` плагина `atlctl` / по пути `.../atlctl/skills/cli/SKILL.md`). Если в каталоге скиллов родителя виден абсолютный путь к `SKILL.md` (Antigravity, Codex, Grok), родитель подставляет его в `{ATLCTL_CLI_SKILL_PATH}` при диспатче субагента; если в Codex путь сжат алиасом вроде `r0/...` — раскрывает его по таблице `### Skill roots` (если она есть) или передаёт `none`, чтобы субагент разрешил `atlctl:cli` из собственного каталога `### Available skills`. В Claude Code передаётся `none` (субагент загружает `atlctl:cli` штатно).

2. **Блок приоритетов над `atlctl:cli` (обязателен в каждом промпте, который загружает `atlctl:cli`):**
   Поскольку `atlctl:cli` содержит правила, противоречащие контрактам `atlassian-scout`, каждый такой промпт явно заявляет: **правила этого промпта главнее `atlctl:cli`**:
   - **Никакой установки и никакой записи:** никогда не переключаться на скилл `setup` (`atlctl:setup`), не выполнять `install`, `profile add/remove/use/unuse/default`, `auth`, `config alias`, и любые мутирующие команды Jira/Confluence (`create`, `update`, `edit`, `delete`, `transition`, `move`, `restore`, `add`, `remove`, `upload`, `link create`); никогда не передавать `--yes`/`-y`.
   - **Закрепление `--profile`:** передавать/опускать `--profile` строго по правилам этого промпта (переопределяет правило `atlctl:cli` «передавать `--profile` только если назвал пользователь»).
   - **Обработка `exit 3` в субагенте:** субагент не может интерактивно спросить пользователя — при ошибке конфига/токена/неоднозначности он останавливается и возвращает текст ошибки `atlctl` вызывающему (за исключением попродуктовой деградации в `Atlassian scout`).
   - **Запрет `-o`/`--output` и `--dir`:** во всех скиллах и субагентах (`analyze-jira-ticket`, `analyze-wiki`, Recon в `investigate-*` и `Atlassian scout`) запрещено использовать `-o`/`--output` и `--dir`. Это гарантирует чистое рабочее дерево (на диск попадают только стандартные каталоги вложений `docs/*-attachments/`) и не триггерит `ask`-правила для `-o`/`--output`/`--dir` из `atlctl/skills/cli/references/safety.md`. *(Примечание: `Bash(*atlctl*-y*)` из `safety.md` всё равно может сработать на подстроку `-y` внутри URL или JQL — не утверждать обратное в документации.)*
   - **Чтение больших ответов (`>100 KiB`) без создания файлов:** `atlctl` не обрезает stdout, но харнес может обрезать длинный вывод shell-команды. Если вывод обрезан или в stderr пришло `hint: output is >100 KB`, разрешено дочитывать части через read-only пайпы (`set -o pipefail; atlctl ... | sed -n '1,400p'`, `| grep -n ...`) — обязательно с `set -o pipefail`, чтобы не терять код возврата `atlctl`. Если часть контента всё же не была просмотрена, явно отметить в сводке, что она неполная.
   - **Проверка версии:** читать поле `.version` из голого JSON-объекта `atlctl version --json` и сравнивать `major.minor.patch >= 0.1.0` (допуская pre-release суффиксы вроде `0.1.0-dev`).
   - **В `Atlassian scout`** (и остальных скаутах/фальсификаторах/челленджерах `investigate-*`) дополнительно запрещено скачивание вложений и создание любых файлов в рабочем дереве; единственное допустимое побочное действие — собственный кэш проектов `atlctl` (`~/.cache/atlctl/projects.json`), явно вынесенный в исключение из `READ-ONLY`.

3. **Единые правила экранирования аргументов shell и JQL/CQL (обязательны во всех промптах и в Recon):**
   При переходе с MCP (JSON) на CLI любые значения от пользователя или из Jira/Confluence (URL с `&`, заголовки, стектрейсы, имена профилей) попадают в командную строку shell. Во всех скиллах и шаблонах скаутов фиксируются три правила:
   - Любой аргумент, происходящий от пользователя или из Jira/Confluence (`{TARGET}`, URL из тикета/вики, JQL/CQL, поисковые запросы), передавать **только в одинарных кавычках `'...'`**, экранируя любую одиночную кавычку внутри как `'\''`; никогда не использовать двойные кавычки (где выполняются `$(...)` и `` `...` ``).
   - Имя профиля перед подстановкой в `--profile` проверять по регулярному выражению самого `atlctl`: `^[a-z0-9][a-z0-9_-]{0,31}$`. Невалидное значение не передавать в shell — остановиться и сообщить об ошибке.
   - Внутри строковых литералов JQL/CQL (`text ~ "..."`, `title ~ "..."`) экранировать `\` и `"` (дополнительно к внешним одинарным кавычкам shell).

4. **Эскалация песочницы во всех харнесах:**
   Раньше MCP-сервер работал вне терминальной песочницы, теперь каждый вызов `atlctl` идёт через shell (нужна сеть до хостов Jira/Confluence, чтение `~/.config/atlctl/config.yaml` и запись кэша `~/.cache/atlctl/projects.json`).
   - В промптах — общее правило: если терминальная песочница харнеса блокирует сеть, `PATH`, конфиг или кэш `atlctl`, повторить ту же команду через штатный механизм эскалации харнеса (например, `BypassSandbox: true` в Antigravity) вместо чтения конфигов вручную, `curl`/REST или молчаливого отказа.
   - В `README.md` — явные заметки по настройке песочницы и allowlist команд чтения по каждому харнесу со ссылкой на `atlctl/skills/cli/references/safety.md`.

5. **Поведенческие гарантии `atlctl 0.1.0`, на которые опирается `atlassian-scout` (проверено по исходникам 0.1.0):**
   - `atlctl version --json` возвращает голый JSON-объект с полем `.version` (`internal/cli/version.go:21-24`).
   - Первая строка текстового ответа команд чтения и загрузки вложений — `[<profile> · <host>]` (`internal/output/table.go:11-16`; в 0.1.0 имя профиля присутствует практически всегда, включая `env`).
   - Явный `--profile` (или переменная окружения `ATLCTL_PROFILE`) в сочетании с URL чужого хоста возвращает `exit 3` (`url_profile_mismatch`, `internal/profile/resolve.go:79-83`, `internal/cli/root.go:81-86`).
   - `jira search` и `wiki search` не используют кэш ключей проектов (`internal/cli/jira.go:373`, `internal/cli/wiki.go:403`).
   - `profile resolve <KEY> --product jira` при промахе кэша может сходить в Jira за списком проектов и, не найдя ключ, тихо откатиться к `dir`/`default`, показав применённое правило в строке `Rule:` (`internal/cli/profile.go:236-237`, `internal/profile/resolve.go:111-206`).
   - `jira issue get --all-fields` включает все непустые кастомные поля, `External links`, таблицу `Attachments` и последние 100 комментариев (с подсказкой `... earlier comments omitted; use --comments all`).
   - `wiki page get` возвращает `Page <ID>`, `URL:`, `Children:`, `Attachments:`, а внутренние ссылки в Markdown рендерятся как абсолютные URL (`internal/convert/storage_to_md.go`).
   - Вложения скачиваются по умолчанию в `<git-root>/docs/jira-attachments/<KEY>/` и `<git-root>/docs/wiki-attachments/<pageId>-<slug>/`; частичный успех даёт `exit 8`.
   - При отсутствии продукта в профиле (включая профиль директории при `Profile: none`) `atlctl` выходит с `exit 3`: в `--json` код `missing_product`, в тексте — `error: profile "..." has no Jira/Confluence instance`.
   - Коды возврата: `1` (400 / ошибка JQL/CQL), `2` (невалидные аргументы / неподдерживаемый URL), `3` (конфиг/токен/профиль/неоднозначность), `4` (404), `5` (401/403), `7` (сеть/TLS/429/5xx), `8` (частичная загрузка вложений).
   - Вывод `>100 KiB` не обрезается `atlctl`, а сопровождается `hint: output is >100 KB; consider -o FILE` в stderr.

6. **Защита основного контекста и очистка `${CLAUDE_PLUGIN_ROOT}`:**
   - В `analyze-jira-ticket` и `analyze-wiki` весь обмен с Jira/Confluence идёт внутри субагента; в основном контексте допустим только pre-flight `atlctl version --json`.
   - В `investigate-bug` и `investigate-feature` главный агент **не загружает** `atlctl:cli` в основной контекст: для 1–2 команд Recon (`atlctl version --json`, `atlctl profile resolve`, `atlctl jira attachment download`) достаточно нашего блока правил и `atlctl <cmd> --help` при необходимости.
   - С удалением `scripts/atlassian-attachments.py` переменная `${CLAUDE_PLUGIN_ROOT}` полностью убирается из всех 4 скиллов. `${CLAUDE_SKILL_DIR}` (с fallback относительно пути `SKILL.md`) остаётся только в `investigate-*` для чтения `references/scout-prompts.md`.

### 2. Pre-flight проверка и реакция на отсутствие `atlctl`

Проверяются **оба обязательных условия** (жёсткий двойной стоп-гейт — выбор пользователя, Вариант B):
1. В сессии доступен скилл `cli` плагина `atlctl` (Claude Code / Codex: `atlctl:cli`; Antigravity: `cli` под `.../atlctl/skills/cli/SKILL.md` в `<skills>`; Grok: `cli` или `atlctl:cli` от плагина `atlctl`).
2. Вызов `atlctl version --json` успешен и `.version` имеет `major.minor.patch >= 0.1.0` (допуская суффиксы вроде `0.1.0-dev`; при блокировке песочницей — эскалация штатным механизмом харнеса).

Поведение при провале проверки:
- **`analyze-jira-ticket` и `analyze-wiki` (проверка до запуска субагента + страховка внутри субагента):**
  - Если скилл плагина `atlctl` не виден -> **остановиться** и сообщить пользователю, что требуется зависимый плагин `atlctl` (`atlctl@zinin` / `https://github.com/zinin/atlctl`), который установит и настроит утилиту `atlctl` через свой `setup`-скилл (добавить подсказку: если плагин уже установлен в Codex/Grok, проверить доверие `--trust` и бюджет списка скиллов).
  - Если плагин `atlctl` виден, но бинарник `atlctl` отсутствует или старее `0.1.0` -> **остановиться** и предложить запустить `setup`-скилл плагина `atlctl` (`/atlctl:setup` в Claude Code / Antigravity).
  - Никогда не запускать `setup` автоматически.
- **`investigate-bug` и `investigate-feature` (проверка в Recon после прохождения Gates):**
  - Если не выполнено любое из двух условий (нет скилла плагина `atlctl` или бинарника `atlctl >= 0.1.0`) -> расследование **не прерывается**: пропускаем `Atlassian scout` (и скачивание вложений, если их ещё нет в `docs/jira-attachments/<KEY>/`) и фиксируем причину в отчёте (`What is missing` в `investigate-bug`, `Constraints and risks` в `investigate-feature`).

### 3. Мультиинстанс-оркестрация по скиллам

#### `skills/analyze-jira-ticket/SKILL.md`
- **Вход:** ключ задачи (`PROJ-123`) **или** полный URL задачи в Jira, плюс опциональное указание профиля (`--profile NAME` или словами в запросе).
- **Промпт субагента:**
  - Плейсхолдеры: `{TARGET}` (ключ или полный URL verbatim), `{PROFILE}` (имя профиля после проверки `^[a-z0-9][a-z0-9_-]{0,31}$` или `none`) и `{ATLCTL_CLI_SKILL_PATH}` (путь к `SKILL.md` скилла `cli` плагина `atlctl`, если виден родителю, иначе `none`).
  - В начале: загрузить и соблюдать скилл `cli` плагина `atlctl` (по `{ATLCTL_CLI_SKILL_PATH}` или штатно по имени) + **блок приоритетов над `atlctl:cli`** + **правила экранирования аргументов** + страховка на недоступность скилла/CLI.
  - **Step 1 (Read the ticket):** прочитать задачу через `atlctl` с `{TARGET}` в одинарных кавычках (`--profile` передавать только если `{PROFILE}` задан). Запросить все непустые кастомные поля (`--all-fields`, чтобы не терять `Epic Link` и кастомные поля) и комментарии по умолчанию (последние 100; `--comments all` дозапрашивать только если `atlctl` сообщил об опущенных комментариях и ранняя дискуссия важна). Извлечь метаданные, кастомные поля, описание, комментарии, подзадачи, связи, `External links` и список вложений.
  - **Фиксация резолвленного инстанса:** прочитать первую строку ответа `[<profile> · <host>]` (или `[<host>]`, если имя профиля вдруг отсутствует — тогда `--profile` на последующих шагах не передавать). Запомнить `<profile>`, `<host>` и канонический `<TICKET_KEY>` из ответа.
  - **Ошибки на Step 1:** при любом сбое (`exit 1`, `2`, `3`, `4`, `5`, `7`) остановиться и вернуть пользователю сообщение `atlctl` verbatim, не угадывая другой профиль.
  - **Step 2 (Identify Confluence links):** искать ссылки на Confluence/wiki в описании, всех комментариях и в `External links` — включая `/pages/`, `/display/`, `/spaces/.../pages/`, `/x/` и любые URL вики.
  - **Step 3 (Read Confluence pages, до 5 страниц):** передавать каждый полный URL Confluence в `atlctl` в одинарных кавычках **всегда без `--profile`** (иначе чужой хост даст `url_profile_mismatch`; если в окружении задана `ATLCTL_PROFILE` и `atlctl` всё равно вернул `url_profile_mismatch`, зафиксировать это в `Linked Resources` и идти дальше). Fallback-поиск по заголовку с `--profile <resolved_profile>` допустим **только** если хост ссылки совпадает с Confluence-хостом профиля тикета (для чужого хоста, отдавшего `exit 4`, не искать в чужой вики — либо кратко отметить в `Linked Resources`, либо при необходимости проверить хост через `atlctl profile resolve '<URL>' --product confluence`). Если прочитанные страницы относятся к другому профилю/хосту Confluence, зафиксировать их хост/профиль в `Linked Resources`.
  - **Step 4 (Download attachments):** если у тикета есть вложения, скачать их через `atlctl` (повторив `{TARGET}` и `{PROFILE}` из Step 1, либо канонический ключ с `--profile <resolved_profile>`, без `--dir`). Назвать в сводке директорию (`docs/jira-attachments/<KEY>/`, untracked в `git status`). Картинки смотреть напрямую, большие текстовые файлы семплировать (`head`/`grep`). При `exit 8` (частичный успех) или сбое отметить, что не скачалось, и продолжить.
  - **Step 5 (Check linked issues, до 3 критичных):** прочитать базовые поля критичных связанных задач (без комментариев и без `--all-fields`) через `atlctl` с `--profile <resolved_profile>` (если известен).
  - **Формат вывода:** сохраняется прежняя структура; сразу под `### <TICKET_KEY>: <summary>` добавляется `**Instance:** <profile> (<host>)` (или `**Instance:** <host>` без имени профиля). В конце — прежний указатель следующего шага (`/atlassian-scout:investigate-bug` или `/atlassian-scout:investigate-feature`).

#### `skills/analyze-wiki/SKILL.md`
- **Вход:** `[--profile NAME] <page_identifier> [question]` (или профиль словами). `<page_identifier>` — числовой ID, полный URL Confluence (включая `/pages/viewpage.action?...`, `/display/...`, `/spaces/.../pages/...`, `/x/<tiny>`), или `SPACE:Page Title`.
- **Парсинг аргументов:**
  - Извлечь опциональный `{PROFILE}` (проверить `^[a-z0-9][a-z0-9_-]{0,31}$`) или `none`.
  - **URL передавать в `atlctl` целиком verbatim** (в одинарных кавычках) — никогда не вырезать `page_id` и не отбрасывать хост. Всё после URL — `{QUESTION}`.
  - Числовой ID и `SPACE:Title` — прежние правила выделения вопроса.
- **Промпт субагента:**
  - Плейсхолдеры: `{TARGET}`, `{PROFILE}`, `{QUESTION}` (опционально), `{ATLCTL_CLI_SKILL_PATH}`.
  - В начале: загрузить и соблюдать скилл `cli` плагина `atlctl` + **блок приоритетов над `atlctl:cli`** + **правила экранирования аргументов** + страховка на недоступность скилла/CLI.
  - **Step 1 (Fetch the page):** получить страницу через `atlctl` в Markdown-формате, передавая `{TARGET}` в одинарных кавычках и `--profile` только если `{PROFILE}` задан. Запомнить `<profile>`, `<host>`, числовой `PAGE_ID`, `Children` и `Attachments`. При `exit 1`/`2`/`3`/`5`/`7` — остановиться и вернуть ошибку `atlctl` без угадывания профиля. При `exit 4` на `SPACE:Title` — попробовать поиск по заголовку через `atlctl` (с `--profile`, если задан).
  - **Закрепление профиля на шагах 2, 4, 5:** передавать `--profile <resolved_profile>` (разрешено блоком приоритетов над `atlctl:cli`) при обращении к дочерним страницам, комментариям и вложениям по числовому `PAGE_ID`, чтобы вызов после URL из недефолтного профиля не ушёл в другой инстанс. (Если имя профиля отсутствует в заголовке — не передавать пустой `--profile` и использовать канонический `URL:` из ответа Step 1.)
  - **Step 2 (Read child pages, до 3):** через `atlctl` с `--profile <resolved_profile>`.
  - **Step 3 (Follow internal links, до 3):** `atlctl` рендерит внутренние ссылки в Markdown как абсолютные URL, поэтому правило простое — **всегда передавать URL целиком в одинарных кавычках без `--profile`** (при `url_profile_mismatch` из-за `ATLCTL_PROFILE` или ненастроенного хоста отметить в сводке и идти дальше).
  - **Step 4 (Check comments):** через `atlctl` с `--profile <resolved_profile>`.
  - **Step 5 (Download page attachments):** если `Attachments > 0` и вложения важны для сводки/вопроса, скачать их через `atlctl` по `PAGE_ID` с `--profile <resolved_profile>` (без `--dir`). Указать `docs/wiki-attachments/<pageId>-<slug>/` (untracked в `git status`) в сводке; при `exit 8` или сбое отметить, что не скачалось.
  - **Step 6 (Answer the question):** без изменений.
  - **Формат вывода:** сохраняется прежняя структура; сразу под `### <Page Title>` добавляется `**Instance:** <profile> (<host>)` (или `**Instance:** <host>`).

#### `skills/investigate-bug/SKILL.md` и `skills/investigate-feature/SKILL.md`
- **Гейты, Synthesis, Falsification / Strength check, Report, Outcomes:** без изменений.
- **Обновление Read-only contract (явные правки текста):**
  - В пункте «Never read Jira yourself» уточнить, что в Recon после прохождения гейтов главному агенту разрешены только read-only вызовы `atlctl`: `atlctl version --json`, `atlctl profile resolve` (при промахе кэша может запросить список проектов Jira) и `atlctl jira attachment download`.
  - Заменить «by the helper script below» на скачивание через `atlctl` (без `--dir`, в `docs/jira-attachments/<KEY>/`).
  - Не загружать скилл `atlctl:cli` в главный контекст `investigate-*` (достаточно блока правил и `atlctl <cmd> --help`).
- **Порядок действий в Recon (обязательно ДО параллельной отправки скаутов в одном сообщении):**
  1. **Pre-flight:** проверить оба условия — доступность скилла `cli` плагина `atlctl` и `atlctl version --json` (`.version >= 0.1.0`). Если не выполнено — пометить `atlctl` недоступным, пропустить скачивание вложений (если их ещё нет на диске) и `Atlassian scout`, зафиксировать причину в отчёте (`What is missing` / `Constraints and risks`) и переходить к отправке остальных скаутов.
  2. **Определение профиля и скачивание вложений (до отправки скаутов):**
     - Взять `<profile>` из строки `**Instance:** <profile> (<host>)` сводки `analyze-jira-ticket` в диалоге (проверить `^[a-z0-9][a-z0-9_-]{0,31}$`) или из явного указания пользователя.
     - Если вложений ещё нет в `docs/jira-attachments/<KEY>/` — скачать их через `atlctl jira attachment download '<KEY>'` (с `--profile '<profile>'`, если профиль известен; без `--dir`). Если переданное из чужой сводки имя профиля вернуло `profile_not_found` (`exit 3`), не сдаваться сразу — проверить профиль через `atlctl profile resolve '<KEY>' --product jira` и повторить с найденным профилем. Если профиль ещё не был известен, забрать `<profile>` из первой строки вывода `[<profile> · <host>]` команды скачивания.
     - Если профиль всё ещё неизвестен (ручная сводка и вложения уже на диске / не скачивались), но известен `{TICKET_KEY}` — выполнить `atlctl profile resolve '<KEY>' --product jira`:
       - забрать `<profile>` и проверить строку `Rule:`; если правило не `url` и не `project_key` (то есть сработал fallback на `dir`/`default`), записать это в отчёт (чтобы пользователь видел, какой инстанс был выбран);
       - при `exit 3` (неоднозначность / нет конфига / нет токена) зафиксировать причину в отчёте и пропустить `Atlassian scout`, не угадывая профиль.
     - Только если ключ задачи вообще не известен, передать в `Atlassian scout` `Profile: none`.
     - Сохраняются все прежние правила по вложениям: предупредить о директории в `git status`, предлагать тесты строго по пути после появления вложений на диске, при `exit 8`/сбое продолжить и отметить в отчёте.
  3. **Параллельный диспатч скаутов одним сообщением:** подставить в `Atlassian scout` `{PROFILE}` и `{ATLCTL_CLI_SKILL_PATH}` (а также при наличии в сводке заметок о прочитанных Confluence-инстансах учитывать их в `{TERMS}`/`{EVIDENCE}`).

#### `skills/investigate-bug/references/scout-prompts.md` и `skills/investigate-feature/references/scout-prompts.md`
- **В `<common block>` (`READ-ONLY`):** добавить короткое исключение для собственного кэша `atlctl` (`~/.cache/atlctl/projects.json`), чтобы чтение Jira в `Atlassian scout` не противоречило запрету «do not create any file».
- **В `## Atlassian scout`:**
  - Проверка доступности: загрузить и соблюдать скилл `cli` плагина `atlctl` (по `{ATLCTL_CLI_SKILL_PATH}` или штатно по имени в сессии) и проверить доступность CLI `atlctl`. Если скилл плагина `atlctl` или CLI `atlctl` недоступны — сразу вернуть `NOT FOUND: atlctl unavailable` и остановиться.
  - **Блок приоритетов над `atlctl:cli`** (никаких write/setup/profile/auth, `--profile` по правилам промпта, при `exit 3` не спрашивать пользователя, никаких `-o`/`--output`/`--dir`/`--yes`, никакого скачивания вложений) + **правила экранирования аргументов** (одинарные кавычки, валидация имени профиля, экранирование `"`/`\` в JQL/CQL, `set -o pipefail` при пайпах).
  - Профиль: `Profile: {PROFILE}`. Если задано имя профиля — передавать `--profile '{PROFILE}'` во все поисковые запросы (`jira search`, `wiki search`) и чтения по ключу/ID; полные URL из результатов всегда передавать в одинарных кавычках **без `--profile`**.
  - **Обработка ошибок `atlctl` в скауте:**
    - `exit 3` с отсутствующим продуктом (в текстовом режиме — `has no Jira instance` / `has no Confluence instance`, в `--json` — `missing_product`; возникает как с `--profile`, так и при `Profile: none` для профиля директории без Confluence): **деградация по продуктам** — сохранить `FINDINGS` доступного продукта и записать отсутствие второго в `NOT FOUND`, не угадывая другой профиль.
    - Прочие `exit 3` (нет конфига/токена, `profile_not_found`, неоднозначность, `url_profile_mismatch` из-за `ATLCTL_PROFILE`): зафиксировать в `NOT FOUND: atlctl profile/config error — <message>` без угадывания профиля.
    - `exit 1` (отклонённый сервером JQL/CQL): сделать одну упрощённую повторную попытку запроса; если снова сбой — записать в `NOT FOUND`.
    - `exit 5` (нет прав) и `exit 7` (сеть/таймаут/5xx): записать в `NOT FOUND` и продолжить по второму продукту, если он доступен.
  - Поисковые цели и формат вывода (`<common block>`) сохраняются без изменений.

### 4. Удаление файлов и обновление документации / манифестов

- **Удалить из репозитория:**
  - `scripts/atlassian-attachments.py`
  - `scripts/atlassian_attachments/` (весь пакет)
  - `tests/` (весь каталог — все 6 тестовых модулей покрывают только `atlassian_attachments`)
- **`README.md`:**
  - Обновить описание (Jira и Confluence **Data Center** через `atlctl`, без MCP, поддержка нескольких инстансов).
  - Обновить раздел `Features` (упомянуть URL и опциональный профиль в `analyze-jira-ticket` и `analyze-wiki`).
  - Сократить раздел `Attachments`: описать, что скачивание делегируется `atlctl`, файлы попадают в `docs/jira-attachments/<KEY>/` и `docs/wiki-attachments/<pageId>-<slug>/` (untracked в `git status`), содержимое никогда не идёт в контекст как base64. Убрать документацию про Python-скрипт и цепочки MCP-конфигов.
  - Обновить `Install` для всех 4 харнесов (убрать `agy mcp add`, `mcp_config.json`, `config.toml`, `grok --trust` для `.mcp.json`; вместо этого — установка обоих плагинов `atlctl` и `atlassian-scout`, затем настройка `atlctl`):
    - **Claude Code:** `/plugin marketplace add zinin/agent-plugins`, `/plugin install atlctl@zinin`, `/plugin install atlassian-scout@zinin`, затем `/atlctl:setup`.
    - **Antigravity (CLI and App):** `agy plugin install https://github.com/zinin/atlctl`, `agy plugin install https://github.com/zinin/atlassian-scout` (или локальные чекауты), затем `/atlctl:setup`.
    - **Codex:** `codex plugin marketplace add zinin/agent-plugins`, `codex plugin add atlctl@zinin`, `codex plugin add atlassian-scout@zinin`, затем запустить `setup`-скилл плагина `atlctl`.
    - **Grok:** `grok plugin install zinin/atlctl --trust` и `grok plugin install zinin/atlassian-scout --trust` (или через `grok plugin marketplace add zinin/agent-plugins`), затем запустить `setup`-скилл плагина `atlctl`.
  - Обновить `Dependencies`:
    - **Required:** плагин [atlctl](https://github.com/zinin/atlctl) (устанавливает `atlctl >= 0.1.0` и настраивает профили через свой `setup`-скилл). Явно указать: **Data Center only** (Atlassian Cloud пока не поддерживается).
    - **Recommended (Security, Read-Only & Sandboxes):** настройка `read_only: true` для инстансов и/или host command permissions по рецептам из `atlctl` (`skills/cli/references/safety.md`) как второй рубеж обороны поверх read-only инструкций скиллов. Добавить заметку по песочницам харнесов: поскольку `atlctl` работает через shell (в отличие от MCP), для бесшовной работы нужен доступ к хостам Jira/Confluence, `~/.config/atlctl/config.yaml` и кэшу `~/.cache/atlctl/projects.json` (в Claude Code / Antigravity / Codex / Grok — через allowlist команд чтения и политику песочницы/сети). Сохранить заметку про `--add-dir` / `/add-dir` / project folders в Antigravity для соседних репозиториев.
    - **Recommended:** `superpowers` (без изменений).
    - Убрать зависимость от Python 3.
  - В `See also` добавить ссылку на [atlctl](https://github.com/zinin/atlctl).
- **`.claude-plugin/plugin.json` и `.antigravity-plugin/plugin.json`:**
  - `version` не менять (остаётся `0.7.0` до релизного коммита `0.8.0`).
  - Добавить ключевые слова `"atlctl"`, `"data-center"` (сохраняя чистоту под `agy plugin validate --strict`).
- **`CHANGELOG.md`:**
  - Добавить секцию `## [Unreleased]` с явной пометкой **BREAKING** в `### Changed` (полный переход с `mcp-atlassian` на плагин `atlctl`, мультиинстанс, Data Center only, короткая инструкция миграции: убрать `mcp-atlassian` из конфигов, если больше не нужен, установить плагин `atlctl` и запустить его `setup`-скилл) и `### Removed` (`mcp-atlassian`, `scripts/atlassian-attachments.py`, `scripts/atlassian_attachments/`, `tests/`).

### 5. Предрелизная смоук-матрица (замена удалённым Python-тестам)

Поскольку Python-тесты удаляются, перед релизом `0.8.0` проводится ручной смоук по ключевым сценариям (цель — покрыть все 4 харнеса: Claude Code, Antigravity, Codex, Grok; минимум Claude Code + Antigravity до мержа PR, Codex/Grok до релиза или по мере доступности):
1. Видимость `atlctl:cli` в родителе и субагентах (включая `general-purpose` в Claude Code и раскрытие `r0/...` в Codex).
2. Корректный стоп при отсутствии бинарника `atlctl` или версии `< 0.1.0` без запуска `setup`.
3. `analyze-jira-ticket` по ключу и по полному URL (включая URL с `&`), с перекрёстной ссылкой на Confluence из другого профиля.
4. `analyze-wiki` по URL из недефолтного профиля с последующими шагами по числовому `PAGE_ID` (дети, комментарии, вложения).
5. `investigate-bug` / `investigate-feature` после `analyze-jira-ticket` И с ручной сводкой (включая проверку `Rule:` и кейс `profile_not_found` из чужой сводки).
6. Деградация по продуктам (`missing_product` в профиле только с Jira), неоднозначный `exit 3`, частичная загрузка вложений `exit 8`.
7. Эскалация песочницы (Antigravity `BypassSandbox`, Codex `--sandbox`, Claude Code sandbox / allowlist).

## Решения, принятые ассистентом (на проверку пользователю)

1. **Единый блок экранирования аргументов (К1) и блок приоритетов над `atlctl:cli` (К2):** включены во все промпты, работающие с `atlctl`, как обязательный контракт потребителя.
2. **Запрет `-o`/`--output` и `--dir` + чтение больших ответов пайпами с `set -o pipefail`:** сохраняет чистое рабочее дерево (`docs/*-attachments/` только) и позволяет читать ответы `>100 KiB` без файлов; при обрезке сводка помечается как неполная.
3. **Строка `**Instance:**` без `--debug` в `analyze-*` + проверка `Rule:` в `investigate-*`:** в шапке `analyze-*` оставляем чистую строку `**Instance:** <profile> (<host>)` без лишних вызовов, а `Rule:` проверяем там, где `investigate-*` и так вызывает `atlctl profile resolve` (ручная сводка или `profile_not_found`).
4. **Попродуктовая деградация в `Atlassian scout` и расширенная обработка exit-кодов:** `missing_product` (распознаваемый по тексту `has no ... instance` и при `Profile: none`) не роняет второй продукт; добавлены обработки `exit 1`/`2` в Step 1 и `exit 1`/`5`/`7` в скауте.
5. **Правки read-only контракта `investigate-*` и порядок шагов Recon:** явно разрешены `atlctl version`, `profile resolve` и `attachment download` в главном контексте, исключён `~/.cache/atlctl/projects.json` из запрета `READ-ONLY` скаутов, закреплён порядок резолва профиля до параллельной отправки скаутов.
6. **Упрощение веток `[<host>]` и относительных ссылок:** в `atlctl 0.1.0` заголовок почти всегда содержит имя профиля, а Markdown-ссылки уже абсолютные → правило «любые URL всегда в одинарных кавычках без `--profile`».
7. **Команды Grok (`zinin/atlctl`) и нейтральная формулировка для `setup`-скилла в Codex/Grok**, плюс пометка **BREAKING** и смоук-матрица перед релизом `0.8.0`.
8. **Версия в `plugin.json`:** оставляем `0.7.0` до релизного коммита, изменения в `CHANGELOG.md` под `## [Unreleased]`.

## Что остаётся на усмотрение исполнителя

- Точные формулировки английского текста в `SKILL.md`, `scout-prompts.md`, `README.md`, `CHANGELOG.md` (в стиле существующих файлов репозитория).
- Решение, оставлять ли `__pycache__/` и `*.pyc` в `.gitignore`.
- Порядок коммитов при реализации (например: удаление Python-загрузчика и тестов -> обновление `analyze-*` -> обновление `investigate-*` -> обновление документации и манифестов).
- Автоматизированные проверки в PR: поиск остаточных упоминаний MCP / Python-загрузчика / `${CLAUDE_PLUGIN_ROOT}` по отслеживаемым файлам (кроме исторических секций `CHANGELOG.md`), проверка `git status` и `agy plugin validate --strict`.
