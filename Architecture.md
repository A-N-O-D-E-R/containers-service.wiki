# Architecture

```
client (tailnet) ──▶ Traefik :443 ──▶ Sablier plugin ──(gated? wake group)──▶ app container
                         │                                      ▲
                         └──── always-on apps ──────────────────┘
                                      anode-shared-network
           shared-db (postgres) · shared-cache (redis) · shared-nosql (mongo) · garage (S3)
```

## Layout

```
<app>/compose-local.yml   # dev machine, /etc/hosts -> 127.0.0.1
<app>/compose-prod.yml    # server, reached over Tailscale
traefik/                  # traefik.yml (static), dynamic.yml (TLS, transports)
sablier/                  # on-demand controller
scripts/                  # backup.sh, auto-suspend.sh, wol-relay.sh
*.service / *.timer       # systemd units (repo root)
```

Each app folder is its own Compose project (`docker compose -p <app>`).

## Infrastructure services (always on)

| Service | Container | Notes |
|---|---|---|
| traefik | `traefik` | ports 80/443, Docker socket read-only |
| sablier | `sablier` | Docker socket read-write (starts/stops containers) |
| db | `shared-db` | postgres:16, one DB per app (created by `db/initdb`) |
| cache | `shared-cache` | redis 7 |
| nosql | `shared-nosql` | mongo 8 (local only) |
| garage | `garage` | S3 at `s3.anode.com`, also mounted on the host with s3fs (`S3_MOUNT_DIR`) |

## Networking

- A single external network, `anode-shared-network`, created by `manage-container.sh`.
  Traefik always routes through it (`providers.docker.network`).
- Stacks with their own internals (immich, calcom, posthog, penpot prod) also have a private project network.
- Host ports outside Traefik: forgejo SSH `2222`, gitlab SSH `2223`, deluge `6881`, unifi UDP ports.

## Persistence

| Variable | Contents |
|---|---|
| `BACKUP_DIR` | infra data: db, cache, nosql, s3 meta/data, sso, freecad; DB dumps in `dumps/` |
| `S3_DATA_DIR` | app data (prod) |
| `S3_MOUNT_DIR` | s3fs mount of garage (local app data, portainer) |
| `CERTS_DIR` | mkcert wildcard certificate |

Named volumes: penpot assets/postgres, posthog stack.

## Startup order

traefik → sablier → db → cache → nosql → garage → apps. This is enforced by `manage-container.sh '*'`
and by the systemd drop-ins (see [[Systemd]]).
