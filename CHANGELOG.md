# Changelog

## v0.1.29

Updated dependencies.

## v0.1.28

Updated dependencies.

## v0.1.27

Updated dependencies.

## v0.1.26

Updated dependencies.

## v0.1.25

Updated dependencies.

## v0.1.24

- `safe-bash` confined allowlist entries (`<cmd> <base>/*`) no longer re-prompt when the command includes flag-value arguments (e.g. `-name README*`, `-type f`, `-maxdepth 2`) or redirect specs (e.g. `2>/dev/null`, `>>/tmp/out.log`). Previously these tokens were resolved as cwd-relative paths and failed the containment check whenever cwd was outside the base directory (e.g. `find /opt/homebrew/Cellar/kern -name 'README*' 2>/dev/null` against pattern `find /opt/homebrew/Cellar/*` always prompted). Path arguments that genuinely escape the base are still blocked.

## v0.1.23

- `safe-bash` approval prompt title is now truncated to the terminal width inside the TUI render callback (using the authoritative `width` parameter), preventing a TUI crash when a long command pushed the rendered line past the terminal width
- `safe-bash` "Allow always…" editor: cancelling (empty submit or Esc) now returns to the option select instead of blocking the command; an invalid pattern also loops back rather than blocking

## v0.1.22

- `safe-bash` line-continuation (`&&\` + newline) is now handled correctly: the backslash+newline is discarded when splitting into approval segments, so the second command is shown cleanly (e.g. `kubectl logs …`) instead of with a leading `\` prefix. The raw command passed to the shell is unaffected.
- `safe-bash` approval prompt redesigned: notes are now inline. Pressing Tab on "Allow once" or "Deny" transforms the option into `"Allow once, "` / `"Deny, "` and lets the user type a note directly on that line. Enter confirms with the note; Esc returns to the option list. The two-step select → separate input dialog is gone.

## v0.1.21

- `safe-bash` now detects compound shell commands (`for`, `while`, `until`, `if`, `case`, `select`, `function`) and presents them as a single approval prompt rather than splitting them into meaningless fragments (`do`, `done`, `then`, `fi`, etc.). Simple `&&` / `||` / `;` / `|` chains without control-flow keywords are still split into per-command prompts as before.

## v0.1.20

- `safe-bash` approval prompts now accept an optional comment: "Allow once" shows a follow-up input where the user can leave a note for the agent (e.g. "use git status instead next time"); the note is appended to the bash tool result so the agent sees it in the same turn. "Deny" shows a similar input whose text is appended to the block reason. "Allow always" is unchanged. Pressing Esc or submitting empty skips the comment.

## v0.1.19

- Add `.pre-commit-config.yaml` with local hooks mirroring CI (biome, tsc, bun test) so formatting and type errors are caught before push

## v0.1.18

- `safe-bash` heredoc commands (`<< 'EOF'` … `EOF`, any delimiter) are now treated as a single segment instead of being split line-by-line, so multiline heredocs no longer trigger a separate approval prompt per line
- `safe-bash` fd-redirects (`2>&1`, `>&2`, `cmd &>/dev/null`, `cmd &>>log`) are no longer split on the `&` character; only bare background operators (`cmd &`, `cmd & cmd2`) still split
- `safe-bash` pure shell variable assignments (`SCRIPTS=/path/to/scripts`) are auto-approved without a prompt — nothing executes, and the command that uses the variable still gets its own prompt; assignments with command substitution (`VAR=$(…)`) are still prompted
- `safe-bash` "Allow always" editor title now shows the original command being allowed, so it remains visible while editing the allowlist pattern
- `templates/PI.md` adds a Shell rule: always write paths as `/abs`, `./rel`, or `~/home` — never via `$VAR/cmd` which the approval system cannot see through

## v0.1.17

- `safe-bash` allowlist entries of the form `<cmd> <base>/*` (e.g. `cat ./*`, `find ~/code/*`, `tail /var/log/*`) now confine the command to the `<base>` directory subtree by resolving each path argument and checking containment, instead of a naive glob. Closes a confinement bypass (`cat ./../../../etc/passwd` matched `cat ./*`) and stops re-prompting on bare relative names (`cat README.md`) and flags before the path (`cat -n README.md`)

## v0.1.16

- Fix `safe-bash` allow-always re-prompting: a trailing `*` pattern (e.g. `ls *`, `git status *`) now also matches the bare command with no args, so a single grant covers both `ls` and `ls -la`. Previously the bare form never matched and kept prompting. `suggestPattern` now always emits `<cmd> *`

## v0.1.15

- Improve `fetch_url` description and prompt snippet: clarify it should be preferred over `curl`/bash for any HTTPS URL, including probing URL availability and surfacing HTTP error status codes

## v0.1.14

- Fix `safe-bash` crash (`undefined is not an object (evaluating '…blocklist.some')`) when `bashSafety` in settings is partial (e.g. only `allowlist` set): `loadRules` now merges per-field defaults instead of falling back only when the whole object is absent

## v0.1.13

- Fix cwd normalization in `safe-bash`: paths under the working directory are rewritten to `./…` before allowlist checks, so patterns like `ls ./*` match across subdirectories
- Fix `~/`-prefixed paths also normalized to `./` when under cwd

## v0.1.12

- Add `/clear` command to `claude-compat` extension: starts a fresh session, discarding all conversation history and context. Mirrors `/clear` in Claude Code.

## v0.1.11

- Rename "Allow always" to "Allow always…" in bash approval prompt to signal a follow-up editor step
- Fix quote-aware `splitSegments`: `|`/`&&`/`||`/`;` inside single or double quotes no longer split into separate segments; unmatched quotes block the command rather than risking hidden segment injection
- Normalize absolute home paths (`/home/<user>/`, `/Users/<user>/`, `$HOME/`) to `~/` before allowlist checks and prompt display, so allowlist patterns are username-independent

## v0.1.10

- Honour `ANTHROPIC_MODEL` env var: inject `--model <value>` unless `--model` already passed on the CLI. Fixes "invalid model identifier" when using Bedrock with a non-default region prefix (e.g. `eu.anthropic.*`).

## v0.1.9

- Fix Bedrock crash after prompt authentication: statically import `bedrock-provider` so bun bundles it (was missing from compiled binary, causing `Cannot find module './amazon-bedrock.js'`)

## v0.1.8

- Suppress skill conflict warnings: skip plugin skills dirs whose skill names are already claimed by user or project skills

## v0.1.7

- Suppress "skill path does not exist" warnings for Claude Code plugins that don't ship a `skills/` directory

## v0.1.6

- Fix `kern v0.0.0` in UI: pass `VERSION` env to Package step so `package.json` in tarball gets the correct version
- Suppress pi.dev update nag in Homebrew install (`PI_SKIP_VERSION_CHECK=1` in wrapper script)

## v0.1.5

- Fix extension conflict errors when pi is installed in parallel: kern now always uses `~/.kern/agent` (no fallback to `~/.pi/agent`). Set `KERN_CODING_AGENT_DIR` to override.

## v0.1.4

- `bun run build` compiles to `dist/` with all runtime assets staged
- `bun run verify` smoke-tests the local binary before tagging
- Add `*.bun-build` and `dist/` to `.gitignore`

## v0.1.3

- UI shows `kern` instead of `π / pi` (via `piConfig.name` in package.json)
- Config dir defaults to `~/.kern/agent`; falls back to `~/.pi/agent` if it exists (migration path), or `~/.claude/kern` if it exists

## v0.1.2

- Add `-v` as alias for `--version`
- Bundle `package.json` with correct version in release tarballs so pi's version fallback path also reports the correct version

## v0.1.1

Fix runtime crash on startup: bundle `theme/`, `assets/`, and `export-html/` directories alongside the binary in release tarballs, and install via a wrapper script that sets `PI_PACKAGE_DIR`.

## v0.1.0

Initial release. Includes the following extensions:

- `safe-bash` — blocklist/allowlist bash safety; per-segment approval with Allow once / Allow always / Deny; command substitution (`$(`, backticks, `<(`, `>(`) always prompts regardless of allowlist
- `claude-compat` — injects `~/.pi/PI.md` and project `.pi/PI.md` / `.claude/CLAUDE.md` into the system prompt; exposes Claude Code skill directories to Pi
- `model-router` — explicit → Ollama classifier → light fallback precedence; human-pin detection; `/ollama` command; decisions traced to `~/.pi/model-decisions.jsonl`
- `fetch-url` — HTTPS-only `fetch_url` tool with SSRF protection (blocklist + DNS pre-resolution), redirect re-validation, 2 MB body limit
- `context-manager` — logs compaction events to `~/.pi/compaction.jsonl`
- `mcp-integration` — auto-discovers tools from MCP servers in `~/.pi/mcp.json`
- `task` — subagent delegation with `ask-caller` question escalation, permission forwarding to the human, `timeout_ms` per run segment, token accounting, live status widget
