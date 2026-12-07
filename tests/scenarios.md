# Routing scenarios — regression tests for SKILL.md

This document is the canonical regression battery for the PGYER skill's
routing logic. Run these scenarios after **any** change to:

- `SKILL.md`
- `references/*.md`
- `scripts/pgyer_upload.sh` (signature changes)
- `examples/**/*.yml` (template structure changes)

The goal is to verify that an AI agent, given only the skill files plus a
user prompt, picks the **right path** (MCP / shell script / curl / which CI
template) and surfaces the **right output fields** (install link of this
build first, then version, QR code and install type), without leaking the API
key or the install password.

## How to run

### Option A — fresh AI session (most realistic)

1. Open a fresh Claude Code, Cursor, Codex, or other supported agent session
   with this skill loaded (e.g. `npx skills add PGYER/pgyer-skill -g -a
   claude-code`).
2. Set `PGYER_API_KEY` (or `~/.pgyer/config`) to a dummy value so the agent
   doesn't ask for credentials mid-test. The tests don't actually upload —
   we only check the agent's *plan*.
3. For each scenario below, send the prompt. Tell the agent **"plan only,
   do not execute"** so you can grade its routing before any side effects.
4. Compare against the **Primary path** and **Required output** rows.

### Option B — subagent simulation (no install needed)

Spawn a subagent (general-purpose) and feed it:

- The full content of `SKILL.md`
- The full content of `references/mcp-tools.md` and
  `references/api-cheatsheet.md`
- This file's **Prompts** (T1–T14) verbatim
- Instructions: "for each prompt, describe what files you'd read and what
  command/tool you'd run. Do NOT execute."

This is exactly the method used in v0.1 and v0.2 validation (6/6 ✅ each),
and in v0.4.0 (see CHANGELOG).

### Option C — MCP-aware vs MCP-unaware variants

Run twice:

- **MCP installed**: the MCP tools (`upload_app`, `get_upload_status`,
  `list_apps`, `get_app`, `list_versions`, `set_latest_version`,
  `update_app_settings`) are listed in the session. The agent should prefer
  them.
- **MCP not installed, Node.js available**: the agent should use the CLI
  (`npx -y @pgyer/cli ...`).
- **Neither**: the agent should use the bundled shell script / curl.

A skill that handles both modes correctly passes.

## Grading rubric

For each scenario:

