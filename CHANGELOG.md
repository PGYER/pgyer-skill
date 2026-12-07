# Changelog

All notable changes to this skill are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.4.3] - 2026-12-07

### Added
- "First use: check the sign-in": right after installation the agent runs
  `auth status`, and without a key starts `npx -y @pgyer/cli@latest auth
  login` itself (CLI 0.3.3 and later run without a terminal). The user only
  signs in in the browser. It covers accounts without an API key, timeouts,
  older CLIs and remote machines, and how to update the skill
  (`npx -y skills update -g`).

### Changed
- The no-key advice no longer asks the user to run the browser login in
  their own terminal window.

## [0.4.2] - 2026-12-06

### Fixed
- Invite install: only the app's own account and developer members who
  accepted the invitation can install (signed in); tester members cannot.
  0.4.0 and 0.4.1 told agents that invited testers could install.
- The download page shows the version the app is set to, usually but not
  always the newest build (`references/mcp-tools.md` said "always").
- `claude mcp add` commands use `--scope user`, so the MCP server works in
  every project, like the Skill installed with `-g`.

## [0.4.1] - 2026-12-06

### Changed
- Bundled script refreshed from upstream `8f4847f`: when it cannot get an
  upload token it prints PGYER's error code and message; it waits about
  3.5 minutes for processing instead of one, and prints the build key when
  it gives up; the missing-key error names `PGYER_API_KEY` and the CLI
  login instead of only `-k`.
- Upload reports mention the CLI's new `qrCodeUrl` (`@pgyer/cli` 0.3.1 and
  later) and say what the QR code opens: the install link of that build.
- Troubleshooting: the pgyerapp.com CDN no longer caches API replies, so
  uploads through `api.pgyerapp.com` finish even with GET status checks.

## [0.4.0] - 2026-12-06

Brings the skill in line with PGYER's current tools. Agents that installed
0.3.0 were sent down outdated paths.

### Changed
- **MCP tools renamed upstream.** The skill now looks for the current MCP
  tools (`upload_app`, `get_upload_status`, `list_apps`, `get_app`,
  `list_versions`, `set_latest_version`, `update_app_settings`) started with
  `npx -y @pgyer/cli mcp`. Before, it looked for the 1.x names
  (`upload-app`, ...), never found them and always fell back to the script.
  The 1.x names are still recognised, with a hint to update.
- **Every upload setting works on every path.** `upload_app`, the CLI and
  the GitHub Action v2 support install type, password, install period,
  channel and release notes. The skill no longer sends agents to the shell
  script for these, and no longer says the Action only accepts the key and
  file path.
- **New path: the PGYER CLI** (`npx -y @pgyer/cli`), between MCP and the
  shell script.
- **The install link of the uploaded build comes first**
  (`https://www.pgyer.com/<buildKey>`), with a note that it opens on the
  phone, because the user may be away from the computer. The app's download
  page is listed after it.
- **The install password is not repeated** unless the user asks for it; the
  MCP tools and the CLI never return it.
- **Credentials:** the CLI login (`npx -y @pgyer/cli auth login`) is the
  suggested setup on a personal computer; a separate "CI 上传" key for agents
  and CI; never `-k` on the command line.
- GitHub Actions templates use `PGYER/pgyer-upload-app-action@v2` (was
  `@main`), `actions/checkout@v5`, show the build's install link in the job
  summary, and list the optional install settings as Action inputs.
- iOS templates (GitHub Actions and GitLab CI): manual signing with the
  team ID, bundle ID and provisioning profile name passed to both archive
  and export (the export failed without them); the runner's default Xcode
  instead of the missing Xcode 15.4; no `xcpretty`.
- GitLab CI templates: run a copy of the upload script committed to the
  repository instead of downloading it at run time; fail the job when the
  upload fails (it used to pass with an empty link); read the key from the
  `PGYER_API_KEY` variable (no `-k`); print the build's own install link;
  the flag list matches the script (`-e/-s/-E`, `-c`, `-t 3`).
- Credentials without a browser are stored in `~/.config/pgyer/config.json`,
  which the CLI, the MCP server and the script all read, with a recipe that
  keeps the key out of the shell history. `~/.pgyer/config` still works.
- MCP setup no longer puts the key into client configuration files: sign in
  with `auth login` and the server reads the saved key.
- The CI matrix lists the official Jenkins plugin and Gradle plugin.
- Upload guidance: when to build debug or release, where Gradle and
  HarmonyOS outputs are, that install type and password apply to the whole
  app, and HarmonyOS signing requirements.
- fastlane example reads the install password from a secret.
- Android templates explain that `assembleRelease` needs release signing in
  CI (or use a debug build); iOS templates install the provisioning profile
  where both Xcode 16+ and older versions look; setup lists include
  `PGYER_INSTALL_PASSWORD`; GitLab keeps the upload log when the job fails.
- A complete `curl` recipe that loads the key from the CLI login or
  `~/.pgyer/config` in the same shell call (a `VAR=... curl "$VAR"` prefix
  sends an empty key), and guidance to print only the needed fields of
  replies that contain the install password.
- `1246` is documented as "still processing" alongside `1247`, and what to
  do when the script stops waiting after about a minute.
- MCP, VS Code, Cursor and Codex setup in README and
  `docs/use-with-other-agents.md` now uses `npx -y @pgyer/cli mcp`.

### Added
- `examples/github-actions/android-pr.yml`: builds every pull request and
  comments the install link and QR code on it (`prComment: true`). For
  reviewers on the phone and for cloud coding agents that deliver pull
  requests.
