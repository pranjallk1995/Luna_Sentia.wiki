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

The model monitor's database is `lunamonitor`, with `LUNAMONITOR_DB_PASSWORD`.
Username `sentia` with `SENTIA_POSTGRES_PASSWORD` sees every database.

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
