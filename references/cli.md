# PGYER CLI — Reference

The PGYER CLI is the npm package [`@pgyer/cli`](https://www.npmjs.com/package/@pgyer/cli)
(source: https://github.com/PGYER/pgyer-cli). It needs Node.js 20.19 or later.
Run it without installing:

```bash
npx -y @pgyer/cli <command> [options]
```

It reads the API key from `$PGYER_API_KEY`, or else from
`~/.config/pgyer/config.json` (written by `pgyer auth login`). Add `--json`
for machine-readable output; without it the output is for people.

## Upload

```bash
npx -y @pgyer/cli upload <file> [options]
```

| Option | Meaning |
|---|---|
| `--build-update-description <text>` | Release notes for this build |
| `--description <text>` | App description on the download page |
| `--install-type public\|password\|invite` | Who can install. Leave out to keep the app's current setting |
| `--password-env NAME` | Password install, reading the password from the environment variable `NAME`. Always give `NAME` (for example `--password-env PGYER_INSTALL_PASSWORD`). Prefer this to `--password` |
| `--password <pwd>` | Password install with this password (shows up in the process list) |
| `--invite-install` | Same as `--install-type invite` |
| `--pubstart <YYYY-MM-DD>` `--pubend <YYYY-MM-DD>` | Install period; set both |
| `--short <shortcut>` | Also publish to this channel download link |
| `--upload-region auto\|overseas\|domestic` | Upload network; default `auto` |
| `--timeout <seconds>` | How long to wait for processing (default 600) |
| `--no-wait` | Return right after the file upload; check later with `uploads wait` |

The human output has an `Install:` line with the link of this build and a QR
code of that link drawn in the terminal.

`--json` output fields: `success`, `status` (`published`; `uploaded` with `--no-wait`),
`appKey`, `buildKey`, `buildName`, `buildVersion` (version),
`buildVersionNo` (version code), `buildBuildVersion` (PGYER build number),
`buildIdentifier`, `shortcut`, `url` (download page), `installUrl` (this
build), `qrCodeUrl` (from CLI 0.3.1: a QR code image of `installUrl`),
`installType`. With an older CLI there is no `qrCodeUrl`: tell the user the
download page shows a QR code.

If processing takes longer than `--timeout`, the error names the build key:

```bash
npx -y @pgyer/cli uploads wait <buildKey> [--json]
npx -y @pgyer/cli uploads status <buildKey> [--json]   # check once
```

## Apps and versions

```bash
npx -y @pgyer/cli apps list [--page N | --all]
npx -y @pgyer/cli apps resolve <shortcut-or-URL>
npx -y @pgyer/cli apps info <appKey> [--build <buildKey>]
npx -y @pgyer/cli versions list <appKey> [--page N | --all]
```

Changes (ask the user first; a **CI 上传** key cannot make them):

```bash
npx -y @pgyer/cli apps update <appKey> --dry-run [--install public|password|invite] \
  [--password-env NAME] [--valid-from YYYY-MM-DD --valid-until YYYY-MM-DD | --no-expiry] \
  [--shortcut <new>] [--language zh|en|auto]
npx -y @pgyer/cli versions set-latest <buildKey> --dry-run
```

Run without `--dry-run` once the user agrees. `apps delete` and
`versions delete` delete permanently: only on an explicit request, and never
with `-f` unless the user said so.

## Account

```bash
npx -y @pgyer/cli@latest auth login    # opens the browser; saves the key (see below)
npx -y @pgyer/cli auth status   # account name and user key (uKey), not the API key
npx -y @pgyer/cli auth logout
```

Do not run `auth token --reveal`: it prints the API key.

`auth login` (0.3.3 and later) runs without a terminal: it prints the sign-in
URL to stderr and waits up to 300 seconds (`--timeout <seconds>`) for the user
to sign in in the browser; `--no-browser` only prints the URL. Run it in the
background or with a longer tool timeout. The browser must be on the same
computer. It fails at once when `CI` is set, and saves nothing when the account
has no API key yet ("create one on https://www.pgyer.com/account/api").

## MCP server

```bash
npx -y @pgyer/cli mcp   # stdio MCP server; see mcp-tools.md
```
