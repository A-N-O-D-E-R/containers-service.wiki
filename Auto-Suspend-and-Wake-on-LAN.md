# Auto-Suspend and Wake-on-LAN

## Suspend

`anode-suspend.timer` runs `anode-suspend <env>` every 5 min (first run 15 min after boot).
The host suspends after `SUSPEND_IDLE_MINUTES` (default 20) of continuous idleness. Idle means:

- no container labelled `sablier.enable=true` is running
- no established client connection to Traefik on :80/:443
- nobody logged in (`who` is empty)
- `anode-backup.service` is not running
- no container from `SUSPEND_BLOCKERS` is running

```bash
SUSPEND_IDLE_MINUTES=20
SUSPEND_BLOCKERS="qbittorrent deluge sabnzbd"
```

```bash
sudo anode-suspend prod --dry-run   # prints the reason it is busy, or the countdown
```

> **Suspend stops everything**, always-on services included: n8n cron jobs, homeassistant,
> unifi, seeding. Add any of them to `SUSPEND_BLOCKERS` if they must keep the host awake.
> Git over SSH (forgejo) does not count as activity.

Enable it **only after** wake-up works:

```bash
sudo systemctl enable --now anode-suspend.timer
```

## Wake-on-LAN

A sleeping server can't hear a packet sent to its Tailscale IP. The magic packet has to be a
broadcast on its LAN, so it goes through an always-on relay (Pi, NAS, router) on the same network:

```
you ──tailscale ssh──▶ relay (LAN) ──broadcast──▶ server
```

Server, once:

1. BIOS: enable *Wake on LAN* / *Power On By PCI-E*.
2. NIC: `nmcli con modify <profile> 802-3-ethernet.wake-on-lan magic`, then check that
   `ethtool <iface>` shows `Wake-on: g`.

Relay: install `wakeonlan` and copy `scripts/wol-relay.sh` to it.

```bash
ssh relay ./wol-relay.sh <server-MAC> 192.168.1.255
```

After resume, Tailscale reconnects and the first request wakes any gated app as usual.
