# Antigravity (CLI and App) Support Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add native Google Antigravity CLI (`agy`) and Antigravity App support to `atlassian-scout` across manifest validation, all four skills and scout prompt templates, attachment credential discovery, and documentation without breaking Claude Code, Codex, or Grok.

**Architecture:** Thin native multi-harness adaptation over the single shared plugin tree (`skills/` and `scripts/` at repo root). Adds `.antigravity-plugin/plugin.json` alongside `.claude-plugin/plugin.json`, extends existing multi-harness MCP/subagent/path/sandbox instructions across the 4 skills and 2 scout prompt files using `invoke_subagent(TypeName="self")`, and adds two symmetric MCP config lookup chains (Claude vs Antigravity, toggled by `ANTIGRAVITY_AGENT`) plus `"disabled": true` filtering to `scripts/atlassian_attachments/credentials.py`.

**Tech Stack:** JSON plugin manifest (`https://antigravity.google/schemas/v1/plugin.json`), Python 3 standard library (`unittest`, `pathlib`, `json`), Markdown skills/docs, `agy plugin` CLI (`agy 1.5.20`).

**Spec:** `docs/superpowers/specs/2026-11-30-antigravity-support-design.md`

## Global Constraints

- Target Antigravity surfaces: **Antigravity CLI (`agy`)** and **Antigravity App**; Antigravity IDE is out of scope.
- Single cross-harness repository: Claude Code, Codex, and Grok behavior must remain 100% intact (keep `.claude-plugin/plugin.json` unchanged, preserve `${CLAUDE_PLUGIN_ROOT}` / `${CLAUDE_SKILL_DIR}` for Claude Code auto-expansion, preserve exact credential lookup order when `ANTIGRAVITY_AGENT` is unset).
- No `mcp_config.json`, `agents/`, `hooks.json`, `rules/`, or `logo` bundled in the plugin; `mcp-atlassian` stays an external prerequisite.
- Plugin `version` stays `"0.6.0"` in both `.claude-plugin/plugin.json` and `.antigravity-plugin/plugin.json` (version bumps happen in a separate release commit); new changelog entries go under `## [Unreleased]` in `CHANGELOG.md`.
- `scripts/atlassian_attachments/` uses Python 3 standard library only; credentials/tokens must never appear in stdout, stderr, `CredentialsError`, or `--explain-auth`.
- All 4 skills use `invoke_subagent` with `TypeName: "self"` in Antigravity; never claim built-in `research` lacks MCP or shell.
- Skills, scout prompt templates, and `README.md` are written in English; `credentials.py` error messages/docstrings and `test_credentials.py` docstrings follow existing Russian style.
- `agy plugin validate --strict .` must pass with 0 errors and 0 warnings.

## Review Focus

1. **Disabled MCP entries (`"disabled": true`) across preferred, fallback, and non-boolean values:** A disabled `mcp-atlassian` entry in `.agents/mcp_config.json` must skip to an active fallback (or `CredentialsError` if none), a disabled non-standard-named entry must also be skipped, and `"disabled": false` or non-boolean `"disabled": "true"` must NOT be treated as disabled — pinned in Task 2.
2. **Empty `ANTIGRAVITY_AGENT=""` environment variable:** Present-but-empty `ANTIGRAVITY_AGENT` must be treated as falsy (Claude chain first), not truthy — pinned in Task 2.
3. **Partial environment (`JIRA_URL` without token) inside Antigravity:** With `ANTIGRAVITY_AGENT="1"` and orphan `JIRA_URL`, fallback must pick `~/.gemini/config/mcp_config.json` over `~/.claude.json`, emit a single-line stderr warning, and leak no token — pinned in Task 2.
4. **Malformed `.agents/mcp_config.json` inside Antigravity:** Invalid JSON in `.agents/mcp_config.json` with `ANTIGRAVITY_AGENT="1"` must skip non-fatally and fall through to `~/.gemini/config/mcp_config.json` — pinned in Task 2.
5. **Cross-harness regressions across the 6 Markdown skill/prompt files:** Editing 4 `SKILL.md` + 2 `scout-prompts.md` risks dropping `${CLAUDE_PLUGIN_ROOT}` / `${CLAUDE_SKILL_DIR}`, missing one harness in a stop/skip/mapping block, leaving a Claude-only download ban, or inserting the false `research` rationale — pinned with automated invariant checks in Tasks 3 and 4.

## File Structure

- Create: `.antigravity-plugin/plugin.json` — native Antigravity plugin manifest for CLI and App.
- Modify: `scripts/atlassian_attachments/credentials.py` — `_claude_paths`, `_antigravity_paths`, `_config_paths(..., prefer_antigravity=...)`, `"disabled": true` skip in `_named_entries`, `ANTIGRAVITY_AGENT` detection in `resolve`, updated `CredentialsError` text.
- Modify: `tests/test_credentials.py` — `AntigravityConfigTest` covering Antigravity configs, symmetric chain precedence, disabled entries, partial env, malformed JSON, error text, and `--explain-auth` source.
- Modify: `skills/analyze-jira-ticket/SKILL.md` — Antigravity MCP checks/calls, `invoke_subagent(TypeName="self")`, `${CLAUDE_PLUGIN_ROOT}` fallback, sandbox retry, config stop rule.
- Modify: `skills/analyze-wiki/SKILL.md` — same Antigravity updates for Confluence analysis.
- Modify: `skills/investigate-bug/SKILL.md` & `skills/investigate-bug/references/scout-prompts.md` — Antigravity MCP checks/calls, parallel `invoke_subagent(TypeName="self")` without polling, `${CLAUDE_SKILL_DIR}` & `${CLAUDE_PLUGIN_ROOT}` fallbacks, sandbox retry, neighbour workspace boundary note.
- Modify: `skills/investigate-feature/SKILL.md` & `skills/investigate-feature/references/scout-prompts.md` — same Antigravity updates for feature investigation.
- Modify: `README.md` & `CHANGELOG.md` — Antigravity CLI/App install, MCP, credentials, sandbox, neighbour docs + `## [Unreleased]` entry.

