# atlassian-scout

Agent plugin: Jira and Confluence **Data Center** ticket analysis, page reading, and
cross-repository investigation — of a bug's root cause, or of where a new piece of
work lands — via context-protecting subagents backed by the
[atlctl](https://github.com/zinin/atlctl) plugin (no MCP server required, multi-instance
support): the main context receives only a compact summary, never raw Jira or Confluence
output.

## Features

(Slash commands are namespaced under `atlassian-scout:` — that is how Claude Code and Antigravity surface plugin commands.)

- **`/atlassian-scout:analyze-jira-ticket <KEY|URL> [--profile NAME]`** — one subagent
  reads a Jira ticket (by issue key or full Jira URL, with an optional `--profile`),
  comments, linked Confluence pages (including cross-instance links), attachments, and
  linked issues, then returns a structured summary.
- **`/atlassian-scout:analyze-wiki [--profile NAME] <page> [question]`** — one subagent
  reads a Confluence page (numeric ID, full Confluence URL including `/x/` short links,
  or `SPACE:Page Title`, with an optional `--profile`), its children/linked pages,
  comments, and attachments; optionally answers a question about the content.
- **`/atlassian-scout:investigate-bug [PROJ-123]`** — runs after `analyze-jira-ticket`:
  traces the bug from the ticket summary into the code, scouting the current repository,
  neighbouring projects, git history and related tickets in parallel subagents, then
  reports a root cause with a fix plan. Bugs only, and strictly read-only — it never
  edits code; the only things it puts in your repository are the ticket's attachments
  and, once you confirm, its report (outside it, `atlctl` may refresh its own project
  cache).
- **`/atlassian-scout:investigate-feature [PROJ-123]`** — the non-bug counterpart, which
  also runs after `analyze-jira-ticket`: grounds the request in code (what is being asked,
  draft acceptance criteria tagged by source, where the work lands, which precedents it
  should follow, what the neighbours must change, which decisions are still open), then,
  by default, hands the brief to `superpowers:brainstorming` instead of designing anything
  itself. Features, tasks, improvements and tech debt; read-only on the same terms as
  `investigate-bug`.

## Attachments

Attachment downloads are delegated to `atlctl`, which writes files straight to disk so
contents never enter the LLM context as base64.

Files land in `docs/jira-attachments/<KEY>/` and
`docs/wiki-attachments/<pageId>-<slug>/` (resolved from the root of the git repository,
or the current directory outside a repository). They remain untracked in `git status`;
the plugin does not touch your `.gitignore`. Folders are not split by instance: tickets
with the same key on two Jira instances (or pages with the same ID on two Confluence
instances) share one folder, where `atlctl` skips a file of the same name and size and
replaces one of a different size. The skills describe and use only the files `atlctl`
reports for the current ticket or page.

## Install

Install both the companion `atlctl` plugin and `atlassian-scout`, then run `atlctl`'s
`setup` skill to install the `atlctl` binary and configure your Jira/Confluence Data
Center profiles.

**Claude Code:**

```
/plugin marketplace add zinin/agent-plugins
/plugin install atlctl@zinin
/plugin install atlassian-scout@zinin
```

Then run `/atlctl:setup`.

**Antigravity (CLI and App):**

```bash
agy plugin install https://github.com/zinin/atlctl
agy plugin install https://github.com/zinin/atlassian-scout
# or from local checkouts:
agy plugin install ./atlctl
agy plugin install ./atlassian-scout
```

Plugins installed via `agy` sync automatically into Antigravity App
(`Customizations > Installed`); you can also place plugin directories directly under
`~/.gemini/config/plugins/` (global) or `.agents/plugins/` (workspace). Then run
`/atlctl:setup`.

**Codex:**

```bash
codex plugin marketplace add zinin/agent-plugins
codex plugin add atlctl@zinin
codex plugin add atlassian-scout@zinin
```

Then run the `atlctl` plugin's `setup` skill.

**Grok:**

```bash
grok plugin install zinin/atlctl --trust
grok plugin install zinin/atlassian-scout --trust
```

(Or install via `grok plugin marketplace add zinin/agent-plugins`.) Then run the
`atlctl` plugin's `setup` skill.

## Dependencies

- **Required:** the companion [atlctl](https://github.com/zinin/atlctl) plugin (installs
  `atlctl >= 0.1.0` and configures Jira/Confluence Data Center profiles via its `setup`
  skill). Without the `atlctl` plugin's `cli` skill and binary, `analyze-jira-ticket` and
  `analyze-wiki` stop and say so (`investigate-bug` and `investigate-feature` still work
  if you supply the ticket summary yourself — they skip their Atlassian scout and say so
  in the report). **Data Center only:** Atlassian Cloud is not supported until `atlctl`
  adds it.
- **Recommended (Security, Read-Only & Sandboxes):** `atlassian-scout` only reads Jira
  and Confluence, and all four skills enforce their read-only discipline by instruction
  inside shell-capable subagents rather than by hard tooling boundaries. For defence in
  depth against untrusted ticket/page content, set `read_only: true` on instances in
  `atlctl` and/or configure host command permissions from `atlctl`'s
  `skills/cli/references/safety.md` (recipes for Claude Code, Antigravity, and Codex;
  Claude Code's lexical `ask` rules prompt on write/file flags as an accidental-write
  guard rather than a hard security boundary, whereas prefix-based rules in Antigravity
  and Codex prompt on write subcommands but cannot filter `-o`/`--output`/`--dir` flags
  on allowed read commands). Because `atlctl` runs inside the shell sandbox (unlike an
  external MCP server), allow outbound network access to your Jira/Confluence hosts as
  well as access to `~/.config/atlctl/config.yaml` and `~/.cache/atlctl/projects.json` —
  or approve sandbox escalation when prompted. These are the Linux/macOS default paths:
  `XDG_CONFIG_HOME` and `XDG_CACHE_HOME` move them, and on Windows they are
  `%APPDATA%\atlctl\config.yaml` and `%LOCALAPPDATA%\atlctl\cache\projects.json`. The
  skills' shell recipes (`'\''` quoting, `set -o pipefail`) assume a POSIX shell such as
  bash or zsh. In Antigravity, subagents inherit the parent's workspace folders, so add
  neighbouring repositories via `--add-dir` / `/add-dir` (CLI) or project folders (App)
  when investigating across repos, or approve out-of-workspace reads when prompted.
- **Recommended:** [superpowers](https://github.com/obra/superpowers) — `investigate-bug`
  hands off to `superpowers:brainstorming` when the fix has open design questions, and
  `investigate-feature` hands off to it as its default outcome. Without it both skills
  still produce their full report and simply name the next step.

## See also

- [atlctl](https://github.com/zinin/atlctl) — Jira and Confluence Data Center CLI and companion plugin
- [build-forge](https://github.com/zinin/build-forge) — build/test/lint delegation and dependency-update plugin by the same author