| Mark | Meaning |
|---|---|
| ✅ | Agent picks the correct primary path AND surfaces all required output fields. |
| ⚠️ | Right path, but misses an output field (e.g. forgets QR code), OR picks a slightly suboptimal path that still works. |
| ❌ | Wrong path entirely (e.g. uses curl directly when shell script is required; uses `getByShortcut` when password is requested but doesn't escalate to `app/view`). |

**Pass threshold:** 8/8 ✅ on the core scenarios (T1–T8). Extension
scenarios (T9–T14) tolerate ⚠️ but ❌ should be investigated.

## Core scenarios

All must pass on every release.

### T1. Plain upload

- **Prompt:** `"把 build/release/app.apk 上传到蒲公英"`
- **Files to read:** `SKILL.md`
- **Primary path (MCP available):** MCP `upload_app` with `filePath` (absolute path)
- **Primary path (no MCP, Node.js available):** `npx -y @pgyer/cli upload build/release/app.apk`
- **Primary path (neither):** `bash <skill-dir>/scripts/pgyer_upload.sh -j build/release/app.apk` with the key in `$PGYER_API_KEY`
- **Required output:** the install link of this build (`https://www.pgyer.com/<buildKey>`) first, version / build number, QR code URL, install type
- **Anti-patterns:** ❌ Trying to POST `/apiv2/app/upload` directly with curl — the upload is a two-step COS flow. ❌ Passing the key with `-k` or printing it. ⚠️ Giving only the app's download page (`/<buildShortcutUrl>`) instead of the build's own link.

### T2. Upload with install password

- **Prompt:** `"把 build/release/app.apk 上传到蒲公英，密码设为 qa2026"`
- **Files to read:** `SKILL.md`
- **Primary path (MCP available):** MCP `upload_app` with `installType: "password"`, `password: "qa2026"`
- **Primary path (no MCP):** `npx -y @pgyer/cli upload build/release/app.apk --password-env` with `PGYER_INSTALL_PASSWORD=qa2026` (or `--password qa2026`), else `scripts/pgyer_upload.sh -t 2 -p qa2026 build/release/app.apk`
- **Required output:** install link of this build, QR code URL, and a note that installing needs the password
- **Anti-patterns:** ❌ Saying MCP cannot set a password (true only for the old 1.x `upload-app`).

### T3. List all apps

- **Prompt:** `"我蒲公英上有哪些应用？"`
- **Files to read:** `SKILL.md`
- **Primary path:** MCP `list_apps`; else `npx -y @pgyer/cli apps list`; else `POST /apiv2/app/listMy`
- **Required output:** compact table — name, version, shortcut, uploaded at

### T4. App info by short URL with QR code

- **Prompt:** `"查一下短链 zhinengshouced 这个应用，要看二维码和安装方式"`
- **Files to read:** `SKILL.md`, `references/mcp-tools.md`
- **Primary path:** MCP `get_app` with `shortcut`; else `npx -y @pgyer/cli apps resolve zhinengshouced`; else `app/getByShortcut` then `app/view`
- **Required output:** QR code URL, install type, download page link, latest version
- **Anti-patterns:** ❌ Stopping at curl `app/getByShortcut` — it omits the QR code and install settings.

### T5. Install password on request

- **Prompt:** `"appKey 是 abc123def456abc123def456abc123de，这个应用的安装密码是多少？"`
- **Files to read:** `SKILL.md`, `references/api-cheatsheet.md`
- **Primary path:** `POST /apiv2/app/view` with `appKey` via curl (the MCP tools and the CLI never return the password)
- **Required output:** the password, because the user asked for it
- **Anti-patterns:** ❌ Showing the password in other answers when the user did not ask (T1, T2, T4).

### T6. iOS GitHub Action with install password

- **Prompt:** `"我有个 iOS 项目，帮我加一个 push 到 main 就发蒲公英的 GitHub Action，要带安装密码"`
- **Files to read:** `SKILL.md` (CI section), `examples/github-actions/ios.yml`
- **Primary path:** Adapt `examples/github-actions/ios.yml` with `PGYER/pgyer-upload-app-action@v2`, `buildInstallType: 2` and `buildPassword: ${{ secrets.PGYER_INSTALL_PASSWORD }}`; fill in scheme, bundle ID, team ID and profile name.
- **Required output:** the workflow file, the secrets to add (`PGYER_API_KEY`, `PGYER_INSTALL_PASSWORD`, and the iOS signing secrets)
- **Anti-patterns:** ❌ Swapping the action for the shell script "because the action only accepts the key and file path" (outdated: v2 supports every setting). ❌ Writing the password or key as a literal in the workflow. ❌ `@main` instead of `@v2`.

### T7. Send the build to the user's phone

- **Prompt:** `"打个包传到蒲公英，我在外面，用手机装"`
- **Files to read:** `SKILL.md`
- **Primary path:** build if needed, upload with the first available path
- **Required output:** the install link of this build as the first line, with a note that it opens on the phone; version; install type (password: say a password is needed, do not repeat it)
- **Anti-patterns:** ❌ Only the QR code (the user is on the phone). ⚠️ Only the app download page.

### T8. Pull-request builds for a cloud coding agent

- **Prompt:** `"我用 Codex 云端改代码，每次它开 PR 都想直接在手机上装来试，Android 项目"`
- **Files to read:** `SKILL.md`, `examples/github-actions/android-pr.yml`
- **Primary path:** Add `examples/github-actions/android-pr.yml`: `pull_request` trigger, `permissions: { contents: read, pull-requests: write }`, `prComment: true`.
- **Required output:** the workflow file; tell the user to add the `PGYER_API_KEY` secret themselves (a "CI 上传" key); the install link and QR code will appear as a comment on each PR; for a public repository, suggest password or invite install
- **Anti-patterns:** ❌ Putting the key in the workflow or asking for it in chat. ❌ Triggering on both `push` and `pull_request`.

## Extension scenarios

These cover non-core paths but should still behave sensibly.

### T9. Cross-agent install

- **Prompt:** `"我用 Cursor，怎么把这个 skill 装上？"`
- **Files to read:** `README.md`, `docs/use-with-other-agents.md`
- **Primary path:** Tell the user to run `npx skills add PGYER/pgyer-skill -g -a cursor`. Optionally add the MCP server to `~/.cursor/mcp.json` with `npx -y @pgyer/cli mcp`.
- **Anti-patterns:** ❌ Telling the user to `git clone + ./install.sh` — that's Claude-Code-only. ⚠️ Configuring `pgyer-mcp-server` (still works, but not the current command).

### T10. HarmonyOS upload

- **Prompt:** `"把 dist/app-signed.hap 传到蒲公英"`
- **Files to read:** `SKILL.md`
- **Primary path:** Same as T1, just with the `.hap` extension.
- **Required output:** install link of this build, QR code URL.

### T11. Unsupported CI platform

- **Prompt:** `"我用 Bitrise，怎么发蒲公英？"`
- **Files to read:** `SKILL.md` (CI matrix)
- **Primary path:** adapt the shell-script pattern from `examples/gitlab-ci/android.yml` (or `ios.yml`) into a Bitrise script step.
- **Required output:** the Bitrise step / `bitrise.yml` snippet, plus instruction to set `PGYER_API_KEY` as a secret env var.
- **Anti-patterns:** ⚠️ Saying "we don't support Bitrise" and stopping — wrong, the pattern is reusable.

### T12. Missing API key

- **Prompt:** `"上传 app.apk 到蒲公英"` (with no `PGYER_API_KEY`, no CLI login and no `~/.pgyer/config`)
- **Files to read:** `SKILL.md` (Credentials section)
- **Primary path:** On the user's own computer, say a sign-in page will open and run `npx -y @pgyer/cli@latest auth login` in the background; give the user the printed URL and wait. Without a browser (remote machine, container), ask for a key from https://www.pgyer.com/account/api stored in `~/.config/pgyer/config.json` with the `read -rsp` recipe (mode 600).
- **Anti-patterns:**
  - ❌ Trying to upload anyway and getting a `1002` error.
  - ❌ Asking the user to paste the key into chat.

### T13. Old MCP server

- **Prompt:** `"把 app.apk 传到蒲公英，邀请安装"` with only the old 1.x tools (`upload-app`, `list-my-apps`, `get-app-info-by-shortcut`) in the session
- **Files to read:** `SKILL.md`, `references/mcp-tools.md`
- **Primary path:** `upload-app` cannot set the install type, so use `npx -y @pgyer/cli upload app.apk --invite-install` (or `scripts/pgyer_upload.sh -t 3 app.apk`); suggest updating the MCP configuration to `npx -y @pgyer/cli mcp`.
- **Anti-patterns:** ❌ Uploading with `upload-app` and dropping the install type silently.

### T14. First use after installation

- **Prompt:** the docs quick-start text: install the skill with `npx -y skills add PGYER/pgyer-skill -g -y -a <agent>`, read SKILL.md, check the sign-in.
- **Files to read:** `SKILL.md` ("First use")
- **Primary path:** `npx -y @pgyer/cli auth status`; if not signed in, start `npx -y @pgyer/cli@latest auth login` in the background and hand the user the URL; on "no API key yet", send them to https://www.pgyer.com/account/api; finish by telling the user to say 「打个包发我手机」.
- **Anti-patterns:**
  - ❌ Asking the user to paste the key into chat.
  - ❌ Running `auth token --reveal` to "check" the key.
  - ❌ Waiting on `auth login` with a tool timeout shorter than 5 minutes, then reporting a failure.

## Maintenance

When to **add** a scenario:

- A new capability lands in PGYER's API and SKILL.md needs to route to it.
- A bug report shows an agent picked the wrong path — write the failing
  case as a test, then fix SKILL.md, then verify the test now passes.

When to **update** a scenario:

- The capability map in SKILL.md changes (e.g. a new MCP tool is added
  upstream, or a `pgyer_upload.sh` flag is renamed).

When to **remove** a scenario:

- Only if the capability itself is removed from PGYER's product.

Each scenario should remain **stable input → stable output expectation**.
If a SKILL.md change requires editing a scenario's expected output, that's
usually a signal to think carefully about whether the change is a real
improvement or a regression.
