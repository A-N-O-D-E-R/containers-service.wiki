# Adding a Service

1. Create `<app>/compose-local.yml` and/or `<app>/compose-prod.yml`.
2. Join the shared network and route through Traefik:

```yaml
services:
  myapp:
    image: example/myapp:1.2.3
    container_name: myapp
    restart: unless-stopped
    environment:
      - DATABASE_URL=postgresql://${MYAPP_DB_USER}:${MYAPP_DB_PASSWORD}@shared-db:5432/${MYAPP_DB_NAME}
    volumes:
      - ${S3_DATA_DIR}/myapp:/data
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.myapp.rule=Host(`myapp.anode.com`)"
      - "traefik.http.routers.myapp.entrypoints=websecure"
      - "traefik.http.services.myapp.loadbalancer.server.port=8080"
    networks:
      - anode-shared-network

networks:
  anode-shared-network:
    external: true
```

3. **Database:** add `MYAPP_DB_*` to the env file. The `db/initdb` script creates DBs on first
   init only, so for an existing cluster create the DB by hand.
4. **Gating:** decide whether it may sleep. It may if it is interactive and HTTP-only, with no
   schedulers, no SSH/UDP and no other app calling it directly. If so, add the labels from
   [[On-Demand Containers]] and pick `blocking` for API or app clients, `dynamic` for browsers.
5. **Backup:** if it has its own database, add a `dump_pg <compose-service> <user>` line in
   `scripts/backup.sh`.
6. Start it: `./manage-container.sh start myapp prod`. Re-run `sudo ./install.sh` to generate its systemd drop-in.

Hostnames are picked up automatically for `/etc/hosts` in local mode, and the wildcard cert covers them.