---

### Task 1: Antigravity Plugin Manifest

**Files:**
- Create: `.antigravity-plugin/plugin.json`

**Interfaces:**
- Consumes: metadata fields from `.claude-plugin/plugin.json` (`name`, `displayName`, `version`, `description`, `author`, `repository`, `license`, `keywords`).
- Produces: `.antigravity-plugin/plugin.json` conforming to `https://antigravity.google/schemas/v1/plugin.json`, validated by `agy plugin validate --strict .`.

- [ ] **Step 1: Verify baseline validation fails before creating the manifest**

Run: `agy plugin validate --strict .`
Expected: FAIL (exit non-zero) with `no plugin.json found at the plugin root or in .antigravity-plugin or .gemini-plugin`.

- [ ] **Step 2: Create `.antigravity-plugin/plugin.json`**

Write `.antigravity-plugin/plugin.json` matching the exact schema in Spec Section 1:
- `$schema`: `"https://antigravity.google/schemas/v1/plugin.json"`
- `name`: `"atlassian-scout"`
- `displayName`: `"Atlassian Scout"`
- `version`: `"0.6.0"` (synced with `.claude-plugin/plugin.json`)
- `description`: `"Jira ticket analysis, Confluence page reading, and cross-repository investigation of bugs and of new work via context-protecting subagents"`
- `suggestedPrompts`: 3 actionable prompts for Antigravity App detail card (Jira ticket analysis, Confluence page reading, bug investigation)
- `author`: `{"name": "Alexander V. Zinin", "email": "azinin@gmail.com", "url": "https://github.com/zinin"}`
- `repository`: `"https://github.com/zinin/atlassian-scout"`
- `license`: `"MIT"`
- `keywords`: same 8 keywords as `.claude-plugin/plugin.json`
- No `logo` field and no extra unknown top-level keys (`additionalProperties: false`).

- [ ] **Step 3: Validate the plugin strictly with `agy`**

Run: `agy plugin validate --strict . && agy plugin validate --json .`
Expected: exit 0; JSON output reports `"manifest": ".antigravity-plugin/plugin.json"`, `"name": "atlassian-scout"`, `"skills": 4`, 0 findings with `"severity": "error"` and 0 findings with `"severity": "warning"` (at most the informational `"no logo"` note).

- [ ] **Step 4: Commit**

```bash
git add .antigravity-plugin/plugin.json
git commit -m "feat: add Antigravity plugin manifest"
```

---

### Task 2: Antigravity MCP Config Discovery in `credentials.py`

**Files:**
- Modify: `scripts/atlassian_attachments/credentials.py:110-141,246-327`
- Test: `tests/test_credentials.py:478-575`

**Interfaces:**
- Consumes: existing `resolve()`, `_from_configs()`, `_config_paths()`, `_named_entries()` in `scripts/atlassian_attachments/credentials.py`.
- Produces:
  - `_claude_paths(current: pathlib.Path, home: pathlib.Path) -> Iterator[pathlib.Path]`
  - `_antigravity_paths(current: pathlib.Path, home: pathlib.Path) -> Iterator[pathlib.Path]`
  - `_config_paths(start_dir: pathlib.Path, home: pathlib.Path, *, prefer_antigravity: bool = False) -> Iterator[pathlib.Path]`
  - `_from_configs(product: str, start_dir: pathlib.Path, home: pathlib.Path, *, prefer_antigravity: bool = False) -> tuple[str | None, str | None, str | None]`
  - `resolve(...)` unchanged public signature, honoring `bool(environ.get("ANTIGRAVITY_AGENT"))` and skipping `entry.get("disabled") is True`.

- [ ] **Step 1: Write failing tests in `tests/test_credentials.py`**

Add a new `AntigravityConfigTest(TempTree)` class (before `if __name__ == "__main__":`) and extend `FailureTest` with assertions for the new paths. Exact test methods and assertions:

