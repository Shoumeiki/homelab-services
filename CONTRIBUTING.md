# Contributing

This is a personal homelab repository, but suggestions and improvements are
welcome.

## Setup
1. Fork the repo and create a branch for your change
2. Install [pre-commit](https://pre-commit.com/) and activate the hooks:
   ```bash
   pip install pre-commit   # or your package manager of choice
   pre-commit install
   ```
   This runs [gitleaks](https://github.com/gitleaks/gitleaks) against staged
   changes before every commit, so secrets never leave your machine.

## Before opening a PR
- Validate any compose file you touched: `docker compose -f <path>/compose.yaml config`
- Include a `.env.example` for any new service, listing every variable it needs
- Double-check you haven't committed a real `.env`, key, or certificate
- Update the README's service table if you're adding or removing a service

## Note on service configuration
Service `compose.yaml` files are hand-authored and maintained directly by the
repo owner. PRs that modify service definitions should expect scrutiny — this
homelab runs these configs in production.
