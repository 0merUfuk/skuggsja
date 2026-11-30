# skuggsja

**Release:** [v0.3.2](https://github.com/0merUfuk/skuggsja/releases/tag/v0.3.2) is available for macOS, Linux and Windows. See [verification](VERIFICATION.md) for platform and data coverage.

**A local-first Rewind for your AI coding agents.**

`skuggsja` (from Old Norse *skuggsjá*, “mirror”) reads the histories already stored by Claude Code, Codex, Hermes Agent, Cursor, GitHub Copilot, Grok, Antigravity, Gemini CLI, Continue, Cline, Roo Code, and Aider, reduces them to privacy-safe aggregates, and opens an editorial report on loopback. It is a record of what survives on one machine, not an account-wide usage statement.

> Verification scope: the code has path handling for macOS, Linux, and Windows, but real-provider-data verification is currently macOS-only. Cursor, GitHub Copilot, Gemini CLI, Continue, Cline, Roo Code and Aider support is schema-verified with synthetic data and is not real-data verified; Antigravity was verified against a single real local conversation. Native tests and isolated installation pass on macOS, Linux and Windows; real harness stores on Linux/Windows and new upstream schemas remain unverified.

## Project film

https://github.com/user-attachments/assets/ba5cc149-a735-4cea-aa77-a83f82b824b7

An illustrative project film showing how surviving local agent history becomes an inspectable, read-only aggregate report. The reconstructed report and all usage figures are synthetic examples, not a recording of a real account or evidence of productivity.

## Quick start

On macOS or Linux with Homebrew installed:

```sh
brew install 0merUfuk/skuggsja/skuggsja
skuggsja version
skuggsja
```

For Windows, use the [release archive](#manual-archives). To compile it yourself, see [Build from source](#build-from-source).

Running `skuggsja` generates the aggregate report, prints a terminal summary, starts an HTTP server bound to `127.0.0.1`, and asks the operating system to open the local Rewind in the default browser. If browser launch is unavailable, open the printed loopback URL yourself. Stop the server with <kbd>Ctrl</kbd>+<kbd>C</kbd>.

Source access is always read-only: **skuggsja does not write to source paths.** The terminal and UI show that guarantee on every run. Keep your agents running; source activity observed during generation is neutral information, for example: “2 files changed during the run by another process; skuggsja does not write to source paths.”

In **Usage**, switch the harness mix between **Sessions** and **Prompts**. Circle area represents the selected recorded count; color identifies the harness. Hover, tap, or keyboard-focus a circle or its legend row for the exact value and coverage. One or two positive counts, or a distribution with circles too small to use, receives exact bars instead. Missing values stay unavailable.

Models remain in separate expandable lists for each harness. The report has no model-level session or prompt attribution, so model bubbles would imply data it does not contain. Model bars use each harness's native events with independent scales. Open **Sources** for coverage, token availability and parser notes before interpreting usage. The Rewind is a generated snapshot; restart the command to include newer history.

The zero-outbound guarantee applies to the installed/built program at runtime: Skuggsja has no telemetry, update check, remote API call, CDN, remote font, or remote browser asset. The report's typefaces ship inside the binary and are served from the loopback origin with the rest of the UI. Use `--no-open` if you also do not want Skuggsja to launch your browser.

## Installation and updates

Skuggsja ships as one Go executable with its UI embedded. A release binary does not require Go, Python, Node.js, a virtual environment, or a separate frontend server.

The [dedicated Homebrew tap](https://github.com/0merUfuk/homebrew-skuggsja) installs prebuilt binaries on macOS and Linux, for both Intel/AMD (`amd64`) and ARM (`arm64`). The fully qualified installation command adds the tap and trusts only the Skuggsja formula on Homebrew versions with tap trust. To update an existing installation:

```sh
brew update
brew upgrade 0merUfuk/skuggsja/skuggsja
skuggsja version
```

To remove the executable:

```sh
brew uninstall 0merUfuk/skuggsja/skuggsja
```

Once installed, `skuggsja` works from any directory and discovers its supported local histories automatically. It does not need project registration or a setup command. Installation and updates use Homebrew's network access; the executable's runtime remains local.

The formula also installs Bash, Zsh and Fish completions. It has no Go, Python or Node runtime dependency. Ordinary removal leaves the generated report in place; `skuggsja clean` is the separate command for removing that regenerable artifact.

### Existing The Matrix tap installations

Keep The Matrix tap for its other tools. Prepare the new destination before
Homebrew processes the migration:

```sh
brew trust --formula 0merUfuk/skuggsja/skuggsja
brew tap 0merUfuk/skuggsja
brew update
```

Check every installed receipt, including retained older kegs:

```sh
for receipt in "$(brew --cellar skuggsja)"/*/INSTALL_RECEIPT.json; do
  printf '%s\n' "$receipt"
  cat "$receipt"
done
```

Automatic migration changes each receipt's `source.tap` to `0merufuk/skuggsja`
without replacing binaries or clearing pins. If an earlier update processed the
move before the destination was trusted, another update may have nothing to
replay. Qualified reinstall alone can retain the old receipt on current Homebrew.

For that case, use the dedicated receipt-recovery command:

```sh
brew trust --command 0merUfuk/skuggsja/skuggsja-migrate
HOMEBREW_NO_AUTO_UPDATE=1 HOMEBREW_NO_INSTALL_FROM_API=1 HOMEBREW_NO_ANALYTICS=1 \
  brew skuggsja-migrate --check
HOMEBREW_NO_AUTO_UPDATE=1 HOMEBREW_NO_INSTALL_FROM_API=1 HOMEBREW_NO_ANALYTICS=1 \
  brew skuggsja-migrate --apply
```

The environment flags suppress Homebrew startup updates, API refresh and analytics
for this offline recovery invocation. This one-time Homebrew command verifies
the original released executables before
changing only the old Matrix receipt's tap association. It preserves retained
kegs, binaries, completions and pins, backs up the original receipts, and refuses
unknown legacy binaries or concurrent Homebrew changes. It does not uninstall
Skuggsja, change application reports, read harness histories or make network
requests. Its writes are confined to Homebrew metadata and receipt backups;
the Skuggsja application remains read-only on source paths.

The command supports the v0.1.0 and v0.1.1 binaries distributed by the former tap.
A check leaves receipts and installed files unchanged; `--apply` is explicit
and safe to repeat after success.
Inspect the reported counts before considering all retained kegs migrated.
Normal future updates use `brew upgrade 0merUfuk/skuggsja/skuggsja`.

### Manual archives

Download the matching v0.3.2 archive and `checksums.txt` from the [v0.3.2 release](https://github.com/0merUfuk/skuggsja/releases/tag/v0.3.2). Archives contain the executable, README and MIT license. Choose `amd64` for Intel/AMD 64-bit systems or `arm64` for Apple Silicon and other ARM64 systems. macOS and Linux use `.tar.gz`; Windows uses `.zip`. A checksummed build for an architecture is not evidence that real harness data was tested there.

For Linux x86-64, verify the downloaded archive before extracting it. The checksum command must report `OK`:

```sh
sha256sum --check --ignore-missing checksums.txt
```

Then install the executable in your user bin directory:

```sh
tar -xzf skuggsja_0.3.2_linux_amd64.tar.gz skuggsja
install -Dm755 skuggsja "$HOME/.local/bin/skuggsja"
"$HOME/.local/bin/skuggsja" version
```

Keep `~/.local/bin` on `PATH` to invoke `skuggsja` from any directory. For ARM64, select the `linux_arm64` archive instead.

For Windows x86-64, compare the SHA-256 output with the archive's entry in `checksums.txt` before extraction:

```powershell
Get-FileHash .\skuggsja_0.3.2_windows_amd64.zip -Algorithm SHA256
Select-String -Path .\checksums.txt -Pattern 'skuggsja_0\.3\.2_windows_amd64\.zip$'
```

Once the hashes match, ignoring letter case:

```powershell
Expand-Archive .\skuggsja_0.3.2_windows_amd64.zip -DestinationPath .\skuggsja
.\skuggsja\skuggsja.exe version
```

For Windows on ARM, select the `windows_arm64` archive. Move the executable to your preferred tools directory and add that directory to your user `PATH` for regular use. Manual updates replace that executable; manual removal deletes it. Generated reports are managed separately by `skuggsja clean`.

### Build from source

From a checkout with Go 1.27.4 or a newer compatible toolchain:

```sh
CGO_ENABLED=0 go build -trimpath -o ./bin/skuggsja ./cmd/skuggsja
./bin/skuggsja
```

On Windows, build with `go build -trimpath -o ./bin/skuggsja.exe ./cmd/skuggsja` and run `./bin/skuggsja.exe`. To install into `GOBIN`, or the Go bin directory, use `go install ./cmd/skuggsja` and keep that directory on `PATH`. The Go tool may download modules or a toolchain during compilation; the resulting executable keeps the same runtime network and source-access guarantees.

## What it reads

| Harness | Default source | Reported capabilities | Verification |
| --- | --- | --- | --- |
| Claude Code | `projects`, `history.jsonl`, and `stats-cache.json` below `CLAUDE_CONFIG_DIR` (otherwise `~/.claude`), recognized sibling `.claude-*` config homes, and global-state metadata; macOS Desktop local-agent transcripts and Code-session indexes are audited as exclusion/coverage evidence only | Root and nested child sessions, human prompts, models, tools, source-recorded message token ledger, and explicit local-coverage evidence | Real data on macOS |
| Codex | Active, archived, and recovery rollout roots plus `history.jsonl`, `session_index.jsonl`, import/state/catalog indexes below `CODEX_HOME` (otherwise `~/.codex`) | Root/child sessions, human prompts, models, tools, final cumulative token fields, validated pagination, and explicit local-coverage evidence | Real data on macOS; compressed-file handling is fixture-tested |
| Hermes Agent | `state.db` below `HERMES_HOME`; otherwise `~/.hermes` on Unix-like systems or the local app-data Hermes directory on Windows | Sessions, parent relationships, prompts, models, tool calls, source-recorded database token ledger | Real data on macOS |
| Cursor | OS-specific `Cursor/User/globalStorage/state.vscdb` | Composer sessions/subagents, human prompts, models, project basename; no token estimates | Schema-verified synthetic; not real-data verified |
| GitHub Copilot | VS Code's `Code/User/globalStorage/github.copilot-chat/session-store.db` | Chat sessions, human prompts, project basename; no model breakdown, no token estimates (not exposed by this schema) | Schema-verified synthetic; not real-data verified (the schema was confirmed live, but the verifying installation had no recorded turns yet) |
| Grok | Per-project `prompt_history.jsonl` below `GROK_HOME` (otherwise `~/.grok`) `sessions/<url-encoded-cwd>/` | Sessions grouped by Grok's own session id, human prompts, project basename; no model breakdown, no token estimates (not exposed by this file) | Real data on macOS |
| Antigravity | `conversation_summaries.db` and `brain/<id>/.system_generated/logs/transcript.jsonl` below `~/.gemini/antigravity` (per-step `.pb` protobuf payloads are not decoded) | Conversations, human prompts with step timestamps and sizes, exact token summaries (`input_tokens`, `output_tokens`, `cache_read_tokens`), tool calls, session activity span, project basename; no model breakdown | Real data on macOS |
| Gemini CLI | `session-*.jsonl` (and legacy `.json`) under `~/.gemini/tmp/<project>/chats/`, including subagent folders | Sessions, human prompts, models, exact token summaries, tool calls, subagent children | Schema-verified synthetic; not real-data verified |
| Continue | `sessions/<id>.json` plus the `sessions.json` index below `CONTINUE_GLOBAL_DIR` (otherwise `~/.continue`) | Sessions, human prompts, session usage block, configured chat-model title; session time is its creation time | Schema-verified synthetic; not real-data verified |
| Cline | `tasks/<id>/ui_messages.json` under VS Code and Cursor `globalStorage/saoudrizwan.claude-dev` and the Cline data directory (`CLINE_DATA_DIR`, otherwise `~/.cline/data`) | Tasks, human prompts with timestamps, token sums from recorded API requests, model when a task used exactly one; SDK-era session stores are not read | Schema-verified synthetic; not real-data verified |
| Roo Code | `tasks/<id>/ui_messages.json` under VS Code and Cursor `globalStorage/rooveterinaryinc.roo-cline` | Tasks, human prompts with timestamps, token sums from recorded API requests; no model breakdown | Schema-verified synthetic; not real-data verified |
| Aider | `.aider.chat.history.md` in the home directory and its direct subfolders, plus any `SKUGGSJA_AIDER_ROOTS` | Chat sessions and human prompts, project basename; no model, no tokens, no prompt timestamps | Schema-verified synthetic; not real-data verified |

When every supported input for a harness is absent, it is reported as `not found`; a missing detailed root accompanied by supplemental index evidence can instead be supported with warnings and marked incomplete. Parser and schema problems appear as provider-scoped warnings. Path-resolution errors or permissions that prevent discovery or proof of source/output separation can stop the whole run before writing; these safety checks are not bypassed to produce a partial report. See [Architecture](ARCHITECTURE.md) for the adapter contract and [Privacy](PRIVACY.md) for the data lifecycle.

## Commands and flags

```text
skuggsja [flags]
skuggsja clean
skuggsja version
skuggsja completion [bash|fish|powershell|zsh]
```

| Flag | Behavior |
| --- | --- |
| `--no-open` | Serve the report without launching the default browser. |
| `--once` | Generate and persist the aggregate, print the summary, then exit without serving. |
| `--json` | Generate and persist the aggregate, write it to standard output, then exit. |
| `--no-source-audit` | Skip optional before/after source activity observation and capture/rediscovery stabilization; parse the first discovery best-effort. Read-only source access remains guaranteed. |
| `--port N` | Prefer loopback port `N`; default `4321`. Use `0` for an ephemeral port. If a requested port is busy, Skuggsja falls back to an ephemeral loopback port. |

Examples:

```sh
# Generate the artifact without starting a server.
skuggsja --once

# Inspect the same aggregate JSON written to stdout.
skuggsja --json | jq '.totals'

# Serve on an automatically selected loopback port without opening a browser.
skuggsja --no-open --port 0

# Remove the default regenerable artifact.
skuggsja clean
```

`skuggsja clean` removes only the selected `rewind.json` artifact, after confirming configured source locations do not overlap or alias it, and removes its product directory only when empty. It does not remove a copy created by redirecting `--json`.

## Source-path overrides

These environment variables replace individual discovery locations:

| Variable | Meaning |
| --- | --- |
| `SKUGGSJA_CLAUDE_PROJECTS` | Claude Code projects directory |
| `SKUGGSJA_CLAUDE_EXTRA_HOMES` | Additional absolute Claude config homes, separated by the OS path-list separator (`:` on Unix, `;` on Windows); an explicitly empty value disables automatic extra homes |
| `SKUGGSJA_CLAUDE_HISTORY` | Claude Code prompt-history JSONL |
| `SKUGGSJA_CLAUDE_STATS` | Claude Code aggregate statistics cache |
| `SKUGGSJA_CLAUDE_GLOBAL_STATE` | Claude global-state JSON; recognized backups are discovered beside it |
| `SKUGGSJA_CLAUDE_DESKTOP_SESSIONS` | Claude Desktop local-agent root, audited as exclusion evidence on macOS |
| `SKUGGSJA_CLAUDE_CODE_SESSIONS` | Claude Desktop Code-session index root on macOS |
| `SKUGGSJA_CODEX_SESSIONS` | Codex active sessions directory |
| `SKUGGSJA_CODEX_ARCHIVED` | Codex archived sessions directory |
| `SKUGGSJA_CODEX_RECOVERY` | Codex recovery directory, recursively inspected for rollout files |
| `SKUGGSJA_CODEX_HISTORY` | Codex prompt-history JSONL |
| `SKUGGSJA_CODEX_SESSION_INDEX` | Codex session index JSONL |
| `SKUGGSJA_CODEX_EXTERNAL_IMPORTS` | Codex external-session import index |
| `SKUGGSJA_CODEX_STATE_DATABASE` | Codex thread-state SQLite database |
| `SKUGGSJA_CODEX_CATALOG_DATABASE` | Codex app catalog SQLite database |
| `SKUGGSJA_CODEX_THREAD_HISTORY_DATABASE` | Codex paginated-history database; audited as unparsed coverage evidence |
| `SKUGGSJA_HERMES_DATABASE` | Hermes `state.db` path |
| `SKUGGSJA_CURSOR_DATABASE` | Cursor `state.vscdb` path |
| `SKUGGSJA_COPILOT_CHAT_DATABASE` | GitHub Copilot Chat `session-store.db` path |
| `SKUGGSJA_GROK_SESSIONS` | Grok's `sessions` root directory |
| `SKUGGSJA_ANTIGRAVITY_ROOT` | Antigravity application directory (default `~/.gemini/antigravity`) |
| `SKUGGSJA_GEMINI_TMP` | Gemini CLI global temp directory holding per-project `chats/` (default `~/.gemini/tmp`) |
| `SKUGGSJA_CONTINUE_SESSIONS` | Continue `sessions` directory |
| `SKUGGSJA_CLINE_TASKS` | Cline `tasks` directories, separated by the OS path-list separator; an explicitly empty value disables automatic discovery |
| `SKUGGSJA_ROO_TASKS` | Roo Code `tasks` directories, same list form |
| `SKUGGSJA_AIDER_ROOTS` | Directories (or history files) searched for `.aider.chat.history.md` in the directory itself and its direct subfolders, same list form; default is the home directory |
| `CLAUDE_CONFIG_DIR` | Base Claude configuration directory for `projects`, prompt history, and statistics; home-level global state and macOS Desktop roots remain separate unless specifically overridden |
| `CODEX_HOME` | Base Codex directory for rollout roots and all supplemental Codex indexes unless their specific overrides are set |
| `HERMES_HOME` | Base Hermes directory; `state.db` is appended unless the specific Skuggsja override is set |

`CLAUDE_CONFIG_DIR`, `CODEX_HOME`, and `HERMES_HOME` change their respective default roots before the more specific `SKUGGSJA_*` overrides are applied. On Linux, `XDG_CONFIG_HOME` affects Cursor's default path; on Windows, `APPDATA` and `LOCALAPPDATA` are used where available.

Claude discovery retains the canonical home when `CLAUDE_CONFIG_DIR` points elsewhere and checks immediate home-level `.claude-*` directories for native history markers. It does not search arbitrary directories across the host at runtime. Setting `SKUGGSJA_CLAUDE_PROJECTS` disables automatic extra homes unless `SKUGGSJA_CLAUDE_EXTRA_HOMES` is also explicitly set. Supplemental paths have their own overrides; isolated fixtures must set those too.

`SKUGGSJA_OUTPUT_DIRECTORY` optionally sets an absolute artifact directory while retaining the fixed `rewind.json` filename and all source-separation checks. Generation and `clean` use the same selected directory. This lets verification isolate output without changing the user's home or harness environment.

Overrides are useful for tests and nonstandard installs. Point them only at histories you intend the current process to read. A source root and the artifact directory may not contain one another; a source file may not be the artifact or lie within its directory. SQLite source directories are also protected from artifact and temporary-copy creation, even when the database is absent. This write protection does not add their other contents to discovery or auditing. Generation and `clean` fail closed on cleaned-path, symlink-component, resolved-symlink, case-insensitive macOS/Windows, and existing hard-link aliases. Declared paths are guarded even when provider discovery fails.

## What the numbers mean

| Metric | Definition |
| --- | --- |
| Sessions | Top-level physical or history-index sessions with trustworthy identity. A timestamp-unavailable physical session can be counted but is excluded from span/rhythm; unanchored copied files are not sessions. Child/subagent histories are excluded. |
| Child sessions | Histories identified as children or subagents. They are counted separately and excluded from session-derived totals and rhythm metrics. |
| Prompts | Unique human prompt events recognized by each adapter. Text is reduced immediately to word and character counts; supported attachment-only events may count as prompts but not as prompt-style samples. Hermes counts one stored prompt event per session, exact timestamp and content, so compaction copies of one message count once while simultaneously live rows stay separate. |
| Projects | Distinct final directory names associated with top-level sessions. Absolute project paths are not persisted. |
| Tool calls | Provider-scoped native counts: deduplicated call identifiers where exposed, otherwise a mapped source count. There is no cross-provider sum or ranking, and a native counter is not necessarily monotonic: Hermes reports its stored active-transcript count, which compaction, rewind or transcript replacement can lower. An unsupported count, such as Cursor's, is shown as unavailable rather than measured zero. |
| Active days | Local calendar dates on which at least one countable top-level session has a trustworthy provider-defined activity time. |
| Model events | Provider-native model/API activity: for example, assistant responses, turn contexts, API-call counts, or eligible Cursor prompt bubbles carrying a model label. Rankings and meter scales compare models only within one harness; there is no global winner or combined event count. |
| Tokens | A provider-scoped ledger copied from recognized source usage records when available. Skuggsja does not estimate an unavailable provider ledger or combine unlike cache semantics. A zero category can mean recorded zero or an absent/null field in formats that do not distinguish those cases. |
| Longest session | Largest non-negative `end - start` duration among countable top-level sessions with trustworthy times. |
| Late night | Percentage of time-binned top-level sessions whose trustworthy activity hour is 00:00 through 04:59 in the machine's local timezone. |

Prompt words are whitespace-delimited Unicode fields; characters are Unicode code points. The prompt-style label uses median words: `terse operator` at 15 or fewer, `specification writer` above 60, and `precision prompter` between them.

The global displayed span runs from the earliest trustworthy top-level session start to the latest top-level session end found locally. Every provider also reports a separate coverage assessment: earliest local evidence, earliest surviving detailed record, history-only sessions, known references without detail, status, confidence, and an explanatory note. A provider can therefore be **known incomplete** even when its recovered counts are large or small. `calendar_framing` is only a presentation hint; deleted, cloud-only, moved, alternate-home, or unsupported histories cannot be inferred from usage totals.

## Privacy in one minute

- Source handles are opened read-only (`O_RDONLY`). SQLite histories and present WAL or journal files must be regular, non-symlink files and are copied into a guarded workspace separate from every configured source and protected source directory. SQLite may recover and check only that copy, then reopens it read-only with query-only protections for provider queries. The copy directory is mode `0700` with mode-`0600` files on Unix-like systems; Windows uses a validated protected DACL for the current user and LocalSystem. This is an architectural guarantee; the production process does not drop its operating-system permissions.
- Raw prompt text is used transiently to calculate counts and is absent from the normalized model and persisted report.
- Source paths, session IDs, prompt IDs, call IDs, and tool IDs may exist temporarily for discovery or deduplication but are excluded from the JSON artifact.
- The persisted artifact contains aggregate timestamps, counts, model labels, project basenames, provider warnings, and source-audit digests. It is privacy-reduced, not anonymous.
- The default artifact is written through a synced same-directory temporary file and rename-over-existing. Unix-like systems receive a mode-`0700` artifact directory and mode-`0600` artifact. Windows applies and validates a protected directory DACL limited to the current user and LocalSystem; this behavior is covered by synthetic Windows amd64/arm64 CI tests.
- Optional before/after SHA-256 observation checks parsed and audit-only contents, configured/root presence, and directory membership. Concurrent activity, unavailable observation, and disabled observation never become source-integrity failures or warnings. The observation does not compare metadata such as access times, identify the other writer, or detect changes reverted between captures.

The JSON report records `privacy.source_access: "read-only"` independently of `privacy.source_observation` (`observed`, `disabled`, or `unavailable`). The retained `privacy.source_audit.verified` field describes snapshot equality only; the terminal and UI do not use it as a source-access verdict.

The aggregate uses schema **3**, which removes `totals.tool_calls`. Consumers should read `providers[].tool_calls` together with `tool_calls_available` and preserve each provider's native semantics. Each artifact also records `generator_version`, the executable that produced it (`dev` marks a source build; an empty value marks an artifact written before this field existed).

An unchanged-source window is a separate opt-in release-verification check. It starts generation directly, without an idle preflight, and tries up to eight windows with fresh before/after manifests and aggregates, stopping at the first complete equality result. When verification is itself running in Codex, its explicitly inventoried and hashed Codex store can be excluded from that release equality comparison because the verification agent writes its own rollout and shared indexes. Original Codex inputs remain included in normal ingestion and runtime observation; no other source is excluded. See [VERIFICATION.md](VERIFICATION.md) for the declared release scope and evidence.

Read [PRIVACY.md](PRIVACY.md) before using real histories and [SECURITY.md](SECURITY.md) for the threat model.

## Limitations

- Upstream history formats are private implementation details and can change without notice. Unknown SQLite schemas are skipped instead of guessed.
- Claude and Codex select candidate histories by filename and parse recognized record shapes rather than validating a version marker. A matching, syntactically valid but unrelated JSONL file can currently appear supported with zero recognized events.
- Real-data verification is currently limited to macOS; Cursor currently has synthetic schema verification only.
- Codex’s paginated `thread_history_1.sqlite` is included in source auditing but is not parsed into usage; its presence produces an explicit coverage warning. Skuggsja never migrates or repairs it.
- Claude project `sessions-index.json` entries contribute only known session references and dates; indexed summaries and message counts never become usage. Runtime debug, session-env, and telemetry residues are not usage inputs.
- Claude's native sibling-home scan is bounded; arbitrary historical homes, opaque archives, and unmounted stores require independent investigation or explicit overrides. Codex traverses one configured `CODEX_HOME`, including its recovery directory; historical account roots outside it are not guessed automatically.
- Claude nested `subagents/agent-*.jsonl` transcripts are discovered and counted as child sessions; their events are excluded wholesale from owner/root usage totals.
- Claude Desktop Cowork/local-agent transcripts are audited and explicitly reported as excluded because they are a different product surface despite embedding Claude Code-shaped history.
- Supplemental history, state, and catalog indexes establish evidence of missing detail. They contribute only fields they actually retain—some Claude prompt-history rows retain a project basename—and do not reconstruct lost model, tool, token, response, or full-detail records.
- Codex model-event counts cannot be joined exactly to its session-level token totals.
- Hermes combines sessions created through all interfaces that share `state.db`.
- Cursor reads only the canonical global composer store, does not merge derived search or legacy workspace stores, and reports no token totals for the supported schema.
- A hard crash or `SIGKILL` can prevent cleanup of a private SQLite copy in a `skuggsja-run-*` workspace under the OS temporary directory.
- The loopback report has no application authentication or encryption. Other local processes may be able to read it while the server runs.

## Development

```sh
go test ./...
go vet ./...
CGO_ENABLED=0 go build -trimpath -o ./bin/skuggsja ./cmd/skuggsja
```

Tests use synthetic fixtures and temporary databases. CI uses Node.js 22.23.1 for frontend and packaging tests; Go skips its frontend check when Node is unavailable. The build writes to the ignored `bin/` directory. Never add real agent histories to the repository. See [CONTRIBUTING.md](CONTRIBUTING.md) for provider and privacy requirements.

Browser verification uses a retained aggregate, the production loopback handler, and a separate Chrome Headless session controlled through CDP. The verification-only scripts capture responsive screenshots, rendered values, and request evidence without rereading source histories. See [the browser verification procedure](CONTRIBUTING.md#browser-verification) and [VERIFICATION.md](VERIFICATION.md) for recorded results.

## Documentation

- [Architecture and data model](ARCHITECTURE.md)
- [Privacy model](PRIVACY.md)
- [Security policy and threat model](SECURITY.md)
- [Contributing](CONTRIBUTING.md)
- [Changelog](CHANGELOG.md)
- [Release procedure](RELEASING.md)

## License

Skuggsja is available under the [MIT License](LICENSE).

See [release scope](CLOSURE.md).
