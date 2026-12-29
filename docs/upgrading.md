# Upgrading Flintbay

Flintbay uses a single Docker image with an embedded database. Before upgrading from 0.1.12
to 0.2.0, record the old image tag or digest, save a verified backup outside the data volume
and review the [migration notes](#widget-and-mcp-release-migrations).

## Standard Upgrade

Complete [Backup Before Upgrade](#backup-before-upgrade) first. If you pinned the image
in Compose, select the published target version before pulling.

```bash
# Pull the configured image
docker compose pull

# Restart with the new image
docker compose up -d
```

That's it. Database migrations run automatically on startup. `docker compose up -d`
recreates the container when its image or environment changes; `docker restart`
alone does not apply new environment values.

## What Happens on Startup

1. PostgreSQL starts (embedded in the container)
2. Redis starts (embedded in the container)
3. Database migrations run automatically (Alembic)
4. API server starts

## Data Persistence

All data lives in the `flintbay_data` Docker volume:
- PostgreSQL database
- Redis persistence (RDB snapshots)
- JWT secret key
- PostgreSQL password
- Backup files

Keeping the volume preserves stored data, but a schema migration can change it and is
not a substitute for a tested backup. Volumes first created before 2026-07-25 have an
additional limitation. See
[Volumes created before 2026-07-25](#volumes-created-before-2026-07-25).

## Breaking Changes

### Widget and MCP release migrations

Upgrading from 0.1.12 to 0.2.0 runs migrations 021–030 at startup:

- **021–023:** Store versioned widget packages, pin recognized legacy widgets to their
  built-in versions and track package selection and palette visibility per workspace.
- **024–027:** Add responsive layouts, optional workspace restrictions on API keys,
  workspace consent for external models, and page-change receipts and undo snapshots.
- **028:** Grant `widget_catalogue:manage` to the `admin` and `editor` roles.
- **029–030:** Record the session limit behind a forced sign-out and store appearance
  overrides for workspaces, screens, pages and widgets.

The new `dashboard` and `full` presets include `widget_catalogue:manage`. Existing
keys that already had `workspace:update` (for example older `full` keys) receive it
automatically, so they keep catalogue access. Other existing keys, such as older
`dashboard` keys, keep their stored scopes, including after rotation: create a new key
to gain it.
Existing unrestricted keys remain unrestricted. Before upgrading,
save a tested, off-volume database backup and record the exact old image tag or digest.
These features are not all present in 0.1.12; check release notes for the image you use.

### MCP data boundaries

On releases with workspace-scoped keys, choose the workspace at key creation to narrow
access; the owner's role and key scopes still apply. See [API keys](api-keys.md).
Sharing device observations and log/health details with external models is off by
default per workspace. A workspace administrator must explicitly enable it in the
workspace settings via a browser session; an API key cannot change it. Configuration
secrets are masked for API-key responses even when consent is enabled. Masking is not
a guarantee that arbitrary free text contains no secrets; review data before sharing.
Package samples are demonstrations, not device observations.

### Optional page renderer

Page preview works without a renderer but returns geometry diagnostics, not screenshots
or visual rendering. An optional isolated `render` Compose profile exists for the
separate renderer; it is not part of the standard public Compose file or main image.
Do not expose its port publicly. A compatible renderer artifact and deployment recipe
must be supplied by a release before enabling it; do not assume one is published.

### Rollback after upgrading to 0.2.0

**Changing only the image tag is not a database rollback.** Stop all writers and retain
the current data and an off-volume backup. The safest path is to restore the verified
pre-upgrade database backup into an isolated datastore using the previous image and
matching configuration, then test before resuming traffic. Do not start the previous
application against the upgraded database. Changes made since that backup will be lost. Restore is
destructive and must not run concurrently with application writers; see
[Restore from Backup](#restore-from-backup). Back up external PostgreSQL separately.

Schema downgrades can stop when appearance overrides, hidden packages, workspace catalogue
selections, available versions or widget references to newer packages would be lost.
Downgrade 028 removes the catalogue permission, its role grants and the scope from stored keys. Downgrade 024
refuses responsive/non-default layouts or off-grid widget geometry.
Downgrade 025 revokes workspace-restricted keys rather than widening their access;
026 deletes stored consent, and 027 deletes page-change receipts and undo snapshots.
Re-upgrading cannot recover those values. Do not force a downgrade by deleting data.

### Volumes created before 2026-07-25

During alpha, the migration history was squashed into a single baseline and
numbering restarted. Revision numbers before and after that change therefore mean
different migrations, and the database records only the number. A volume first
created before 2026-07-25 cannot be upgraded: continuing would either fail part-way
or, worse, skip migrations silently and leave the schema incomplete.

Startup now detects this and stops before changing anything, with a message naming
the recorded version. If you see it, nothing has been damaged — the old container
image still runs against that volume.

To keep your data, export what you need through the API while running the old
image, then start a current release on a fresh volume and re-import. To discard it,
remove the volume and start clean:

```bash
docker compose down
docker volume rm flintbay_data
docker compose up -d
```

A PostgreSQL dump taken from the old volume is **not** a shortcut here: it restores
the old schema, which is what the guard refuses. The export has to go through the
API.

Volumes created on or after 2026-07-25 upgrade normally, and this will not apply to
any future release — numbering is stable now.

### The image now publishes a live-video port

Camera Sources are delivered as WebRTC, which cannot share the HTTP port, so the
image exposes `8189` (UDP and TCP) in addition to `19580`. Nothing breaks if you
upgrade without changing your Compose file — the port simply is not published,
and camera playback uses the LL-HLS fallback over `19580` with about a second
more latency. To get the low-latency path, add:

```yaml
    ports:
      - "19580:19580"
      - "8189:8189/udp"
      - "8189:8189/tcp"
```

and open the port in the host firewall or cloud security group. See
[Live video](environment.md#live-video).

### `FLINTBAY_SUPERADMIN_USERNAMES` was replaced

It named a comma-separated set of accounts and configured nothing else, which left
the deployment administrator unrecoverable without a shell if its password was
lost. It is replaced by two variables:

```yaml
environment:
  FLINTBAY_SUPERADMIN_USERNAME: admin         # one account, not a list
  FLINTBAY_SUPERADMIN_PASSWORD: change-me     # defaults to "admin"
```

The old name is **not** accepted as an alias, because its meaning changed. Startup
logs a warning while it is still present in the environment, so a Compose file that
sets it says so at boot rather than at the first unexplained 403.

Upgrading is safe without editing anything: both new variables default to `admin`,
and the first boot **adopts** an existing `admin` account without touching its
password. If your administrator account has a different name, set
`FLINTBAY_SUPERADMIN_USERNAME` to it before restarting — otherwise that account keeps
working but stops being the deployment administrator, and an `admin` account is
created alongside it.

From then on the account is reconciled with the environment on every start: created
if absent, reactivated if disabled, and its password reapplied whenever
`FLINTBAY_SUPERADMIN_PASSWORD` changes. That last part is the recovery path — lost the
password, change the variable and restart.

### `FLINTBAY_API_ENABLE_DOCS` no longer does anything

From 0.1.11 the image never serves Swagger UI, ReDoc or `/api/openapi.json`, whatever the
environment says. Upgrading needs no edit: if the variable is still set, startup logs a warning and
otherwise ignores it. Remove it from your Compose file to silence the warning. Tooling that fetched
`/api/openapi.json` from a deployment has to get the schema some other way.

## Backup Before Upgrade

```bash
# Create backup
docker exec flintbay /usr/local/bin/backup.sh

# Backups are stored in the volume at /var/lib/flintbay/backups/
# List backups:
docker exec flintbay ls -la /var/lib/flintbay/backups/
```

Copy the new PostgreSQL dump to a protected location outside the data volume. Replace
the timestamp below with the actual filename from the listing. These commands assume
the default container name and a local Bash shell.

```bash
dump=pg_YYYYMMDD_HHMMSS.sql.gz
mkdir -p -m 700 "$HOME/flintbay-backups"
docker cp "flintbay:/var/lib/flintbay/backups/$dump" "$HOME/flintbay-backups/$dump"
gzip -t "$HOME/flintbay-backups/$dump"
```

Stop if any command fails. `gzip -t` checks compression integrity only. Verify the dump
by restoring it into an isolated test database before upgrading. The backup script prunes
old backups in the volume after 7 days.

## Restore from Backup

Stop or isolate all application and external database writers first. Take a separate
backup of the current database before clearing its schema; this operation destroys
the current contents. Use a maintenance environment, not a live deployment.

Use an isolated container running the version that created the backup. Check that it
points to the intended restore database, especially with external PostgreSQL. For the
default all-in-one installation, stop the web listener, MCP and API while leaving
PostgreSQL running. Omit `mcp` if disabled. Keep other writers disconnected.

```bash
docker exec flintbay supervisorctl -c /etc/supervisor/conf.d/flintbay.conf stop caddy mcp api
```

Once the writers have stopped, use the **off-volume** copy from the backup step.
Set `dump` to the actual filename. Allow enough disk space for the uncompressed SQL.
The following Bash block checks the archive before touching PostgreSQL and restores
the schema and data in one transaction:

```bash
(
  set -euo pipefail
  dump=pg_YYYYMMDD_HHMMSS.sql.gz
  sql=$(mktemp "$HOME/flintbay-backups/restore.XXXXXXXX")
  trap 'rm -f "$sql"' EXIT
  gzip -dc "$HOME/flintbay-backups/$dump" > "$sql"
  tail -n 5 "$sql" | grep -q 'PostgreSQL database dump complete'
  docker exec -i flintbay sh -ec '. /etc/flintbay-datastore.env
    PGPASSWORD="$PG_PASS" psql -X -h "$PG_HOST" -p "$PG_PORT" -U "$PG_USER" -d "$PG_NAME" \
      -1 -v ON_ERROR_STOP=1 -c "DROP SCHEMA public CASCADE; CREATE SCHEMA public;" -f -' < "$sql"
  docker restart flintbay
)
```

If a statement fails, `ON_ERROR_STOP=1` stops the restore and `-1` rolls back the
transaction, including the schema drop. Leave writers stopped until the error is
resolved. After a successful restart, sign in and verify your dashboards, connections
and live readings before resuming traffic.

## Pinning a Version

`latest` moves when a stable version is published, and pulling it does not update
a running container — a locally cached image may be older than the tag suggests.
Pin an explicit version in production:

```yaml
services:
  flintbay:
    image: ghcr.io/flintbayhq/flintbay:0.1.12
```

Version tags are immutable: `flintbay:0.1.12` is never rebuilt or overwritten. For a
guarantee that survives even a registry mistake, pin the index digest instead:

```yaml
    image: ghcr.io/flintbayhq/flintbay@sha256:...
```

Resolve the digest for a tag with `docker buildx imagetools inspect
ghcr.io/flintbayhq/flintbay:0.1.12`. When you pin, update the pin deliberately
whenever a security release is published.

### Verifying the image

Each published version is signed with cosign through GitHub OIDC:

```bash
cosign verify \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --certificate-identity-regexp '^https://github\.com/flintbayhq/flintbay-core/\.github/workflows/build\.yml@' \
  ghcr.io/flintbayhq/flintbay:0.1.12
```

After upgrading, confirm the container is running what you intended:

```bash
docker exec flintbay cat /app/release.json
```

It reports `version`, the git revision and `protection` — `nuitka` from 0.1.11 on.

## ARM64 (Jetson / Raspberry Pi)

Nothing to select. Each version is one multi-architecture index covering
`linux/amd64` and `linux/arm64`, so both architectures share the tag and the
digest, and Docker pulls the variant matching the host. The upgrade procedure at
the top of this page is the whole story on ARM64 too.

If an ARM host reports `no matching manifest`, it is pulling through something
that flattened the index — check for a mirror or a proxy in front of the
registry, and confirm the platform with:

```bash
docker buildx imagetools inspect ghcr.io/flintbayhq/flintbay:0.1.12
```

## Troubleshooting Upgrades

| Problem | Fix |
|---------|-----|
| Container won't start after upgrade | Check logs: `docker logs flintbay` — usually a migration issue |
| "cannot be upgraded by this version" | The volume predates 2026-07-25. See [Volumes created before 2026-07-25](#volumes-created-before-2026-07-25) — do not restart, it will not help |
| "relation does not exist" during migration | Restarting repeats the same failure. Check `docker logs flintbay` for the recorded schema version and compare against the section above |
| Lost data after upgrade | You deleted the volume. Restore from backup if available |
| Want to roll back | See [Rollback after upgrading to 0.2.0](#rollback-after-upgrading-to-020); do not merely change the image tag |
