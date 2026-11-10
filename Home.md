# containers-service

Self-hosted services on Docker Compose, orchestrated by `manage-container.sh`, with an
energy-sober design adapted from [sober-selfhost](https://github.com/mbaelde/sober-selfhost):
heavy services sleep until someone requests them, and the host suspends when idle.

| Component | Role |
|---|---|
| Traefik | Reverse proxy, HTTPS (mkcert wildcard), Docker-label routing, Sablier plugin |
| Sablier | Starts gated containers on request, stops them after 30 min idle |
| Docker Compose | One project per service folder |
| Tailscale | Remote access to the private `anode.com` |
| Wake-on-LAN | Wakes the suspended host through an always-on LAN relay |
| rclone crypt | Encrypted offsite backups |
| systemd | Boot ordering, daily backup, idle suspend |

## Pages

- [[Architecture]]: components, networking, persistence, request flow
- [[Container Lifecycle]]: `manage-container.sh` and `start` / `stop` / `down`
- [[Traefik and TLS]]: static/dynamic config, certificates, dashboard
- [[On-Demand Containers]]: Sablier gating, labels, which apps sleep
- [[Remote Access]]: Tailscale, split DNS, installing the CA on clients
- [[Backups]]: dumps and rclone crypt
- [[Auto-Suspend and Wake-on-LAN]]
- [[Systemd]]: units, timers, install
- [[Adding a Service]]
- [[Troubleshooting]]
