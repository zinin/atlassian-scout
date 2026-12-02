# atlassian-scout Migration to atlctl Plugin Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Migrate `atlassian-scout` completely off `mcp-atlassian` and its Python attachment downloader onto the companion `atlctl` plugin (`atlctl:cli` + `atlctl` CLI) with full multi-instance Data Center support across Claude Code, Antigravity, Codex, and Grok.

**Architecture:** Approach 2 (thin delegation with consumer contract). Subagents in `analyze-jira-ticket`, `analyze-wiki`, and both `Atlassian scout` templates load and follow the `atlctl` plugin's `cli` skill for command syntax and flags, governed by explicit `atlassian-scout` precedence rules, shell/JQL/CQL quoting rules, and multi-instance profile orchestration. Main contexts of `investigate-bug` and `investigate-feature` avoid loading `atlctl:cli` (using our rules + `atlctl <cmd> --help`) so write documentation never enters the main context.

**Tech Stack:** Markdown agent skills (`SKILL.md`, `references/scout-prompts.md`), JSON plugin manifests (`.claude-plugin/plugin.json`, `.antigravity-plugin/plugin.json`), `atlctl` CLI (`>= 0.1.0`, Jira & Confluence Data Center), `agy plugin validate --strict`.

**Spec:** `docs/superpowers/specs/2026-12-02-atlctl-migration-design.md`

## Global Constraints

- **Data Center only:** Jira and Confluence Data Center via `atlctl` only; zero references to `mcp-atlassian`, MCP configs, or Atlassian Cloud fallback.
- **Hard double pre-flight gate (Variant B):** both conditions required — (1) `atlctl` plugin's `cli` skill visible in session (Claude Code / Codex: `atlctl:cli`; Antigravity: `cli` under `.../atlctl/skills/cli/SKILL.md` in `<skills>`; Grok: `cli` or `atlctl:cli` from plugin `atlctl`), and (2) `atlctl version --json` succeeds with `.version` having `major.minor.patch >= 0.1.0` (accepting pre-release suffixes such as `0.1.0-dev`). Never auto-invoke `atlctl`'s `setup` skill.
- **Strict read-only & clean working tree:** never run mutating `atlctl` commands or `setup`/`install`/`profile add|remove|use|unuse|default`/`auth`/`config alias`; never pass `--yes`/`-y`, `-o`/`--output`, or `--dir`. Only default attachment directories (`docs/jira-attachments/<KEY>/`, `docs/wiki-attachments/<pageId>-<slug>/`) and confirmed investigation reports touch the repository; `~/.cache/atlctl/projects.json` is carved out as `atlctl`'s own cache.
- **Shell & query quoting:** wrap every user/Jira/Confluence argument in single quotes `'...'` (escaping `'` as `'\''`, never double quotes); validate profile names against `^[a-z0-9][a-z0-9_-]{0,31}$` before shell use; escape `\` and `"` inside JQL/CQL string literals; use `set -o pipefail` whenever piping `atlctl` output (e.g., `| sed -n`, `| grep -n`) for `>100 KiB` responses.
- **Language & release conventions:** all plugin files (`SKILL.md`, `scout-prompts.md`, `README.md`, `CHANGELOG.md`, `plugin.json`) are in English; investigation reports remain in the user's language. Keep `"version": "0.7.0"` in both `plugin.json` files and record changes under `## [Unreleased]` in `CHANGELOG.md` (marked **BREAKING**).
- **Untracked local `docs/`:** never modify or commit untracked files under `docs/` outside `docs/superpowers/`.

## Review Focus

1. **Shell injection / metacharacters in CLI arguments:** URLs with `&` (`viewpage.action?spaceKey=S&title=T`), single quotes or `$(...)` in Jira comments/titles, stack traces in JQL/CQL, or malformed profile names must never execute shell syntax or break commands. *(Pinned in Tasks 2, 3, 4, 5.)*
2. **Precedence conflict with `atlctl:cli`:** `atlctl:cli` instructs agents to run `/atlctl:setup` when missing/old, pass `--profile` only when user named it, and ask the user on `exit 3`; without an explicit override block, subagents hang, auto-run setup, or drop pinned `--profile` on `PAGE_ID` and hit the wrong instance. *(Pinned in Tasks 2, 3, 4, 5.)*
3. **Manual or colleague-supplied summaries in `investigate-*`:** `jira search`/`wiki search` do not use the project key cache, a pasted `**Instance:**` profile name may not exist locally (`profile_not_found`), and `profile resolve` silently falls back to `dir`/`default` on cache miss; Recon must resolve before parallel dispatch, retry via `profile resolve` on `profile_not_found`, and check `Rule:`. *(Pinned in Tasks 4, 5.)*
4. **Cross-instance Confluence links, `ATLCTL_PROFILE`, and single-product profiles:** forcing `--profile` on a foreign Confluence URL triggers `url_profile_mismatch`; searching a foreign URL's title in the ticket's wiki returns false matches; `has no Confluence/Jira instance` (`missing_product`) in a Jira-only profile (or `Profile: none` dir profile) must degrade per-product instead of discarding valid findings. *(Pinned in Tasks 2, 3, 4, 5.)*
5. **Cross-harness skill discovery & shell sandboxes:** bare `cli` in Antigravity/Grok vs `atlctl:cli` in Claude Code/Codex, Codex `r0/...` compressed paths, bare-JSON `.version` with `0.1.0-dev`, and shell sandboxes blocking network/config/`~/.cache/atlctl/projects.json` must all be handled cleanly without false stops or silent failures. *(Pinned in Tasks 2, 3, 4, 5, 6.)*

---

## File Structure

