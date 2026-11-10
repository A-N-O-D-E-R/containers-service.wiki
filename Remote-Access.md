# Remote Access (Tailscale)

`anode.com` exists only inside the tailnet. Nothing is exposed publicly.

1. **Server:** install Tailscale on the host (not in a container), run `tailscale up`, and note its `100.x.y.z` IP.
2. **Resolver:** run a resolver for `anode.com` on an **always-on** device, ideally the
   WoL relay, so names still resolve while the server sleeps. With dnsmasq:
   ```
   address=/anode.com/100.x.y.z
   ```
3. **Split DNS:** Tailscale admin → DNS → Add nameserver → the relay's Tailscale IP →
   *Restrict to domain* `anode.com`.
4. **Trust the CA:** copy `$(mkcert -CAROOT)/rootCA.pem` from the server (as the user that created
   the certificate) and install it on each client:
   - Linux: `sudo cp rootCA.pem /usr/local/share/ca-certificates/anode.crt && sudo update-ca-certificates`
   - macOS: Keychain → System → import → *Always Trust*
   - Windows: `certutil -addstore -f ROOT rootCA.pem`
   - Android: Settings → Security → Install certificate → CA
   - iOS: install the profile, then General → About → Certificate Trust Settings
   - Firefox uses its own store: Settings → Certificates → Import

For local development, `manage-container.sh start <app> local` writes `127.0.0.1 <host>` entries
into `/etc/hosts` instead.

**Keep a copy of the CA** (`MKCERT_CAROOT` in [[Backups]]). Losing it means reinstalling
a new CA on every device.
