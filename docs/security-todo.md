# Security next steps

Tracked follow-ups from a manual security scan of `Services/**/compose.yaml`
(2026-07-20). Check items off as the maintainer addresses them in the
relevant `compose.yaml` — Claude should not make these changes unilaterally
per the `compose.yaml` boundary in `CLAUDE.md`, only flag/remind and assist
when asked.

## Open

- [ ] **Qbittorrent runs `privileged: true`** (`Services/Media-Management/Qbittorrent/compose.yaml`).
      Combined with `cap_add: NET_ADMIN`, this disables almost all container
      isolation. `binhex/arch-qbittorrentvpn`'s VPN killswitch typically only
      needs `NET_ADMIN` (already granted) plus `/dev/net/tun` — test without
      `privileged: true` and add only what's actually required.
- [ ] **Qbittorrent has a malformed `labels:` block** (same file, duplicate
      nested `labels:` key) — likely means the Caddy route for its WebUI
      isn't registering as intended. Run `docker compose config` on it to
      confirm, then fix the label block.
- [ ] **Vaultwarden has no explicit `SIGNUPS_ALLOWED=false`**
      (`Services/Management-and-Productivity/Vaultwarden/compose.yaml`) —
      Vaultwarden defaults to open signups; anyone reaching `vw.${DOMAIN}`
      could currently register a vault.

## Decide (not necessarily a bug, but worth an explicit call)

- [ ] **Direct host port publishing alongside Caddy reverse-proxy labels** —
      qBittorrent WebUI (`8081:8081`), Adguard's setup UI (`3000:3000`), and
      every *arr app's ports on the `gluetun` container all publish directly
      to the host in addition to being routed through Caddy. Vaultwarden is
      the one exception, binding to loopback only (`127.0.0.1:8001:80`) so
      the raw port is unreachable except via Caddy. Decide per-service
      whether the direct port should stay open, move to loopback-only, or be
      dropped in favor of the Caddy route.

## Lower priority

- [ ] Wireguard's `cap_add: SYS_MODULE` (`Services/Networking-and-Access/Wireguard/compose.yaml`)
      is broader than usually needed if the host already has the wireguard
      kernel module loaded.
- [ ] PlayIt uses `network_mode: host` (`Services/Gaming/PlayIt/compose.yaml`)
      — full host network access. Likely required for its tunneling
      function; confirm it can't be scoped down.

## Accepted risk (no action, just documented)

- Caddy mounts `/var/run/docker.sock:/var/run/docker.sock:ro`
  (`Services/Networking-and-Access/Caddy/compose.yaml`). The `:ro` suffix
  only restricts writes to the socket *file*, not calls made *through* it —
  any container reaching the Docker socket can create privileged containers
  via the API, equivalent to root on the host. This is inherent to how
  `caddy-docker-proxy` works and isn't easily avoidable. Mitigation: keep
  this container single-purpose, pin its image tag instead of tracking
  `ci-alpine` as a floating tag, and treat "Caddy container compromised" as
  equivalent to "host compromised" when reasoning about blast radius.
