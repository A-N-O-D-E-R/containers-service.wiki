# Traefik and TLS

Version: `traefik:v3.6`, the minimum needed for routes to stopped containers.

## Static config: `traefik/traefik.yml`

- `web :80` redirects to `websecure :443`
- `websecure` has TLS enabled for every router, so per-router `tls=true` labels are optional
- Docker provider: `exposedByDefault: false`, network `anode-shared-network`
- File provider: `dynamic.yml` with `watch: false`, so **restart Traefik after editing it**.
  The watcher can fail with `too many open files` on hosts with low inotify limits.
- Sablier plugin `github.com/sablierapp/sablier-traefik-plugin` `v1.4.0`.
  It is downloaded at Traefik start, which needs internet access.

## Dynamic config: `traefik/dynamic.yml`

- Default certificate: `/certs/_wildcard.anode.com+1.pem` (mounted from `CERTS_DIR`)
- `unifi-transport@file`: `insecureSkipVerify` for unifi's self-signed backend

## Certificates

`anode.com` is not publicly reachable, so there is no Let's Encrypt. `manage-container.sh start`
runs `mkcert "*.anode.com" anode.com` into `CERTS_DIR` if the cert is missing.
The mkcert root CA must be trusted on every client (see [[Remote Access]]).

## Routing labels

```yaml
labels:
  - "traefik.enable=true"
  - "traefik.http.routers.myapp.rule=Host(`myapp.anode.com`)"
  - "traefik.http.routers.myapp.entrypoints=websecure"
  - "traefik.http.services.myapp.loadbalancer.server.port=8080"
```

## Dashboard

`https://traefik.anode.com`, behind basic auth:

```bash
htpasswd -nB admin   # put the output in the env file, single-quoted:
TRAEFIK_DASHBOARD_AUTH='admin:$2y$05$...'
```

If the variable is empty, the dashboard fails closed (401).
