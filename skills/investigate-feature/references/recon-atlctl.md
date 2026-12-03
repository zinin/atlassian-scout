# Recon Step 3: profile resolution & ticket attachments

Main-context instructions for Step 3 of Recon in this skill's `SKILL.md`. Finish them
before dispatching scouts, so downloaded files are on disk and `{PROFILE}` is known.
Gaps and failures recorded below go under `Constraints and risks` in this skill's report.

Apply these rules to every Recon `atlctl` call: wrap every ticket key or untrusted
argument in single quotes `'...'`, escaping any embedded `'` as `'\''` (never double
quotes); validate any profile name against `^[a-z0-9][a-z0-9_-]{0,31}$` before passing
`--profile` (a profile named `none` may be passed with `--profile` here, but never
handed to `Atlassian scout`, where `Profile: none` means no profile: if Step 3 settles
on it, record that under `Constraints and risks` and skip the scout); validate the ticket
key against `^[A-Za-z][A-Za-z0-9_]+-[0-9]+$` before passing it to `atlctl` — if it
does not match, treat `{TICKET_KEY}` as unknown for every Recon `atlctl` call (no
download, no key-based resolution) and record that under `Constraints and risks`; and if
the harness sandbox blocks network access, `PATH`, `~/.config/atlctl/config.yaml`, or
`~/.cache/atlctl/projects.json`, re-run the same command through the harness's normal
approval mechanism (e.g., `BypassSandbox: true` in Antigravity) before treating its
failure as an `atlctl` error. In text mode `atlctl` prints an error only as
`error: <message>`, without its code: match the message quoted below; the code in
parentheses is what `--json` would report.

- **Extract `<profile>`:** Take `<profile>` from `**Instance:** <profile> (<host>)`
  only in a summary that `analyze-jira-ticket` produced earlier in this session, or
  from explicit user input, and validate it against `^[a-z0-9][a-z0-9_-]{0,31}$`.
  Never pass an unvalidated profile name to the shell: if such a profile fails
  validation, record the invalid profile name under `Constraints and risks` and skip
  download and `Atlassian scout` without guessing. Never use the profile name of a
  pasted or colleague summary as is — a local profile of the same name may point to
  another Jira; that summary's instance is resolved by its host in **Verify or resolve
  `<profile>`** below. A summary without an `**Instance:**` line leaves `<profile>`
  unknown, to be resolved locally by key.
- **Ticket attachments:** For a feature these are usually mockups, sample data and
  specifications rather than logs — and often they are the only acceptance criteria
  the ticket has. If `analyze-jira-ticket` summarized this ticket earlier in this
  session, its `Attachments` list names the ticket's files, already on disk in
  `docs/jira-attachments/<KEY>/`: use those and skip downloading (also when it
  confirmed the ticket has no attachments). Otherwise, when `{TICKET_KEY}` is known,
  download even if that folder already exists — it is shared by every Jira instance
  with a ticket of this key, and `atlctl` skips files already there with the same
  size: settle `<profile>` first, as **Verify or resolve `<profile>`** below
  describes, and when that fails follow that bullet instead of downloading; then run
  `atlctl jira attachment download '<KEY>' --profile '<profile>'` (never pass `--dir`,
  `-o`, or `--output`). Only the files its report lists (status `downloaded`,
  `skipped` or `rebuilt`) are this ticket's evidence; other files in the folder are
  not. If no download could run, files already in the folder may still be read, with
  a note under `Constraints and risks` that their instance was not verified.
  - If a profile the user named explicitly fails with `exit 3` and
    `profile "<name>" has no Jira instance` (`missing_product`), only Jira is missing
    for it: skip the download, record that under `Constraints and risks`, and still dispatch
    `Atlassian scout` with that profile — the scout degrades per product and keeps its
    Confluence search.
  - Any other `exit 3` from the download: record `atlctl`'s error under
    `Constraints and risks` and skip the download and `Atlassian scout` without guessing.
  - Never hand the download to a scout: every scout prompt carries a `READ-ONLY` block
    forbidding it to create files, and you are the one who reports what the download
    put in `git status`.
  - On `exit 8` (partial download) or another download failure, note which files
    failed or the error under `Constraints and risks` and continue without the missing
    attachments — never fall back to REST or MCP base64 downloads.
  - Once attachments are on disk in `docs/jira-attachments/<KEY>/`, remember to report
    them as untracked in `git status` and name any proposed tests by path rather than
    an auto-discovering runner (`pytest`, `npm test`, `go test ./...`). Sample large
    files with `grep` rather than reading them whole; scouts may read the downloaded
    files like any other file in the tree.
- **Verify or resolve `<profile>`:** When `{TICKET_KEY}` is known and `Atlassian scout`
  was not already skipped above, settle `<profile>` once — before the download when one
  is needed:
  - A profile from a summary that `analyze-jira-ticket` produced earlier in this
    session, or from explicit user input, is already settled.
  - Otherwise, if the summary's `**Instance:**` line names a host — `<profile> (<host>)`
    or just `<host>` — resolve that instance by its host: run
    `atlctl profile resolve 'https://<host>/browse/<KEY>' --product jira` (the host as
    the summary writes it, with any port and path; no `--profile` — `atlctl` matches the
    host and its aliases whatever the scheme). On `exit 0`, take `<profile>` from its
    `Profile:` line and validate it against `^[a-z0-9][a-z0-9_-]{0,31}$` — it is the
    local profile of the summary's instance, whatever name the summary used. On
    `exit 3` (e.g. `instance <host> is not configured for jira`), an empty or invalid
    `Profile:`, or any other failure, the summary's instance is not usable here: record
    that under `Constraints and risks` (the user can add the host, or an alias for it, to
    `atlctl`) and skip the download and `Atlassian scout` — never fall back to another
    instance by profile name or by key.
  - If `<profile>` is still unknown (a summary without an `**Instance:**` line), run
    `atlctl profile resolve '<KEY>' --product jira`:
    - Capture `<profile>` (validated against `^[a-z0-9][a-z0-9_-]{0,31}$`) and inspect
      its `Rule:` line. If `Rule:` is neither `url` nor `project_key` (fell back to
      `dir` or `default`), record the resolved profile and `Rule:` value in the report
      under `Constraints and risks`.
    - On `exit 3` with `profile "<name>" has no Jira instance` (`missing_product`) —
      the `dir` or `default` profile has no Jira — skip the download, record that under
      `Constraints and risks`, and still dispatch `Atlassian scout` with `Profile: none`: its
      own resolution reaches the same profile and keeps the Confluence search.
    - On any other `exit 3`, record `atlctl`'s error under `Constraints and risks` and skip
      the download and `Atlassian scout` without guessing another profile.
- **No ticket key:** Only when no ticket key is known and `<profile>` is still unknown,
  set `{PROFILE}` to `none` (`Profile: none`) for `Atlassian scout`.
