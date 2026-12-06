# Bundled scripts

## `pgyer_upload.sh`

A production-grade Bash script that uploads `.ipa` / `.apk` / `.hap` packages
to PGYER using the new two-step COS upload flow.

**Source:** copied verbatim from PGYER's official sample repository
[`PGYER/upload-app-api-example`](https://github.com/PGYER/upload-app-api-example/tree/main/shell-demo).
See `UPSTREAM-README.md` for the original documentation.

**Why bundled:** the script handles details that are tedious to redo
(multi-domain failover, DoH DNS resolution, large-file streaming, all
optional upload parameters). Rather than reinvent these in this skill,
we ship the upstream script directly.

### Quick usage

The script finds the API key itself: `-k` first, then `$PGYER_API_KEY`, then
the login saved by the PGYER CLI (`pgyer auth login`). Prefer the
environment variable over `-k`: a key on the command line shows up in the
process list and shell history.

```bash
export PGYER_API_KEY=<key>
./pgyer_upload.sh /path/to/app.apk                       # keeps the app's install setting
./pgyer_upload.sh -t 2 -p secret /path/to/app.ipa         # password install
./pgyer_upload.sh -t 3 /path/to/app.ipa                   # invite-only install
./pgyer_upload.sh -d "fix login bug" /path/to/app.apk     # with release notes
./pgyer_upload.sh -j /path/to/app.apk                     # also print the full JSON result
```

Run with `-h` for the full option list. After publishing, the script prints
`Build: https://<domain>/<buildKey>`, the link that installs exactly this
build, and `URL:`, the app's download page.

### In CI

Commit a copy of this script to the repository (for example
`ci/pgyer_upload.sh`) instead of downloading it at run time, set
`PGYER_API_KEY` as a secret variable, and run it with `set -o pipefail` when
you pipe its output, so a failed upload fails the job. The GitLab CI
templates in `examples/gitlab-ci/` show the pattern.

### Keys kept in `~/.pgyer/config`

Earlier versions of this skill stored the key as `api_key=...` in
`~/.pgyer/config`, which the script does not read. Pass it through the
environment for that one command:

```bash
PGYER_API_KEY="$(sed -n 's/^api_key=//p' ~/.pgyer/config)" ./pgyer_upload.sh /path/to/app.apk
```

### Updating this copy

The copy matches upstream commit `8f4847f` (2026-12-06). To re-pull:

```bash
curl -fsSL \
  https://raw.githubusercontent.com/PGYER/upload-app-api-example/main/shell-demo/pgyer_upload.sh \
  -o pgyer_upload.sh && chmod +x pgyer_upload.sh
curl -fsSL \
  https://raw.githubusercontent.com/PGYER/upload-app-api-example/main/shell-demo/README.md \
  -o UPSTREAM-README.md
```
