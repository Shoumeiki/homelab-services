# Homelab Services

Docker Compose configurations for a self-hosted homelab spanning networking,
media, productivity, and gaming services across two hosts.

## Table of Contents
- [Overview](#overview)
- [Infrastructure](#infrastructure)
- [Services](#services)
- [Potential Future Services](#potential-future-services)
- [Stack Management](#stack-management)
- [Environment Variables](#environment-variables)
- [Getting Started](#getting-started)
- [Security](#security)
- [Backup Strategy](#backup-strategy)
- [Contributing](#contributing)

## Overview
This repository contains Docker Compose configurations for a self-hosted
homelab. Services are distributed across two hosts based on their resource
and uptime requirements.

### Design Principles
- **Reverse proxy first**: external access to services routes through Caddy
- **High availability**: critical services run on the always-on Unit-01 host; resource-intensive workloads run on Unit-02
- **Privacy**: all data stays self-hosted
- **Automation**: workflows built around the existing service stack

## Infrastructure
### Unit-01
- **Hardware**: Intel N150 Mini PC, 12GB RAM
- **Role**: Networking, security, productivity, and orchestration
- **Uptime**: Always on

### Unit-02
- **Hardware**: AMD Ryzen 2600K, GTX 1060 6GB, 16GB RAM
- **Role**: Media processing and gaming servers
- **Uptime**: On demand

## Services
### Networking and Access
| Service | Host | Description |
|---------|------|-------------|
| **AdGuard** | Unit-01 | Network-wide ad blocking and DNS filtering |
| **Caddy** | Unit-01 | Reverse proxy with automatic HTTPS |
| **WireGuard** | Unit-01 | VPN tunnel for remote access |

### Management and Productivity
| Service | Host | Description |
|---------|------|-------------|
| **Forgejo** | Unit-01 | Self-hosted Git service |
| **Vaultwarden** | Unit-01 | Password manager (Bitwarden compatible) |

### Media Management
#### Arr Stack (Unit-01)
Automated media acquisition pipeline, routed through a VPN container.

| Service | Description |
|---------|-------------|
| **Gluetun** | VPN container routing traffic for the stack |
| **Prowlarr** | Indexer manager |
| **Radarr** | Movie collection manager |
| **Sonarr** | TV show manager |
| **Bazarr** | Subtitle downloader |
| **SABnzbd** | Usenet downloader |
| **Jellyseerr** | Media request management |

#### Media Services
| Service | Host | Description |
|---------|------|-------------|
| **Deemix** | Unit-01 | Music downloader |
| **Jellyfin** | Unit-02 | Media streaming server |
| **qBittorrent** | Unit-01 | Torrent client with VPN |
| **Tdarr** | Unit-02 | Media transcoding automation |

### Gaming
| Service | Host | Description |
|---------|------|-------------|
| **Minecraft** | Unit-02 | Minecraft game server |
| **PlayIt** | Unit-02 | Tunnel for exposing game servers without port forwarding |
| **TeamSpeak6** | Unit-02 | Voice chat server |

## Potential Future Services
This homelab is under active development. Additional categories under
consideration include media library and document management, system
monitoring and observability, backup orchestration, local AI/LLM tooling,
and further productivity apps. These aren't committed to a roadmap — they're
added here as they're actually built out and tested.

## Stack Management
Services are deployed and managed with [Dockge](https://github.com/louislam/dockge)
rather than Portainer. See [`docs/dockge-layout.md`](docs/dockge-layout.md)
for how this repo's category-based folder layout maps onto Dockge's flat
stacks directory.

## Environment Variables
Sensitive configuration lives in `.env` files, which are never committed.
Each service directory has its own self-contained `.env.example` listing
every variable that service needs — including shared ones like `PUID` and
`TZ` — since each service runs as an independent Dockge stack rather than
sharing a root-level `.env`. The root [`.env.example`](.env.example) is a
quick reference for the variables that recur across most services.

**Setup**:
1. Copy each service's `.env.example` to `.env` in that same directory
2. Fill in your own values
3. Never commit `.env` files — they're excluded via `.gitignore`

## Getting Started
### Prerequisites
- Docker Engine 24.0+
- Docker Compose v2.20+
- Static IP addresses for hosts and macvlan container networks

### Initial Setup
```bash
git clone git@github.com:Shoumeiki/homelab-services.git
cd homelab-services

# Copy environment files for the services you want to run
find Services -name ".env.example" -exec sh -c 'cp "$1" "${1%.example}"' _ {} \;

# Edit each .env with your own values, then bring services up per-directory
cd Services/Networking-and-Access/Caddy
docker compose up -d
```

### Suggested Deployment Order
1. **Networking** (Unit-01): Caddy → AdGuard → WireGuard
2. **Management** (Unit-01): Forgejo → Vaultwarden
3. **Media Backend** (Unit-01): Arr Stack (with Gluetun) → qBittorrent → Deemix
4. **Media Frontend** (Unit-02): Jellyfin → Tdarr
5. **Everything else**: as needed

## Security
This is a public repository, so secret hygiene is enforced at two layers:
- A [gitleaks](https://github.com/gitleaks/gitleaks) pre-commit hook (see
  [`CONTRIBUTING.md`](CONTRIBUTING.md)) scans staged changes locally before
  they're committed
- A gitleaks GitHub Actions workflow scans every push and pull request as a
  non-bypassable backstop

`.env` files, keys, certificates, and other sensitive material are excluded
via `.gitignore` and are never intended to be tracked. Domains, real
timezones, and home network details (LAN subnet, macvlan IPs) are templated
as `${VAR}` placeholders in compose files rather than hardcoded, so nothing
identifying is committed even in the version-controlled config itself.

## Backup Strategy
### Automated Backups
- **Frequency**: Daily incremental, weekly full
- **Retention**: 30 daily, 12 weekly, 12 monthly
- **Targets**: Local NAS, backup Git repositories

### Critical Data
- Database dumps (Vaultwarden, Forgejo, etc.)
- Configuration files (compose files, `.env`)
- Media metadata (not media files themselves)
- Git repositories

## Contributing
See [`CONTRIBUTING.md`](CONTRIBUTING.md).

## Notes
- Unit-02 can be powered off to save energy when not in use
- External access routes through Caddy
- Torrent/Usenet traffic in the Arr Stack is routed through Gluetun
- GPU acceleration is available on Unit-02 for transcoding

---

**Maintained by**: Ellen Dowling