| Action | Path | Responsibility |
|---|---|---|
| Delete | `scripts/atlassian-attachments.py`, `scripts/atlassian_attachments/*`, `tests/*` | Legacy REST attachment downloader and its `unittest` suite, fully superseded by `atlctl` |
| Modify | `skills/analyze-jira-ticket/SKILL.md` | Jira ticket reader via `atlctl:cli` subagent; produces `**Instance:**` header for `investigate-*` |
| Modify | `skills/analyze-wiki/SKILL.md` | Confluence page reader via `atlctl:cli` subagent; preserves verbatim URLs and pins `--profile` on `PAGE_ID` follow-ups |
| Modify | `skills/investigate-bug/SKILL.md`, `skills/investigate-bug/references/scout-prompts.md` | Bug Recon (`atlctl` pre-flight, profile resolution, attachments without loading `atlctl:cli` in main context) + `Atlassian scout` |
| Modify | `skills/investigate-feature/SKILL.md`, `skills/investigate-feature/references/scout-prompts.md` | Feature Recon (same `atlctl` orchestration, reporting gaps under `Constraints and risks`) + `Atlassian scout` |
| Modify | `README.md`, `CHANGELOG.md`, `.claude-plugin/plugin.json`, `.antigravity-plugin/plugin.json` | 4-harness install & sandbox docs, **BREAKING** changelog under `[Unreleased]`, manifest keywords |

---

### Task 1: Remove Python attachment downloader and its test suite

**Files:**
- Delete: `scripts/atlassian-attachments.py`
- Delete: `scripts/atlassian_attachments/__init__.py`
- Delete: `scripts/atlassian_attachments/__main__.py`
- Delete: `scripts/atlassian_attachments/client.py`
- Delete: `scripts/atlassian_attachments/credentials.py`
- Delete: `scripts/atlassian_attachments/errors.py`
- Delete: `scripts/atlassian_attachments/identifiers.py`
- Delete: `scripts/atlassian_attachments/naming.py`
- Delete: `tests/__init__.py`
- Delete: `tests/test_cli.py`
- Delete: `tests/test_client.py`
- Delete: `tests/test_credentials.py`
- Delete: `tests/test_errors.py`
- Delete: `tests/test_identifiers.py`
- Delete: `tests/test_naming.py`

**Interfaces:**
- Consumes: none.
- Produces: Python-free repository layout (zero tracked files under `scripts/` and `tests/`); `.gitignore` left unchanged unless cleanup is trivial.

- [ ] **Step 1: Verify current tracked files under `scripts/` and `tests/`**

Run: `git ls-files scripts tests`
Expected: 15 tracked Python files listed (`scripts/atlassian-attachments.py`, 7 files in `scripts/atlassian_attachments/`, 7 files in `tests/`).

- [ ] **Step 2: Remove `scripts/` and `tests/` from git and clean empty directories/caches**

Run: `git rm -r scripts tests`
Also remove any leftover untracked `__pycache__` directories under `scripts/` or `tests/` so empty directories do not linger locally.

- [ ] **Step 3: Verify deletion and manifest validity**

Run:
```bash
test -z "$(git ls-files scripts tests)" && echo "OK: no scripts/tests tracked"
test ! -e scripts && test ! -e tests && echo "OK: directories removed"
agy plugin validate --strict .
```
Expected: both `OK` lines printed and `Validation passed`.

- [ ] **Step 4: Commit**

```bash
git commit -m "refactor: remove Python attachment downloader and its tests"
```

---

### Task 2: Migrate `analyze-jira-ticket` skill to `atlctl` plugin

**Files:**
- Modify: `skills/analyze-jira-ticket/SKILL.md:1-140`

