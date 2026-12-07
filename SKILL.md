---
name: pgyer
description: Official PGYER (蒲公英) skill for app beta distribution. Use whenever the user mentions PGYER / 蒲公英 / pgyer.com, or asks to upload an ipa/apk/hap for beta testing, get a build onto their phone, fetch install links or QR codes, query a beta app's versions, or wire up CI/CD (including a build for every pull request) that publishes to PGYER. Covers iOS, Android, and HarmonyOS. Reads the API key from $PGYER_API_KEY or the PGYER CLI login.
---

# PGYER (蒲公英) — Official Skill

PGYER (https://www.pgyer.com) is China's leading iOS / Android / HarmonyOS beta-distribution service. This skill helps you upload builds, hand the install link to the user, inspect app metadata, and wire CI/CD to PGYER.

Paths such as `scripts/…`, `references/…` and `examples/…` are relative to the directory of this SKILL.md, not to the user's project.

## Pick the path at the start of every task

Use the first path that is available. All three call the same PGYER API.

1. **PGYER MCP tools.** The session lists `upload_app`, `get_upload_status`, `list_apps`, `get_app`, `list_versions`, `set_latest_version` and `update_app_settings` (some clients show a prefix, such as `mcp__pgyer__upload_app`). The tools support every upload setting. Details: `references/mcp-tools.md`.
2. **PGYER CLI**, when Node.js 20.19 or later is available: `npx -y @pgyer/cli <command>`. Add `--json` when you need to parse the result. Details: `references/cli.md`.
3. **Bundled shell script** `scripts/pgyer_upload.sh` (bash + curl only), and `curl` for the rest of the HTTP API (`references/api-cheatsheet.md`).

If the session lists the **old** MCP tools `upload-app`, `list-my-apps` or `get-app-info-by-shortcut`, the user has `pgyer-mcp-server` 1.x. Those tools still work, but `upload-app` takes only `filePath`: use path 2 or 3 for any other upload setting, and suggest changing the MCP configuration to `npx -y @pgyer/cli mcp`.

## First use: check the sign-in

Right after the skill is installed, and before the first upload in a session, check that PGYER can be reached with a key:

1. Run `npx -y @pgyer/cli auth status`. "Logged in as …" means the CLI login is saved (the uKey it shows is not the API key). A set `$PGYER_API_KEY`, or a key in `~/.pgyer/config` (see Credentials), also counts.
2. If there is no key and the user is at this computer, start the browser login yourself. Say first that a PGYER sign-in page will open:

   ```bash
   npx -y @pgyer/cli@latest auth login
   ```

   It opens the PGYER website in the user's browser, prints the sign-in URL to stderr and waits up to 5 minutes, so run it in the background or with a tool timeout over 300 seconds. Give the user the URL in case no browser window opened, and wait for the command to finish. It saves the key and never prints it. `@latest` makes `npx` fetch CLI 0.3.3 or later instead of an older cached copy.
   - "This PGYER account has no API key yet": the account (new accounts, or keys revoked after 180 idle days) has no key. Ask the user to create one on https://www.pgyer.com/account/api, then run the login again.
   - "Timed out": ask whether they signed in, and run it again if they want.
   - "Browser login requires Human mode": an older CLI ran. Ask the user to run `npx -y @pgyer/cli@latest auth login` in their own terminal window.
   - On a remote machine, in a container, over SSH or in a cloud agent, the browser cannot reach the CLI. Use the "Without a browser" route under Credentials instead.
3. Optionally confirm with `npx -y @pgyer/cli apps list` (a new account has no apps, which is fine).
4. Tell the user how to ask from now on, for example 「打个包发我手机」 / "build it and send it to my phone".

The skill does not update itself. If the user meets behaviour that this file does not describe, suggest updating it with `npx -y skills update -g`.

## Credentials

PGYER authenticates with an API key from https://www.pgyer.com/account/api. The key can be in three places (first match wins):

1. `$PGYER_API_KEY` environment variable
2. `~/.config/pgyer/config.json` (`{"apiKey": "..."}`), written by `pgyer auth login`. Check with `npx -y @pgyer/cli auth status`: it shows the account name and its user key (uKey), which is not the API key.
3. `api_key=...` line in `~/.pgyer/config`, set up by earlier versions of this skill.

The MCP server, the CLI and the bundled script read 1 and 2 themselves. When the key is only in 3, give it to the CLI or the script for that one command, without printing it:

```bash
PGYER_API_KEY="$(sed -n 's/^api_key=//p' ~/.pgyer/config)" npx -y @pgyer/cli upload ./app-release.apk
```

For `curl`, set the variable first and run curl in the same shell call (a `VAR=... curl "$VAR"` prefix would expand to an empty key):

```bash
[ -n "$PGYER_API_KEY" ] || PGYER_API_KEY="$(sed -n 's/.*"apiKey"[[:space:]]*:[[:space:]]*"\([^"]*\)".*/\1/p' ~/.config/pgyer/config.json 2>/dev/null)"
[ -n "$PGYER_API_KEY" ] || PGYER_API_KEY="$(sed -n 's/^api_key=//p' ~/.pgyer/config 2>/dev/null)"
curl -s -X POST https://api.pgyer.com/apiv2/app/view --data-urlencode "_api_key=$PGYER_API_KEY" --data-urlencode "appKey=<appKey>" \
  | python3 -c 'import json,sys; r=json.load(sys.stdin); d=r.get("data") or {}; print(r["code"], d.get("buildName"), d.get("buildInstallType"))'
```

Refer to the key only as `$PGYER_API_KEY`, so it stays out of the commands you show, the shell history and the chat. Never type the key itself into a command or a file in the repository. Do not use the script's `-k` option, even though its error message suggests it: set `PGYER_API_KEY` instead.

If there is no key, stop and ask the user to set one up. Never ask them to paste the key into the chat. Suggest, in this order:

- On their own computer: the browser login described under "First use". You can run it; the user only signs in in the browser.
- Without a browser (remote machine, container): create a key on https://www.pgyer.com/account/api and store it where the CLI, the MCP server and the script all read it. In bash, this asks for the key without showing it:

  ```bash
  mkdir -p ~/.config/pgyer && chmod 700 ~/.config/pgyer
  ( umask 077; read -rsp 'PGYER API key: ' k; echo
    [ -n "$k" ] && printf '{"apiKey":"%s"}\n' "$k" > ~/.config/pgyer/config.json || echo 'No key entered' )
  ```

  The user runs this in their own terminal: it waits for them to type the key. Do not run it yourself.

- In CI: a repository or pipeline secret named `PGYER_API_KEY`.

For an agent or a CI pipeline, suggest a separate key with the **CI 上传 (CI upload)** preset on https://www.pgyer.com/account/api. It can upload builds (including the install type, password and install period sent with the upload) and read apps and builds. It cannot change settings afterwards (`update_app_settings`, `set_latest_version`) or delete anything, and it can be revoked on its own.

## Capability map

| Task | MCP | CLI | Shell / curl |
|---|---|---|---|
| Upload ipa/apk/hap, with any settings | `upload_app` | `pgyer upload <file>` (options in `references/cli.md`) | `scripts/pgyer_upload.sh -j [-t 1\|2\|3] [-p <pwd>] [-d <notes>] [-e 1 -s <start> -E <end>] [-c <channel>] <file>` |
| Upload still processing | `get_upload_status` | `pgyer uploads wait <buildKey>` | `POST /apiv2/app/buildInfo` |
| List my apps | `list_apps` | `pgyer apps list` | `POST /apiv2/app/listMy` |
| App details by shortcut or appKey (QR code, install type, install period) | `get_app` | `pgyer apps resolve <shortcut>`, `pgyer apps info <appKey>` | `app/getByShortcut`, then `app/view` |
| Version history | `list_versions` | `pgyer versions list <appKey>` | `POST /apiv2/app/builds` |
| Change install type, period or page settings (ask the user first) | `update_app_settings` | `pgyer apps update <appKey>` | avoid raw `app/update`: it resets settings you leave out |
| Read the install password (only when the user asks for it) | — | — | `POST /apiv2/app/view` → `buildPassword` |
| CI/CD | — | — | templates in `examples/` |

The MCP tools and the CLI never return the install password. `app/view` and `app/listMy` do: when you call them with curl, print only the fields you need, never the whole reply, and show the password only when the user asked for it.

## Typical workflows

### "Upload this build" / "Send it to my phone"

The user may be away from the computer, driving you from a phone. The install link is the deliverable.

1. Resolve the file. If ambiguous, look for the newest `*.ipa`, `*.apk` or `*.hap` under `build/`, `dist/`, `app/build/outputs/apk/` (Android Gradle), `entry/build/` (HarmonyOS) or the project root.
2. If the user asked you to build it ("打个包"):
   - Android: `./gradlew assembleDebug`, unless they want a release build and release signing is configured (`assembleRelease`; an unsigned release APK cannot be installed).
   - iOS: export a signed ad-hoc or enterprise `.ipa`. If signing is not set up on this machine, say so instead of guessing.
   - HarmonyOS: build a signed `.hap`.
3. Confirm credentials are resolvable.
4. Upload with the first available path. Leave the install type and password out unless the user asked for them: the app then keeps its current setting.
5. Report, in this order:
   - the **install link for this exact build**: MCP `installUrl`, CLI `Install:` line or `installUrl`, script `Build:` line. It is `https://www.pgyer.com/<buildKey>`; give the script's link as printed (it may use `pgyer.com` or a fallback domain, which work the same). Say it can be opened on the phone to install;
   - app name, version and version code, and PGYER's build number (see Conventions);
   - the QR code URL, when the result has one (MCP `qrCodeUrl`, CLI `--json` `qrCodeUrl` from 0.3.1, script `-j` `buildQRCodeURL`). It is an image of this build's install link. Without one, say the download page shows a QR code;
   - the app's download page `https://www.pgyer.com/<shortcut>`, which shows the version the app is set to (usually the newest build, but `set_latest_version` can pin another).
6. Say how the build installs: password install needs the password (say so, do not repeat it); invite install works only for the app's own account and developer members (成员类型「开发成员」) who accepted the invitation, signed in to PGYER in the phone's browser; tester members (测试成员) cannot install, so suggest public or password install for them. The script's result does not include the install type: say it keeps the app's current setting, or the one set with `-t`.
7. If PGYER is still processing when the wait ends, report the `buildKey` and check later with `get_upload_status` or `pgyer uploads wait <buildKey>`. The script waits about 3.5 minutes; when it gives up it prints the build key ("PGYER may still publish it as build …"), and older copies print none: then find the new build with `list_versions` / `pgyer versions list` / `app/builds`. Do not upload again.

The install type, password and install period apply to the whole app (its download page and every tester), not only to this build. Set them at upload only when the user asked; switching to password install locks out testers who don't have the password, and invite install locks out every tester member.

Install problems on devices:

- iOS: an ad-hoc build installs only on devices whose UDID is in its provisioning profile. If one iPhone fails, add its UDID in the Apple Developer account, regenerate the profile and rebuild.
- HarmonyOS: the `.hap` must be signed. A build signed with a debug profile installs only on devices registered in AppGallery Connect.

### "What's on PGYER right now?"

List my apps (`list_apps`, `pgyer apps list` or `app/listMy`). Render a compact table: name, version, build number, shortcut URL, uploaded at.

### "Tell me about app X"

- Shortcut or download-page URL: `get_app` with `shortcut`, `pgyer apps resolve <shortcut>`, or `app/getByShortcut`.
- appKey (32 hex characters): `get_app` with `appKey`, `pgyer apps info <appKey>`, or `app/view`.
- One older build: `get_app` with `appKey` and `buildKey`, `pgyer apps info <appKey> --build <buildKey>`, or `list_versions`.
- The install password: only on explicit request, with `app/view` (curl).

### "Publish to PGYER from CI"

Pick the template by **(CI platform × target OS)**. Read the matching file from `examples/` and adapt it to the project (scheme, build output path, branches). Tell the user exactly which secrets to add, including signing: an Android release build needs the release keystore in CI (otherwise use a debug build), and iOS needs the certificate and provisioning profile.

| CI platform | Android | iOS | HarmonyOS |
|---|---|---|---|
| GitHub Actions, on push to main | `examples/github-actions/android.yml` | `examples/github-actions/ios.yml` | `examples/github-actions/harmony.yml` |
| GitHub Actions, every pull request with the install link posted on it | `examples/github-actions/android-pr.yml` | adapt `ios.yml` (see the pull-request section) | adapt `harmony.yml` the same way |
| GitLab CI | `examples/gitlab-ci/android.yml` | `examples/gitlab-ci/ios.yml` | the upload job of `gitlab-ci/android.yml` with the `.hap` path, on a runner that can build HarmonyOS |
| fastlane | `examples/fastlane/README.md` (official plugin) | same | — |
| Gradle (Android) | official plugin `com.pgyer.upload` (https://plugins.gradle.org/plugin/com.pgyer.upload) | — | — |
| Jenkins | official plugin "Upload to pgyer" (`upload-pgyer`) | same | same |
| Bitrise / other | a script step with the bundled `scripts/pgyer_upload.sh`, as in the GitLab templates | same | same |

The GitHub Action `PGYER/pgyer-upload-app-action@v2` supports every upload setting as an input: `buildInstallType` (1 public, 2 password, 3 invite), `buildPassword`, `buildUpdateDescription`, `buildDescription`, `buildInstallStartDate` / `buildInstallEndDate`, `buildChannelShortcut`, `oversea`, `downloadFileName`. Outputs include `appBuildURL` (this build), `appPgyerURL` (download page) and `buildQRCodeURL`. Always pass the API key and any install password from secrets, never as literals in the workflow.

For script-based CI, commit a copy of `scripts/pgyer_upload.sh` to the user's repository instead of downloading it at run time, and make the job fail when the upload fails.

Questions to settle. Answer what you can from the project and the request; ask only what is left, and otherwise use the default and say which one you chose:

1. Which CI platform? (GitHub Actions is the default.)
2. Which OS / package type? (`.apk` → Android, `.ipa` → iOS, `.hap` → HarmonyOS)
3. Build on every push to main, or on every pull request?
4. Install password, install period or channel?

HarmonyOS caveat: the SDK is not on GitHub-hosted runners. Without a self-hosted runner, point the user to the upload-only variant at the bottom of `harmony.yml`.

### "Give me a build for every pull request" / cloud coding agents

Use this when the user reviews changes as pull requests, or works with a cloud coding agent that has no local build environment and delivers pull requests (GitHub Copilot coding agent, OpenAI Codex, Claude Code on the web). Each push to the pull request is built and uploaded, and the action comments the install link and QR code on the pull request, then updates that comment on later pushes. The user installs from the pull request on their phone, including in the GitHub mobile app.

1. Add `examples/github-actions/android-pr.yml` (adapted). To turn another template into a pull-request build: trigger on `pull_request`; add `permissions: { contents: read, pull-requests: write }`; set `prComment: true` on the upload step; and take `buildUpdateDescription` from the pull request (`github.event.pull_request.title`), because `github.event.head_commit` is empty on pull requests.
2. Tell the user to add the `PGYER_API_KEY` repository secret, ideally a **CI 上传** key. You cannot add secrets yourself, and must not put the key in the workflow.
3. Public repository: everyone who can see the pull request can open the install link. Suggest password (`buildInstallType: 2` with `buildPassword` from a secret) or invite install.
4. Pull requests from forks get neither secrets nor write permission, so they are not built or commented.
5. Trigger on `pull_request` or on `push`, not both, or every pull-request commit is uploaded twice.

## Conventions when reporting results

- Lead with the **install link for this exact build** and say it can be opened on the phone.
- Version numbers: report the **version** (`buildVersion`, MCP `version`, e.g. 1.2.0), the **version code** from the package (`buildVersionNo`, MCP `versionCode`), and PGYER's **build number** (`buildBuildVersion`, MCP `buildNumber`), which counts uploads of the app. Label each one.
- Include the QR code URL when the result has one.
- State the install type. Do not repeat an install password in chat unless the user asks for it.
- Note the install period end date when one is set.
- Never print the API key.

## Where to look next

- `references/mcp-tools.md` — MCP tool parameters and results, and the 1.x → current mapping.
- `references/cli.md` — CLI commands, options and `--json` fields.
- `references/api-cheatsheet.md` — raw HTTP endpoints, params, response shapes.
- `references/troubleshooting.md` — error codes, network/domain fallback, signing issues.
- `scripts/pgyer_upload.sh` — bundled official upload script (multi-domain, all parameters).
- `examples/` — CI/CD templates organized as `<platform>/<os>.yml`.
  - `github-actions/{android,android-pr,ios,harmony}.yml`
  - `gitlab-ci/{android,ios}.yml`
  - `fastlane/README.md`
- `docs/use-with-other-agents.md` — installing the skill and the MCP server in Cursor, Codex, VS Code and other agents.
