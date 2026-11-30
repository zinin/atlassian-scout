# Поддержка Antigravity (CLI и App) — дизайн

Дата: 2026-11-30. Репозиторий: `atlassian-scout`. Ветка: `feature/antigravity-support`.

## Зачем и для кого

`atlassian-scout` — кросс-харнесный плагин для анализа Jira-тикетов, чтения страниц Confluence и read-only разведки по коду перед фиксом бага или проектированием новой работы. Сейчас он оформлен под Claude Code (`.claude-plugin/plugin.json`), а тексты скиллов учитывают Claude Code, Codex и Grok.

Цель этой работы — добавить полноценную нативную поддержку **Google Antigravity**: **Antigravity CLI (`agy`)** и **Antigravity App**, чтобы плагин валидировался и ставился штатными средствами `agy`, корректно отображался в App и без костылей выполнял все четыре скилла вместе со скачиванием вложений.

## Цели, не-цели и антицели

**Цели:**
- Плагин напрямую распознаётся Antigravity CLI и App и проходит `agy plugin validate --strict .` без ошибок и предупреждений.
- Все 4 скилла (`analyze-jira-ticket`, `analyze-wiki`, `investigate-bug`, `investigate-feature`) работают в Antigravity CLI и App: правильно проверяют наличие `mcp-atlassian`, вызывают его инструменты, запускают субагентов, находят `references/scout-prompts.md` и `scripts/atlassian-attachments.py`, и корректно ведут себя при включённой терминальной песочнице.
- Загрузчик вложений (`scripts/atlassian_attachments/credentials.py`) находит креды в конфигах Antigravity (`.agents/mcp_config.json` и `~/.gemini/config/mcp_config.json`) и пропускает отключённые записи (`"disabled": true`).
- [README.md](../../../README.md) описывает установку и настройку `mcp-atlassian` для Antigravity CLI и App; [CHANGELOG.md](../../../CHANGELOG.md) фиксирует изменения в `## [Unreleased]`.

**Не-цели:**
- Поддержка Antigravity IDE (устаревший клиент — пользователь явно исключил).
- Публикация в публичный Antigravity Marketplace (не готовим логотип и заявку на публикацию).
- Бандлинг `mcp_config.json` внутри плагина (`mcp-atlassian` остаётся внешней зависимостью, настраиваемой пользователем).
- Переписывание логики существующих скиллов или смена поведения в Claude Code, Codex и Grok.

**Антицели (провал даже при формально рабочем коде):**
- Регрессия в Claude Code, Codex или Grok (например, сломанная автоподстановка `${CLAUDE_PLUGIN_ROOT}` / `${CLAUDE_SKILL_DIR}` в Claude Code или смена порядка поиска кред вне Antigravity).
- Утечка токена из `mcp_config.json` в контекст модели, stdout/stderr, сообщения об ошибках или обход стоп-правила при отключённом MCP.
- Откат на MCP-инструменты загрузки вложений (`jira_download_attachments`, `confluence_download_attachment*`), заливающие base64 в контекст.
- Использование CLI-специфичных имён инструментов в манифестах агентов, из-за которых плагин ломается или зависает в Antigravity App.

## Ограничения

- **Общий формат CLI и App:** обе поверхности читают плагины из `~/.gemini/config/plugins/<name>/` и `.agents/plugins/<name>/`, MCP-конфиги из `~/.gemini/config/mcp_config.json` и `.agents/mcp_config.json`, и именуют слэш-команды плагина как `/atlassian-scout:<skill>`.
- **Переменные в `SKILL.md`:** в отличие от Claude Code, Antigravity не разворачивает `${CLAUDE_PLUGIN_ROOT}`, `${CLAUDE_SKILL_DIR}` и `${PLUGIN_ROOT}` внутри `SKILL.md` (`${PLUGIN_ROOT}` работает только в `mcp_config.json`). При этом в системном промпте `<skills>` Antigravity всегда указывает абсолютный путь до `SKILL.md` каждого скилла.
- **MCP в Antigravity:** инструменты подключённых серверов по умолчанию ленивые (`Lazy:` под `# mcp-atlassian` в `<mcp_servers>`) — модель читает JSON-схему инструмента и вызывает его через `call_mcp_tool(ServerName="mcp-atlassian", ToolName="...", Arguments={...})`. При включённом `eager: true` (или фолбэке) инструмент объявляется напрямую под `Eager:`.
- **Терминальная песочница Antigravity:** по умолчанию режет исходящую сеть и файлы за пределами workspace (включая `~/.gemini/config/mcp_config.json` и соседние репозитории). Для запуска `atlassian-attachments.py` при включённой песочнице нужен повторный запуск вне песочницы через стандартный запрос подтверждения.
- **Только стандартная библиотека Python 3** для `scripts/atlassian_attachments/` — никаких новых зависимостей.
- **Релизная конвенция репозитория:** версия в манифестах остаётся `0.6.0` до отдельного релизного коммита; новые изменения пишутся под `## [Unreleased]` в `CHANGELOG.md`.

