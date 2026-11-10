# Systemd

```bash
sudo ./install.sh
```

`install.sh`:
- checks dependencies (docker, compose; warns about missing mkcert, rclone, tailscale)
- symlinks `/usr/local/bin/anode-container`, `anode-backup` and `anode-suspend` to the repo scripts
- symlinks the repo's `*.service`, `*.target` and `*.timer` files into `/etc/systemd/system`
- writes `anode-container@<app>.service.d/order.conf` for each app: `After=` traefik and sablier,
  plus `Requires=` db/cache for apps that reference `shared-db` / `shared-cache`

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
