# Troubleshooting

| Symptom | Cause and fix |
|---|---|
| Gated app returns 404 while asleep | Missing `traefik.docker.allownonrunning=true`, or Traefik older than 3.6 |
| Gated app 404 or 502 after `down` | Containers were removed. Run `manage-container.sh start <app> <env>` |
| Loading page forever | Container is `unhealthy` or crashes. Check `docker ps -a` and `docker logs <c>`, and inherit the image's healthcheck |
| 500 on gated app | Traefik can't reach `http://sablier:10000`. Is `sablier` running on `anode-shared-network`? |
| Plugin error at Traefik start | No internet access to download the Sablier plugin |
| Browser certificate warning | mkcert root CA not trusted on that client, see [[Remote Access]] |
| Default Traefik cert served | `dynamic.yml` not loaded. Check `docker logs traefik` for `Cannot start the provider`, and check that `CERTS_DIR` holds `_wildcard.anode.com+1.pem` |
| Dashboard 401 with correct password | `TRAEFIK_DASHBOARD_AUTH` not single-quoted in the env file, so `$` got interpolated |
| App stopped although "always on" | Host suspended, see [[Auto-Suspend and Wake-on-LAN]] |
| Host never suspends | `sudo anode-suspend prod --dry-run` prints why (often a desktop session showing up in `who`) |
| Gated app stays up after reboot | Expected: one 30 min warm session, then it sleeps |

## Known open issues

- `qbittorrent` (local): the second `rule` label overrides the `Host` rule.
- `sabnzbd` (local): the volume `...:/data:/incomplete-downloads` is invalid.
- The s3fs mount goes through Traefik (`https://s3.anode.com`). Restarting Traefik drops it under running apps.