## Рассмотренные подходы

| Подход | Суть | Компромиссы |
|--------|------|-------------|
| **1. Тонкая нативная адаптация поверх общих скиллов** *(выбран)* | `.antigravity-plugin/plugin.json` + расширение мульти-харнесных оговорок в существующих скиллах и шаблонах скаутов + поддержка `mcp_config.json` в `credentials.py` + `README.md`. Без `agents/*.md` и `hooks.json`. | Read-only скаутов и запрет MCP-скачивания вложений остаются на уровне инструкций (как в Claude Code, Codex и Grok), а не на уровне харнес-ограничений; разрешение путей при неразвёрнутых переменных опирается на вычисление пути от `SKILL.md`. |
| **2. Подход 1 + нативные `agents/*.md` и/или `hooks.json`** | Добавить бандловых read-only субагентов с `tools`-allowlist и/или `PreToolUse`-хук, режущий MCP-загрузку вложений. | В документации Antigravity описан баг: несовпавшее имя инструмента в `tools` может подвесить субагент, а имена встроенных инструментов различаются между CLI (`read_file`, `run_command`) и App (`view_file`, `grep_search`). К тому же `History`-скаут и `analyze-*` всё равно требуют shell-инструмент, так что убрать исполнение команд нельзя. `hooks.json` добавляет отдельный скрипт и слой отладки только ради одного харнеса. |
| **3. Вынос харнес-маппинга в отдельный reference-файл** | Собрать различия 4 харнесов в один справочник (`references/harnesses.md`), а из скиллов ссылаться на него. | Лишний ход чтения файла на каждый простой вызов `/atlassian-scout:analyze-jira-ticket`, риск что агент забудет прочитать файл перед диспатчем субагента (сам субагент справочник не видит), и лишний объём правок в отлаженных текстах для Claude/Codex/Grok. |

**Почему выбран Подход 1:** он продолжает уже принятую в репозитории модель (так же были добавлены Codex и Grok), держит единый источник правды для всех четырёх харнесов, безопасно покрывает и Antigravity CLI, и Antigravity App без риска расхождения имён инструментов в `agents/*.md`, и даёт минимальный объём поддержки.

## Закреплённые решения

**Решения пользователя:**
- Выбран Подход 1 (тонкая нативная адаптация без `agents/*.md` и `hooks.json`).
- Целевые поверхности Antigravity: **CLI (`agy`) и App**; IDE не поддерживается.
- `mcp-atlassian` остаётся внешним сервером (не бандлится в `mcp_config.json` плагина).
- Единый кросс-харнесный репозиторий с полной сохранностью Claude Code, Codex и Grok.
- Во всех 4 скиллах (включая скаутов/фальсификаторов/челленджеров в `investigate-bug` и `investigate-feature`) используется `TypeName: "self"`, а не `research`.

**Мои решения (для проверки при чтении дизайна):**
- **Без `logo` в `.antigravity-plugin/plugin.json`:** `agy plugin validate --strict` проходит без логотипа (выдаёт только информационное `note`), в App показывается стандартная иконка. При необходимости SVG-логотип легко добавить позже.
- **Пропуск `"disabled": true` в `credentials.py`:** в `mcp_config.json` Antigravity сервер можно отключить флагом `"disabled": true` без удаления записи; загрузчик не должен брать креды из явно отключённой записи.
- **Две раздельные цепочки поиска конфигов (`prefer_antigravity` по `ANTIGRAVITY_AGENT`):**
  - Вне Antigravity сначала целиком отрабатывает существующая цепочка Claude/Codex (ни один существующий сценарий не меняется, даже если в репозитории лежит `.agents/mcp_config.json`), а конфиги Antigravity идут чистым фолбэком в конце.
  - Внутри Antigravity (`ANTIGRAVITY_AGENT` выставлен) сначала целиком отрабатывает цепочка Antigravity (`.agents/mcp_config.json` вверх по дереву → `~/.gemini/config/mcp_config.json`), поскольку сам Antigravity игнорирует `.mcp.json`, и только затем фолбэком идёт цепочка Claude.