```python
class AntigravityConfigTest(TempTree):
    def write_agy_workspace(self, rel_dir, servers):
        path = self.root / rel_dir / ".agents" / "mcp_config.json"
        path.parent.mkdir(parents=True, exist_ok=True)
        path.write_text(json.dumps({"mcpServers": servers}), encoding="utf-8")
        return path

    def write_agy_global(self, servers):
        path = self.home / ".gemini" / "config" / "mcp_config.json"
        path.parent.mkdir(parents=True, exist_ok=True)
        path.write_text(json.dumps({"mcpServers": servers}), encoding="utf-8")
        return path

    def test_workspace_agents_mcp_config_found_walking_up(self):
        # .agents/mcp_config.json at self.root (both args and env forms); resolve from self.root/a/b
        self.write_agy_workspace(
            ".",
            {
                "mcp-atlassian": {
                    "args": [
                        "--jira-url=https://agy-ws.example",
                        "--jira-personal-token=ws-tok",
                    ],
                    "env": {
                        "CONFLUENCE_URL": "https://agy-wiki.example",
                        "CONFLUENCE_PERSONAL_TOKEN": "ws-wiki-tok",
                    },
                }
            },
        )
        deep = self.root / "a" / "b"
        deep.mkdir(parents=True)
        jira = resolve("jira", environ={}, start_dir=deep)
        wiki = resolve("confluence", environ={}, start_dir=deep)
        self.assertEqual(jira.url, "https://agy-ws.example")
        self.assertEqual(jira.auth, "Bearer ws-tok")
        self.assertIn(".agents/mcp_config.json", jira.source)
        self.assertNotIn("ws-tok", jira.source)
        self.assertEqual(wiki.url, "https://agy-wiki.example")
        self.assertEqual(wiki.auth, "Bearer ws-wiki-tok")

    def test_global_gemini_mcp_config_supports_server_and_cloud(self):
        self.write_agy_global(
            {
                "mcp-atlassian": {
                    "env": {
                        "JIRA_URL": "https://agy-global.example",
                        "JIRA_PERSONAL_TOKEN": "glob-tok",
                        "CONFLUENCE_URL": "https://acme.atlassian.net",
                        "CONFLUENCE_USERNAME": "u@acme.com",
                        "CONFLUENCE_API_TOKEN": "cloud-tok",
                    }
                }
            }
        )
        jira = resolve("jira", environ={}, start_dir=self.root)
        wiki = resolve("confluence", environ={}, start_dir=self.root)
        self.assertEqual(jira.url, "https://agy-global.example")
        self.assertEqual(jira.auth, "Bearer glob-tok")
        self.assertIn(".gemini/config/mcp_config.json", jira.source)
        self.assertIn('mcpServers["mcp-atlassian"].env', jira.source)
        self.assertIn("Bearer", jira.source)
        self.assertNotIn("glob-tok", jira.source)
        self.assertEqual(wiki.url, "https://acme.atlassian.net/wiki")
        self.assertTrue(wiki.auth.startswith("Basic "))

    def test_without_antigravity_env_claude_chain_wins_strictly(self):
        # Parent .mcp.json and ~/.claude.json must beat nearer .agents/mcp_config.json
        self.write(
            ".mcp.json",
            {
                "mcpServers": {
                    "mcp-atlassian": {
                        "env": {
                            "JIRA_URL": "https://claude-parent.example",
                            "JIRA_PERSONAL_TOKEN": "c-parent",
                        }
                    }
                }
            },
        )
        sub = self.root / "sub"
        sub.mkdir()
        self.write_agy_workspace(
            "sub",
            {
                "mcp-atlassian": {
                    "env": {
                        "JIRA_URL": "https://agy-sub.example",
                        "JIRA_PERSONAL_TOKEN": "a-sub",
                    }
                }
            },
        )
        creds = resolve("jira", environ={}, start_dir=sub)
        self.assertEqual(creds.url, "https://claude-parent.example")
        # Empty ANTIGRAVITY_AGENT="" must behave identically (falsy)
        creds_empty = resolve("jira", environ={"ANTIGRAVITY_AGENT": ""}, start_dir=sub)
        self.assertEqual(creds_empty.url, "https://claude-parent.example")

    def test_without_antigravity_env_claude_global_wins_over_agents_workspace(self):
        (self.home / ".claude.json").write_text(
            json.dumps(
                {
                    "mcpServers": {
                        "mcp-atlassian": {
                            "env": {
                                "JIRA_URL": "https://claude-home.example",
                                "JIRA_PERSONAL_TOKEN": "c-home",
                            }
                        }
                    }
                }
            ),
            encoding="utf-8",
        )
        self.write_agy_workspace(
            ".",
            {
                "mcp-atlassian": {
                    "env": {
                        "JIRA_URL": "https://agy-ws.example",
                        "JIRA_PERSONAL_TOKEN": "a-ws",
                    }
                }
            },
        )
        creds = resolve("jira", environ={}, start_dir=self.root)
        self.assertEqual(creds.url, "https://claude-home.example")

    def test_with_antigravity_env_antigravity_chain_wins_and_falls_back_to_claude(self):
        self.write(
            ".mcp.json",
            {
                "mcpServers": {
                    "mcp-atlassian": {
                        "env": {
                            "JIRA_URL": "https://claude-ws.example",
                            "JIRA_PERSONAL_TOKEN": "c-ws",
                        }
                    }
                }
            },
        )
        self.write_agy_global(
            {
                "mcp-atlassian": {
                    "env": {
                        "JIRA_URL": "https://agy-global.example",
                        "JIRA_PERSONAL_TOKEN": "a-glob",
                    }
                }
            }
        )
        # Global ~/.gemini/config/mcp_config.json beats workspace .mcp.json under ANTIGRAVITY_AGENT=1
        creds_global = resolve("jira", environ={"ANTIGRAVITY_AGENT": "1"}, start_dir=self.root)
        self.assertEqual(creds_global.url, "https://agy-global.example")

        # Workspace .agents/mcp_config.json beats global ~/.gemini/config/mcp_config.json
        self.write_agy_workspace(
            ".",
            {
                "mcp-atlassian": {
                    "env": {
                        "JIRA_URL": "https://agy-ws.example",
                        "JIRA_PERSONAL_TOKEN": "a-ws",
                    }
                }
            },
        )
        creds_ws = resolve("jira", environ={"ANTIGRAVITY_AGENT": "1"}, start_dir=self.root)
        self.assertEqual(creds_ws.url, "https://agy-ws.example")

        # Fallback to Claude chain when Antigravity configs lack the requested product (confluence)
        self.write(
            ".mcp.json",
            {
                "mcpServers": {
                    "mcp-atlassian": {
                        "env": {
                            "CONFLUENCE_URL": "https://claude-wiki.example",
                            "CONFLUENCE_PERSONAL_TOKEN": "c-wiki",
                        }
                    }
                }
            },
        )
        creds_fb = resolve("confluence", environ={"ANTIGRAVITY_AGENT": "1"}, start_dir=self.root)
        self.assertEqual(creds_fb.url, "https://claude-wiki.example")

    def test_disabled_entries_are_skipped_only_when_strictly_true(self):
        self.write_agy_workspace(
            ".",
            {
                "mcp-atlassian": {
                    "disabled": True,
                    "env": {
                        "JIRA_URL": "https://disabled.example",
                        "JIRA_PERSONAL_TOKEN": "bad-tok",
                    },
                },
                "custom-atlassian": {
                    "disabled": True,
                    "env": {
                        "JIRA_URL": "https://disabled-fallback.example",
                        "JIRA_PERSONAL_TOKEN": "bad-tok-2",
                    },
                },
            },
        )
        self.write_agy_global(
            {
                "mcp-atlassian": {
                    "disabled": False,
                    "env": {
                        "JIRA_URL": "https://enabled.example",
                        "JIRA_PERSONAL_TOKEN": "good-tok",
                    },
                }
            }
        )
        creds = resolve("jira", environ={"ANTIGRAVITY_AGENT": "1"}, start_dir=self.root)
        self.assertEqual(creds.url, "https://enabled.example")

        # Non-boolean disabled ("true") is not treated as disabled
        self.write_agy_workspace(
            ".",
            {
                "mcp-atlassian": {
                    "disabled": "true",
                    "env": {
                        "JIRA_URL": "https://string-disabled.example",
                        "JIRA_PERSONAL_TOKEN": "str-tok",
                    },
                }
            },
        )
        creds_str = resolve("jira", environ={"ANTIGRAVITY_AGENT": "1"}, start_dir=self.root)
        self.assertEqual(creds_str.url, "https://string-disabled.example")

    def test_disabled_only_entry_raises_credentials_error(self):
        self.write_agy_global(
            {
                "mcp-atlassian": {
                    "disabled": True,
                    "env": {
                        "JIRA_URL": "https://disabled.example",
                        "JIRA_PERSONAL_TOKEN": "disabled-secret",
                    },
                }
            }
        )
        with self.assertRaises(CredentialsError) as caught:
            resolve("jira", environ={"ANTIGRAVITY_AGENT": "1"}, start_dir=self.root)
        self.assertNotIn("disabled-secret", str(caught.exception))

    def test_malformed_agents_mcp_config_falls_through_to_global(self):
        broken = self.root / ".agents" / "mcp_config.json"
        broken.parent.mkdir(parents=True, exist_ok=True)
        broken.write_text("{not json", encoding="utf-8")
        self.write_agy_global(
            {
                "mcp-atlassian": {
                    "env": {
                        "JIRA_URL": "https://agy-global.example",
                        "JIRA_PERSONAL_TOKEN": "glob-tok",
                    }
                }
            }
        )
        creds = resolve("jira", environ={"ANTIGRAVITY_AGENT": "1"}, start_dir=self.root)
        self.assertEqual(creds.url, "https://agy-global.example")

    def test_partial_env_under_antigravity_warns_and_picks_antigravity_config(self):
        (self.home / ".claude.json").write_text(
            json.dumps(
                {
                    "mcpServers": {
                        "mcp-atlassian": {
                            "env": {
                                "JIRA_URL": "https://claude.example",
                                "JIRA_PERSONAL_TOKEN": "c-tok",
                            }
                        }
                    }
                }
            ),
            encoding="utf-8",
        )
        self.write_agy_global(
            {
                "mcp-atlassian": {
                    "env": {
                        "JIRA_URL": "https://agy.example",
                        "JIRA_PERSONAL_TOKEN": "agy-secret",
                    }
                }
            }
        )
        stderr = io.StringIO()
        with contextlib.redirect_stderr(stderr):
            creds = resolve(
                "jira",
                environ={"ANTIGRAVITY_AGENT": "1", "JIRA_URL": "https://env.example"},
                start_dir=self.root,
            )
        self.assertEqual(creds.url, "https://agy.example")
        warning = stderr.getvalue()
        self.assertIn(".gemini/config/mcp_config.json", warning)
        self.assertEqual(len(warning.strip().splitlines()), 1)
        self.assertNotIn("agy-secret", warning)
```

