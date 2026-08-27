# Nexus Theme Manager for IT Flow

> A safe, lifecycle-managed way to apply the Nexus interface theme to a precisely supported ITFlow installation.

[![Latest release](https://img.shields.io/github/v/release/ithealthtech/nexus-theme-manager-for-itflow?display_name=tag&sort=semver)](https://github.com/ithealthtech/nexus-theme-manager-for-itflow/releases/latest)
[![CI](https://github.com/ithealthtech/nexus-theme-manager-for-itflow/actions/workflows/ci.yml/badge.svg)](https://github.com/ithealthtech/nexus-theme-manager-for-itflow/actions/workflows/ci.yml)
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://github.com/ithealthtech/nexus-theme-manager-for-itflow/blob/main/LICENSE)
[![ITFlow compatibility](https://img.shields.io/badge/ITFlow-26.08-2f7d32.svg)](https://github.com/itflow-org/itflow)

This guide covers installation, configuration, everyday operation, upgrades, rollback, recovery, and troubleshooting for **Nexus Theme Manager 2.0.0**. The manager adds a cohesive dark customer experience and a high-density technician interface without adding a privileged web installer, database migration, remote asset, or tracking dependency.

> [!IMPORTANT]
> Version 2.0.0 supports **ITFlow 26.08 at commit `ccaa45b0ae9900ad731a6491559f65ff8d87a8f3` only**. The `doctor` command deliberately refuses newer, older, missing, or locally modified baseline templates. Never bypass this protection by copying payload files manually.

## At a glance

| Item | Supported value |
|---|---|
| Theme Manager | 2.0.0 |
| Theme payload | 26.08.2 |
| ITFlow release | 26.08 |
| ITFlow commit | `ccaa45b0ae9900ad731a6491559f65ff8d87a8f3` |
| Runtime | PHP 8.1+ using the CLI SAPI |
| Primary target | Debian/Ubuntu ITFlow installations |
| Default state root | `/var/lib/nexus-itflow-theme` |
| Managed content | 12 PHP templates plus `css/nexus-theme.css` |

## Design overview

- Authentication and customer-facing pages use a spacious, dark-first interface.
- Technician and administrator pages retain a light, information-dense workspace within a cohesive dark navigation shell.
- Persistent labels, visible focus treatment, reduced-motion handling, print normalization, and narrow-screen table containment are preserved.
- Password recovery, MFA, role choice, remember-me, and Microsoft Entra paths remain available when configured in ITFlow.
- Company name, logo, favicon, user identity, permissions, modules, custom links, and white-label behavior continue to come from ITFlow—not from the theme package.

## How the lifecycle works

```text
not installed --install/adopt--> enabled --disable--> disabled
                                  ^               |
                                  |----enable-----|

enabled/disabled --uninstall--> not installed + archived recovery state
enabled/disabled --uninstall --purge--> not installed
```

- **Install** validates the exact ITFlow baseline, backs up originals outside the web root, and activates the theme atomically.
- **Disable** restores the original templates but keeps protected state and backups, making it the preferred visual rollback.
- **Enable** reapplies the verified payload after a disable.
- **Uninstall** restores originals and archives recovery state by default.
- **Purge uninstall** restores originals and permanently removes the recovery state.
- **Adopt** records an already-present, byte-for-byte exact payload without rewriting live ITFlow files.

## Before you install

Complete every item below on a staging instance first, then repeat the accepted procedure in production.

- Confirm the ITFlow release and checkout are exactly supported.
- Create an ITFlow application-file backup and a database backup.
- Test that the backups can be read and record where they are stored.
- Confirm `php -v` reports PHP 8.1 or newer and the CLI SAPI.
- Ensure the operator can use `sudo` and can gracefully reload the web/PHP service.
- Identify the ITFlow document root, such as `/var/www/itflow.example.com`.
- Plan a short maintenance window and active-session communication.
- Download the **versioned release ZIP**, not an arbitrary branch archive.

> [!CAUTION]
> The manager changes PHP templates inside the ITFlow document root. Although every write is backed up and conflict-checked, an application and database backup is still required before production installation.

## Installation

### 1. Install command-line prerequisites

On Debian or Ubuntu:

```bash
sudo apt-get update
sudo apt-get install -y ca-certificates curl unzip
php -v
```

If `php` is not installed, use the PHP package appropriate for the same supported runtime family as the ITFlow server. The manager requires CLI PHP 8.1 or newer.

### 2. Download and verify the release

Set the version once, download both the tested ZIP and its adjacent checksum, and verify before extraction:

```bash
nexus_version="2.0.0"
nexus_asset="Nexus-Theme-Manager-for-ITFlow-${nexus_version}"
nexus_download_dir="$HOME/Downloads/nexus-theme-manager"

mkdir -p "$nexus_download_dir"
cd "$nexus_download_dir"

curl --fail --location --remote-name \
  "https://github.com/ithealthtech/nexus-theme-manager-for-itflow/releases/download/v${nexus_version}/${nexus_asset}.zip"
curl --fail --location --remote-name \
  "https://github.com/ithealthtech/nexus-theme-manager-for-itflow/releases/download/v${nexus_version}/${nexus_asset}.zip.sha256.txt"

sha256sum --check "${nexus_asset}.zip.sha256.txt"
```

Expected result:

```text
Nexus-Theme-Manager-for-ITFlow-2.0.0.zip: OK
```

Stop if the result is anything other than `OK`. The outer checksum is the authenticity/integrity boundary for the package; the manager then validates every packaged baseline and payload file against `manifest.json`.

### 3. Extract outside the web root

```bash
sudo unzip -q "${nexus_asset}.zip" -d /opt
cd "/opt/${nexus_asset}"
```

Keep the manager outside the ITFlow document root. A typical layout is:

```text
/opt/Nexus-Theme-Manager-for-ITFlow-2.0.0/   manager package
/var/www/itflow.example.com/                  ITFlow document root
/var/lib/nexus-itflow-theme/                   protected state and backups
```

### 4. Run the non-mutating preflight

Replace the example root with the real ITFlow document root:

```bash
sudo php manager.php doctor --root /var/www/itflow.example.com
```

A successful preflight resembles:

```text
READY: Preflight passed. This ITFlow checkout is compatible with the package.
package_version: 2.0.0
theme_version: 26.08.2
itflow_release: 26.08
itflow_commit: ccaa45b0ae9900ad731a6491559f65ff8d87a8f3
```

`doctor` changes nothing. It checks the package, exact target templates, and PHP payload syntax. If it reports an incompatibility, read [Troubleshooting](#troubleshooting); do not force the installation.

### 5. Install and enable

Interactive installation:

```bash
sudo php manager.php install --root /var/www/itflow.example.com
```

Non-interactive installation after the preflight has passed:

```bash
sudo php manager.php install --root /var/www/itflow.example.com --yes
```

The optional wrapper is equivalent:

```bash
sudo ./install.sh --root /var/www/itflow.example.com --yes
```

Expected result:

```text
INSTALLED: Theme installed and verified. Reload the web/PHP service to clear opcode caches.
mode: enabled
```

During installation, the manager:

1. Acquires a per-instance operation lock.
2. Validates package checksums and exact upstream baseline hashes.
3. Lints every payload PHP file.
4. Saves original files, ownership, group, and modes under protected state storage.
5. Activates managed files with same-directory temporary files and atomic rename on Linux.
6. Verifies the final enabled state.
7. Attempts automatic rollback if activation fails.

### 6. Reload the PHP/web service

Use the graceful reload appropriate for the server. For Apache:

```bash
sudo systemctl reload apache2
```

For PHP-FPM, reload the installed service name, for example:

```bash
sudo systemctl reload php8.2-fpm
```

Do not copy a service name blindly; confirm the service actually used by the ITFlow host.

### 7. Verify and smoke-test

```bash
sudo php manager.php verify --root /var/www/itflow.example.com
sudo php manager.php status --root /var/www/itflow.example.com
```

Then test in a private browser window:

- Login with password and, if enabled, MFA and Entra ID.
- Password-reset request and reset page.
- Customer portal home, ticket list, new request, and ticket conversation.
- Technician ticket queue, client navigation, forms, tables, and modals.
- Administrator navigation and at least one settings page.
- Mobile-width navigation and one table-heavy page.
- Any integration or custom link your deployment depends on.

## Configuration

The Theme Manager intentionally has no database settings page or separate theme configuration file. This keeps the package outside the web attack surface and lets ITFlow remain the source of truth.

### ITFlow branding and white-label settings

Continue to manage these values in ITFlow:

- Company/application name
- Company logo and favicon
- White-label attribution behavior
- User and client identity
- Enabled modules and permission-controlled menus
- Custom navigation links
- User-selectable dark mode

The theme reads the same ITFlow/session values as the upstream templates. Reinstalling the theme is not required after ordinary branding changes; refresh the page or clear the relevant application/browser cache if needed.

### State storage

By default, state and original-file backups are stored outside the web root:

```text
/var/lib/nexus-itflow-theme/
  <instance-id>.lock
  <instance-id>/
    state.json
    original/
      ...exact pre-install files...
  archives/
    <instance-id>-<UTC timestamp>/
      state.json
      original/
```

Security modes are restrictive: state files use `0600`; state and backup directories use `0700`.

To use another location, pass `--state-root` on the very first lifecycle command and then pass the **same value on every later command**:

```bash
sudo php manager.php doctor \
  --root /var/www/itflow.example.com \
  --state-root /srv/secure/nexus-theme-state

sudo php manager.php install \
  --root /var/www/itflow.example.com \
  --state-root /srv/secure/nexus-theme-state \
  --yes
```

The state root must be local, protected from web access, writable by the lifecycle operator, and included in the server's recovery plan. Do not place it beneath the ITFlow document root.

### Multiple ITFlow instances

Each canonical document-root path receives a deterministic instance ID, so one state root can safely track multiple ITFlow instances. Always supply the intended `--root`; never assume the current working directory selects an instance.

### JSON output for monitoring

Add `--json` to any command for machine-readable output:

```bash
sudo php manager.php status \
  --root /var/www/itflow.example.com \
  --json
```

Example shape:

```json
{
  "status": "healthy",
  "mode": "enabled",
  "message": "Managed files match the recorded state.",
  "issues": [],
  "package_version": "2.0.0",
  "theme_version": "26.08.2"
}
```

Use the process exit code as the primary automation signal:

| Code | Meaning |
|---:|---|
| `0` | Success |
| `2` | Invalid usage or cancelled prompt |
| `3` | Conflict or incompatible ITFlow baseline |
| `4` | Verification failure |
| `5` | Operation failure |

## Everyday command reference

All examples assume the shell is inside the extracted package directory.

| Goal | Command | Changes ITFlow files? |
|---|---|:---:|
| Check compatibility | `sudo php manager.php doctor --root /var/www/itflow.example.com` | No |
| Install and enable | `sudo php manager.php install --root /var/www/itflow.example.com --yes` | Yes |
| Adopt an exact manual payload | `sudo php manager.php adopt --root /var/www/itflow.example.com --yes` | No live-file rewrite |
| Inspect mode and drift | `sudo php manager.php status --root /var/www/itflow.example.com` | No |
| Verify integrity and syntax | `sudo php manager.php verify --root /var/www/itflow.example.com` | No |
| Temporarily restore upstream UI | `sudo php manager.php disable --root /var/www/itflow.example.com --yes` | Yes |
| Reapply after disable | `sudo php manager.php enable --root /var/www/itflow.example.com --yes` | Yes |
| Remove and archive recovery state | `sudo php manager.php uninstall --root /var/www/itflow.example.com --yes` | Yes |
| Remove and delete recovery state | `sudo php manager.php uninstall --root /var/www/itflow.example.com --yes --purge` | Yes |
| Display built-in help | `php manager.php help` | No |

> [!TIP]
> Run `status` before and `verify` after every planned lifecycle change. Reload the PHP/web service after `install` or `enable` to clear opcode caches.

## Operational playbooks

### Temporarily disable the theme

Use this for visual rollback, troubleshooting, or preparation for an ITFlow update:

```bash
sudo php manager.php status --root /var/www/itflow.example.com
sudo php manager.php disable --root /var/www/itflow.example.com --yes
sudo systemctl reload apache2
sudo php manager.php verify --root /var/www/itflow.example.com
```

The 12 original templates become active, the theme-owned stylesheet is removed, and protected manager state is retained.

### Re-enable the theme

```bash
sudo php manager.php enable --root /var/www/itflow.example.com --yes
sudo systemctl reload apache2
sudo php manager.php verify --root /var/www/itflow.example.com
```

Enable is refused if the original files changed while the theme was disabled.

### Normal uninstall

```bash
sudo php manager.php status --root /var/www/itflow.example.com
sudo php manager.php uninstall --root /var/www/itflow.example.com --yes
sudo systemctl reload apache2
```

Normal uninstall restores originals and moves active manager state into a timestamped archive. Keep that archive until the upstream interface and business workflows pass acceptance testing.

### Purge uninstall

```bash
sudo php manager.php uninstall \
  --root /var/www/itflow.example.com \
  --yes \
  --purge
```

> [!WARNING]
> `--purge` permanently removes Theme Manager recovery state after restoring originals. Use it only when separate backups are verified and the archived state is no longer needed.

### Adopt an existing exact manual installation

If the exact same 2.0.0 payload was manually copied before the lifecycle manager was introduced:

```bash
sudo php manager.php doctor --root /var/www/itflow.example.com
sudo php manager.php adopt --root /var/www/itflow.example.com --yes
sudo php manager.php verify --root /var/www/itflow.example.com
```

Adoption requires all 13 live files to match the package exactly. It writes protected state and original baseline backups but does not rewrite live ITFlow files. Any mismatch is refused.

### Migrate from Theme Manager 1.0.0

Version 2.0.0 uses a new brand-neutral package identity, stylesheet namespace, and state root. Do not install it over an enabled 1.0.0 payload.

1. With the **extracted 1.0.0 manager**, verify and uninstall the old theme:

   ```bash
   sudo php /opt/theme-manager-1.0.0/manager.php verify \
     --root /var/www/itflow.example.com

   sudo php /opt/theme-manager-1.0.0/manager.php uninstall \
     --root /var/www/itflow.example.com \
     --yes
   ```

2. With the extracted 2.0.0 manager, preflight and install:

   ```bash
   sudo php /opt/Nexus-Theme-Manager-for-ITFlow-2.0.0/manager.php doctor \
     --root /var/www/itflow.example.com

   sudo php /opt/Nexus-Theme-Manager-for-ITFlow-2.0.0/manager.php install \
     --root /var/www/itflow.example.com \
     --yes
   ```

3. Reload the PHP/web service and complete the smoke-test checklist.
4. Retain the archived 1.0.0 recovery state until acceptance is complete.

### Update ITFlow safely

Do **not** run the ITFlow updater over an enabled theme.

1. Record `status` and run `verify`.
2. Disable or uninstall the theme.
3. Update ITFlow and complete its migrations and application tests.
4. Obtain a Theme Manager release whose manifest explicitly supports the new ITFlow revision.
5. Run that release's `doctor` command.
6. Install only after the new preflight passes.
7. Reload services and repeat smoke testing.

Because ITFlow does not currently expose native theme hooks or a template override registry, compatibility cannot safely be assumed across template revisions.

## Understanding safety and conflicts

The manager has no force-overwrite option by design.

- Install requires every managed upstream template to match the supported baseline.
- Enable requires the exact backed-up originals to still be active.
- Disable and uninstall require the active managed payload to match its recorded hash.
- Package payload and baseline files must match `manifest.json`.
- PHP payload files must pass `php -l` before activation.
- A per-instance lock prevents concurrent lifecycle operations.
- An interrupted or failed installation attempts rollback.

If an administrator, ITFlow update, or emergency patch changes a managed file, the manager reports a conflict instead of silently overwriting the change. Preserve and review the changed file, determine its source, restore a known state deliberately, and rerun `status` before another lifecycle operation.

## Troubleshooting

| Symptom | Likely cause | Safe response |
|---|---|---|
| `php: command not found` | CLI PHP is missing or not on `PATH` | Install/enable the supported CLI PHP package; confirm with `php -v`. |
| `--root is required` | Document root was omitted | Add the absolute ITFlow document root after `--root`. |
| `Compatibility check failed. No files were changed` | Wrong ITFlow revision, missing template, or local modification | Confirm the ITFlow commit and compare the reported files; obtain a compatible Theme Manager release. |
| `Package integrity check failed` | Corrupt extraction or modified package file | Delete the extracted copy, re-download the versioned ZIP and checksum, verify, and extract again. |
| `Theme manager state already exists` | The instance is already managed | Use `status`, `verify`, `enable`, `disable`, or `uninstall`; do not install twice. |
| `managed file changed after installation` | Drift from an update or manual edit | Preserve the changed file, identify the owner/change, and resolve explicitly. The manager will not overwrite it. |
| `original file changed while the theme was disabled` | ITFlow was updated or edited while disabled | Do not enable the old payload. Obtain a Theme Manager release compatible with the new revision. |
| Theme appears unchanged after success | Opcode or browser cache still holds old assets | Gracefully reload the actual PHP/web service and hard-refresh a private browser window. |
| Permission denied under `/var/lib` | Operator lacks required privileges | Run lifecycle commands with the expected `sudo` access, or choose a protected custom state root consistently. |
| State not found after using a custom location | `--state-root` was omitted or changed | Repeat the command with the exact state-root path used during installation. |
| Operation reports a lock | Another lifecycle process is active or a previous process ended unexpectedly | Confirm no manager process is running before investigating the instance lock. Never remove a live lock. |

Start every investigation with read-only commands:

```bash
sudo php manager.php status --root /var/www/itflow.example.com
sudo php manager.php verify --root /var/www/itflow.example.com
```

For structured diagnostic capture:

```bash
sudo php manager.php status --root /var/www/itflow.example.com --json
sudo php manager.php verify --root /var/www/itflow.example.com --json
```

Review output before sharing it publicly, and never post production configuration, credentials, database content, customer information, private screenshots, or protected state files.

## Package map

```text
manager.php       Lifecycle engine and CLI
manifest.json     Package identity, compatibility pin, and file hashes
payload/          Themed templates and css/nexus-theme.css
baseline/         Exact supported upstream templates
docs/             Architecture, design, changed-file, release, and test notes
tests/            Isolated lifecycle test suite
install.sh        Optional install wrapper
uninstall.sh      Optional uninstall wrapper
SHA256SUMS.txt    Package-level source checksum manifest
```

The manager adds no SQL migration, vendor package, JavaScript bundle, remote font, tracker, or externally hosted runtime asset.

## Frequently asked questions

### Is this an official ITFlow project?

No. It is an independent GPL-3.0 integration that packages modified ITFlow templates. ITFlow remains a separate upstream project.

### Why isn't this installed from an ITFlow administration page?

The supported ITFlow revision does not provide a plugin loader, theme manifest, template override registry, or lifecycle hooks. A privileged web installer would add attack surface while still patching templates, so the manager runs through the existing PHP CLI and stays outside the document root.

### Can I install it on a newer ITFlow release?

Only when a Theme Manager release explicitly names that ITFlow release and commit in `manifest.json`. `doctor` must pass without modification.

### Can I edit `nexus-theme.css` after installation?

Not if you want managed verification, disable, and uninstall to remain conflict-safe. A local edit is detected as drift. Build and test a new compatibility package instead.

### Does the theme replace my company branding?

No. Company identity and white-label behavior remain dynamic ITFlow configuration. The package supplies visual structure and tokens, not a hard-coded operator identity.

### Does disable delete my backups?

No. Disable restores upstream templates while retaining state and original-file backups. Normal uninstall archives that state; only `uninstall --purge` deletes it.

### Does the manager change the database?

No. It does not add a schema migration or change ITFlow database configuration.

## Support and further reading

- [Latest release and verified ZIP](https://github.com/ithealthtech/nexus-theme-manager-for-itflow/releases/latest)
- [Project README](https://github.com/ithealthtech/nexus-theme-manager-for-itflow#readme)
- [Architecture](https://github.com/ithealthtech/nexus-theme-manager-for-itflow/blob/main/docs/architecture.md)
- [Design specification](https://github.com/ithealthtech/nexus-theme-manager-for-itflow/blob/main/docs/design-spec.md)
- [Changed-file manifest](https://github.com/ithealthtech/nexus-theme-manager-for-itflow/blob/main/docs/changed-files.md)
- [Verification report](https://github.com/ithealthtech/nexus-theme-manager-for-itflow/blob/main/docs/test-report.md)
- [Security policy](https://github.com/ithealthtech/nexus-theme-manager-for-itflow/security/policy)
- [Reproducible defects](https://github.com/ithealthtech/nexus-theme-manager-for-itflow/issues)
- [General questions and discussion](https://github.com/ithealthtech/nexus-theme-manager-for-itflow/discussions)

---

Nexus Theme Manager for IT Flow is licensed under GPL-3.0 because it packages modified ITFlow templates. Use it only with the exact compatibility target declared by the release.