- **Поддержка только `.agents/mcp_config.json` (без устаревших `.agent/`, `_agents/`, `_agent/`):** в официальной документации Antigravity по MCP для новых и текущих проектов указан именно `.agents/mcp_config.json`; это держит логику и текст `CredentialsError` чистыми.

## Детальный дизайн

### 1. Манифест `.antigravity-plugin/plugin.json`

Создаётся файл `.antigravity-plugin/plugin.json` — официальное расположение манифеста для мульти-харнесных репозиториев рядом с `.claude-plugin/plugin.json`. Директории `skills/` и `scripts/` остаются в корне репозитория.

Поля строго по схеме `https://antigravity.google/schemas/v1/plugin.json` (`additionalProperties: false`):

```json
{
  "$schema": "https://antigravity.google/schemas/v1/plugin.json",
  "name": "atlassian-scout",
  "displayName": "Atlassian Scout",
  "version": "0.6.0",
  "description": "Jira ticket analysis, Confluence page reading, and cross-repository investigation of bugs and of new work via context-protecting subagents",
  "suggestedPrompts": [
    "Analyze Jira ticket PROJ-123",
    "Read Confluence page 123456789 and summarize its key decisions",
    "Investigate the bug from the analyzed Jira ticket in this repository"
  ],
  "author": {
    "name": "Alexander V. Zinin",
    "email": "azinin@gmail.com",
    "url": "https://github.com/zinin"
  },
  "repository": "https://github.com/zinin/atlassian-scout",
  "license": "MIT",
  "keywords": [
    "agent-skills",
    "jira",
    "confluence",
    "atlassian",
    "bug-investigation",
    "root-cause-analysis",
    "feature-analysis",
    "requirements"
  ]
}
```

- При будущих релизах `version` обновляется синхронно в `.claude-plugin/plugin.json` и `.antigravity-plugin/plugin.json`.
- `.claude-plugin/plugin.json` не меняется.
- Проверка: `agy plugin validate --strict .` должна вернуть код выхода `0` (0 errors, 0 warnings). Если валидатор выдаст предупреждение на какой-либо посторонний файл репозитория (например, из-за мульти-харнесной структуры), это проверяется на этапе реализации и фиксируется в документации.

### 2. MCP-проверки и вызовы в скиллах и шаблонах скаутов

Затрагиваемые файлы (все 6):
- `skills/analyze-jira-ticket/SKILL.md`
- `skills/analyze-wiki/SKILL.md`
- `skills/investigate-bug/SKILL.md`
- `skills/investigate-bug/references/scout-prompts.md`
- `skills/investigate-feature/SKILL.md`
- `skills/investigate-feature/references/scout-prompts.md`

Во всех шести файлах вносятся согласованные правки (английский язык, в стиле существующих текстов):

1. **Проверка доступности `mcp-atlassian`** (в стоп-правиле `analyze-jira-ticket` / `analyze-wiki`, в условии пропуска Atlassian-скаута в `investigate-bug` / `investigate-feature` и в шаблонах Atlassian-скаута в обоих `scout-prompts.md`):
   - К текущему перечню (`Claude Code`, `Codex`, `Grok`) добавляется Antigravity:
     `Antigravity: no # mcp-atlassian server listed in <mcp_servers>` (инструменты `mcp-atlassian` отсутствуют среди доступных MCP-серверов сессии).
2. **Запрет обхода MCP через конфиги** (в стоп-правиле `analyze-jira-ticket` и `analyze-wiki`):
   - К списку конфигов (`.mcp.json`, `~/.claude.json`) добавляются `~/.gemini/config/mcp_config.json` и `.agents/mcp_config.json` — субагент не имеет права читать из них токены напрямую; разрешён только штатный вызов скрипта `atlassian-attachments.py`.