In `FailureTest.test_message_lists_what_was_searched_and_never_leaks_a_token`, also assert:
- `self.assertIn(".agents/mcp_config.json", message)`
- `self.assertIn(".gemini/config/mcp_config.json", message)`

- [ ] **Step 2: Run the new tests to verify they fail**

Run: `PYTHONPATH=scripts python3 -m unittest tests.test_credentials.AntigravityConfigTest tests.test_credentials.FailureTest -v`
Expected: FAIL (cannot find `.agents/mcp_config.json` / `.gemini/config/mcp_config.json`, missing paths in error message, disabled entry not skipped).

- [ ] **Step 3: Implement Antigravity config lookup and disabled filtering in `scripts/atlassian_attachments/credentials.py`**

Update `scripts/atlassian_attachments/credentials.py`:
1. Replace `_config_paths` with:
   - `_claude_paths(current: pathlib.Path, home: pathlib.Path) -> Iterator[pathlib.Path]`: yields `directory / ".mcp.json"` for `[current, *current.parents]`, then `home / ".claude.json"`, `home / ".mcp.json"`, `current / ".claude" / "settings.local.json"`, `current / ".claude" / "settings.json"`.
   - `_antigravity_paths(current: pathlib.Path, home: pathlib.Path) -> Iterator[pathlib.Path]`: yields `directory / ".agents" / "mcp_config.json"` for `[current, *current.parents]`, then `home / ".gemini" / "config" / "mcp_config.json"`.
   - `_config_paths(start_dir: pathlib.Path, home: pathlib.Path, *, prefer_antigravity: bool = False) -> Iterator[pathlib.Path]`: resolves `current = start_dir.resolve()`, yields `_antigravity_paths` then `_claude_paths` when `prefer_antigravity` is `True`, and `_claude_paths` then `_antigravity_paths` otherwise.
