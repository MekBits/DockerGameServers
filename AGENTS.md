# DockerGameServers

Work in progress: unofficial Docker images for self-hosted dedicated game servers (Valheim, V Rising,
Enshrouded), not yet used by the homelab stacks (HomeAutomation runs Valheim from another image).
Dockerfiles and shell scripts on `debian:trixie-slim`; `README.md` is the human overview.
Cross-repo rules: the `mekbits:workspace` skill.

## Build and test

There are no tests. Build and run one server from its folder:

```
cd <game>-docker          # valheim-docker, vrising-docker or enshrouded-docker
cp .env.example .env
docker compose up -d --build
```

CI (`.github/workflows/docker-publish.yml`) builds all three images and pushes each to
`ghcr.io/mekbits/games/<game>-server`, except on pull requests.

## Rules

- A new image follows the shared design in README "Shared design": SteamCMD install onto a volume,
  non-root `steam` user, `tini` as PID 1, env-driven config, healthcheck, optional backups and
  Discord notifications. Per-server differences stay in that server's README.
- A new server joins the CI matrix and the README server table in the same change, or it is never
  built or found.
- V Rising and Enshrouded are Windows binaries run under 64-bit Wine; Valheim runs natively.

## Read before the task

- Changing a server's variables, ports or volumes → that server's `README.md` and `.env.example`
- Reviewing or self-reviewing → `mekbits:code-review`

## Layout

- `<game>-docker/` one server: `Dockerfile`, `docker-compose.yml`, `.env.example`, `README.md`
  and `scripts/` (entrypoint, backup, healthcheck, notify; `merge-config.sh` for V Rising and
  Enshrouded)
- `.github/workflows/docker-publish.yml` the build and publish matrix
