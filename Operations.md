## CPU fallback

If NVIDIA passthrough is unavailable, remove `gpus: all` from the `ollama`
service. Every app keeps working, but model calls are slower.

## Database UI

Adminer is available at <http://127.0.0.1:19000> and is bound to localhost. It
reaches `luna-sentia-db` over `luna_sentia_network`; no database port is
published to the host. Sign in with System `PostgreSQL`, Server
`luna-sentia-db`, and the app's credentials:

| App | Username and database | Password (default) |
| --- | --- | --- |
| Luna Visia | `lunavisia` | `POSTGRES_PASSWORD` (`lunavisia-dev`) |
| Luna Vita | `lunavita` | `POSTGRES_PASSWORD` (`lunavita-dev`) |
| Luna Lumia | `lunalumia` | `POSTGRES_PASSWORD` (`lunalumia-dev`) |
| Luna Fiora | `lunafiora` | `POSTGRES_PASSWORD` (`lunafiora-dev`) |
| Luna Lexia | `lunalexia` | `POSTGRES_PASSWORD` (`lunalexia-dev`) |
| Luna Vibia | `lunavibia` | `POSTGRES_PASSWORD` (`lunavibia-dev`) |

The model monitor's database is `lunamonitor`, with `LUNAMONITOR_DB_PASSWORD`, and SonarQube's `lunasonar`, with
`LUNASONAR_DB_PASSWORD`.
Username `sentia` with `SENTIA_POSTGRES_PASSWORD` sees every database.

## Docker Swarm: updates without downtime

`./luna.sh start` sets up a one-machine Docker Swarm, listening on `127.0.0.1` only, and deploys every app that
has a `docker-stack.yaml` as the stack `luna_<app>` instead of starting it with Compose:

- **The page runs twice**, a master (`luna-<app>-ui`) and a backup (`luna-<app>-ui-backup`). Sentia's proxy
  (`proxy/Caddyfile`) sends every request to the master, and to the backup only while the master is down or being
  replaced; a request the master drops is tried again on the backup. Updating an app never shows an error page.
- **The backend runs once** (`luna-<app>-mcp`): it keeps work in memory (playing schemes, schedules, hotkeys), which
  two copies would do twice. An update starts the new one, waits until it is healthy, then stops the old one, and
  rolls back if the new one never becomes healthy. A request that finds it restarting is retried for a few seconds.
- **Ports** belong to the proxy, since Swarm can only publish on every interface; the addresses stay the same.
- **Updating:** `./luna.sh start <app>` pulls the release, `./luna.sh start --build <app>` deploys the local code;
  `./luna.sh status <app>` lists its services. `--watch` skips stack apps. Never `docker compose up` a stack app's
  services: they would take the proxy's ports. A release bumps `${LUNA_IMAGE_TAG:-vX}` in both
  `docker-compose.yaml` and `docker-stack.yaml`.
- **GPU apps** get the GPU through Docker's default runtime (`"default-runtime": "nvidia"` in
  `/etc/docker/daemon.json`) and keep their data in their existing volumes (`external: true`).
- **The first start with Swarm** moves `luna_sentia_network` from a bridge to an overlay network, which stops every
  stack once.

## SonarQube: code quality

SonarQube on <http://127.0.0.1:19003> shows every app's code side by side: bugs, vulnerabilities, security
hotspots, smells, duplication and test coverage, each against its quality gate. Sign in as `admin` with
`LUNASENTIA_SONAR_PASSWORD` from Sentia's `.env`.

- `sonar-scanner` scans every `Luna_<App>` folder (read-only) each night at `SONAR_SCAN_AT`, in the machine's
  time (UTC under WSL). Git stays on, so files git ignores (notebooks, results, `.env`) are never read.
- `./luna.sh sonar [APP...]` scans now, after running each service's tests under coverage.py in its own image
  (`sonar/coverage.sh`); the nightly scan reuses those coverage reports. Coverage is Python only.
- Each scan sets SonarQube's admin password to `LUNASENTIA_SONAR_PASSWORD` if it is still `admin/admin` or the
  localhost default, and uses a token it revokes when done.
- Its data is in the `lunasonar` database (`LUNASONAR_DB_PASSWORD`). Behind a tunnel, set its public address in
  Luna Unia's `LUNASENTIA_SONAR_URL`, so Sentia's card links to it; SonarQube asks everyone to sign in.

## Operations

- **Stopping:** stop the apps first, then Sentia (`../luna.sh stop` does both in
  order). `docker compose down` stops PostgreSQL and Ollama but keeps their
  volumes; the network is removed only when no Luna app is still attached.
- **Privacy:** PostgreSQL and Ollama have no host port; only containers on
  `luna_sentia_network` can reach them. Adminer, the sign-on service, and the model
  monitor's page listen only on localhost; publish the sign-on service and the
  monitor through your tunnel.
- **Adding an app:** add it to the loop in `postgres/init-databases.sh` and its
  `LUNA<APP>_DB_PASSWORD` to `.env`, `.env.example`, and the `postgres-init`
  service, run `postgres-init`, then join the external network in the app's
  Compose file with a unique alias per service. Name them `luna-<app>-ui` and
  `luna-<app>-mcp` and add the app to `LUNA_APPS` in Luna Unia's
  `ui/config.py`, so Unia finds it and links to it:

```yaml
services:
  mcp:
    environment:
      DATABASE_URL: postgresql://lunamyapp:${POSTGRES_PASSWORD}@luna-sentia-db:5432/lunamyapp
      OLLAMA_URL: http://luna-sentia-ollama:11434
    networks:
      sentia_network:
        aliases: [luna-myapp-mcp]

networks:
  sentia_network:
    external: true
    name: luna_sentia_network
```
