## CPU fallback

If NVIDIA passthrough is unavailable, remove `gpus: all` from the `ollama`
service. Every app keeps working, but model calls are slower.

## Database UI

Adminer is available at <http://127.0.0.1:19000>, bound to localhost through Sentia's proxy. It
reaches `luna-sentia-db` over `luna_sentia_network`; no database port is
published to the host. On a public hostname (a tunnel to `127.0.0.1:19000`, e.g. `adminer.example.com`) it is
for the owner only: the proxy asks the sign-on service (`/gate/owner`) about every request, sends anyone signed
out to Google sign-in, and refuses everyone else; the database passwords are still asked for after that. On
`localhost` and `127.0.0.1` it opens directly. Keep the tunnel route's HTTP Host header unchanged: a route that
rewrites it to `localhost` would skip the sign-in check. Sign in with System `PostgreSQL`, Server
`luna-sentia-db`, and the app's credentials:

| App | Username and database | Password (default) |
| --- | --- | --- |
| Luna Visia | `lunavisia` | `POSTGRES_PASSWORD` (`lunavisia-dev`) |
| Luna Vita | `lunavita` | `POSTGRES_PASSWORD` (`lunavita-dev`) |
| Luna Lumia | `lunalumia` | `POSTGRES_PASSWORD` (`lunalumia-dev`) |
| Luna Fiora | `lunafiora` | `POSTGRES_PASSWORD` (`lunafiora-dev`) |
| Luna Vibia | `lunavibia` | `POSTGRES_PASSWORD` (`lunavibia-dev`) |
| Luna Scientia | `lunascientia` | `POSTGRES_PASSWORD` (`lunascientia-dev`) |

The model monitor's database is `lunamonitor`, with `LUNAMONITOR_DB_PASSWORD`, and SonarQube's `lunasonar`, with
`LUNASONAR_DB_PASSWORD`.
Username `sentia` with `SENTIA_POSTGRES_PASSWORD` sees every database. Lexia 3.0 keeps its data in the graph, and
since Sentia 2.4.3 `postgres-init` no longer creates a `lunalexia` database. One left from Lexia 2.x holds what Lexia
stored there then; open it as `sentia`, and drop it once you no longer need it as a backup.

## Graph UI

Neo4j Browser is at <http://127.0.0.1:19474> (the Graph link on Sentia's card in Luna Unia), bound to localhost
through Sentia's proxy, which also carries the Bolt connection the Browser opens (`bolt://localhost:19687`). Sign
in as `neo4j` with `SENTIA_GRAPH_PASSWORD`, or as an app's user (`lunalexia` with `LUNALEXIA_GRAPH_PASSWORD`).
Neo4j Community has no roles, so either sees the whole graph; filter on `user` for one person's Lexia data.

**From other devices:** route a hostname under `SENTIA_AUTH_COOKIE_DOMAIN` (e.g. `neo4j.example.com`) to
`127.0.0.1:19004` in your tunnel. That port is for the owner only: Sentia's proxy asks the sign-on service
(`/gate/owner`) about every request, sends anyone signed out to Google sign-in and back, and refuses everyone but
the owner. No Neo4j password is asked for after that: `https://neo4j.example.com/browser/` opens Browser connecting
over HTTPS (Neo4j's Query API) as `neo4j`, and the proxy signs each of its requests in with `SENTIA_GRAPH_PASSWORD`.
The first time in a browser, click **Connect** with the password left empty; Browser reconnects by itself after
that. Set `https://neo4j.example.com/browser/` as `LUNASENTIA_GRAPH_URL` in Luna Unia for its Graph link. The same
address still carries a Bolt connection over a WebSocket (`bolt+s://neo4j.example.com:443`), which asks for its own
password. See
[Shared graph](https://github.com/pranjallk1995/Luna_Sentia/wiki/Architecture#shared-graph-neo4j).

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
`LUNASENTIA_SONAR_PASSWORD` from Sentia's `.env`. Its port belongs to Sentia's proxy: on a public hostname (a
tunnel to `127.0.0.1:19003`) Luna's sign-on lets only the owner in and signs them in to SonarQube as `owner`, an
administrator (SonarQube's `sonar.web.sso`); a request with a token, such as CI's scanner, goes straight through.

- `sonar-scanner` scans every `Luna_<App>` folder (read-only) each night at `SONAR_SCAN_AT`, in the machine's
  time (UTC under WSL). Git stays on, so files git ignores (notebooks, results, `.env`) are never read.
  Folders with a dot in their name, such as a wiki clone (`Luna_Scientia.wiki`), are skipped: clone wikis
  somewhere else, not beside the apps.
- `./luna.sh sonar [APP...]` scans now, after running each service's tests under coverage.py in its own image
  (`sonar/coverage.sh`); the nightly scan reuses those coverage reports. Coverage is Python only.
- Each scan sets SonarQube's admin password to `LUNASENTIA_SONAR_PASSWORD` if it is still `admin/admin` or the
  localhost default, and uses a token it revokes when done.
- Its data is in the `lunasonar` database (`LUNASONAR_DB_PASSWORD`). Behind a tunnel, set its public address in
  Luna Unia's `LUNASENTIA_SONAR_URL`, so Sentia's card links to it.
- **In CI:** every push to `main` in any Luna repository runs its `.github/workflows/sonar-scan.yml`, which
  calls Sentia's shared [`sonar.yml`](https://github.com/pranjallk1995/Luna_Sentia/blob/main/.github/workflows/sonar.yml).
  It checks the app out beside Sentia, waits until the images `docker-compose.yaml` names are published, runs
  `sonar/coverage.sh`, and sends the analysis with `scan.sh`'s settings (same `luna-<app>` project, same
  exclusions), so CI and the nightly scan share one history. A send that times out (several apps at once,
  through the tunnel) is tried again, up to three times. Run it by hand from a repository's **Actions** tab.
- **CI's secrets,** in each repository: `SONAR_HOST_URL` (SonarQube's public address) and `SONAR_TOKEN`, an
  analysis-only token named `github-actions`, made with the admin password and never printed.
- **Findings that are by design** are marked in SonarQube with the reason, not changed in code: the
  `${...:-<app>-dev}` database passwords (fresh-clone localhost defaults, which `.env` replaces), plain HTTP
  between containers on Luna's private network, servers binding all interfaces inside their container, and
  non-security random numbers. Images still run as root, since their data volumes are root-owned; moving them to
  a non-root user needs a volume migration.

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