2. In `_named_entries(servers: object, prefix: str = "")`: skip any entry where `entry.get("disabled") is True` (covers both top-level `mcpServers` and `projects[...].mcpServers`, for both preferred and fallback entries).
3. Update `_from_configs(product: str, start_dir: pathlib.Path, home: pathlib.Path, *, prefer_antigravity: bool = False)` to forward `prefer_antigravity` to `_config_paths`.
4. In `resolve(...)`: pass `prefer_antigravity=bool(environ.get("ANTIGRAVITY_AGENT"))` to `_from_configs`.
5. Update `CredentialsError` message in `resolve(...)` item 3 to list both Claude and Antigravity config locations (`.mcp.json` вверх от `{start_dir}`, `{home}/.claude.json`, `{home}/.mcp.json`, `.claude/settings*.json`, а также `.agents/mcp_config.json` вверх от `{start_dir}` и `{home}/.gemini/config/mcp_config.json`).

- [ ] **Step 4: Run the full unit test suite**

Run: `PYTHONPATH=scripts python3 -m unittest discover -s tests -v`
Expected: PASS (all existing 172 tests + all new `AntigravityConfigTest` tests green).

- [ ] **Step 5: Commit**

```bash
git add scripts/atlassian_attachments/credentials.py tests/test_credentials.py
git commit -m "feat: resolve Atlassian credentials from Antigravity mcp_config.json"
```

---

### Task 3: Antigravity Support in Analysis Skills (`analyze-jira-ticket` & `analyze-wiki`)

**Files:**
- Modify: `skills/analyze-jira-ticket/SKILL.md:18-47,69-97,132-139`
- Modify: `skills/analyze-wiki/SKILL.md:35-63,88-113,151-156`

**Interfaces:**
- Consumes: Task 1 manifest layout (`.antigravity-plugin/plugin.json` with `skills/` and `scripts/` at plugin root); Task 2 `credentials.py` support for `.agents/mcp_config.json` and `~/.gemini/config/mcp_config.json`.
- Produces: Antigravity-compatible `analyze-jira-ticket` and `analyze-wiki` skills preserving Claude Code, Codex, and Grok behavior.

- [ ] **Step 1: Update `skills/analyze-jira-ticket/SKILL.md`**

Apply all 5 changes from Spec Sections 2–5, keeping concise English matching the existing skill style:
1. **Step 1 (Subagent dispatch + main-context ban):**
   - Keep `Task` (`subagent_type: "general-purpose"`) for Claude Code / other harnesses; add Antigravity dispatch rule right below it: use `invoke_subagent` with `TypeName: "self"`, `Role: "Jira Ticket Reader"`, and the filled `Prompt`, then stop calling tools without polling and wait for its reply.
   - Broaden the **CRITICAL** main-context ban so it covers all harness forms of `mcp-atlassian` tools — including Antigravity's `call_mcp_tool` with `ServerName: "mcp-atlassian"` (and eager `mcp-atlassian` tools).
2. **Subagent Prompt Template preamble (path resolution note):**
   - Right after `Replace {TICKET_KEY} with the actual issue key from the argument.`, instruct the parent agent: if `${CLAUDE_PLUGIN_ROOT}` in Step 4 was not pre-expanded by the harness (as in Antigravity, Codex, or Grok), resolve `<plugin_root>` as two levels up (`../..`) from this skill's `SKILL.md` path (listed in `<skills>`) and substitute that literal absolute path before dispatching the subagent.
3. **Subagent stop rule & MCP tool mapping (lines 43–45):**
   - Add `Antigravity: no # mcp-atlassian server listed in <mcp_servers>` to the unavailability check.
   - Add `~/.gemini/config/mcp_config.json` and `.agents/mcp_config.json` to the forbidden config-reading list alongside `.mcp.json` and `~/.claude.json`.
   - Add Antigravity to the tool-name mapping sentence: for Lazy tools (default), read the tool's JSON schema in `<appDataDir>/mcp/mcp-atlassian/<tool>.json` and call `call_mcp_tool` with `ServerName: "mcp-atlassian"`, `ToolName: "<tool>"` (bare name after `mcp__mcp-atlassian__`), and `Arguments`; for Eager tools listed under `Eager:`, call the declared tool directly.
4. **Step 4 (Attachments):**
   - Keep `python3 "${CLAUDE_PLUGIN_ROOT}/scripts/atlassian-attachments.py" jira {TICKET_KEY}` verbatim so Claude Code still pre-expands it.
   - Replace the assumption that the path is *always* pre-expanded with the two-branch explanation (pre-expanded by Claude Code vs substituted by the parent from `<skills>` path; still pass the resolved literal absolute path to shell unchanged, never a shell variable).
   - Add Antigravity terminal-sandbox rule: inside the standard sandbox the script has no network and no access to `~/.gemini/config/mcp_config.json`; if the sandboxed run fails for either reason, retry the same command outside the sandbox (`BypassSandbox: true` via normal approval prompt) rather than giving up, reading config files manually, or falling back to MCP attachment tools.
   - Broaden `NEVER call mcp__mcp-atlassian__jira_download_attachments` to cover every harness form (including `call_mcp_tool` with `ServerName: "mcp-atlassian"`, `ToolName: "jira_download_attachments"`).
