# On-Demand Containers (Sablier)

Sablier (`sablierapp/sablier:1.20.0`) watches Docker. When a request reaches a gated router,
the Traefik plugin asks Sablier to start the group, waits (or shows a loading page), then proxies.
After `sessionDuration` (30 min) with no requests, Sablier stops the group.

## Labels

On the container that carries the router:

```yaml
- "sablier.enable=true"
- "sablier.group=immich"
- "traefik.docker.allownonrunning=true"          # keep the route while stopped
- "traefik.http.routers.immich.middlewares=immich-sablier"
- "traefik.http.middlewares.immich-sablier.plugin.sablier.sablierUrl=http://sablier:10000"
- "traefik.http.middlewares.immich-sablier.plugin.sablier.group=immich"
- "traefik.http.middlewares.immich-sablier.plugin.sablier.sessionDuration=30m"
- "traefik.http.middlewares.immich-sablier.plugin.sablier.blocking.timeout=5m"
# or, for a browser loading page:
# - "traefik.http.middlewares.immich-sablier.plugin.sablier.dynamic.displayName=Immich"
```

On every other long-running container of the same stack:

```yaml
- "sablier.enable=true"
- "sablier.group=immich"
```

## Strategies

| Strategy | Behaviour | Used for |
|---|---|---|
| `blocking` | holds the request until the app is ready (max 5 min) | gitlab (git clients), immich (mobile app), posthog (SDK ingest), jellyfin (TV apps) |
| `dynamic` | serves an HTML waiting page that refreshes | penpot, documenso, calcom, freecad, note, portainer, searxng, zabbix-web |

## What stays always on, and why

| App | Reason |
|---|---|
| traefik, sablier, shared-db/cache/nosql, garage | infrastructure; garage backs the s3fs mount |
| forgejo | SSH on 2222 bypasses Traefik and can't wake it |
| n8n | cron triggers and inbound webhooks |
| listmonk | scheduled campaigns |
| unifi, homeassistant | devices check in, automations |
| sonarr/radarr/lidarr/prowlarr/bazarr, download clients | scheduled jobs; they call each other directly, not through Traefik |
| zabbix-server | keeps collecting; only `zabbix-web` is gated |
| pocket-id, authelia | auth for other apps |

## Rules

- **Dependencies:** Sablier honours compose `depends_on` inside a project. Shared DBs live in
  another project, so they must stay always on.
- **Restart policy:** use `restart: unless-stopped` (or `"no"`). With `always`, Docker restarts a
  container Sablier stopped when the daemon restarts.
- **Healthchecks:** if an image ships a healthcheck, inherit it and only override the timings.
  A permanently `unhealthy` container makes Sablier hold every request.
- **Non-HTTP traffic** (SSH, UDP) never wakes a group.
