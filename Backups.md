# Backups (rclone crypt)

`scripts/backup.sh` (installed as `anode-backup`) runs daily through `anode-backup.timer` (03:00,
`Persistent=true`, so it catches up after a suspend).

## Setup (as root)

```bash
sudo rclone config
#  1) "offsite"        any backend (s3, b2, sftp, ...)
#  2) "offsite-crypt"  type crypt, remote = offsite:anode-backup
# store both crypt passwords OFF this server
```

In `.env-<env>`:

```bash
RCLONE_REMOTE=offsite-crypt
WEBHOOK_URL=                 # optional, Discord-style {"content": ...}
MKCERT_CAROOT=/root/.local/share/mkcert   # optional, `mkcert -CAROOT`
```

```bash
sudo anode-backup prod                          # manual run
sudo systemctl enable --now anode-backup.timer
journalctl -u anode-backup                      # logs
```

## What is backed up

| Source | Method | Remote path |
|---|---|---|
| `shared-db`, `immich-postgres`, `penpot-postgres`, `posthog-db` | `pg_dumpall -c`, gzipped | `infra/dumps` |
| `shared-nosql` | `mongodump --archive --gzip` | `infra/dumps` |
| `shared-cache` | `redis-cli SAVE`, then `cache/dump.rdb` | `infra/cache` |
| `BACKUP_DIR` (excluding live `db/`, `nosql/`, `s3/meta/db.lmdb/`) | `rclone sync` | `infra` |
| garage metadata | Garage auto snapshots every 6h (`meta/snapshots`) | `infra/s3/meta/snapshots` |
| `S3_DATA_DIR` (excluding immich pgdata and model cache) | `rclone sync` | `data` |
| `CERTS_DIR`, `MKCERT_CAROOT` | `rclone sync` | `certs`, `mkcert-ca` |
| `.env-<env>` | `rclone copy` | `env` |

DB containers stopped by Sablier are started for the dump; Sablier stops them again after one session.
The script exits non-zero if any step fails.

**Not covered:** penpot assets and posthog clickhouse/kafka/minio named volumes.

## Restore (outline)

```bash
rclone copy offsite-crypt:infra/dumps ./dumps
gunzip -c dumps/shared-db.sql.gz | docker exec -i shared-db psql -U admin -d postgres
docker exec -i shared-nosql mongorestore --archive --gzip -u admin -p "$ADMIN_NOSQL_PASSWORD" < dumps/shared-nosql.archive.gz
```

For garage: restore `s3/data` and the latest snapshot into `s3/meta`, then run
`garage repair -a --yes tables`.