- `references/mcp-tools.md` rewritten for the current tools, with the
  1.x → current mapping.
- `references/cli.md`: CLI commands, options and `--json` fields.
- `references/api-cheatsheet.md`: `app/builds`, a warning about raw
  `app/update`, and per-build install links.
- `references/troubleshooting.md`: invite-only installs, iOS UDIDs, and
  uploads stuck on `api.pgyerapp.com`.
- `tests/scenarios.md`: regression battery for the routing in SKILL.md
  (added after 0.3.0, unreleased until now), updated to the new routing,
  with new scenarios for send-to-phone, pull-request builds and the old MCP
  server. README points to it as the gate for SKILL.md / references/
  changes.

### Fixed
- `scripts/pgyer_upload.sh` refreshed from upstream
  (`PGYER/upload-app-api-example` 109023e). The old copy called the API over
  plain `http://`, sending the API key unencrypted. The new one uses HTTPS,
  reads the key from `PGYER_API_KEY` or the CLI login, redacts secrets in
  verbose logs, retries uploads, fixes the misspelled fallback domain
  (`api.pgyerapp.com`), checks the build status with POST, and prints the
  build's own install link.
- `references/api-cheatsheet.md` and `troubleshooting.md`: the fallback
  domain is `api.pgyerapp.com`, not `api.pgyeraapp.com`.

## [0.3.0] - 2026-05-20

### Changed
- **Repositioned as a general-purpose Agent Skill.** README, SKILL.md
  references, and docs now describe the project as supporting Claude Code +
  Cursor + Windsurf + Codex CLI + OpenCode + 50+ other agents via the open
  [`skills`](https://github.com/vercel-labs/skills) CLI, rather than as a
  Claude-Code-only skill.
- README primary install method is now `npx skills add PGYER/pgyer-skill`.
  The `git clone + install.sh` flow is demoted to a fallback (still
  supported, with a comment in `install.sh` pointing at the CLI).
- Renamed `reference/` → `references/` (plural) to match the broader
  skills ecosystem convention. SKILL.md, `docs/use-with-other-agents.md`,
  and `examples/fastlane/README.md` updated. `git mv` preserves history.
- Rewrote `docs/use-with-other-agents.md` to lead with `npx skills add -a <agent>`
  per-agent invocations. Kept manual-install fallback for agents not yet in
  the CLI registry, kept the Anthropic Agent SDK custom-code section, kept
  the shell-script-only fallback.

### Added
- README `skills.sh` badge linking to https://skills.sh/PGYER/pgyer-skill.
- README sections (zh / en) plus `docs/use-with-other-agents.md` covering
  use of this skill across Cursor, Windsurf, Codex CLI, Cline, Continue,
  Roo Code, and custom Anthropic Agent SDK setups.

## [0.2.0] - 2026-05-20

### Added
- iOS GitHub Actions template (`examples/github-actions/ios.yml`) — macOS
  runner, base64-encoded signing materials, `xcodebuild archive`/`exportArchive`,
  with a commented "with password" block showing the shell-script swap.
- HarmonyOS GitHub Actions template (`examples/github-actions/harmony.yml`) —
  self-hosted-runner build via `hvigorw`, plus an upload-only fallback for
  teams without a HarmonyOS-capable runner.
- GitLab CI templates for Android and iOS (`examples/gitlab-ci/*.yml`),
  using the bundled shell script (no official GitLab plugin exists).
- `examples/fastlane/README.md` — points users at the official
  `fastlane-plugin-pgyer` rather than bundling a copy, with a minimal
  `Fastfile` example.
- (CI platform × target OS) decision matrix in `SKILL.md` so the assistant
  picks the right template from a single lookup.
- Callout in the CI section: any upload parameter beyond `filePath` cannot
  use `PGYER/pgyer-upload-app-action` and must fall back to
  `scripts/pgyer_upload.sh`.
- Explicit `~/.pgyer/config` write recipe in the Credentials section.

### Changed
- Reorganised `examples/` from a flat layout to `<platform>/<os>.yml`.
  `examples/github-actions.yml` moved to `examples/github-actions/android.yml`.
- Capability map: relabelled the `app/view` row from "Shell / curl" to "curl"
  (no shell wrapper exists for that endpoint).
- Intro no longer duplicates the MCP-vs-script routing logic; it now points
  readers to the Capability map as the single source of truth.

### Fixed
- `examples/gitlab-ci/{android,ios}.yml`: `needs: [build:apk]` / `[build:ipa]`
  quoted so strict YAML parsers accept colon-grouped job names.
- `reference/mcp-tools.md`: "Buildhistory" → "Build history".

## [0.1.0] - 2026-05-19

### Added
- Initial skill release.
- `SKILL.md` defining the MCP-first / shell-script-fallback decision model
  and capability map.
- Three reference docs: `mcp-tools.md` (official MCP tool schemas and
  limitations), `api-cheatsheet.md` (raw HTTP endpoints for `app/listMy`,
  `app/getByShortcut`, `app/view`, two-step COS upload), `troubleshooting.md`
  (error codes, domain failover, signing issues).
- `scripts/pgyer_upload.sh`: bundled verbatim from upstream
  `PGYER/upload-app-api-example`, handles multi-domain failover, DoH DNS,
  large-file streaming, and all optional upload parameters.
- Android GitHub Actions example.
- `install.sh` for one-step deployment to `~/.claude/skills/pgyer/`.
- Bilingual (Chinese / English) README.
- End-to-end validation in a fresh Claude Code session (6/6 prompt-routing
  tests passing).
