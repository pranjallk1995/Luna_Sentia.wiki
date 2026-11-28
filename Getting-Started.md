## Quickstart

On one machine you need no `.env` and no source build. Clone Sentia and the apps you
want into one folder, then start them all:

```sh
mkdir Luna && cd Luna
git clone https://github.com/pranjallk1995/Luna_Sentia.git
git clone https://github.com/pranjallk1995/Luna_Visia.git        # and any other Luna_<App> you want
./Luna_Sentia/luna.sh start
```

`start` pulls the release images each `docker-compose.yaml` names. It starts Sentia and
waits until PostgreSQL, Ollama, auth, and the model monitor are healthy, creates every
app's database, then starts each cloned app, with Unia last. Once a stack is up, it deletes
the images its new ones replaced. The first start also downloads the models, several GB,
so it can take a while: `docker compose logs -f ollama-pull` in `Luna_Sentia` shows the
progress. Then open Unia at <http://localhost:42069>, or an app at its port in
[Ports](#ports), and sign in as the owner with one click.

| To | Run |
| --- | --- |
| Start only some apps | `./Luna_Sentia/luna.sh start visia vita` |
| Run your local code changes | `./Luna_Sentia/luna.sh start --build` |
| Start those builds again without rebuilding | `LUNA_IMAGE_TAG=dev ./Luna_Sentia/luna.sh start --no-pull` |
| Update to newer releases | `git pull` in each folder, then `start` again |
| See or stop the containers | `./Luna_Sentia/luna.sh status`, `./Luna_Sentia/luna.sh stop` |
| See or stop one app | `./Luna_Sentia/luna.sh status lumia`, `./Luna_Sentia/luna.sh stop lumia` |
| Sync source changes into the running apps | `./Luna_Sentia/luna.sh start --watch` |

Before reaching Luna through a tunnel, give each stack its own secrets in its `.env` (see
each `.env.example`). `start` refuses a public address that still uses a localhost default.
[Start everything](#start-everything) has the details.

## Releases

Each repository's Releases page has its releases, with what changed and how to upgrade.
The `docker-compose.yaml` on each `main` names the images of its latest release, so
`git pull` in each folder, then `./Luna_Sentia/luna.sh start`, updates everything. Upgrade
Sentia first when an app's release notes ask for a newer one. The latest releases:

| App | Latest release |
| --- | --- |
| [Luna Sentia](https://github.com/pranjallk1995/Luna_Sentia) | [v2.0.7](https://github.com/pranjallk1995/Luna_Sentia/releases/tag/v2.0.7) |
| [Luna Fiora](https://github.com/pranjallk1995/Luna_Fiora) | Early access: no releases yet, `latest` images from `main` |
| [Luna Lexia](https://github.com/pranjallk1995/Luna_Lexia) | [v2.4.2](https://github.com/pranjallk1995/Luna_Lexia/releases/tag/v2.4.2) |
| [Luna Lumia](https://github.com/pranjallk1995/Luna_Lumia) | [v2.1.0](https://github.com/pranjallk1995/Luna_Lumia/releases/tag/v2.1.0) |
| [Luna Socia](https://github.com/pranjallk1995/Luna_Socia) | [v2.1.3](https://github.com/pranjallk1995/Luna_Socia/releases/tag/v2.1.3) |
| [Luna Unia](https://github.com/pranjallk1995/Luna_Unia) | [v2.0.1](https://github.com/pranjallk1995/Luna_Unia/releases/tag/v2.0.1) |
| [Luna Vibia](https://github.com/pranjallk1995/Luna_Vibia) | [v2.1.2](https://github.com/pranjallk1995/Luna_Vibia/releases/tag/v2.1.2) |
| [Luna Visia](https://github.com/pranjallk1995/Luna_Visia) | [v2.0.3](https://github.com/pranjallk1995/Luna_Visia/releases/tag/v2.0.3) |
| [Luna Vita](https://github.com/pranjallk1995/Luna_Vita) | [v2.3.2](https://github.com/pranjallk1995/Luna_Vita/releases/tag/v2.3.2) |

## Start everything

<p align="center">
  <a href="https://github.com/pranjallk1995/Luna_Sentia/raw/main/assets/luna-sh-demo.mp4"><img src="https://raw.githubusercontent.com/pranjallk1995/Luna_Sentia/main/assets/luna-sh-demo.webp" alt="A terminal running luna.sh: starting Sentia and every app, showing one app's containers, stopping and starting Lumia alone, listing every app's containers, then watching Lumia while a saved file syncs and restarts its UI" width="900"></a>
</p>

<p align="center"><em>Start everything, check one app, stop and start it alone, list every app, then
develop with <code>--watch</code>. Select it for the sharper video.</em></p>

`luna.sh` starts Sentia first and waits until PostgreSQL and Ollama are healthy
and Adminer is up, runs `postgres-init` so every app's database exists, starts
the sign-on service and the model monitor and waits for them, then starts each app in turn, waiting until its services are running or
healthy. It
works from this repository (`./luna.sh`) or copied into the folder that holds
`Luna_Sentia` and the app folders (`../luna.sh` from here, as below). An app
whose folder is missing is skipped, so cloning only some apps is enough; an app
that fails to start does not hold up the others, and the script names it at the end
and exits with an error.

To run on one machine without a tunnel, clone `Luna_Sentia` and the apps you want
into one folder and run `./Luna_Sentia/luna.sh start`. No `.env` is needed: every
password, token, and secret has a localhost default (`lunasentia-dev`, `luna<app>-dev`,
...), and without a Google client the owner signs in with one click on localhost
(see [Single sign-on](https://github.com/pranjallk1995/Luna_Sentia/wiki/Architecture#single-sign-on)).
Without an argument, `start` runs every `Luna_<App>` folder beside Sentia that has a
`docker-compose.yaml`, in the usual order and Unia last. Each app then opens at
`http://localhost:<port>`: Fiora 18500, Lexia 18501, Lumia 18502, Socia 18503,
Vibia 18504, Visia 18505, Vita 18506, and Unia 42069 (see [Ports](#ports)).

A stack whose address is public (an `https` public URL or a cookie domain) must set its
own secrets in its `.env` (see each `.env.example`); `start` refuses it while it still
uses a localhost default.

```sh
./luna.sh start                    # Sentia + every app cloned beside it, Unia last
./luna.sh start vita lumia         # Sentia + only the named apps
./luna.sh start --build            # build images from the local source instead
./luna.sh start --no-pull          # use the images already on this machine
./luna.sh start --watch            # then run Compose Watch for every app
./luna.sh status                   # containers of Sentia and every app
./luna.sh status lumia             # Sentia's containers, then only Lumia's
./luna.sh stop                     # stop every app, then Sentia
./luna.sh stop vita                # stop one app; Sentia keeps running
```

### Published images

Every push to `main` that changes a service's folder builds its image in GitHub
Actions (`.github/workflows/images.yml` in each repository) and publishes it to
GitHub Container Registry as `ghcr.io/pranjallk1995/luna-<app>-<service>`,
tagged `latest` and with the commit SHA. Pushing a release tag such as `v1.2.3`
publishes every service under that version too. Each `docker-compose.yaml` names
the version it runs, so a release also updates the tags there. The images are
public and hold no secrets: every setting and credential comes from each stack's
`.env` at runtime.

A machine that only runs Luna therefore needs no source code: each stack's
`docker-compose.yaml` and `.env`, in folders named `Luna_Sentia` and
`Luna_<App>`, plus `luna.sh` beside them. Sentia's `postgres-init` script is part
of the postgres image. The source is needed only for `start --build` and
`--watch`.

`start` pulls the images each `docker-compose.yaml` names (for Sentia, only its
own `postgres`, `auth`, and `monitor`; Ollama and Adminer update when you pull
them yourself) and recreates any container whose image changed, so updating means
taking the newer `docker-compose.yaml` and running it again. A
pull that fails, offline or before an image is first published, is skipped and
Compose builds that image locally. Use `--build` while changing code, so the
containers run your local source. Those builds are tagged `:dev`, so local code never
takes a release's name; `LUNA_IMAGE_TAG=dev ./luna.sh start --no-pull` starts them again
without rebuilding.

Once a stack is up, `start` deletes the images its new ones replaced: the older releases
of Luna's own images (v1.3.1 once v1.3.2 runs) and the untagged leftovers of every image
it uses, including Ollama's. `:dev` builds and any other tags stay, and an image a
container still uses is kept. `--no-pull` deletes nothing.

Each image is built and its tests run in GitHub Actions before anything is published, by
the steps in `.github/workflows/service-images.yml`, which every repository's `images.yml`
calls. The release the footers and Luna Unia's cards show comes from the git tag, so
publishing a release takes these steps: set the new tag in the `docker-compose.yaml`, commit,
tag, and push the commit and tag together (`git push --atomic origin main v1.2.3`).

`common/` holds the files every app shares. Change them there, run `common/sync.sh` to copy
them into each app, and commit each app. The image workflow warns when a copy differs.

With `--watch`, the script stays in the foreground and runs one
`docker compose watch` per app, prefixing each line with the time and the app's
name (for example `2026-11-24 19:40:47 UTC [vita] Syncing service "ui"`). Times
follow the machine's time zone; start with `TZ=Asia/Kolkata ./luna.sh start --watch`
to see another. Press Ctrl+C to stop watching; the
containers keep running. Sentia itself has no source to watch. If an app does not
start, it is named and the apps that did start are still watched.

`stop` runs `docker compose down`, which removes containers but keeps every
volume and its data. Set `LUNA_APPS` to change the default app list, for
example `LUNA_APPS="visia vita" ../luna.sh start`. The script expects each app
in a folder named `Luna_<App>` beside it and beside `Luna_Sentia`; a folder such as
`Luna_Socia-dev`, a second copy or worktree, is not started.

## Start Sentia only

On one machine the defaults work as they are; for a tunnel, copy `.env.example` to `.env` and set the database passwords (see
[Shared PostgreSQL](https://github.com/pranjallk1995/Luna_Sentia/wiki/Architecture#shared-postgresql)), then start Sentia and wait for it:

```sh
docker compose up -d --wait postgres ollama adminer
docker compose run --rm postgres-init
docker compose up -d --build --wait auth
```

## Is Sentia healthy?

Start an app only once Sentia reports healthy:

```sh
docker compose ps        # postgres, ollama, auth: "Up ... (healthy)"; adminer: "Up"
```

- `postgres (healthy)`: the server accepts connections (`pg_isready`).
- `ollama (healthy)`: the model server answers (`ollama list`).
- `auth (healthy)`: the sign-on service answers <http://127.0.0.1:19001/health>.
- `monitor (healthy)`: the model monitor answers <http://127.0.0.1:19003/health>.
  If auth is not healthy, `luna.sh` prints its last log lines and starts no app.
- `postgres-init` printed `Ready: luna<app>` for every app with a password set.

If `postgres` is not healthy, check `docker compose logs postgres`; an app
started now will restart until the database answers. Models can still be
downloading; that only delays the first model call, not startup.

The first start pulls every model in `SENTIA_MODELS` (`qwen3-embedding:0.6b`,
`huihui_ai/qwen3-abliterated:8b` and `huihui_ai/qwen3-vl-abliterated:8b-instruct` by default), which can take several minutes. Follow progress with:

```sh
docker compose logs -f ollama-pull
```

Once Sentia is healthy, start the apps in any order, for example:

```sh
cd ../Luna_Visia && docker compose up -d --build
```

Check what is loaded and whether the GPU is used:

```sh
docker compose exec ollama ollama list
docker compose exec ollama ollama ps
nvidia-smi
```

## Ports

Every port is published on `127.0.0.1` only; a tunnel routes a public hostname to it.
Sentia's services take 19000 onwards, the MCP servers (Sentia's among the apps') 18000
onwards, and the apps' pages 18500 onwards, each in alphabetical order.

| Host port | Service | Typical tunnel hostname |
| --- | --- | --- |
| 19000 | Sentia: Adminer | (localhost only) |
| 19001 | Sentia: auth (sign-on) | `auth.example.com` |
| 19003 | Sentia: model monitor page | `monitor.example.com` |
| 18000 | Fiora MCP | `fiora-mcp.example.com` |
| 18001 | Lexia MCP | `lexia-mcp.example.com` |
| 18002 | Lumia MCP | `lumia-mcp.example.com` |
| 18003 | Sentia MCP (GPU and model calls) | `sentia-mcp.example.com` |
| 18004 | Vibia MCP | `vibia-mcp.example.com` |
| 18005 | Visia MCP | `visia-mcp.example.com` |
| 18006 | Vita MCP | `vita-mcp.example.com` |
| 18500 | Fiora UI | `fiora.example.com` |
| 18501 | Lexia UI | `lexia.example.com` |
| 18502 | Lumia UI | `lumia.example.com` |
| 18503 | Socia UI | `socia.example.com` |
| 18504 | Vibia UI | `vibia.example.com` |
| 18505 | Visia UI | `visia.example.com` |
| 18506 | Vita UI | `vita.example.com` |
| 42069 | Unia UI (home page) | `example.com` |

Luna Vibia's speaker helper runs on the WSL host itself, on 18007, and is not routed.