3. **Маппинг вызовов MCP-инструментов** (в шаблонах `analyze-jira-ticket`, `analyze-wiki` и обоих Atlassian-скаутов):
   - К существующей строке про Claude Code / Codex / Grok добавляется Antigravity:
     - **Lazy (по умолчанию):** прочитать JSON-схему нужного инструмента в каталоге MCP-схем (`<appDataDir>/mcp/mcp-atlassian/<tool>.json`) и вызвать `call_mcp_tool` с `ServerName: "mcp-atlassian"`, `ToolName: "<tool>"` (имя без префикса `mcp__mcp-atlassian__`, например `jira_get_issue`, `confluence_get_page`, `confluence_search`, `confluence_get_page_children`, `confluence_get_comments`, `jira_search`) и `Arguments`.
     - **Eager (если инструмент указан под `Eager:` в `# mcp-atlassian`):** вызвать объявленный инструмент напрямую.
4. **Запрет вызова MCP в основном контексте и запрет MCP-скачивания вложений:**
   - В `analyze-jira-ticket` и `analyze-wiki` правило «CRITICAL: Do NOT call any `mcp__mcp-atlassian__*` tools in the main context» и запрет `jira_download_attachments` / `confluence_download_attachment` / `confluence_download_content_attachments` (и аналогичный запрет в `investigate-feature`) расширяются так, чтобы явно покрывать все формы вызова, включая `call_mcp_tool` с `ServerName: "mcp-atlassian"`.
   - В разделе `Important Notes` обоих `analyze-*` скиллов обновляется формулировка про доступ субагента к инструментам `mcp-atlassian` (не привязанная к одному префиксу Claude Code).

### 3. Диспатч субагентов в Antigravity

Затрагиваемые файлы: все 4 `SKILL.md`.

- **`analyze-jira-ticket/SKILL.md` и `analyze-wiki/SKILL.md`:**
  - Рядом с инструкцией для `Task` (`subagent_type: "general-purpose"`) добавляется явное правило для Antigravity: запускать субагент через `invoke_subagent` с `TypeName: "self"`, понятным `Role` (например, `"Jira Ticket Reader"` / `"Confluence Page Reader"`) и заполненным `Prompt`. После запуска не опрашивать статус в цикле — завершить ход без дополнительных вызовов инструментов и дождаться ответа субагента.
- **`investigate-bug/SKILL.md` и `investigate-feature/SKILL.md`:**
  - В разделе `Recon` (и применимо к `Falsification` / `Strength check` и узким доп-скаутам в `Synthesis`): указать, что в Antigravity параллельные скауты/фальсификаторы/челленджеры запускаются в одном ходе множественными вызовами `invoke_subagent` с `TypeName: "self"` и разными `Role` (например, `"Code Scout"`, `"History Scout"`, `"Falsifier - Data Flow"`), после чего ход завершается без поллинга.
  - Обоснование выбора `self` (если поясняется в тексте скилла): `self` клонирует полный набор инструментов родителя одинаково в CLI и App (без зависимости от состава инструментов встроенного `research` на разных поверхностях) и оставляет `Neighbour`-скауту возможность запросить доступ вне workspace; дисциплина read-only держится на общем `READ-ONLY`-блоке шаблона, точно так же как у `general-purpose` в Claude Code. Не утверждать, что у `research` нет MCP или shell (в `agy 1.5.20` они у него есть).
  - Для `Neighbour` scout добавить краткую заметку по границам workspace в Antigravity: если соседние репозитории не добавлены в проект (в CLI — `--add-dir` / `/add-dir`, в App — папки проекта), чтение вне workspace потребует подтверждения пользователя или будет недоступно в песочнице; недоступные репозитории фиксируются в отчёте (`What is missing` / `Constraints and risks`), а не обходятся широким сканированием ФС.

### 4. Разрешение путей `${CLAUDE_PLUGIN_ROOT}` и `${CLAUDE_SKILL_DIR}`

Проблема: Claude Code подставляет `${CLAUDE_PLUGIN_ROOT}` и `${CLAUDE_SKILL_DIR}` при загрузке `SKILL.md`; Antigravity (как и Codex/Grok) отдаёт текст `SKILL.md` буквально.

