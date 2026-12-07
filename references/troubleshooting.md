# PGYER — Troubleshooting

All API responses follow `{ "code": <int>, "message": "<str>", "data": <obj> }`.
A non-zero `code` is an error; the human-readable message is in `message`.

## Common error codes

| Code | Meaning | What to do |
|---|---|---|
| `1002` | `_api_key not found` | Key is missing or wrong. Re-check `$PGYER_API_KEY`, the CLI login (`npx -y @pgyer/cli auth status`) or `~/.pgyer/config`. Reset key at https://www.pgyer.com/account/api if it was leaked. |
| `1216` | App expired or quota exceeded | Visit https://www.pgyer.com to renew the app or upgrade the plan. |
| `1246`, `1247` | Build still processing | Not really an error — PGYER is still processing the upload. Wait a few seconds and retry `app/buildInfo`. |
| `1271` | App package error | The file is corrupted, unsigned, or wrong type. Verify the build locally (`unzip -l app.apk`; for an `.ipa`, `unzip -q app.ipa -d ipa && codesign -dvvv ipa/Payload/*.app`). |
| `1280` | Required parameter missing | Recheck the call — usually `_api_key`, `buildType`, or a form field omitted. |

## Network / domain issues

PGYER serves API traffic from three hostnames; if one is blocked in the
user's network, the others usually work. The bundled shell script tries
them in order:

1. `api.pgyer.com`
2. `api.xcxwo.com`
3. `api.pgyerapp.com`

To diagnose manually:

```bash
for d in api.pgyer.com api.xcxwo.com api.pgyerapp.com; do
  echo -n "$d -> "
  curl -s -o /dev/null -w '%{http_code}\n' --connect-timeout 5 "https://$d/apiv2/app/getCOSToken"
done
```

A `200`, `400`, or `405` from any host means the host is reachable —
the API key / params may still be wrong, but the network is fine.
`000` means the connection itself failed; try the next host.

If all three fail, the user's network is blocking PGYER. Suggest:

- Switching networks (corporate firewalls sometimes filter `*.pgyer.com`).
- Using a VPN.
- Falling back to DoH DNS resolution (the bundled script already attempts this via `https://dns.alidns.com/resolve`).

## Upload-specific failures

**Step 2 (COS upload) returns non-204:** the signed token expired or the
file changed mid-upload. Retry from Step 1.

**Step 3 keeps returning `1246` / `1247` for >2 minutes:** the build is
unusually large or PGYER's processing is backed up. Continue polling; abort
after ~5 min and report the `buildKey` to the user so they can check the web
dashboard. The bundled script stops after about 3.5 minutes ("Build check
failed after 60 attempts") and prints the build key, but PGYER usually still
publishes the build: check the app's builds before uploading again or
re-running a CI job.

**Script says "Failed to get upload token (code N): …":** look the code up
in the table above: `1002` is a wrong key, `1216` a quota or expired app.
Older copies (Skill 0.4.0 and earlier) print no code: run
`npx -y @pgyer/cli apps list` (or `app/listMy` with curl) with the same key
to see it.

**iOS upload succeeds but the iPhone cannot install it:** the device's
UDID is not in the build's provisioning profile (development and ad-hoc
profiles list devices; enterprise profiles do not). Add the UDID, regenerate
the profile and rebuild, or use an enterprise profile if the team has one.

**Upload succeeds but testers cannot install:** check the install type
(`installType` from MCP `get_app`, or `buildInstallType` from `app/view`).
Password install (`2`): testers need the password; show it only if the user
asks for it. Invite-only install (`3`): only the app's own account and developer
members (「开发成员」) who accepted the invitation can install, signed in to
PGYER; tester members (「测试成员」) cannot. Use public or password install
for testers. An install period that has ended also blocks
installs.

**iOS install fails on one iPhone but works on others:** an ad-hoc build
installs only on devices whose UDID is in its provisioning profile. Add
the UDID in the Apple Developer account, regenerate the profile and
rebuild.

**Upload through `api.pgyerapp.com` never finished (before 2026-12-06):**
the pgyerapp.com CDN cached GET replies, so `app/buildInfo` returned the
first "still processing" answer on every check. The CDN no longer caches
API replies; polling with POST, as the bundled script does, avoids the
problem with any cache.

## Auth setup confusion

If the user can't find their key:

1. Sign in at https://www.pgyer.com/
2. Open https://www.pgyer.com/account/api
3. Create a key there (a separate key with the **CI 上传 / CI upload**
   preset is best for agents and CI), then either:
   - `export PGYER_API_KEY=<key>` for the current shell, or
   - store it in `~/.config/pgyer/config.json` for persistence, with the
     recipe in SKILL.md's Credentials section (the CLI, the MCP server and
     the script read that file).

Or, on their own computer, run `npx -y @pgyer/cli@latest auth login` (you
can run it for them; see "First use" in SKILL.md): it signs in through the
browser and saves the key for the CLI, the MCP server and the bundled script.

### Login said "successful", but `auth status` says "Not logged in"

CLI 0.3.2 and older saved an empty key when the account had no API key (new
accounts get none by default, and keys are revoked after 180 idle days).
Create a key on https://www.pgyer.com/account/api, then run
`npx -y @pgyer/cli@latest auth login` again. From 0.3.3 the CLI says
"This PGYER account has no API key yet" instead.

### `auth login`: "Browser login requires Human mode"

An older CLI (before 0.3.3) ran without a terminal. Run
`npx -y @pgyer/cli@latest auth login`, or ask the user to run it in their own
terminal window.

If the key was pasted into a chat or repo, treat it as compromised:
delete it on the same page and create a new one.
