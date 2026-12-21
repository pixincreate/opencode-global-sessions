# Changelog

All notable changes to this project will be documented in this file.

## [Unreleased]

## [3.0.6] - 2026-12-21

### Changed

- Updated `@opencode/plugin` to 2.5.1 and `@types/node` to 26.6.12.

## [3.0.5] - 2026-12-14

### Changed

- Updated OpenTUI Core and Solid to 0.9.17 and `@opencode/plugin` to 2.4.5.

## [3.0.4] - 2026-12-05

### Changed

- Content search checks recent sessions first and stops when it reaches the result limit.
- Indexed search filters matches in SQLite, and the fallback looks up message content by session.
- Updated OpenTUI Core and Solid to 0.9.12, `@opencode/plugin` to 2.4.3, and `@types/node` to 26.6.11.

### Fixed

- The global session picker opens at the intended width on OpenCode v1 and v2.

## [3.0.3] - 2026-11-25

### Changed

- Dependency refresh: @opentui/core and @opentui/solid to 0.9.9; @opencode-ai/plugin to 1.19.6; @opencode/plugin to 2.4.1; @types/node to 26.6.10.

## [3.0.2] - 2026-11-14

### Changed

- Dependency refresh: @opentui/core and @opentui/solid to 0.9.0; @opencode/plugin to 2.3.0; @opencode-ai/plugin to 1.19.5; @types/node to 26.6.6.

### Fixed

- Force effect to 4.1.0, seroval to 1.8.1, seroval-plugins to 1.8.0, and zod to 4.6.7 with npm overrides so the known advisories clear; `npm audit` reports no high or critical vulnerabilities.

## [3.0.1] - 2026-10-23

### Changed

- Dependency refresh: @opentui/core and @opentui/solid to 0.6.7; @opencode-ai/plugin to 1.19.4; @opencode/plugin to 2.1.3.

### Fixed

- Force effect to 4.0.1 with an npm override so the toml advisories from the @opencode-ai/plugin dependency chain clear; `npm audit` reports no vulnerabilities.

## [3.0.0] - 2026-10-11

### Changed

- `scripts/install.sh` installs the `sesh` CLI only. Install the OpenCode plugin with `opencode plugin add opencode-global-sessions`; the installer no longer writes plugin configuration.
- The installer asks before it adds `sesh` to `PATH`, and it honors `--cli` and `--no-cli`.
- The CLI is copied to a managed path (`~/.local/share/opencode-global-sessions/sesh`) and symlinked to `~/.local/bin/sesh`.

### Removed

- The `--clone` and `--opencode-version` installer options.
- The `SESH_INSTALL_CONFIG`, `SESH_INSTALL_PLUGIN_SPEC`, `SESH_INSTALL_REPO_DIR`, and `SESH_INSTALL_REPO_URL` variables.

## [2.1.1] - 2026-10-10

### Changed

- Refresh the pinned dependencies: @opentui/core and @opentui/solid to 0.5.17, plus @babel/core, @types/node, @opencode/plugin, and @opencode-ai/plugin.
- Ignore solid-js updates in Dependabot while @opentui/solid pins it to exactly 1.9.12.

### Fixed

- Force seroval and seroval-plugins to 1.6.9 so the critical GHSA-p6vx-979v-rg4c advisory clears while the @opentui/solid peer pin stays in place.

## [2.1.0] - 2026-10-04

### Added

- Local FTS5 search index for v2-only databases, stored in the XDG cache directory (`~/.cache/sesh/index.db`). `sesh search` builds it on first use and syncs it incrementally, and it carries a versioned stamp (format version, tokenizer, source database) that rebuilds it on mismatch.
- `sesh index [--rebuild]` builds or refreshes the index; `--no-index` bypasses it.
- `SESH_INDEX_DB` overrides the index path.
- `sesh search --title` (alias `--no-content`) searches titles and directories only.
- Restore OpenCode v1 support alongside v2 through separate TUI entrypoints.
- Read v1, v2, and mixed session databases, with v2 taking precedence for migrated sessions.
- Add installer host detection and `--opencode-version 1|2`.

### Changed