**Interfaces:**
- Consumes: `atlctl` plugin's `cli` skill (`atlctl:cli`, or `cli` under `.../atlctl/skills/cli/SKILL.md` in `<skills>`); `atlctl` CLI (`>= 0.1.0`).
- Produces: Summary header format consumed by Tasks 4 and 5:
  - `### <TICKET_KEY>: <summary>`
  - `**Instance:** <profile> (<host>)` (or `**Instance:** <host>` if no profile name appears in `atlctl`'s header)
  - `Linked Resources` noting Confluence instance host/profile whenever a read wiki page belongs to a different Confluence instance than the ticket's profile, and `docs/jira-attachments/<KEY>/` when attachments were downloaded.

- [ ] **Step 1: Update frontmatter, `Input`, and `Protocol` in `skills/analyze-jira-ticket/SKILL.md`**

Apply these exact changes:
1. Frontmatter `description`: keep clear trigger phrasing (now noting issue key or Jira URL; zero MCP mentions).
2. `## Input`: accept Jira issue key (`PROJ-123`) **or** full Jira issue URL (e.g., `https://jira.example.com/browse/PROJ-123`), plus optional profile (`--profile NAME` or named in the user's request). Update invocation examples accordingly.
3. Add **Step 0 (Pre-flight in main context, before dispatching subagent)** enforcing the strict double gate (Variant B):
   - Check that the `atlctl` plugin's `cli` skill is reachable in this session: Claude Code / Codex: `atlctl:cli` (`### Available skills` in Codex); Antigravity: `cli` under `.../atlctl/skills/cli/SKILL.md` in `<skills>`; Grok: `cli` or `atlctl:cli` from plugin `atlctl`.
   - Run `atlctl version --json` (read bare JSON field `.version` and require `major.minor.patch >= 0.1.0`, accepting pre-release suffixes like `0.1.0-dev`; if a harness sandbox blocks execution, escalate via the harness's normal approval mechanism, e.g., `BypassSandbox: true` in Antigravity).
   - If the `atlctl` plugin's `cli` skill is not visible → **STOP** and tell the user that `atlassian-scout` requires the companion `atlctl` plugin (`atlctl@zinin` / `https://github.com/zinin/atlctl`), which installs and configures `atlctl` via its `setup` skill (add troubleshooting note: if already installed in Codex/Grok, verify `--trust` and skill-listing budget).
   - If the plugin is visible but `atlctl` binary is missing or older than `0.1.0` → **STOP** and ask the user to run the `atlctl` plugin's `setup` skill (`/atlctl:setup` in Claude Code / Antigravity). Never invoke `setup` automatically.
4. `Step 1: Dispatch Jira Reader Subagent`:
   - Keep `Task` (`general-purpose`) and Antigravity `invoke_subagent` (`TypeName: "self"`, `Role: "Jira Ticket Reader"`) dispatch instructions.
   - Replace the `CRITICAL` MCP ban with: **CRITICAL:** Do NOT read Jira or Confluence in the main context (the only `atlctl` command permitted in main context is the `atlctl version --json` pre-flight check).
   - Placeholders before dispatch:
     - `{TARGET}`: issue key or full Jira URL verbatim.
     - `{PROFILE}`: profile name explicitly given by the user after validating against `^[a-z0-9][a-z0-9_-]{0,31}$` (if invalid, stop and report instead of passing to shell), or `none`.
     - `{ATLCTL_CLI_SKILL_PATH}`: absolute path to the `atlctl` plugin's `skills/cli/SKILL.md` if visible in the parent's skill catalog (in Codex, expand compressed aliases like `r0/...` via `### Skill roots` if present, otherwise pass `none` so the subagent resolves `atlctl:cli` from its own `### Available skills`); in Claude Code pass `none`.
   - Remove all `${CLAUDE_PLUGIN_ROOT}` expansion instructions.
5. `Step 2: Return Summary`: unchanged (present as-is + one-line pointer to `/atlassian-scout:investigate-bug` or `/atlassian-scout:investigate-feature`).

- [ ] **Step 2: Rewrite `## Subagent Prompt Template`, `## Example`, and `## Important Notes` in `skills/analyze-jira-ticket/SKILL.md`**

Include all of these required sections in the prompt template:
1. Opening line referencing `{TARGET}`, `{PROFILE}`, `{ATLCTL_CLI_SKILL_PATH}` and `SECURITY` untrusted-data block (including downloaded attachment names and contents).
2. **Load `atlctl:cli` + double-gate safeguard:** read `{ATLCTL_CLI_SKILL_PATH}` (if not `none`) or load the `atlctl` plugin's `cli` skill (`atlctl:cli`, or `cli` from plugin `atlctl`) and verify `atlctl` (`>= 0.1.0`) is available; if either is unavailable, stop immediately and return `atlctl unavailable — install the atlctl plugin and run its setup skill`. Never read Jira/Confluence via `curl`, Python, REST, MCP, or by opening `config.yaml` / MCP configs.
3. **Precedence over `atlctl:cli` block (Review Focus #2):** state explicitly that this prompt overrides `atlctl:cli` whenever they conflict:
   - Strictly read-only (+ Step 4 attachment download): never run `setup`, `install`, `profile add/remove/use/unuse/default`, `auth`, `config alias`, or any mutating Jira/Confluence command; never pass `--yes`/`-y`.
   - Follow this prompt's `--profile` pinning rules (overriding `atlctl:cli`'s user-named-only rule).
   - On `exit 3`, stop and return `atlctl`'s error message verbatim to the caller — never attempt to interactively ask the user.
   - Never pass `-o`/`--output` or `--dir`. For large (`>100 KiB`) or harness-truncated stdout, read slices via read-only pipes with `set -o pipefail` (e.g., `set -o pipefail; atlctl ... | sed -n '1,400p'`, `| grep -n`); if `hint: output is >100 KB` appears and any part was not inspected, explicitly mark the summary incomplete.
   - Version checks read bare JSON `.version` and accept pre-release dev suffixes (`0.1.0-dev`).
4. **Shell & query quoting rules (Review Focus #1):**
   - Pass every user/Jira/Confluence value (`{TARGET}`, URLs, titles, queries) in single quotes `'...'`, escaping any embedded `'` as `'\''`; never use double quotes.
   - Validate any profile name against `^[a-z0-9][a-z0-9_-]{0,31}$` before passing `--profile`.
   - Escape `\` and `"` inside JQL/CQL string literals.
5. **Sandbox escalation rule (Review Focus #5):** if the harness sandbox blocks network, `PATH`, `~/.config/atlctl/config.yaml`, or `~/.cache/atlctl/projects.json`, re-run through the harness's normal approval/escalation mechanism (e.g., `BypassSandbox: true` in Antigravity).
6. **Step 1 (Read the ticket):** fetch `{TARGET}` via `atlctl` with all non-empty custom fields (`--all-fields`) and default latest 100 comments (`--profile '{PROFILE}'` only if `{PROFILE}` is not `none`; re-fetch with `--comments all` only if `atlctl` reports omitted earlier comments and early discussion matters). Record `<profile>` and `<host>` from the first line `[<profile> · <host>]` (or `[<host>]` if no profile name — then omit `--profile` on subsequent steps) and canonical `<TICKET_KEY>`. On `exit 1, 2, 3, 4, 5, 7`, stop immediately and return `atlctl`'s error verbatim without guessing another profile. Extract standard + custom fields, description, comments, subtasks, issue links, `External links`, and attachments list.
7. **Step 2 (Identify Confluence links):** scan description, all comments, AND `External links` for Confluence/wiki URLs (`/pages/`, `/display/`, `/spaces/.../pages/`, `/x/`, or any wiki URL).
8. **Step 3 (Read Confluence pages, up to 5, Review Focus #4):** pass each full Confluence URL in single quotes **always without `--profile`**. If a link fails with `url_profile_mismatch` (e.g., `ATLCTL_PROFILE` is set in env) or unconfigured host (`exit 3`), note it briefly in `Linked Resources` and continue. Fallback title search with `--profile '<resolved_profile>'` is allowed **only** when the link's host matches the ticket's paired Confluence instance (never search a foreign host's title in the ticket's wiki; for foreign host `exit 4`, note it in `Linked Resources` or resolve its host with `atlctl profile resolve '<URL>' --product confluence`). Record host/profile in `Linked Resources` whenever a read page belongs to a different Confluence instance than the ticket's profile.
9. **Step 4 (Download attachments):** if the ticket has attachments, download them via `atlctl` (reusing Step 1 `{TARGET}`/`{PROFILE}` or canonical `<TICKET_KEY>` + `--profile '<resolved_profile>'`; never `--dir`). Report `docs/jira-attachments/<KEY>/` and warn that files remain untracked in `git status`. Inspect images directly; sample large text files with `head`/`grep`. On `exit 8` (partial) or error, note which files failed and continue.
10. **Step 5 (Check linked issues, up to 3 critical):** fetch basic fields (no comments, no `--all-fields`) via `atlctl` with `--profile '<resolved_profile>'` (if known).
11. **Output Format:**
    - `### <TICKET_KEY>: <summary>`
    - `**Instance:** <profile> (<host>)` (or `**Instance:** <host>` if no profile name)
    - Preserve all remaining sections (`Type/Status/Priority`, `Assignee/Reporter`, `Created/Updated`, `Labels`, `Description`, `Discussion`, `Linked Resources`, `Key Takeaways`).
12. Update `## Example` (show key + URL/profile examples) and `## Important Notes` (reflect `atlctl` plugin / single subagent / zero MCP).

- [ ] **Step 3: Verify `skills/analyze-jira-ticket/SKILL.md` against all spec constraints and Review Focus checks**

Run:
```bash
! grep -Ei 'mcp-atlassian|mcp_atlassian|atlassian-attachments|CLAUDE_PLUGIN_ROOT|jira_download_attachments|mcp_config|\.mcp\.json|call_mcp_tool' skills/analyze-jira-ticket/SKILL.md && echo "OK: no legacy MCP/script refs"
for pat in '\*\*Instance:\*\*' 'a-z0-9_-' 'set -o pipefail' 'ATLCTL_CLI_SKILL_PATH' 'External links' 'ATLCTL_PROFILE' 'url_profile_mismatch' 'exit 8' '0\.1\.0-dev' 'precedence|overrides'; do
  grep -Eq "$pat" skills/analyze-jira-ticket/SKILL.md || { echo "MISSING: $pat"; exit 1; }
done && echo "OK: all required contracts present"
agy plugin validate --strict .
```
Expected: both `OK` lines and `Validation passed`.

- [ ] **Step 4: Commit**

```bash
git add skills/analyze-jira-ticket/SKILL.md
git commit -m "feat(analyze-jira-ticket): migrate from mcp-atlassian to atlctl plugin"
```

---

### Task 3: Migrate `analyze-wiki` skill to `atlctl` plugin

**Files:**
- Modify: `skills/analyze-wiki/SKILL.md:1-166`

**Interfaces:**
- Consumes: `atlctl` plugin's `cli` skill (`atlctl:cli` / `cli` under `.../atlctl/skills/cli/SKILL.md`); `atlctl` CLI (`>= 0.1.0`).
- Produces: Summary format containing `### <Page Title>` and `**Instance:** <profile> (<host>)` (or `**Instance:** <host>`), plus `docs/wiki-attachments/<pageId>-<slug>/` when attachments were downloaded.

- [ ] **Step 1: Update `Input`, `Argument Parsing`, and `Protocol` in `skills/analyze-wiki/SKILL.md`**

Apply these exact changes:
1. `## Input`: `[--profile NAME] <page_identifier> [question]` (or profile named naturally). Update examples to include a Data Center URL (including `/x/` short link) and `--profile`.
2. `## Argument Parsing`:
   - Extract optional `{PROFILE}` (validate against `^[a-z0-9][a-z0-9_-]{0,31}$`; stop on invalid name) or `none`.
   - **URL rule (critical change):** when `<page_identifier>` starts with `http://` or `https://`, pass the **entire URL verbatim** as `{TARGET}` — NEVER strip the host or extract `page_id` before calling `atlctl`. Everything after the URL is `{QUESTION}`.
   - Keep numeric ID and `SPACE:Title` parsing rules.
3. Add **Step 0 (Pre-flight in main context)**: exact same Variant B double gate (`atlctl` plugin's `cli` skill + `atlctl version --json` `.version >= 0.1.0` accepting `0.1.0-dev`), stop-only guidance (install `atlctl` plugin / run its `setup` skill; Codex/Grok `--trust` & budget hint; never auto-run `setup`).
4. `Step 1: Dispatch Wiki Reader Subagent`:
   - Replace `CRITICAL` MCP ban with: zero Confluence reads in main context (only `atlctl version --json` pre-flight).
   - Resolve placeholders `{TARGET}`, `{PROFILE}`, `{QUESTION}` (optional), and `{ATLCTL_CLI_SKILL_PATH}` (same Codex `r0/...` handling as Task 2). Remove `${CLAUDE_PLUGIN_ROOT}`.

- [ ] **Step 2: Rewrite `## Subagent Prompt Template` and `## Important Notes` in `skills/analyze-wiki/SKILL.md`**

Include all required sections:
1. `SECURITY` block + load `atlctl` plugin's `cli` skill (via `{ATLCTL_CLI_SKILL_PATH}` or by name) + double-gate safeguard (`atlctl unavailable — install the atlctl plugin and run its setup skill`).
2. **Precedence over `atlctl:cli` block (Review Focus #2)**, **shell & CQL quoting rules (Review Focus #1)**, **`>100 KiB` pipes with `set -o pipefail`**, and **sandbox escalation (Review Focus #5)** — aligned verbatim in intent with Task 2.
3. **Step 1 (Fetch the page):** fetch `'{TARGET}'` verbatim in Markdown format (`--profile '{PROFILE}'` only if `{PROFILE}` is not `none`). Capture `[<profile> · <host>]` (or `[<host>]` fallback), numeric `PAGE_ID`, canonical `URL:`, `Children`, and `Attachments`. On `exit 1, 2, 3, 5, 7`, stop immediately and return `atlctl`'s error verbatim without guessing. On `exit 4` for `SPACE:Title`, try searching Confluence via `atlctl` (with `--profile` if given).
4. **Pinning profile for `PAGE_ID` follow-ups (Steps 2, 4, 5):** pass `--profile '<resolved_profile>'` (authorized by the precedence block) when calling children, comments, and attachment downloads by numeric `PAGE_ID`, so a page opened via non-default-profile URL never drifts to `cwd`/`default_profile` on follow-up steps. (If no profile name appeared in Step 1's header, omit `--profile` and use the canonical `URL:` from Step 1 instead.)
5. **Step 2 (Read child pages, up to 3):** via `atlctl` using `PAGE_ID` + `--profile '<resolved_profile>'` when `Children` / page structure indicates an overview page.
6. **Step 3 (Follow internal links, up to 3, Review Focus #4):** `atlctl` renders internal Confluence links in Markdown as absolute URLs — **always pass full URLs in single quotes without `--profile`**. If a link fails with `url_profile_mismatch` (e.g., `ATLCTL_PROFILE` set) or unconfigured host (`exit 3`), note it briefly and continue.
7. **Step 4 (Check comments):** list page comments via `atlctl` using `PAGE_ID` + `--profile '<resolved_profile>'`.
8. **Step 5 (Download page attachments):** if `Attachments > 0` and attachments matter for the summary/question, download them via `atlctl` using `PAGE_ID` + `--profile '<resolved_profile>'` (never `--dir`). Report `docs/wiki-attachments/<pageId>-<slug>/` (untracked in `git status`), inspect images directly / sample large text files, and handle `exit 8` or failure gracefully without any base64 fallback.
9. **Step 6 (Answer the question):** unchanged.
10. **Output Format:** add `**Instance:** <profile> (<host>)` (or `**Instance:** <host>`) directly under `### <Page Title>`, keeping all existing sections (`Space/Author/Last updated/Version`, `Labels`, `Summary`, `Structure`, `Key Points`, `Comments`, `Attachments`, optional `Answer`).
11. Update `## Important Notes` (zero MCP).

- [ ] **Step 3: Verify `skills/analyze-wiki/SKILL.md` against all spec constraints and Review Focus checks**

Run:
```bash
! grep -Ei 'mcp-atlassian|mcp_atlassian|atlassian-attachments|CLAUDE_PLUGIN_ROOT|confluence_download_attachment|mcp_config|\.mcp\.json|call_mcp_tool|Extract page_id from URL path' skills/analyze-wiki/SKILL.md && echo "OK: no legacy MCP/script/host-strip refs"
for pat in '\*\*Instance:\*\*' 'a-z0-9_-' 'set -o pipefail' 'ATLCTL_CLI_SKILL_PATH' 'ATLCTL_PROFILE' 'url_profile_mismatch' 'exit 8' '0\.1\.0-dev' 'precedence|overrides'; do
  grep -Eq "$pat" skills/analyze-wiki/SKILL.md || { echo "MISSING: $pat"; exit 1; }
done && echo "OK: all required contracts present"
agy plugin validate --strict .
```
Expected: both `OK` lines and `Validation passed`.

- [ ] **Step 4: Commit**

```bash
git add skills/analyze-wiki/SKILL.md
git commit -m "feat(analyze-wiki): migrate from mcp-atlassian to atlctl plugin"
```

---

### Task 4: Migrate `investigate-bug` skill and scout prompt template to `atlctl` plugin

**Files:**
- Modify: `skills/investigate-bug/SKILL.md:27-150`
- Modify: `skills/investigate-bug/references/scout-prompts.md:10-40,89-106`

**Interfaces:**
- Consumes: `**Instance:** <profile> (<host>)` produced by Task 2's `analyze-jira-ticket` summary (or a manual summary with/without ticket key); `atlctl` plugin's `cli` skill (for `Atlassian scout`) and `atlctl` CLI (`>= 0.1.0`).
- Produces: `Atlassian scout` template accepting `{PROFILE}`, `{ATLCTL_CLI_SKILL_PATH}`, `{ERROR_TEXT}`, `{TERMS}`, `{TICKET_KEY}`.

- [ ] **Step 1: Update `Read-only contract` and `Recon` in `skills/investigate-bug/SKILL.md`**

Apply these exact changes (keeping `Gates`, `Rationalizations`, `Red Flags`, `Synthesis`, `Falsification`, `Report`, and `Outcomes` unchanged):
1. `## Read-only contract`:
   - Update `"Never read Jira yourself..."` (lines 48–50): in Recon after Gates pass, main context may run only read-only `atlctl` commands — `atlctl version --json`, `atlctl profile resolve` (which may query Jira's project list on cache miss), and `atlctl jira attachment download`. Never load the full `atlctl:cli` skill into main context (use this skill's rules + `atlctl <cmd> --help` if needed, keeping write recipes out of main context).
   - Update `"The only files you may ever create..."` (lines 54–59): replace `"by the helper script below"` with `atlctl jira attachment download` (without `--dir`, landing in `docs/jira-attachments/<KEY>/`; never use `-o`/`--output`/`--dir`; note `atlctl`'s own `~/.cache/atlctl/projects.json` cache outside the repo).
2. `## Recon` — explicitly enforce the pre-dispatch sequence **before** dispatching all scouts in a SINGLE message:
   - Keep `${CLAUDE_SKILL_DIR}/references/scout-prompts.md` (with fallback relative to `SKILL.md`); remove all `${CLAUDE_PLUGIN_ROOT}` and MCP checks.
   - **Pre-flight (Variant B double gate):** check that `atlctl` plugin's `cli` skill is visible (all 4 harness forms) AND `atlctl version --json` succeeds with `.version >= 0.1.0` (accepting `0.1.0-dev`; escalate sandbox if blocked). If either condition fails, do **not** abort the investigation: skip attachment download (if not already on disk) and skip `Atlassian scout`, and report the reason under `What is missing`.
   - **Profile resolution & ticket attachments (before parallel scout dispatch, Review Focus #3):**
     - Apply shell quoting (single quotes `'...'` + `'\''`) and profile validation (`^[a-z0-9][a-z0-9_-]{0,31}$`) to all Recon `atlctl` calls.
     - Extract `<profile>` from `**Instance:** <profile> (<host>)` in the conversation's `analyze-jira-ticket` summary (or explicit user input).
     - If attachments are not already in `docs/jira-attachments/<KEY>/`, run `atlctl jira attachment download '<KEY>'` (with `--profile '<profile>'` if known; never `--dir`). If a profile from a pasted/colleague summary returns `profile_not_found` (`exit 3`), resolve via `atlctl profile resolve '<KEY>' --product jira` and retry with the resolved profile. If profile was not yet known, capture `<profile>` from `[<profile> · <host>]` in the download header.
     - If profile is still unknown (manual summary and attachments already on disk/skipped) and `{TICKET_KEY}` is known, run `atlctl profile resolve '<KEY>' --product jira`: capture `<profile>` and check its `Rule:` line — if `Rule:` is neither `url` nor `project_key` (fell back to `dir`/`default`), record the resolved profile and rule in the report; on `exit 3`, record the error under `What is missing` and skip `Atlassian scout` without guessing.
     - Only if no ticket key is known, pass `Profile: none` to `Atlassian scout`.
     - Preserve untracked `git status` reporting, test-by-path warning once attachments are on disk, never delegating downloads to scouts, and graceful continuation on `exit 8` or download failure (noting failures under `What is missing`).
   - **Parallel scout dispatch:** fill `{PROFILE}` and `{ATLCTL_CLI_SKILL_PATH}` (expanding Codex `r0/...` via `### Skill roots` or passing `none`) in `Atlassian scout` alongside existing placeholders; pass any Confluence instance notes from `analyze-jira-ticket`'s `Linked Resources` in `{EVIDENCE}`/`{TERMS}`.

- [ ] **Step 2: Update `<common block>` and `## Atlassian scout` in `skills/investigate-bug/references/scout-prompts.md`**

Apply these exact changes:
1. In `<common block>` → `READ-ONLY`: add an explicit carve-out permitting `atlctl`'s own project cache (`~/.cache/atlctl/projects.json`) outside the repository while keeping `"do not edit, create or delete any file"` in force for everything else (including never downloading attachments or using `-o`/`--output`/`--dir`).
2. Replace `## Atlassian scout` MCP block with:
   - Load & follow the `atlctl` plugin's `cli` skill (read `{ATLCTL_CLI_SKILL_PATH}` if not `none`, else find `atlctl:cli` / `cli` from plugin `atlctl`) and verify `atlctl` (`>= 0.1.0`) is available; if either is unavailable, return `NOT FOUND: atlctl unavailable` immediately and stop.
   - **Precedence block over `atlctl:cli` (Review Focus #2):** strictly read-only Jira/Confluence searches and page/issue reads only; no `setup`/`install`/`profile`/`auth`/`alias`/writes/`--yes`/`-y`; no attachment downloads and no `-o`/`--output`/`--dir`; follow this prompt's `--profile` rules; never try to ask the user on `exit 3`; use `set -o pipefail` on read-only pipes for `>100 KiB` output; escalate via harness sandbox mechanism if blocked.
   - **Shell & query quoting rules (Review Focus #1):** single-quote all untrusted/query arguments (`'...'` + `'\''`), validate `{PROFILE}` against `^[a-z0-9][a-z0-9_-]{0,31}$`, escape `\` and `"` inside JQL/CQL string literals.
   - **Profile & URL handling (Review Focus #4):** `Profile: {PROFILE}`. When a profile name is set, pass `--profile '{PROFILE}'` to `jira search`, `wiki search`, and key/ID reads; **always** pass full URLs in single quotes **without `--profile`**.
   - **Error handling (Review Focus #4):**
     - `exit 3` for an unconfigured product (`has no Jira instance` / `has no Confluence instance` in text, or `missing_product` in JSON — whether with `--profile` or `Profile: none` dir profile): degrade per-product, keep the other product's `FINDINGS`, and record the missing product in `NOT FOUND` without guessing another profile.
     - Other `exit 3` (missing config/token, `profile_not_found`, ambiguity, `url_profile_mismatch` from `ATLCTL_PROFILE`): record `NOT FOUND: atlctl profile/config error — <message>` and stop for that product without guessing.
     - `exit 1` (rejected JQL/CQL): retry once with a simplified query; if it still fails, record in `NOT FOUND`.
     - `exit 5` (permission) or `exit 7` (network/timeout/5xx): record in `NOT FOUND` and continue with the other product.
   - Preserve bug-search goal (`Error text: {ERROR_TEXT}`, `Terms: {TERMS}`, exclude `{TICKET_KEY}`) and `<common block>`.

- [ ] **Step 3: Verify `investigate-bug` files and cross-file placeholder alignment**

Run:
```bash
! grep -Ei 'mcp-atlassian|mcp_atlassian|atlassian-attachments|CLAUDE_PLUGIN_ROOT|jira_download_attachments|mcp_config|\.mcp\.json|call_mcp_tool|helper script' skills/investigate-bug/SKILL.md skills/investigate-bug/references/scout-prompts.md && echo "OK: no legacy refs"
for pat in 'atlctl profile resolve' 'Rule:' 'profile_not_found' 'ATLCTL_CLI_SKILL_PATH' '\{PROFILE\}' 'projects\.json' 'a-z0-9_-' '--help'; do
  grep -Eq "$pat" skills/investigate-bug/SKILL.md || { echo "MISSING in SKILL.md: $pat"; exit 1; }
done
for pat in 'projects\.json' 'ATLCTL_CLI_SKILL_PATH' '\{PROFILE\}' 'has no ' 'missing_product' 'set -o pipefail' 'a-z0-9_-' 'ATLCTL_PROFILE' 'NOT FOUND: atlctl unavailable'; do
  grep -Eq "$pat" skills/investigate-bug/references/scout-prompts.md || { echo "MISSING in scout-prompts.md: $pat"; exit 1; }
done && echo "OK: all investigate-bug contracts present"
agy plugin validate --strict .
```
Expected: both `OK` lines and `Validation passed`.

- [ ] **Step 4: Commit**

```bash
git add skills/investigate-bug/SKILL.md skills/investigate-bug/references/scout-prompts.md
git commit -m "feat(investigate-bug): migrate recon and Atlassian scout to atlctl plugin"
```

---

### Task 5: Migrate `investigate-feature` skill and scout prompt template to `atlctl` plugin

**Files:**
- Modify: `skills/investigate-feature/SKILL.md:35-176`
- Modify: `skills/investigate-feature/references/scout-prompts.md:10-48,149-176`

**Interfaces:**
- Consumes: `**Instance:** <profile> (<host>)` produced by Task 2's `analyze-jira-ticket` summary (or a manual summary with/without ticket key); `atlctl` plugin's `cli` skill (for `Atlassian scout`) and `atlctl` CLI (`>= 0.1.0`).
- Produces: `Atlassian scout` template accepting `{PROFILE}`, `{ATLCTL_CLI_SKILL_PATH}`, `{TICKET_KEY}`, `{TERMS}`.

- [ ] **Step 1: Update `Read-only contract` and `Recon` in `skills/investigate-feature/SKILL.md`**

Apply the exact same `Read-only contract` and `Recon` changes as Task 4 (keeping `Gates`, `Rationalizations`, `Red Flags`, `Synthesis`, `Strength check`, `Report`, `Outcomes`, and `superpowers:brainstorming` handoff unchanged), with one schema-specific difference:
- Report skipped `Atlassian scout`, missing/failed attachments, `exit 3` profile issues, and non-`url`/`project_key` `Rule:` fallbacks under **`Constraints and risks`** (not `What is missing`, matching `investigate-feature`'s Report schema).
- Preserve `${CLAUDE_SKILL_DIR}/references/scout-prompts.md` fallback and `{MODE}` / `{CAPABILITY_KIND}` instructions; remove all `${CLAUDE_PLUGIN_ROOT}` and MCP checks.
- Keep `atlctl:cli` out of main context (use explicit rules + `atlctl <cmd> --help`), enforce pre-flight + profile resolution + attachment download **before** parallel scout dispatch, and fill `{PROFILE}` and `{ATLCTL_CLI_SKILL_PATH}` in `Atlassian scout`.

- [ ] **Step 2: Update `<common block>` and `## Atlassian scout` in `skills/investigate-feature/references/scout-prompts.md`**

Apply the exact same `<common block>` (`~/.cache/atlctl/projects.json` carve-out) and `## Atlassian scout` contract as Task 4 (double-gate check, precedence over `atlctl:cli`, single-quote shell + JQL/CQL escaping, `{PROFILE}` & URL-without-`--profile` rule, per-product `has no ... instance` / `missing_product` degradation, `exit 1`/`3`/`5`/`7` handling, `set -o pipefail`, sandbox escalation), while preserving `investigate-feature`'s search goals (parent epic, sibling/rejected/duplicate tickets, Confluence requirements/standards/accepted decisions, excluding `{TICKET_KEY}`) and `<common block>`.

- [ ] **Step 3: Verify `investigate-feature` files and cross-file placeholder alignment**

Run:
```bash
! grep -Ei 'mcp-atlassian|mcp_atlassian|atlassian-attachments|CLAUDE_PLUGIN_ROOT|jira_download_attachments|mcp_config|\.mcp\.json|call_mcp_tool|helper script' skills/investigate-feature/SKILL.md skills/investigate-feature/references/scout-prompts.md && echo "OK: no legacy refs"
for pat in 'atlctl profile resolve' 'Rule:' 'profile_not_found' 'ATLCTL_CLI_SKILL_PATH' '\{PROFILE\}' 'projects\.json' 'a-z0-9_-' 'Constraints and risks' '--help'; do
  grep -Eq "$pat" skills/investigate-feature/SKILL.md || { echo "MISSING in SKILL.md: $pat"; exit 1; }
done
for pat in 'projects\.json' 'ATLCTL_CLI_SKILL_PATH' '\{PROFILE\}' 'has no ' 'missing_product' 'set -o pipefail' 'a-z0-9_-' 'ATLCTL_PROFILE' 'NOT FOUND: atlctl unavailable'; do
  grep -Eq "$pat" skills/investigate-feature/references/scout-prompts.md || { echo "MISSING in scout-prompts.md: $pat"; exit 1; }
done && echo "OK: all investigate-feature contracts present"
agy plugin validate --strict .
```
Expected: both `OK` lines and `Validation passed`.

- [ ] **Step 4: Commit**

```bash
git add skills/investigate-feature/SKILL.md skills/investigate-feature/references/scout-prompts.md
git commit -m "feat(investigate-feature): migrate recon and Atlassian scout to atlctl plugin"
```

---

### Task 6: Update `README.md`, `CHANGELOG.md`, and plugin manifests + whole-repo verification

**Files:**
- Modify: `README.md:1-149`
- Modify: `CHANGELOG.md:1-130`
- Modify: `.claude-plugin/plugin.json:1-10`
- Modify: `.antigravity-plugin/plugin.json:1-29`

**Interfaces:**
- Consumes: Final skill contracts from Tasks 2–5.
- Produces: Updated user-facing docs, **BREAKING** changelog under `## [Unreleased]`, and valid manifests (keeping `"version": "0.7.0"` until release `0.8.0`).

- [ ] **Step 1: Update `README.md`**

Rewrite the outdated MCP / Python-script sections while preserving the repo's direct, concise English style:
1. Intro: Jira and Confluence **Data Center** ticket analysis, page reading, and cross-repository investigation via context-protecting subagents backed by the `atlctl` plugin (no MCP server required, multi-instance support).
2. `## Features`: update `analyze-jira-ticket` (issue key or full Jira URL, optional `--profile`) and `analyze-wiki` (page ID, full Confluence URL including `/x/`, or `SPACE:Page Title`, optional `--profile`).
3. `## Attachments`: concise section stating attachment downloads are delegated to `atlctl`, files land unchanged in `docs/jira-attachments/<KEY>/` and `docs/wiki-attachments/<pageId>-<slug>/` (untracked in `git status`), and contents never enter LLM context as base64. Remove all `scripts/atlassian-attachments.py` CLI flags and MCP credential-chain documentation.
4. `## Install` (4 harnesses):
   - **Claude Code:** `/plugin marketplace add zinin/agent-plugins`, `/plugin install atlctl@zinin`, `/plugin install atlassian-scout@zinin`, then `/atlctl:setup`.
   - **Antigravity (CLI and App):** `agy plugin install https://github.com/zinin/atlctl`, `agy plugin install https://github.com/zinin/atlassian-scout` (or local checkouts), then `/atlctl:setup`.
   - **Codex:** `codex plugin marketplace add zinin/agent-plugins`, `codex plugin add atlctl@zinin`, `codex plugin add atlassian-scout@zinin`, then run the `atlctl` plugin's `setup` skill.
   - **Grok:** `grok plugin install zinin/atlctl --trust` and `grok plugin install zinin/atlassian-scout --trust` (or via `grok plugin marketplace add zinin/agent-plugins`), then run the `atlctl` plugin's `setup` skill.
5. `## Dependencies`:
   - **Required:** the companion [atlctl](https://github.com/zinin/atlctl) plugin (installs `atlctl >= 0.1.0` and configures Jira/Confluence Data Center profiles via its `setup` skill). Explicitly state **Data Center only** (Atlassian Cloud is not supported until `atlctl` adds it).
   - **Recommended (Security, Read-Only & Sandboxes):** set `read_only: true` on instances and/or configure host command permissions from `atlctl`'s `skills/cli/references/safety.md` (Claude Code, Antigravity, Codex; note that `atlctl` runs inside the shell sandbox rather than outside it like MCP, so allow outbound network to Jira/Confluence hosts, `~/.config/atlctl/config.yaml`, and `~/.cache/atlctl/projects.json`; do not claim `safety.md` `ask` rules never trigger). Retain the Antigravity `--add-dir` / `/add-dir` / project folders note for neighbouring repositories.
   - **Recommended:** `superpowers` (unchanged).
   - Remove Python 3 dependency.
6. `## See also`: add [atlctl](https://github.com/zinin/atlctl) alongside `build-forge`.

- [ ] **Step 2: Update `.claude-plugin/plugin.json` and `.antigravity-plugin/plugin.json`**

- Keep `"version": "0.7.0"` in both files.
- Add `"atlctl"` and `"data-center"` to `"keywords"` in both manifests (and refine `"description"` cleanly for Jira/Confluence Data Center if helpful).

- [ ] **Step 3: Update `CHANGELOG.md`**

Add `## [Unreleased]` at the top (above `## [0.7.0] - 2026-11-30`) with:
- `### Changed` — marked **BREAKING**: complete migration from `mcp-atlassian` to the companion `atlctl` plugin (`>= 0.1.0`), multi-instance Data Center support (URLs verbatim, optional `--profile`, `**Instance:**` carry-over to `investigate-*`, cross-instance Confluence links, per-product degradation), Data Center–only scope, and a brief migration note (remove `mcp-atlassian` from MCP configs if no longer needed, install the `atlctl` plugin, and run its `setup` skill).
- `### Removed` — `mcp-atlassian` integration across all skills and templates, `scripts/atlassian-attachments.py`, `scripts/atlassian_attachments/`, and `tests/`.

- [ ] **Step 4: Run whole-repo verification sweep**

Run:
```bash
python3 -m json.tool .claude-plugin/plugin.json > /dev/null
python3 -m json.tool .antigravity-plugin/plugin.json > /dev/null
agy plugin validate --strict .
test -z "$(git ls-files scripts tests)" && echo "OK: scripts and tests removed"
! git grep -Ei 'mcp-atlassian|mcp_atlassian|atlassian-attachments|CLAUDE_PLUGIN_ROOT|jira_download_attachments|confluence_download_attachment|mcp_config|\.mcp\.json|call_mcp_tool|JIRA_PERSONAL_TOKEN|CONFLUENCE_' -- ':!CHANGELOG.md' ':!docs/superpowers/*' && echo "OK: zero stale MCP/script references"
grep -q 'BREAKING' CHANGELOG.md && echo "OK: BREAKING noted in CHANGELOG"
grep -q 'zinin/atlctl' README.md && grep -q 'grok plugin install' README.md && echo "OK: 4-harness install docs present"
```
Expected: `Validation passed` and all four `OK` lines with exit code 0.

- [ ] **Step 5: Commit**

```bash
git add README.md CHANGELOG.md .claude-plugin/plugin.json .antigravity-plugin/plugin.json
git commit -m "docs: update README, CHANGELOG, and manifests for atlctl migration"
```

---

## Pre-Release Smoke Checklist (Manual, before `0.8.0` release)

After implementation is complete and reviewed, run the smoke matrix from Section 5 of the spec (minimum Claude Code + Antigravity before PR merge; Codex/Grok before `0.8.0` release or as available):
- [ ] `atlctl:cli` visibility in parent and subagents (including Claude Code `general-purpose` and Codex `r0/...` root expansion)
- [ ] Stop without invoking `setup` when `atlctl` binary is missing or `< 0.1.0`
- [ ] `analyze-jira-ticket` by key and by full URL (including `&`), with a cross-instance Confluence link
- [ ] `analyze-wiki` by non-default-profile URL followed by `PAGE_ID` children/comments/attachments
- [ ] `investigate-bug` / `investigate-feature` both after `analyze-jira-ticket` and from a manual summary (verifying `Rule:` and foreign `profile_not_found` fallback)
- [ ] Single-product profile (`has no Confluence instance` / `missing_product`), ambiguous `exit 3`, partial attachment download `exit 8`, and harness sandbox escalation
