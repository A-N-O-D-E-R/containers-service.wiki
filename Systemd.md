# Systemd

```bash
sudo ./install.sh
```

`install.sh` (run as root, from a checkout or piped):
- installs missing dependencies (git, docker, compose, keepassxc-cli); warns about missing mkcert, s3fs, rclone and tailscale
- clones or updates the repo into `INSTALL_DIR` (default `/opt/anode`, branch `BRANCH`, default `master`)
- asks for storage paths and Garage buckets, generates secrets, stores them in a KeePassXC DB
  (`anode-service.db`), and writes `.env-local`
- lets you pick services (`all`, or comma-separated names; non-interactive: `SERVICES=traefik,sablier,db,...`)
- symlinks `/usr/local/bin/anode-container`, `anode-backup` and `anode-suspend` to the repo scripts
- symlinks the repo's `*.service`, `*.target` and `*.timer` files into `/etc/systemd/system` and enables the selected apps
- writes `anode-container@<app>.service.d/order.conf`: `After=` traefik and sablier,
  plus `Requires=` db/cache for apps that reference `shared-db` / `shared-cache`

Include `sablier` in the selection: gated apps depend on it.
The generated env file has no `TRAEFIK_DASHBOARD_AUTH`, `RCLONE_REMOTE` or suspend settings.
Add them from `.env.exemple`.

Tests: `bats .tests/install.bats`

| Unit | Purpose |
|---|---|
| `anode-container@<app>.service` | `anode-container start|stop <app> ${ENV}` (oneshot, RemainAfterExit) |
| `anode-backup.service` / `.timer` | daily backup, see [[Backups]] |
| `anode-suspend.service` / `.timer` | idle check every 5 min, see [[Auto-Suspend and Wake-on-LAN]] |

Every unit defaults to `ENV=local`. On the server, override each one:

```bash
sudo systemctl edit anode-container@forgejo     # and anode-backup, anode-suspend
```

```ini
[Service]
Environment=ENV=prod
```

```bash
sudo systemctl enable --now anode-container@traefik anode-container@sablier anode-container@db
sudo systemctl enable --now anode-container@immich
```