Решение во всех 4 `SKILL.md`:
- **Сохранить** `${CLAUDE_PLUGIN_ROOT}/scripts/atlassian-attachments.py` и `${CLAUDE_SKILL_DIR}/references/scout-prompts.md` в тексте, чтобы автоподстановка Claude Code продолжила работать без изменений.
- **Для `references/scout-prompts.md`** (`investigate-bug`, `investigate-feature`): добавить правило — если `${CLAUDE_SKILL_DIR}` не развёрнута харнесом в абсолютный путь, брать `references/scout-prompts.md` в том же каталоге, где лежит `SKILL.md` текущего скилла (абсолютный путь к `SKILL.md` доступен в списке `<skills>`).
- **Для `scripts/atlassian-attachments.py`** (все 4 скилла):
  - Заменить категоричное утверждение «The path above is already absolute — it is filled in when this skill loads» на двухветвевое правило:
    1. Если `${CLAUDE_PLUGIN_ROOT}` уже развёрнута харнесом в абсолютный путь — оставить её дословно.
    2. Если в тексте по-прежнему буквально написано `${CLAUDE_PLUGIN_ROOT}` (Antigravity и др.) — вычислить корень плагина как каталог на два уровня выше `SKILL.md` этого скилла (из пути в `<skills>`: `<plugin_root>/skills/<skill>/SKILL.md` → `<plugin_root>/scripts/atlassian-attachments.py`) и **подставить вычисленный буквальный абсолютный путь** перед вызовом shell-команды (`investigate-*`) или перед отправкой шаблона промпта субагенту (`analyze-*`).
  - Сохранить предупреждение о том, что в саму shell-команду всегда передаётся готовый абсолютный путь (никогда не shell-переменная `${CLAUDE_PLUGIN_ROOT}`, которая в bash раскроется в пустую строку).

### 5. Загрузчик вложений (`credentials.py`) и песочница Antigravity

#### Изменения в `scripts/atlassian_attachments/credentials.py`

1. **Сигнатура и определение порядка поиска:**
   - Выделить две симметричные цепочки:
     - **Цепочка Claude (существующая, без изменений):**
       1. `directory / ".mcp.json"` для каждого `directory` в `[current, *current.parents]`
       2. `home / ".claude.json"`
       3. `home / ".mcp.json"`
       4. `current / ".claude" / "settings.local.json"`
       5. `current / ".claude" / "settings.json"`
     - **Цепочка Antigravity:**
       1. `directory / ".agents" / "mcp_config.json"` для каждого `directory` в `[current, *current.parents]`
       2. `home / ".gemini" / "config" / "mcp_config.json"`
   - `_config_paths(start_dir: pathlib.Path, home: pathlib.Path, *, prefer_antigravity: bool = False) -> Iterator[pathlib.Path]`
   - В `resolve(...)` флаг `prefer_antigravity = bool(environ.get("ANTIGRAVITY_AGENT"))` передаётся в `_from_configs(..., prefer_antigravity=prefer_antigravity)`.
   - Порядок при `prefer_antigravity=False` (по умолчанию — строгая 100% обратная совместимость): сначала вся цепочка Claude, затем вся цепочка Antigravity как фолбэк.
   - Порядок при `prefer_antigravity=True`: сначала вся цепочка Antigravity (поскольку сам Antigravity игнорирует `.mcp.json`), затем вся цепочка Claude как фолбэк.
2. **Пропуск отключённых записей MCP:**
   - В `_named_entries()` (либо при отборе в `_from_configs()`): если `entry.get("disabled") is True`, запись пропускается. Небулевы значения (`"true"`, `1`) и `False` отключением не считаются — только строгий `is True`.
3. **Сообщение `CredentialsError`:**
   - В пункте 3 перечислить конфиги обеих цепочек (в порядке, понятном пользователю: `.mcp.json` вверх от `{start_dir}`, `{home}/.claude.json`, `{home}/.mcp.json`, `.claude/settings*.json`, а также `.agents/mcp_config.json` вверх от `{start_dir}` и `{home}/.gemini/config/mcp_config.json`).
   - Сохранить инвариант: токен никогда не попадает в сообщение ошибки, warning в stderr и вывод `--explain-auth`.

#### Тесты в `tests/test_credentials.py`