5. **Example & Important Notes:**
   - Update the `Important Notes` bullet so MCP access is described for `mcp-atlassian` across harnesses (not Claude-prefix-only).

- [ ] **Step 2: Update `skills/analyze-wiki/SKILL.md`**

Apply the exact symmetric 5 changes to `skills/analyze-wiki/SKILL.md`:
1. Step 1: add `invoke_subagent` (`TypeName: "self"`, `Role: "Confluence Page Reader"`, no polling) and broaden the **CRITICAL** main-context ban to include `call_mcp_tool` (`ServerName: "mcp-atlassian"`) / eager tools.
2. Subagent Prompt Template preamble: parent resolves `${CLAUDE_PLUGIN_ROOT}` (`../..` from `SKILL.md` in `<skills>`) if not pre-expanded by the harness and substitutes the literal absolute path before dispatching.
3. Stop rule & tool mapping: add `Antigravity: no # mcp-atlassian server listed in <mcp_servers>`, add `~/.gemini/config/mcp_config.json` and `.agents/mcp_config.json` to forbidden token sources, and add Antigravity Lazy (`call_mcp_tool`) + Eager mapping.
4. Step 5 (Attachments): keep `python3 "${CLAUDE_PLUGIN_ROOT}/scripts/atlassian-attachments.py" wiki PAGE_ID`, update the path note to the two-branch rule, add the Antigravity sandbox retry rule (`BypassSandbox: true`), and broaden the NEVER-call ban on `confluence_download_attachment` / `confluence_download_content_attachments` to all harness forms including `call_mcp_tool`.
5. Important Notes: generalize the `mcp-atlassian` tools bullet across harnesses.

- [ ] **Step 3: Verify invariants across both analysis skills and run `agy plugin validate`**

Run:
```bash
python3 -c '
from pathlib import Path
for name in ("analyze-jira-ticket", "analyze-wiki"):
    text = Path(f"skills/{name}/SKILL.md").read_text(encoding="utf-8")
    for token in (
        "mcp__mcp-atlassian__",
        "mcp__mcp_atlassian__",
        "mcp-atlassian__",
        "call_mcp_tool",
        "# mcp-atlassian",
        "invoke_subagent",
        "\"self\"",
        "${CLAUDE_PLUGIN_ROOT}/scripts/atlassian-attachments.py",
        ".gemini/config/mcp_config.json",
        ".agents/mcp_config.json",
        "BypassSandbox",
    ):
        assert token in text, f"{name}: missing {token}"
print("OK: analysis skills invariants passed")
'
```
And run: `agy plugin validate --strict .`
Expected: `OK: analysis skills invariants passed` and `agy plugin validate --strict .` exits 0.

- [ ] **Step 4: Commit**

```bash
git add skills/analyze-jira-ticket/SKILL.md skills/analyze-wiki/SKILL.md
git commit -m "feat: adapt analyze-jira-ticket and analyze-wiki for Antigravity"
```

---

### Task 4: Antigravity Support in Investigation Skills (`investigate-bug` & `investigate-feature`)

**Files:**
- Modify: `skills/investigate-bug/SKILL.md:99-155`
- Modify: `skills/investigate-bug/references/scout-prompts.md:89-101`
- Modify: `skills/investigate-feature/SKILL.md:110-206`
- Modify: `skills/investigate-feature/references/scout-prompts.md:149-170`

**Interfaces:**
- Consumes: Task 1 manifest layout; Task 2 `credentials.py` Antigravity config support.
- Produces: Antigravity-compatible `investigate-bug` and `investigate-feature` skills and scout prompt templates, keeping Claude Code, Codex, and Grok intact.

- [ ] **Step 1: Update `skills/investigate-bug/SKILL.md` and `skills/investigate-bug/references/scout-prompts.md`**

In `skills/investigate-bug/SKILL.md`:
1. **Scout-prompts path (`${CLAUDE_SKILL_DIR}`):** keep `Read ${CLAUDE_SKILL_DIR}/references/scout-prompts.md`, and add: if `${CLAUDE_SKILL_DIR}` was not pre-expanded by the harness, read `references/scout-prompts.md` inside this skill's `SKILL.md` directory (from `<skills>`).
2. **Subagent dispatch (Recon, Synthesis narrow scouts, Falsification):**
   - Keep `subagent_type: "general-purpose"` for Claude Code / other harnesses; add Antigravity dispatch rule: call `invoke_subagent` with `TypeName: "self"` and distinct `Role` names (e.g. `"Code Scout"`, `"History Scout"`, `"Falsifier - Data Flow"`), all in one turn for parallel execution, then end the turn without polling so the system delivers replies.
   - Rationale (keep accurate — **never** say `research` lacks MCP or shell): `self` clones the parent's full toolset uniformly across Antigravity CLI and App and lets `Neighbour` scouts request out-of-workspace read approval when needed; read-only discipline rests on every template's `READ-ONLY` block, just like `general-purpose`.
