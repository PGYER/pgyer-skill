# PGYER MCP Server — Tool Reference

PGYER's official MCP server is part of the PGYER CLI (npm package
[`@pgyer/cli`](https://www.npmjs.com/package/@pgyer/cli), source
https://github.com/PGYER/pgyer-cli). Start it with `npx -y @pgyer/cli mcp`.
The `pgyer-mcp-server` package 2.x starts the same server, so existing
configurations with `npx -y pgyer-mcp-server` keep working.

It reads the API key from `PGYER_API_KEY`, or from the login saved by
`pgyer auth login`. It needs Node.js 20.19 or later.

## Install

On the user's own computer, sign in once with `npx -y @pgyer/cli auth login`;
the server then reads the saved key and the configuration needs no key:

```bash
# Claude Code
claude mcp add --scope user pgyer -- npx -y @pgyer/cli mcp
# or, with a key from an environment variable the user has set:
claude mcp add --scope user pgyer --env PGYER_API_KEY="$PGYER_API_KEY" -- npx -y @pgyer/cli mcp

# Codex (~/.codex/config.toml); raise the 60-second tool timeout for large uploads
# [mcp_servers.pgyer]
# command = "npx"
# args = ["-y", "@pgyer/cli", "mcp"]
# tool_timeout_sec = 900
```

Cursor, Claude Desktop, VS Code, Windsurf and other clients: see
`docs/use-with-other-agents.md`.

## Tools

| Tool | What it does | Changes data |
|---|---|---|
| `upload_app` | Upload an .apk / .ipa / .hap with any upload setting, wait for processing, return the install link of this build | yes (adds a build) |
| `get_upload_status` | Check a build that was still processing | no |
| `list_apps` | List apps, 20 per page | no |
| `get_app` | App details by appKey or shortcut; one older build with appKey + buildKey | no |
| `list_versions` | Builds of an app, newest first | no |
| `set_latest_version` | Set or remove the latest-version mark of a build | yes — ask the user first |
| `update_app_settings` | Change shortcut, install type, password, install period, page settings | yes — ask the user first; `dryRun: true` previews |

There is no delete tool, and no tool returns the install password.

### `upload_app`

| Param | Type | Required | Notes |
|---|---|---|---|
| `filePath` | string | yes | Absolute path of the `.apk`, `.ipa` or `.hap` |
| `updateDescription` | string | no | Release notes for this build |
| `description` | string | no | App description on the download page |
| `installType` | `public` / `password` / `invite` | no | Leave out to keep the app's current setting |
| `password` | string | no | Install password; implies `password` |
| `installStartDate`, `installEndDate` | `YYYY-MM-DD` | no | Set both, or neither |
| `channelShortcut` | string | no | Publish to a channel download link |
| `oversea` | boolean | no | `true` overseas network, `false` mainland China; leave out to auto-detect |
| `processingTimeoutSeconds` | integer 1–3600 | no | How long to wait for processing |

Only the settings you pass change; the app keeps its current values for the
rest. PGYER matches the package to an existing app by package name / bundle
ID, or creates the app on the first upload.

**Returns** (structured content):

- `status`: `published`, or `processing` when the wait ended first
- `buildKey`
- `installUrl` — `https://www.pgyer.com/<buildKey>`, the install link of
  **this** build. Give it to the user first.
- `appName`, `platform`, `version`, `versionCode`, `buildNumber`, `identifier`
- `shortcut`, `downloadPageUrl` — the app's download page, which shows the
  version the app is set to (usually the newest build)
- `qrCodeUrl`, `installType`, `fileName`, `fileSize`, `createdAt`

When `status` is `processing`, call `get_upload_status` with the `buildKey`
(optionally `waitSeconds` up to 600). Do not upload again.

### `get_upload_status`

| Param | Type | Required | Notes |
|---|---|---|---|
| `buildKey` | string | yes | From `upload_app` |
| `waitSeconds` | integer 0–600 | no | Keep checking for up to this long (default: check once) |

Returns the same shape as `upload_app`.

### `list_apps`

| Param | Type | Required |
|---|---|---|
| `page` | integer ≥ 1 | no |

Returns `page`, `pageCount`, `totalApps` and `apps[]` with `appKey`, `name`,
`platform`, `version`, `buildNumber`, `identifier`, `shortcut`,
`downloadPageUrl`, `latestBuildKey`, `lastUploadAt`.

### `get_app`

| Param | Type | Required | Notes |
|---|---|---|---|
| `appKey` | string | one of the two | |
| `shortcut` | string | one of the two | Slug or full `https://www.pgyer.com/<shortcut>` URL |
| `buildKey` | string | no | A specific build (only with `appKey`) |

Returns name, version, download page, `qrCodeUrl`, `installType`,
`installPeriod`, page settings. The password is never returned: if the user
explicitly asks for it, use `app/view` (see `api-cheatsheet.md`).

### `list_versions`

`appKey` or `shortcut`, optional `page`. Returns `versions[]` with
`buildKey`, version, build number, `isLatest`, `createdAt`, and so on.

### `set_latest_version`

`buildKey`, optional `latest` (default `true`; `false` removes the mark).

### `update_app_settings`

`appKey` plus any of `shortcut`, `installType`, `password`,
`installStartDate` + `installEndDate`, `removeInstallPeriod`, `language`
(`zh` / `en` / `auto`), `versionSource` (`pgyer` / `app`), `autoSync`,
`showPgyerCopyright`, `dryRun`.

## Old tool names (pgyer-mcp-server 1.x)

If the session lists these instead, the user runs `pgyer-mcp-server` 1.x:

| 1.x tool | Current tool | Note |
|---|---|---|
| `upload-app` | `upload_app` | 1.x accepts only `filePath`: for any other setting use the CLI or the script |
| `list-my-apps` | `list_apps` | |
| `get-app-info-by-shortcut` | `get_app` | 1.x returns less: no QR code or install settings |

Suggest updating the MCP configuration to `npx -y @pgyer/cli mcp`.
