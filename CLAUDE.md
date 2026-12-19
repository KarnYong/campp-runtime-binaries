# CLAUDE.md — Adding / Updating Runtime Versions

How to add a new runtime version to CAMPP end-to-end. Two things get touched:

1. **This repo** (`KarnYong/campp-runtime-binaries`) — hosts the binaries some components mirror (via GitHub Releases).
2. **`runtime-config.json`** (this repo's root, + `runtime-config.json.minisig`) — the signed catalog CAMPP fetches at startup to know what to download + verify (spec 007). Pushing both to `main` updates every install; no CAMPP release needed. `campp/src-tauri/runtime-config.json` is only the bundled offline fallback, synced with `--sync-bundle`.

CAMPP downloads a runtime, computes its SHA-256, and **refuses to run if it doesn't match** the checksum in the config. So the whole job is: get the right file, get its *real* SHA-256, point the config at it.

---

## 🔑 The one rule: hash the real bytes

**Never copy a checksum out of an upstream checksum file without confirming its algorithm and that it's for the actual file.** This has broken the build twice:

- **Caddy's `caddy_<v>_checksums.txt` is SHA-512, not SHA-256.** Grabbing 64 hex chars gives you half a SHA-512 → verification fails.
- **MariaDB's `sha256sums.txt` lists the `.tar.gz.asc` signature line before the `.tar.gz` line.** A naive `head -1` grabs the signature's hash, not the tarball's.

Safe checksum sources (genuine per-file SHA-256): PostgreSQL `.sha256` sidecars, MariaDB `sha256sums.txt` *when anchored to the exact `.tar.gz` name*. Everything else: **download the file and run `sha256sum` yourself.** When in doubt, hash the bytes — it's the only source that can't lie.

---

## Per-component cheat sheet

| Component | Upstream source | Platforms | Mirror to this repo? | Checksum source |
|---|---|---|---|---|
| **PHP** | Win: `downloads.php.net/~windows/releases/` (moves to `/archives/`); Linux+macOS: `dl.static-php.dev/static-php-cli/bulk/` | Win x64 + Linux/macOS x64/arm64 (no Win arm64) | **Yes** — tag `php-<winpatch>` | hash yourself |
| **MySQL** | `cdn.mysql.com/Downloads/MySQL-8.0/…` (see note) | **Win + macOS only** | **Yes** — tag `mysql-<ver>` | hash yourself |
| **phpMyAdmin** | `phpmyadmin.net` | universal zip | **Yes** — tag `phpmyadmin-<ver>` | hash yourself |
| **Caddy** | `github.com/caddyserver/caddy/releases` | all 5 | No — direct URL | ⚠️ checksums.txt is **SHA-512** → hash yourself |
| **MariaDB** | `archive.mariadb.org` (Linux: `bintar-linux-systemd-x86_64/`; Windows: `winx64-packages/mariadb-<v>-winx64.zip`) | **Linux x64 + Windows x64** (Windows ARM64 reuses the x64 zip; no aarch64 bintar, no macOS) | **Yes** — tag `mariadb-<ver>` | REST `files[]` / `sha256sums.txt`, anchored to the exact file name |
| **PostgreSQL** | `github.com/theseus-rs/postgresql-binaries/releases` | all 5 | **Yes** — tag `postgresql-<ver>` (most fragile upstream: third-party repo) | `.sha256` sidecar (real SHA-256) |
| **Adminer** | `github.com/vrana/adminer/releases` | single php file | **Yes** — tag `adminer-<ver>` | hash yourself |
| **Composer** | `getcomposer.org/download/<v>/composer.phar` (versions: `getcomposer.org/versions`) | universal phar | **Yes** — tag `composer-<ver>` | `.sha256sum` sidecar + hash yourself |
| **PHP CLI** (`php_cli`) | static-php `php-<v>-cli-{linux,macos}-{x86_64,aarch64}.tar.gz` | Linux + macOS only (Windows uses `php.exe` from the PHP zip) | **Yes** — tag `php_cli-<ver>` | hash yourself. **Version must equal the php entry's php-fpm file version**; ids match the `php` ids. The script pins it automatically. |
| **Node.js** (`node`) | `nodejs.org/dist/v<v>/node-v<v>-{win-x64,win-arm64}.zip`, `-{linux,darwin}-{x64,arm64}.tar.gz`; versions: `nodejs.org/dist/index.json` | all 6 | No — direct URL | `SHASUMS256.txt` (real SHA-256) anchored to the exact file name; the script also hashes the bytes. **LTS lines only** (ids `node-<major>`); the newest Active LTS is the default. App needs >= 0.7.0 (`min_app_version`). |
| **ngrok** | `bin.ngrok.com` | all 5 | **Never** — proprietary, no redistribution | n/a (no checksum field) |

**DB platform split (keep it):** MySQL serves Windows + macOS, MariaDB serves Linux **and Windows** (on Windows the user picks MySQL or MariaDB; MySQL is the default). PostgreSQL serves all five. Linux MySQL is out: it needs the system `libaio`.

### Component notes
- **PHP patch mismatch is normal.** Windows (php.net) and Linux/macOS (static-php.dev) ship different patch numbers; static-php lags. One config entry can carry different patches per platform (e.g. Win 8.4.25, Linux/mac 8.4.23). Set `version` to the Windows patch.
- **MySQL download is fussy.** `dev.mysql.com/get/…` and HEAD requests are blocked (Oracle edge / datacenter IPs). Download with a GET + browser UA straight from the CDN:
  `curl -sL -A "Mozilla/5.0" "https://cdn.mysql.com/Downloads/MySQL-8.0/<file>" -o <file>`
  macOS builds are tagged by OS (`macos15-x86_64`, `macos15-arm64`) — confirm the exact suffix before downloading. Windows has no arm64 build; reuse the x64 zip for `windowsArm64` (same URL + same checksum).
- **Caddy filenames:** `caddy_<v>_windows_amd64.zip`, `_windows_arm64.zip`, `_linux_amd64.tar.gz`, `_mac_amd64.tar.gz`, `_mac_arm64.tar.gz`.

---

## Workflow

### Automated: `scripts/update_runtimes.py` (use this first)

Runs the steps below for every component, following the rules on this page.

- `python scripts/update_runtimes.py`: check-only report. It never changes anything.
- `--apply --only <comp,...>`: downloads each file, hashes it itself, and mirrors PHP/MySQL/phpMyAdmin to releases. It asks before creating a release (`--yes` skips the prompt). It updates each release line's entry in place, except Caddy, which gets a new entry that becomes the default. It then verifies.
- `--verify [--deep]`: checks that the JSON parses and has exactly one default per component, that every URL responds, and that mirror digests match. With `--deep`, it also re-downloads and re-hashes.
- New major lines (e.g. PHP 8.6) are reported only. Add them by hand using the steps below. ngrok is report-only too.
- Run `python scripts/test_update_runtimes.py` after changing the script.

The manual steps below remain the fallback, and the reference for what the script does.

### A) Direct-upstream components (Caddy, ngrok)
No upload. Just get real SHA-256s and add the config entry pointing at the upstream URL.

```bash
# Example: hash a file yourself (the always-safe method)
curl -sL -A "Mozilla/5.0" "<upstream-url>" -o /tmp/f && sha256sum /tmp/f

# PostgreSQL — trust the sidecar (real SHA-256):
curl -sL "<...>/postgresql-<v>-<target>.tar.gz.sha256" | grep -oiE '[0-9a-f]{64}' | head -1

# MariaDB — anchor to the exact tarball, NOT the .asc line:
curl -sL "https://archive.mariadb.org/mariadb-<v>/bintar-linux-systemd-x86_64/sha256sums.txt" \
  | grep -iE "mariadb-<v>-linux-systemd-x86_64\.tar\.gz$" | grep -oiE '^[0-9a-f]{64}'
```

### B) Mirrored components (PHP, MySQL, phpMyAdmin, PostgreSQL, MariaDB, Adminer)
Download from upstream → hash → upload here → point config at this repo.

```bash
# 1. download from upstream (PowerShell Invoke-WebRequest is fine EXCEPT MySQL — see note above)
# 2. hash:
sha256sum <files>
# 3. one release per version, tag matches the config URL (php-<ver> / mysql-<ver> / phpmyadmin-<ver>):
gh release create <tag> --repo KarnYong/campp-runtime-binaries --title "<Name> <ver>" --notes "<...>"
gh release upload <tag> --repo KarnYong/campp-runtime-binaries <file1> <file2> ...
# 4. verify assets landed:
gh release view <tag> --repo KarnYong/campp-runtime-binaries --json assets --jq '.assets[].name'
```

---

## `runtime-config.json` structure

Lives at this repo's root (canonical, signed); `campp/src-tauri/runtime-config.json` is a copy. Each component has a `versions` array. A version entry:

```json
{
  "id": "php-8.4",                 // stable id, referenced elsewhere
  "version": "8.4.25",             // headline patch (Windows patch for PHP)
  "selected": false,               // exactly ONE per component is true = the default
  "display_name": "PHP 8.4.25 (Active Support)",
  "eol": false,
  "lts": false,
  "checksums": {                   // real SHA-256 per platform key
    "windowsX64": "…", "windowsArm64": "…",
    "linuxX64": "…", "linuxArm64": "…",
    "macOSX64": "…", "macOSArm64": "…"
  },
  "urls": {                        // same keys → download URLs
    "windowsX64": "https://…", ...
  }
}
```

Rules:
- **Platform keys:** `windowsX64`, `windowsArm64`, `linuxX64`, `linuxArm64`, `macOSX64`, `macOSArm64`. **Omit keys a platform doesn't ship** (e.g. MariaDB LTS = `linuxX64` only; MySQL = no `linux*`). The downloader tolerates missing keys.
- **Single-file components** (phpMyAdmin, Adminer) use flat `"checksum"` + `"url"` instead of the `checksums`/`urls` maps.
- **`selected`:** keep exactly one `true` per component. Adding a new version → leave it `false` unless you intend to change the default. (Caddy is the exception where the newest patch is promoted to the selected "Latest".)
- Adding a version = **append** an entry, don't disturb existing defaults.
- **`min_app_version`** (optional, `X.Y.Z`): older CAMPP builds hide the entry. Use it for a runtime that needs new app code (e.g. a new DB major). A breaking format change goes to a new file (`runtime-config-v2.json`), never into v1.
- **Fallback:** mirrored entries keep the original upstream URL in `fallback_urls` (same platform keys) or `fallback_url` (single-file). The app tries the mirror first and the fallback on any failure; both must match the same checksum. The script writes these automatically; `--mirror-existing` moves pre-existing upstream entries onto the mirror once.

---

## Signing and publishing the catalog (spec 007)

The app only uses an online/cached catalog whose minisign signature verifies against `PUBLIC_KEY` in `campp/src-tauri/src/runtime/catalog.rs`.

- **Key**: `~/.campp-catalog/catalog-key.pem` (Ed25519 PEM; override with `CAMPP_CATALOG_KEY`, password via `CAMPP_CATALOG_KEY_PASSWORD` or prompt). Never commit it. Back it up: losing it means a CAMPP release with a new public key.
- `--gen-key`: create the key once (refuses to overwrite) and print the public key to embed.
- `--apply` / `--mirror-existing`: load the key **before** any download (missing key = exit 1, nothing written), then write the catalog and its signature together.
- `--sign`: re-sign after a hand edit. `--verify` fails on a missing/bad signature.
- **Publish**: commit `runtime-config.json` **and** `runtime-config.json.minisig` in one commit, push `main`. Installs pick it up on next start (raw GitHub CDN caches ~5 min).
- **Before a CAMPP release**: `python scripts/update_runtimes.py --sync-bundle` (verifies, then copies the catalog into the app), commit in `campp/`.
- **Line endings**: the catalog is LF and `.gitattributes` marks it `-text`, so git can't rewrite the signed bytes. Keep it that way.
- Needs the `cryptography` Python package (signing only).

---

## AI agent prompt list (`agent-prompts.json`)

The templates behind CAMPP's **AI prompt** (sidebar) / Sites > **Generate AI prompt** (Reload list fetches them). Same trust as the catalog: signed with the catalog key, and the app ignores an unsigned or tampered list. These prompts are pasted into agents that run commands, so review every edit as code.

- Format v1: `{"version": 1, "prompts": [{"id", "group", "label", "requires": ["php"|"composer"|"node"|"postgresql"], "databases": ["mysql"|"postgresql"], "task": [lines]}]}`. `group` is the dialog's Category picker; `databases` lists what the task supports (empty = no DB; PostgreSQL is offered only when installed). Placeholders in `task`: `{{name}} {{db}} {{url}} {{webPort}} {{dbName}} {{dbPort}} {{password}} {{describe}}` (dbName/dbPort/password follow the chosen database) and `{{db:mysql text|postgresql text}}`, e.g. `DB_CONNECTION={{db:mysql|pgsql}}`. Never build the file with Python `str.format`: it turns `{{x}}` into `{x}`.
- Languages (optional, newer apps): `frame` holds the prompt's fixed English sentences (`intro`, `projects`, `path`, `mysql`, `pgsql`, `ports`, `missing`, `outro`, `describe`, `passwordMysql`, `passwordPg`, with `{{placeholders}}`); `languages: [{code, name, line, frame}]` lists the prompt languages, each with its native first line and translated frame; each prompt's `tasks: {code: [lines]}` translates `task` line for line. A prompt is fully in a language only when that template has `tasks[code]`; otherwise it stays English with a reply-in-that-language line on top. Translations must keep every `{{placeholder}}`, command, path, env line and URL byte-for-byte; when adding a template, translate it for every language (or leave `tasks` out and it falls back to English). The app adds the environment facts (paths, versions, ports) itself. The app fills `{{password}}` with the user's real local root password at runtime; never put real secrets in the list itself.
- After editing: `python scripts/update_runtimes.py --sign --config agent-prompts.json`, commit `agent-prompts.json` + `.minisig` together, push `main`.
- Before a CAMPP release: `python scripts/update_runtimes.py --sync-bundle --config agent-prompts.json` (copies the built-in fallback to `campp/src-tauri/agent-prompts.json`).
- A breaking format change goes to `agent-prompts-v2.json`, never into v1.

---

## Always verify before declaring done

```bash
# JSON parses:
python -c "import json; json.load(open('runtime-config.json')); print('ok')"

# Every new URL resolves (note: use GET-range, not HEAD — GitHub/MySQL reject HEAD; strip CR on Windows):
curl -sL --retry 2 -r 0-0 -o /dev/null -w "%{http_code}\n" "<url>"   # expect 200 or 206

# Definitive checksum check: download the real file, sha256sum it, compare to config.
```

⚠️ **Windows CRLF gotcha:** files/URLs read in Bash on this host carry trailing `\r`. Strip with `tr -d '\r'` or `${u%$'\r'}` before feeding to `curl`/comparisons, or you'll get spurious `000` connection failures and false checksum mismatches.
