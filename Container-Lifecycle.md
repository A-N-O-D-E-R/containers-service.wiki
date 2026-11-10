# Container Lifecycle

```
./manage-container.sh <start|stop|down> <app|*> <local|prod>
```

| Command | Does | Use |
|---|---|---|
| `start` | creates the mkcert cert if missing, adds `/etc/hosts` entries (local), mounts S3 if the app needs it, `compose up -d` | normal start |
| `stop` | `compose stop`: containers are **kept** | normal stop, also systemd `ExecStop` |
| `down` | `compose down`: containers are **removed** | cleanup and full recreate |

`*` targets every app that has a `compose-<env>.yml`, in priority order
(traefik, sablier, db, cache, nosql, garage, then alphabetical). Stop/down run in reverse.

The env file `.env-<env>` (repo root, git-ignored) is loaded for every command.
See `.env.exemple`.

## Why `stop` and not `down`

Sablier starts containers that **exist**. It never creates them. After a `down`, a
gated app is unreachable until `start` recreates it.

## Gated apps after `start`

`compose up -d` starts them. Sablier then seeds one 30 min session
(`--provider.auto-warm-externally-started`), and they sleep afterwards unless used.
The same applies after a reboot or a Docker daemon restart.