Добавить unit-тесты на:
- чтение `.agents/mcp_config.json` из текущего каталога и при подъёме по дереву предков (как `args`, так и `env`);
- чтение глобального `~/.gemini/config/mcp_config.json` (Jira и Confluence, Cloud и Server/DC);
- строгий фолбэк без `ANTIGRAVITY_AGENT`: `.mcp.json` (в т. ч. в родительском каталоге) и `~/.claude.json` старше `.agents/mcp_config.json` в текущем каталоге и `~/.gemini/config/mcp_config.json`;
- приоритет с `ANTIGRAVITY_AGENT="1"`: `.agents/mcp_config.json` старше `~/.gemini/config/mcp_config.json`, а оба они старше `.mcp.json` и `~/.claude.json`; при отсутствии кредов в конфигах Antigravity срабатывает фолбэк в цепочку Claude;
- пропуск записи с `"disabled": true` (с падением в следующий валидный конфиг / в `CredentialsError`, если больше ничего нет) и сохранение записи с `"disabled": false`;
- упоминание новых путей в тексте `CredentialsError` и корректный `source` для `--explain-auth` (без утечки токена).

#### Терминальная песочница Antigravity в скиллах

Во всех 4 `SKILL.md` в блоке запуска `atlassian-attachments.py` добавить краткое указание для Antigravity:
- В стандартной песочнице Antigravity у команды нет сети и нет доступа к `~/.gemini/config/mcp_config.json`; если запуск в песочнице падает из-за сети или недоступного глобального конфига, повторить ту же команду вне песочницы (с запросом подтверждения `BypassSandbox: true`), а не отказываться от скачивания и не падать обратно в MCP-инструменты загрузки вложений.

### 6. Документация (`README.md`, `CHANGELOG.md`)

- **`README.md`:**
  - В `Features` уточнить, что префикс `/atlassian-scout:<skill>` используется в Claude Code и Antigravity.
  - В `Attachments` обновить список источников кред (добавить `.agents/mcp_config.json` и `~/.gemini/config/mcp_config.json`, отметить приоритет под Antigravity) и кратко упомянуть, что в Antigravity с включённой песочницей скрипт запрашивает запуск вне песочницы для доступа в сеть и к `~/.gemini/config/mcp_config.json`.
  - В `Install` добавить блок для Antigravity CLI и App:
    - установка через CLI: `agy plugin install https://github.com/zinin/atlassian-scout` (или локальный путь `agy plugin install /path/to/atlassian-scout`);
    - синхронизация с Antigravity App (`Customizations > Installed`), либо ручное размещение в `~/.gemini/config/plugins/atlassian-scout` / `.agents/plugins/atlassian-scout`;
    - подключение `mcp-atlassian`: `agy mcp add mcp-atlassian ...` или запись в `~/.gemini/config/mcp_config.json` / `.agents/mcp_config.json` (с возможностью ограничить набор инструментов через `enabledTools` / `disabledTools`).
  - В `Dependencies` дополнить описание `mcp-atlassian` упоминанием Antigravity (lazy `call_mcp_tool` / eager) и границ workspace для соседних репозиториев (`--add-dir` в CLI / папки проекта в App).
- **`CHANGELOG.md`:**
  - Добавить секцию `## [Unreleased]` с кратким описанием поддержки Antigravity CLI и App (манифест, скиллы/субагенты/пути/MCP, конфиги `mcp_config.json` в загрузчике вложений, документация).

### 7. Проверка готовности

Перед завершением реализации выполняются проверки:
1. Полный прогон unit-тестов: `PYTHONPATH=scripts python3 -m unittest discover -s tests` (все старые и новые тесты зелёные).
2. Валидация манифеста: `agy plugin validate --strict .` (0 errors, 0 warnings).
3. Локальный smoke-тест установки в `agy`: установка локального каталога через `agy plugin install`, проверка `agy plugin list --json` (видны все 4 скилла, без ошибок загрузки) и возврат локального окружения в исходное состояние (или оставление установленным по желанию пользователя).
4. Проверка `--explain-auth` на временном конфиге `mcp_config.json` (с `ANTIGRAVITY_AGENT=1` и без него, без вывода секретов).

## Что остаётся на усмотрение исполнителя

- Точные английские формулировки в 4 `SKILL.md`, 2 `scout-prompts.md` и `README.md` (с сохранением лаконичного, прямого стиля репозитория).
- Точные формулировки 3 стартовых подсказок `suggestedPrompts` в `.antigravity-plugin/plugin.json`.
- Структура и разбиение новых тест-кейсов в `tests/test_credentials.py`.
- Конкретный порядок коммитов в ветке `feature/antigravity-support` (после утверждения плана).