- `sesh search` detects v2-only databases at runtime and skips the mixed legacy projection when no legacy-only sessions remain.
- Read queries use a 256 MB SQLite cache.

### Fixed

- `sesh search --json` prints `[]` when no sessions match.
- Preserve existing inline plugin arrays during installation and reinstallation.
- Reject session moves in v2 and mixed databases before backup or mutation.

## [2.0.0] - 2026-09-21

### Changed

- Rewrote the TUI plugin against the OpenCode v2 plugin API: `Plugin.define` with a `setup` function, `ui.slot`, `keymap.layer`, `ui.dialog.select`, and `ui.router.navigate`
- Installer writes the plugin entry to `~/.config/opencode/cli.json` under `plugins`, using the `{ "package": ..., "options": ... }` form
- Clone installs register the local `dist` directory instead of a `dist/tui.js` file path

### Removed

- OpenCode v1 support. On OpenCode v1, install version 1.x of this package.

## [1.0.3] - 2026-08-07

### Added

- `updated` (last-updated) column in `sesh search` and `sesh today` output

### Changed

- `sesh today` now lists sessions active in the last 24 hours (filtered by last update time) instead of only sessions created in that window, so resumed sessions appear

## [1.0.1] - 2026-07-08

### Added

- `sesh move <session-id> <target-project-dir>` to reclassify a session into an existing OpenCode project from the CLI
  - Defaults to a dry run that previews the current and target project without writing
  - `--apply` creates a SQLite backup and updates exactly one existing session row
  - Rejects unknown sessions, unknown target projects, duplicate project worktrees, conflicting flags, unsupported schemas, and no-op moves
- One-line installer support for installing both the `sesh` CLI and the OpenCode TUI plugin from the latest GitHub release
- Installer workflow coverage for versioned installs, clone-mode development installs, and uninstall paths
- `.omo/` ignore rule for local agent state

### Changed

- README now documents the move command, the dry-run/apply workflow, and the fact that `sesh move ... --apply` is the only write-capable CLI path
- The OpenCode database notes now describe the `project` table and clarify that session moves use a normal SQLite `UPDATE`, not a schema migration
- Release metadata now points at package version `1.0.1`

### Fixed

- Move backups now use SQLite `VACUUM INTO` instead of copying the database file directly, so backups remain valid for WAL-mode SQLite databases
- Move E2E coverage now verifies that backups are readable and contain the pre-move session row

## [1.0.0] - 2026-07-03

### Added

- Initial `sesh` CLI for finding OpenCode sessions across every project on the machine
- Global session listing with JSON output for scripting, `jq`, and picker integrations
- Session search across titles, directories, prompts, and assistant text responses
- Search filters for fuzzy matching, date ranges, result limits, JSON output, and verbose subagent inclusion
- `sesh show <id>` for full session details, message summaries, token counts, costs, and touched files
- `sesh log <id>` and `sesh prompts <id>` for reading conversation text from a session
- `sesh files <id>` to list files touched in a session
- `sesh resume <id>` to print the `opencode -s <id>` resume command
- `sesh today`, `sesh stats`, and `sesh config` helper commands
- Native OpenCode TUI plugin with `/sessions-global` for opening recent global sessions from a picker
- Default filtering of OpenCode subagent sessions from discovery commands, with `--verbose` to include them
- End-to-end CLI and TUI coverage against temporary SQLite databases
- ShellCheck, build, and test CI coverage
- GitHub release workflow that builds and attaches the npm plugin tarball
- Release helper script for version bumps, checks, tagging, and pushing releases
- Dependabot configuration for dependency updates

### Changed

- Renamed the package to `opencode-global-sessions`
- Replaced Bun-specific execution with Node `child_process` usage in the plugin
- Removed compiled `dist/` files from git tracking; release packaging now builds generated output
- Simplified and reorganized README installation, usage, limitations, and development documentation
- Reformatted README tables and TUI plugin source for consistency
- Upgraded `esbuild` from `0.28.0` to `0.28.1`

### Fixed

- `--content` search now queries `part.data`, where OpenCode stores actual prompt and response text
- Help and terminal output no longer include ANSI color codes that rendered poorly in some terminals
- Path handling and security/error handling were hardened during the project cleanup
