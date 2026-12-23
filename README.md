# claude-config

Personal Claude Code configuration, versioned so it stays consistent
across machines.

Currently tracks:

- `CLAUDE.md` — global instructions installed at `~/.claude/CLAUDE.md`
  (and `~/.codex/AGENTS.md` if Codex is installed).
- `commands/*.md` — Claude slash commands installed at
  `~/.claude/commands/<name>.md`. Each file becomes a `/<name>`
  slash command.
- `skills/<name>/` — Claude skills (a `SKILL.md` plus its scripts),
  each symlinked to `~/.claude/skills/<name>`. Skills not in this repo
  are left alone; an existing skill of the same name is moved to
  `~/.claude/skills.bak.<timestamp>/<name>` first. A link into this
  repo at a skill or command it no longer has is deleted.
  `benchmark-checklist`, `blast-radius`, `correct`, `hillclimb`,
  `trace-forensics`, `statechart`, the two
  `*-formal-verification-skill` skills and the three `principle-*`
  skills are adapted from [pstack](https://github.com/cursor/plugins/tree/41e400932eca14f289e7db717a70455256b6d388/pstack)
  (MIT, `third_party/pstack/LICENSE`); `statechart` runs on Node
  22.18+, Bun or Deno, with `TLA2TOOLS`/`JAVA` set or mise on PATH.
- `caucus/settings.toml` — global caucus settings, symlinked to
  `~/.caucus/settings.toml` when `caucus` is in PATH. caucus reads it
  only at startup.
- `cargo/config.toml` — cargo build profile for every project on the
  machine: dev builds without debug info or incremental compilation.
  `install.sh` adds an `include` of it (cargo 1.94 or later) as the first
  line of `~/.cargo/config.toml`, which stays a machine file for keys
  such as `[env]` paths. A key set in both takes the machine's value.
- `audit/` — long-form methodology notes kept with the config
  rather than inside any one project
  (`audit/port-translation-lessons.md`). Not symlinked anywhere.
- `hooks/` — executable hook scripts referenced by absolute path
  from `~/.claude/settings.json`. Not symlinked; the settings entry
  points directly at the in-repo file so updates land via `git pull`.
- `settings.partial.json` — repo-managed Claude Code settings keys.
  Not symlinked: `install.sh` **merges** these keys into the existing
  `~/.claude/settings.json` (jq), so machine-specific entries survive.
- `hooks.partial.json` — repo-managed hook registrations, merged into
  the same file but entry by entry rather than by the generic key
  merge, so hooks you registered yourself are never dropped. `{{REPO}}`
  in a command is replaced with this clone's absolute path at install
  time.
- `claude-json.partial.json` — repo-managed **global config** keys, for
  the options Claude Code accepts only in `~/.claude.json` and not in
  `settings.json`. Merged the same way, under Claude's own write lock.

## Before you run install.sh

This is one person's config, not a starter template. `install.sh` writes
to four files outside the repo — `~/.claude/CLAUDE.md` (replaced by a
symlink to this repo), `~/.claude/settings.json`, `~/.claude.json` and
`~/.cargo/config.toml` — and the settings it merges deliberately loosen
Claude Code's defaults:

- `permissions.defaultMode: "auto"` and
  `skipDangerousModePermissionPrompt: true` — fewer permission prompts,
  and no confirmation prompt when starting with
  `--dangerously-skip-permissions`;
- `permissions.allow` runs `git add`, `git commit`, `git push`,
  `cargo check` and `cargo generate-lockfile` without asking. It is
  added to your allowlist, and the entries you had stay;
- `attribution` blanks the commit and PR trailers;
- `CLAUDE.md` is a strict working contract — mandated report format,
  banned phrases, English/Korean only — and it applies to every project
  on the machine, not just this one.

Read `settings.partial.json` and `CLAUDE.md` first and drop what you do
not want. Every file is copied to `<file>.bak.<timestamp>` before a
change (`.1`, `.2`, … appended if a run in the same second took that
name), so a run is recoverable; note that after install, edits to
`~/.claude/CLAUDE.md` land in this repo through the symlink.

## Install on a new machine

```sh
git clone <this-repo-url> ~/codes/claude-config
cd ~/codes/claude-config
./install.sh
```

`install.sh` symlinks `~/.claude/CLAUDE.md` to this repo's copy. Any
existing `~/.claude/CLAUDE.md` is moved aside to
`~/.claude/CLAUDE.md.bak.<timestamp>` first — never overwritten in
place.

After install, edits in either location go through this repo because
of the symlink. Commit and push from `~/codes/claude-config` to
share across machines.

## Update workflow

```sh
cd ~/codes/claude-config
git pull          # fetch updates from other machines
$EDITOR CLAUDE.md
git commit -am "..."
git push
```

On other machines: `git pull` and the symlink picks up the new
content immediately — no reinstall.

## Why a symlink instead of a copy

A copy means every edit needs a manual sync step (edit → copy →
commit). With a symlink, `~/.claude/CLAUDE.md` *is* the repo file,
so any edit Claude Code or you make goes through git directly.

## Settings merge

`~/.claude/settings.json` is **not** symlinked, because it mixes
repo-portable keys with machine-specific ones (tool paths, plugins,
external hook commands). Instead, `install.sh` merges
`settings.partial.json` into it with jq, objects key by key:

- repo keys win a scalar conflict (re-running enforces them);
- an array keeps your entries in order and appends the repo's missing
  ones, so a merge never removes an entry you had;
- every other key in the user's file is preserved;
- the file is backed up to `settings.json.bak.<timestamp>` before any
  change, and only when the merge actually changes something;
- if `jq` is missing or the existing file is invalid JSON, the merge is
  skipped and the file is left untouched.

To add a setting to the repo-managed set, edit `settings.partial.json`
and re-run `./install.sh` (or `git pull` on other machines and re-run).
Currently managed: `permissions.defaultMode`, `permissions.allow`,
`enabledPlugins`, `effortLevel`, `autoUpdatesChannel`,
`skipDangerousModePermissionPrompt`, `disableRemoteControl`,
`autoCompactEnabled`, `autoCompactWindow`, `attribution` (empty `commit`/`pr` strings hide the
Co-authored-by / "Generated with Claude Code" trailers on commits and
PRs).

`permissions.allow` is an array, so the repo's entries are added to the
machine-local ones. The flip side: an entry deleted from the repo stays
on every machine that installed it until removed there by hand.
`enabledPlugins` is an object, so it merges: repo plugins are added and
machine-local plugins are kept.

On a machine with `~/work`, `install.sh` also sets
`env.CLAUDE_CODE_TMPDIR` to `~/work/.claude-tmp` (created 0700). That
directory holds Claude Code's temp dir and session scratchpads, where
build output lands, so they stay off `/tmp`. The key is not in
`settings.partial.json` because the path differs per machine.

`hooks` is not in this file: after a moved clone, the array merge would
keep a hook's old path beside the new one. See [Hook merge](#hook-merge).

## Global config merge

Some Claude Code options are **not** settings.json keys. They live in the
global config at `~/.claude.json` (top level), the file `/config` writes
to. Internally the CLI keeps two lists: `GLOBAL_CONFIG_KEYS` (everything
storable there) and a 16-key subset that `settings.json` is allowed to
override. A key in the first list but not the second can *only* be set in
`~/.claude.json` — putting it in `settings.json` silently does nothing.

`claude-json.partial.json` holds those keys, and `install.sh` merges it
into `~/.claude.json` with the same merge and backup dance
as settings.json, plus three extra guards, because that file also holds
auth, onboarding and per-project state:

- **never created** — if `~/.claude.json` is missing, the merge is
  skipped (run `claude` once first) rather than writing a stub;
- **locked** — `install.sh` takes Claude's own mutex first. The CLI locks
  the file with `proper-lockfile`, which is `mkdir("~/.claude.json.lock")`;
  `mkdir` in the script reproduces that atomically, so EEXIST means a
  session is mid-write and the merge is skipped instead of racing it. The
  lock is released via `trap ... EXIT`, and Claude treats any lock older
  than 10s as stale anyway;
- **atomic** — the temp file is created beside the target so the final
  `mv` is a same-filesystem rename.

Currently managed:

| Key | Effect |
|---|---|
| `leftArrowOpensAgents: false` | Stops `←` on an empty prompt from backgrounding the conversation and opening the agents/FleetView list. Default is on; `esc` returns, but the switch is involuntary. Equivalent to `/config` → "← opens agents" → off. |

A running session caches the global config in-process, so the change
takes effect in **newly started sessions**; sessions already open keep the
old behaviour until restarted.

## Adding more files later

Likely future additions, not included yet:

- `keybindings.json`
- `agents/*.md` (subagent definitions)

## Hooks

| Hook | Event | Managed | Purpose |
|---|---|---|---|
| [`hooks/rg-replace-guard.sh`](hooks/rg-replace-guard.sh) | `PreToolUse(Bash)` | yes | Block `rg` invocations that would silently rewrite output through `-r`/`--replace` — a short-flag bundle where `r` is not last (`-rn` parses as `--replace=n`), or an unquoted replacement value. Intentional quoted use passes. |
| [`hooks/no-deferral-guard.py`](hooks/no-deferral-guard.py) | `Stop` | no | Block the response if the last assistant turn defers a discovered defect with phrases like `scope 밖`, `별도 PR`, `out of scope`, `separate PR` and lacks an `UNFIXED:` block. Forces the model to either fix the defect now or properly classify it. Escape hatch: include `[allow-defer]` in your message to pass through. |

Multiple commands under the same `matcher` run together; if any exits
with code 2, Claude is forced to continue with the hook's stderr
reinjected as a new user message.

### Hook merge

A hook marked *managed* above lives in `hooks.partial.json` and is
installed by `install.sh`. Add one there, with `{{REPO}}` standing in
for the clone path:

```json
{
  "Stop": [
    {
      "matcher": "",
      "hooks": [
        { "type": "command", "command": "{{REPO}}/hooks/no-deferral-guard.py" }
      ]
    }
  ]
}
```

The merge is not the settings array merge, which would keep the old
path beside the new one after a moved clone. Instead `install.sh` owns exactly
the entries whose command basename appears in `hooks.partial.json`: it
drops those (which is how a re-run from a moved clone rewrites the path
instead of duplicating the entry), then re-adds them, appending to the
group with the same `matcher` if one exists. Every other entry in your
`hooks` is left alone.

The consequence of that ownership rule: a managed hook script is placed
where `hooks.partial.json` says, so registering it yourself under a
different event or path will be undone on the next install. An unmanaged
hook — `no-deferral-guard.py` today — is yours to register in
`~/.claude/settings.json` by hand and `install.sh` never touches it.