3. **Neighbour workspace boundary note (Recon):** add a concise note that in Antigravity, subagents inherit the parent's workspace folders, so sibling repos outside the workspace require adding them to the project (`--add-dir` / `/add-dir` in CLI; project folders in App) or user approval; any repo that stays inaccessible is reported under `What is missing` instead of scanning broadly.
4. **Atlassian scout skip rule (Recon):** add `Antigravity: no # mcp-atlassian server listed in <mcp_servers>` alongside Claude Code, Codex, and Grok.
5. **Ticket attachments (Recon):**
   - Keep `python3 "${CLAUDE_PLUGIN_ROOT}/scripts/atlassian-attachments.py" jira <KEY>`.
   - Update path note to the two-branch rule (pre-expanded by Claude Code vs resolved by the agent as `../..` from this skill's `SKILL.md` in `<skills>`, passed verbatim into the command without shell variables).
   - Add Antigravity sandbox retry rule (`BypassSandbox: true` via normal approval prompt when blocked by network or `~/.gemini/config/mcp_config.json` access; never fall back to MCP attachment-download tools in any harness form, including `call_mcp_tool`).

In `skills/investigate-bug/references/scout-prompts.md` (`## Atlassian scout`):
- Add `Antigravity: no # mcp-atlassian server listed in <mcp_servers>` to the stop rule.
- Add Antigravity tool-call mapping right after Codex/Grok: for Lazy tools (default), read `<appDataDir>/mcp/mcp-atlassian/<tool>.json` and call `call_mcp_tool` with `ServerName: "mcp-atlassian"`, `ToolName: "<tool>"`, and `Arguments`; for Eager tools listed under `Eager:`, call the declared tool directly.

- [ ] **Step 2: Update `skills/investigate-feature/SKILL.md` and `skills/investigate-feature/references/scout-prompts.md`**

Apply the exact symmetric changes to `skills/investigate-feature/SKILL.md` and `skills/investigate-feature/references/scout-prompts.md`:
1. `SKILL.md` (`Recon`, `Synthesis`, `Strength check`):
   - `${CLAUDE_SKILL_DIR}/references/scout-prompts.md` fallback from `<skills>` path.
   - Antigravity dispatch rule: parallel `invoke_subagent` calls in one turn with `TypeName: "self"` and distinct `Role` names (scouts and challengers), ending the turn without polling; accurate `self` rationale (CLI/App parity + out-of-workspace approval; prompt-enforced `READ-ONLY`).
   - Neighbour workspace boundary note (`--add-dir` / `/add-dir` in CLI, project folders in App; report inaccessible repos under `Constraints and risks`).
   - Atlassian scout skip rule: add `Antigravity: no # mcp-atlassian server listed in <mcp_servers>`.
   - Ticket attachments: keep `python3 "${CLAUDE_PLUGIN_ROOT}/scripts/atlassian-attachments.py" jira <KEY>`, two-branch path resolution, Antigravity sandbox retry (`BypassSandbox: true`), and broaden the `jira_download_attachments` ban to all harness forms including `call_mcp_tool`.
2. `references/scout-prompts.md` (`## Atlassian scout`):
   - Add Antigravity to the stop rule and Lazy (`call_mcp_tool`) + Eager tool-call mapping.

- [ ] **Step 3: Verify invariants across all 4 investigation files and run `agy plugin validate`**

Run:
```bash
python3 -c '
from pathlib import Path
for name in ("investigate-bug", "investigate-feature"):
    skill = Path(f"skills/{name}/SKILL.md").read_text(encoding="utf-8")
    for token in (
        "mcp__mcp-atlassian__",
        "mcp__mcp_atlassian__",
        "mcp-atlassian__",
        "# mcp-atlassian",
        "call_mcp_tool",
        "invoke_subagent",
        "\"self\"",
        "${CLAUDE_SKILL_DIR}/references/scout-prompts.md",
        "${CLAUDE_PLUGIN_ROOT}/scripts/atlassian-attachments.py",
        "BypassSandbox",
        "--add-dir",
    ):
        assert token in skill, f"{name}/SKILL.md: missing {token}"
    lower = skill.lower()
    assert "research has no" not in lower and "research lacks" not in lower, f"{name}: false research claim"

    prompts = Path(f"skills/{name}/references/scout-prompts.md").read_text(encoding="utf-8")
    for token in (
        "mcp__mcp-atlassian__",
        "mcp__mcp_atlassian__",
        "mcp-atlassian__",
        "# mcp-atlassian",
        "call_mcp_tool",
    ):
        assert token in prompts, f"{name}/scout-prompts.md: missing {token}"
print("OK: investigation skills invariants passed")
'
```
And run: `agy plugin validate --strict .`
Expected: `OK: investigation skills invariants passed` and `agy plugin validate --strict .` exits 0.

- [ ] **Step 4: Commit**

```bash
git add skills/investigate-bug/SKILL.md skills/investigate-bug/references/scout-prompts.md skills/investigate-feature/SKILL.md skills/investigate-feature/references/scout-prompts.md
git commit -m "feat: adapt investigate-bug and investigate-feature for Antigravity"
```

---

### Task 5: Documentation (`README.md`, `CHANGELOG.md`) and End-to-End Antigravity Verification

**Files:**
- Modify: `README.md:8-12,72-116`
- Modify: `CHANGELOG.md:1-6`

**Interfaces:**
- Consumes: Tasks 1–4 (`.antigravity-plugin/plugin.json`, `credentials.py`, all 4 skills and 2 scout-prompt files).
- Produces: updated user documentation and verified end-to-end plugin installation + credential resolution in Antigravity.

- [ ] **Step 1: Update `README.md`**

Apply all 4 doc updates from Spec Section 6 (concise English, matching existing README prose):
1. **Features (line 10):** note that `/atlassian-scout:<skill>` namespacing applies to Claude Code and Antigravity.
2. **Attachments (lines 72–80):** update the MCP config list to include `.agents/mcp_config.json` (walking up from cwd) and `~/.gemini/config/mcp_config.json`, explain that under Antigravity (`ANTIGRAVITY_AGENT`) Antigravity configs are searched before Claude's (while outside Antigravity the Claude chain stays first with Antigravity as fallback) and entries with `"disabled": true` are skipped, and note that with Antigravity's terminal sandbox enabled the script asks to run outside the sandbox to reach the network and `~/.gemini/config/mcp_config.json`.
3. **Install (lines 81–92):** add Antigravity CLI and App instructions:
   - CLI: `agy plugin install https://github.com/zinin/atlassian-scout` (or local directory `agy plugin install ./atlassian-scout`).
   - App: plugins installed via `agy` sync automatically to Antigravity App (`Customizations > Installed`), or place the plugin directory in `~/.gemini/config/plugins/atlassian-scout` (global) / `.agents/plugins/atlassian-scout` (workspace).
   - MCP setup: `agy mcp add mcp-atlassian ...` or declare `"mcp-atlassian"` in `~/.gemini/config/mcp_config.json` / `.agents/mcp_config.json` (with `enabledTools` / `disabledTools` or read-only tokens).
4. **Dependencies (lines 93–116):** mention Antigravity's MCP tool handling (lazy `call_mcp_tool` / eager under `# mcp-atlassian`) alongside Claude Code's prefix, and add a short note on neighbour repository access under Antigravity (`--add-dir` / `/add-dir` in CLI, project folders in App).

- [ ] **Step 2: Update `CHANGELOG.md`**

Insert `## [Unreleased]` above `## [0.6.0] - 2026-09-27` with concise `### Added` / `### Changed` bullets covering:
- Antigravity CLI and Antigravity App plugin manifest (`.antigravity-plugin/plugin.json`).
- Antigravity support across all four skills and scout templates (lazy/eager `mcp-atlassian` calls, `invoke_subagent(TypeName="self")`, `${CLAUDE_PLUGIN_ROOT}` / `${CLAUDE_SKILL_DIR}` fallback path resolution, terminal sandbox and neighbour workspace guidance).
- `scripts/atlassian-attachments.py` credential lookup in `.agents/mcp_config.json` and `~/.gemini/config/mcp_config.json` with `ANTIGRAVITY_AGENT`-aware chain precedence and `"disabled": true` skipping.

- [ ] **Step 3: Run full unit test suite and strict plugin validation**

Run: `PYTHONPATH=scripts python3 -m unittest discover -s tests -v`
Expected: exit 0, all tests pass.

Run: `agy plugin validate --strict .`
Expected: exit 0, 0 errors, 0 warnings.

- [ ] **Step 4: Smoke-test `--explain-auth` with temporary Antigravity `mcp_config.json` (no real tokens touched)**

Run:
```bash
python3 -c '
import json, os, subprocess, sys, tempfile
from pathlib import Path

with tempfile.TemporaryDirectory() as tmp:
    root = Path(tmp)
    home = root / "home"
    (home / ".gemini" / "config").mkdir(parents=True)
    (home / ".gemini" / "config" / "mcp_config.json").write_text(json.dumps({
        "mcpServers": {
            "mcp-atlassian": {
                "env": {
                    "JIRA_URL": "http://127.0.0.1:1/agy",
                    "JIRA_PERSONAL_TOKEN": "SMOKE_SECRET_AGY"
                }
            }
        }
    }))
    (home / ".claude.json").write_text(json.dumps({
        "mcpServers": {
            "mcp-atlassian": {
                "env": {
                    "JIRA_URL": "http://127.0.0.1:1/claude",
                    "JIRA_PERSONAL_TOKEN": "SMOKE_SECRET_CLAUDE"
                }
            }
        }
    }))
    script = str(Path("scripts/atlassian-attachments.py").resolve())
    for agy_flag, expected_url, expected_cfg in [
        ("1", "http://127.0.0.1:1/agy", ".gemini/config/mcp_config.json"),
        ("", "http://127.0.0.1:1/claude", ".claude.json"),
    ]:
        env = {"PATH": os.environ.get("PATH", ""), "HOME": str(home)}
        if agy_flag:
            env["ANTIGRAVITY_AGENT"] = agy_flag
        res = subprocess.run(
            [sys.executable, script, "jira", "PROJ-1", "--explain-auth"],
            cwd=str(root), env=env, capture_output=True, text=True, timeout=15
        )
        out = res.stdout + res.stderr
        assert expected_url in out, f"flag={agy_flag!r}: expected {expected_url} in {out!r}"
        assert expected_cfg in out, f"flag={agy_flag!r}: expected {expected_cfg} in {out!r}"
        assert "SMOKE_SECRET_AGY" not in out and "SMOKE_SECRET_CLAUDE" not in out, f"token leaked: {out!r}"
print("OK: --explain-auth smoke passed")
'
```
Expected: `OK: --explain-auth smoke passed` (connection to `127.0.0.1:1` fails fast locally after printing the `auth:` line; no secret in output).

- [ ] **Step 5: Smoke-test local installation in `agy` and restore clean local state**

Check `agy plugin list --json` first to see whether `atlassian-scout` is already installed.
If not already installed:
- Run: `agy plugin install /opt/github/zinin/atlassian-scout` (may require `BypassSandbox: true` since it writes to `~/.gemini/config/plugins/`).
- Run: `agy plugin list --json` — assert an entry with `"name": "atlassian-scout"`, `"enabled": true`, and all 4 skills (`analyze-jira-ticket`, `analyze-wiki`, `investigate-bug`, `investigate-feature`).
- Run: `agy plugin uninstall atlassian-scout` (restoring the user's local profile to its pre-smoke state; if the user wants it kept installed, note in the final report that they can run `agy plugin install .`).

- [ ] **Step 6: Commit documentation**

```bash
git add README.md CHANGELOG.md
git commit -m "docs: document Antigravity CLI and App support"
```
