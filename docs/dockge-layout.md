# Dockge stack layout

This repo organizes services by category (`Services/<Category>/<Service>/`) for
readability. Dockge, however, expects its configured stacks directory to
contain one stack per immediate subdirectory, each holding a `compose.yaml` —
a flat layout, not a nested one. (Verify this against the Dockge release
you're running; recursive/nested stack support may have changed since this
was written.)

To reconcile the two, keep this repo's nested layout as the source of truth
and point Dockge at a separate, flat directory of symlinks instead of the
repo itself:

```bash
mkdir -p /opt/stacks
ln -s ~/homelab-services/Services/Management-and-Productivity/Forgejo   /opt/stacks/forgejo
ln -s ~/homelab-services/Services/Management-and-Productivity/Vaultwarden /opt/stacks/vaultwarden
ln -s ~/homelab-services/Services/Media-Management/Arr-Stack             /opt/stacks/arr-stack
# ...repeat per service
```

Point Dockge's stacks directory setting at `/opt/stacks`. Each symlink
resolves to a real folder containing `compose.yaml`, so Dockge (and the
`docker compose` CLI it shells out to) sees a normal directory either way.

If a future Dockge release supports nested stack directories natively, this
symlink layer can be dropped and Dockge pointed directly at `Services/`.
