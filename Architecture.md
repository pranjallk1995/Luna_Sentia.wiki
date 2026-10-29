## Architecture

### Luna ecosystem

![Luna ecosystem architecture](https://github.com/pranjallk1995/Luna_Sentia/raw/main/assets/luna-ecosystem.svg)

Every Luna app is a Streamlit UI plus a FastMCP service on Luna Sentia's
`luna_sentia_network`: its data lives in Sentia's PostgreSQL, people sign in
through Sentia's `auth`, and model calls go to Sentia's Ollama. Orange lines are
Visia image URLs that other apps use: food images for Vita, room images for
Lumia, and cover art for Vibia. Grey dashed lines are planned: links into Fiora
(tax details from Lexia, transaction image and icon URLs from Visia). Luna Unia
is the one home for all of them, on port 42069: it checks which Luna stacks are
running and opens each one with the shared sign-in. The purple line is the mood and
beats of the track Vibia plays, which Lumia's lights follow.

| Component | Technology | Purpose |
| --- | --- | --- |
| Database | PostgreSQL 17 + pgvector (`luna-sentia-db`) | One server; each app has its own role and database, with the `vector` extension; never published on a host port |
| Database setup | `postgres-init` (one-shot) | Creates each app's role and database and syncs role passwords, then exits |
| Single sign-on | Starlette (`luna-sentia-auth`) | One Google sign-in for every app; host port 19090 |
| Model server | Ollama | Serves local models to every Luna app; never published on a host port |
| Model pull | Ollama CLI (one-shot) | Pulls every model in `SENTIA_MODELS` at startup, then exits |
| Database UI | Adminer | Browses every app's database, on localhost port 19080 |
| Storage | `luna_sentia_postgres_data`, `luna_sentia_ollama_data` volumes | Every app's data and the downloaded models, kept across restarts |
| Network | `luna_sentia_network` | Shared private network every Luna app joins as an external network |

```text
Luna Visia / Vita / Lumia / Fiora / Lexia / Vibia
        -> luna_sentia_network
        -> luna-sentia-db:5432 (PostgreSQL: lunavisia, lunavita, lunalumia, lunafiora, lunalexia, lunavibia)
        -> luna-sentia-ollama:11434 (Ollama)
        -> luna-sentia-auth:8000 (who is signed in)
```

Every service on the network uses a unique, project-prefixed alias, such as
`luna-sentia-db`, `luna-sentia-ollama`, or `luna-visia-mcp`, so the apps never
collide.

## Models

`SENTIA_MODELS` is a space-separated list of the models to pull. To change it,
copy `.env.example` to `.env` and edit it:

```dotenv
SENTIA_MODELS=qwen3-vl:8b-instruct qwen3-embedding:0.6b llama3.2-vision:11b
```

Restart with `docker compose up -d` to pull the new models. Each app then
selects which served model it uses in its own `.env` (`VISION_MODEL` in Visia,
`OLLAMA_MODEL` in Fiora, `DOCUMENT_MODEL` and `EMBEDDING_MODEL` in Lexia, `CAPTION_MODEL` in Vibia).
The default list includes `qwen3-embedding:0.6b` (about 640 MB), the embedding
model behind Lexia's semantic search. A model an app asks for that is not listed here fails
when that app first calls it. Vibia's music model, CLAP (`laion/clap-htsat-unfused`), is not
served here: it is baked into Vibia's image and runs on the CPU, so it never takes VRAM.

Ollama loads models on demand and unloads them after a few idle minutes, so
apps sharing one model share its memory, while different models compete for VRAM.
A model is also reloaded whenever a request asks for a different context size,
so every app asks for the same 16,384 tokens and one copy of Qwen3-VL serves
them all.

Three settings in `.env` tune the server for a 12 GB GPU:

| Variable | Value | Why |
| --- | --- | --- |
| `OLLAMA_FLASH_ATTENTION` | `1` | Needed for a quantized KV cache; less memory per token |
| `OLLAMA_KV_CACHE_TYPE` | `q8_0` | Halves the KV cache: Qwen3-VL at 16k takes 6.6 GB instead of 7.8 GB |
| `OLLAMA_NUM_PARALLEL` | `1` | Ollama does not run Qwen3-VL requests in parallel ("model architecture does not currently support parallel requests"), so requests from the apps queue |

## Shared PostgreSQL

One PostgreSQL 17 server, `luna-sentia-db`, holds every app's data. Each app
gets its own login role and database of the same name (`lunavisia`, `lunavita`,
`lunalumia`, `lunafiora`, `lunalexia`, `lunavibia`) and owns only that database, so apps
cannot read each other's data. Each app creates and upgrades its own tables
when it starts.

The server is the official `postgres:17-alpine` image with
[pgvector](https://github.com/pgvector/pgvector) 0.8.1 compiled in
(`postgres/Dockerfile`), so the existing databases keep their collation. pgvector
is not a trusted extension, so `postgres-init` installs `vector` in every app
database as the superuser.

`postgres-init` (`postgres/init-databases.sh`) creates any missing role or
database and resets each role's password from Sentia's `.env`; it never drops
or changes data, so it is safe to run on every start. Set in `.env`:

| Variable | Purpose |
| --- | --- |
| `SENTIA_POSTGRES_PASSWORD` | The `sentia` superuser; used only by `postgres-init` and for maintenance |
| `LUNAVISIA_DB_PASSWORD`, `LUNAVITA_DB_PASSWORD`, `LUNALUMIA_DB_PASSWORD`, `LUNAFIORA_DB_PASSWORD`, `LUNALEXIA_DB_PASSWORD`, `LUNAVIBIA_DB_PASSWORD` | Each app's role password; **must equal `POSTGRES_PASSWORD` in that app's `.env`** |

An app whose password is unset is skipped. After changing a password in both
places, run `docker compose run --rm postgres-init` and restart that app.

Back up and restore one app's database:

```sh
docker compose exec -T postgres pg_dump -U sentia -Fc lunavita > lunavita.dump
docker compose exec -T postgres pg_restore -U sentia -d lunavita --clean --if-exists \
    --no-owner --role=lunavita < lunavita.dump
```

Open a SQL shell: `docker compose exec postgres psql -U sentia -d lunavita`.

## Single sign-on

`auth` gives every Luna app one shared sign-in. The first app you open sends you
to Sentia, which signs you in with Google once and sets an HTTP-only, secure
`luna_sso` cookie for the parent domain of all the apps (`lunaapps.fyi`). Every
app then reads that cookie, asks Sentia over `luna_sentia_network` whose session
it is (`GET /session`), and applies its own `LUNA<APP>_ALLOWED_EMAILS`. Opening
another app needs no second sign-in, and **Sign out** in any app ends the session
for all of them (other open apps notice within a minute). Sessions last
`SENTIA_AUTH_SESSION_DAYS` (30) and are stored, hashed, in the `lunaauth`
database.

| Route | Purpose |
| --- | --- |
| `/login?next=<app url>` | Sign in with Google (skipped when already signed in), then return to the app |
| `/callback` | Google's redirect back to Sentia |
| `/logout?next=<app url>` | End the session for every app, then return |
| `/session` | For app servers: the account behind the `X-Luna-Session` token |
| `/` | Who is signed in, with a sign-out link |

Only addresses under `SENTIA_AUTH_COOKIE_DOMAIN` (or localhost, when it is
blank) are accepted as `next`, so the service cannot be used to redirect
anywhere else.

Set up once:

1. **Public address.** Route a public hostname to `http://localhost:19090`, for
   example `auth.lunaapps.fyi` as a Public Hostname of your Cloudflare tunnel,
   and set it as `SENTIA_AUTH_PUBLIC_URL`. It must share the apps' parent
   domain, set as `SENTIA_AUTH_COOKIE_DOMAIN`.
2. **Google client.** Use a Google OAuth "Web application" client (one of the
   apps' UI clients works) and add `<SENTIA_AUTH_PUBLIC_URL>/callback` to its
   authorized redirect URIs. Set `SENTIA_AUTH_GOOGLE_CLIENT_ID` and
   `SENTIA_AUTH_GOOGLE_CLIENT_SECRET`.
3. **Secrets and accounts.** Set `SENTIA_AUTH_SECRET` (`openssl rand -hex 32`),
   `LUNAAUTH_DB_PASSWORD`, and `SENTIA_AUTH_ALLOWED_EMAILS`, the accounts that
   may sign in at all; each app narrows this with its own allowlist.
4. **Apps.** In each app's `.env`, set `LUNA_SSO_URL` to the public address and
   `LUNA_SSO_INTERNAL_URL` to `http://luna-sentia-auth:8000`.

For use only on localhost, leave `SENTIA_AUTH_COOKIE_DOMAIN` blank and set
`SENTIA_AUTH_PUBLIC_URL` and every `LUNA_SSO_URL` to `http://localhost:19090`;
browsers share localhost cookies across ports, so the apps still share one
sign-in. Tests: `docker compose run --rm --no-deps -v "$PWD/auth/tests:/workspace/auth/tests" auth python -m unittest discover -s tests -t .`
