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
[Ports](https://github.com/pranjallk1995/Luna_Sentia/wiki/Getting-Started#ports), and sign in as the owner with one click.

| To | Run |
| --- | --- |
| Start only some apps | `./Luna_Sentia/luna.sh start visia vita` |
| Run your local code changes | `./Luna_Sentia/luna.sh start --build` |
| Start those builds again without rebuilding | `LUNA_IMAGE_TAG=dev ./Luna_Sentia/luna.sh start --no-pull` |
| Update to newer releases | `git pull` in each folder, then `start` again |
| See versions (running, and the latest on GitHub) or stop the containers | `./Luna_Sentia/luna.sh status`, `./Luna_Sentia/luna.sh stop` |
| See or stop one app | `./Luna_Sentia/luna.sh status lumia`, `./Luna_Sentia/luna.sh stop lumia` |
| Sync source changes into the running apps | `./Luna_Sentia/luna.sh start --watch` |

Before reaching Luna through a tunnel, give each stack its own secrets in its `.env` (see
each `.env.example`). `start` refuses a public address that still uses a localhost default.
[Start everything](https://github.com/pranjallk1995/Luna_Sentia/wiki/Getting-Started#start-everything) has the details and a short video of each command.

## Releases

Each repository's Releases page has its releases, with what changed and how to upgrade.
The `docker-compose.yaml` on each `main` names the images of its latest release, so
`git pull` in each folder, then `./Luna_Sentia/luna.sh start`, updates everything. Upgrade
Sentia first when an app's release notes ask for a newer one. The latest releases:

| App | Latest release |
| --- | --- |
| [Luna Sentia](https://github.com/pranjallk1995/Luna_Sentia) | [v2.5.5](https://github.com/pranjallk1995/Luna_Sentia/releases/tag/v2.5.5) |
| [Luna Scientia](https://github.com/pranjallk1995/Luna_Scientia) | [v1.3.1](https://github.com/pranjallk1995/Luna_Scientia/releases/tag/v1.3.1) |
| [Luna Fiora](https://github.com/pranjallk1995/Luna_Fiora) | Early access: no releases yet, `latest` images from `main` |
| [Luna Lexia](https://github.com/pranjallk1995/Luna_Lexia) | [v3.0.0](https://github.com/pranjallk1995/Luna_Lexia/releases/tag/v3.0.0) |
| [Luna Lumia](https://github.com/pranjallk1995/Luna_Lumia) | [v3.4.3](https://github.com/pranjallk1995/Luna_Lumia/releases/tag/v3.4.3) |
| [Luna Socia](https://github.com/pranjallk1995/Luna_Socia) | [v3.2.4](https://github.com/pranjallk1995/Luna_Socia/releases/tag/v3.2.4) |
| [Luna Unia](https://github.com/pranjallk1995/Luna_Unia) | [v2.3.5](https://github.com/pranjallk1995/Luna_Unia/releases/tag/v2.3.5) |
| [Luna Vibia](https://github.com/pranjallk1995/Luna_Vibia) | [v2.2.3](https://github.com/pranjallk1995/Luna_Vibia/releases/tag/v2.2.3) |
| [Luna Visia](https://github.com/pranjallk1995/Luna_Visia) | [v2.3.3](https://github.com/pranjallk1995/Luna_Visia/releases/tag/v2.3.3) |
| [Luna Vita](https://github.com/pranjallk1995/Luna_Vita) | [v3.2.2](https://github.com/pranjallk1995/Luna_Vita/releases/tag/v3.2.2) |

## Start everything

<p align="center">
  <a href="https://github.com/pranjallk1995/Luna_Sentia/raw/main/assets/luna-sh-demo.mp4"><img src="https://github.com/pranjallk1995/Luna_Sentia/raw/main/assets/luna-sh-demo.webp" alt="A terminal running luna.sh: starting Sentia and every app, showing one app's containers, stopping and starting Lumia alone, listing every app's containers, then watching Lumia while a saved file syncs and restarts its UI" width="900"></a>
</p>

<p align="center"><em>Start everything, check one app, stop and start it alone, list every app, then
develop with <code>--watch</code>. Select it for the sharper video.</em></p>

`luna.sh` starts Sentia first and waits until PostgreSQL, the graph and Ollama are healthy
and Adminer is up, runs `postgres-init` and `graph-init` so every app's database and graph user exist, starts
the sign-on service and the model monitor and waits for them, then starts each app in turn, waiting until its services are running or
healthy. It
works from this repository (`./luna.sh`) or copied into the folder that holds
`Luna_Sentia` and the app folders (`../luna.sh` from here, as below). It finds the
apps itself: every `Luna_<App>` folder beside `Luna_Sentia` with a
`docker-compose.yaml` starts, so cloning only some apps is enough, and a new app
starts as soon as it is cloned. Known apps start in the usual order, any others after
them alphabetically, and Unia last. An app that fails to start does not hold up the
others, and the script names it at the end and exits with an error.

To run on one machine, clone `Luna_Sentia` and the apps you want into one folder and
run `./Luna_Sentia/luna.sh start`. That is all: no `.env` is needed. Every password,
token and secret has a localhost default (`lunasentia-dev` for Sentia's own roles,
`luna<app>-dev` for each app's), and without a Google client the sign-in page offers
the owner a one-click **Continue as owner**, which works on localhost only. Each app
then opens at `http://localhost:<port>`: Fiora 18500, Lexia 18501, Lumia 18502,
Socia 18503, Vibia 18504, Visia 18505, Vita 18506, Scientia 18508, and Unia 42069 (see [Ports](https://github.com/pranjallk1995/Luna_Sentia/wiki/Getting-Started#ports)).

To sign in with Google, from other devices, or through a tunnel, copy each
repository's `.env.example` to `.env` and set your own values (see
[Single sign-on](https://github.com/pranjallk1995/Luna_Sentia/wiki/Architecture#single-sign-on)). `luna.sh start` refuses any stack that has a public
(https) address while it still uses a localhost default.

```sh
./luna.sh start                    # Sentia + every app cloned beside it, Unia last
./luna.sh start vita lumia         # Sentia + only the named apps
./luna.sh start --build            # build images from the local source instead
./luna.sh start --no-pull          # use the images already on this machine
./luna.sh start --watch            # then run Compose Watch for every app
./luna.sh status                   # each app's running version, its latest GitHub release, and its containers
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

Once a stack is up, `start` deletes the images its new ones replaced: the untagged
leftovers of every image it uses, including Ollama's, and Luna's own images other than the
release it runs (older releases, `:dev` builds and `:latest`). So a plain `start` after
working with `--build` moves every container back to the releases and frees the `:dev`
builds; the next `--build` builds them again. `start --build` keeps the releases, an image a
container still uses is kept, and `--no-pull` deletes nothing.

The whole ecosystem, started with `./luna.sh start`, downloads these images. Each
`docker-compose.yaml` names the release (Fiora, still early, uses `latest`). Sizes are on
disk; images share their Python and CUDA layers, so all of them together take about 58 GB,
not the sum.

| Stack | Image | Size | What it is |
| --- | --- | --- | --- |
| Sentia | `luna-sentia-postgres` | 0.4 GB | PostgreSQL 17 with pgvector: every app's database; also runs `postgres-init` |
| Sentia | `luna-sentia-auth` | 0.3 GB | Single sign-on for every app |
| Sentia | `luna-sentia-monitor` | 0.3 GB | Model monitor: Ollama's queue, its page and the owner's MCP server |
| Sentia | `luna-sentia-imagegen` | 9.3 GB | diffusers with PyTorch for CUDA: the image model's runtime |
| Sentia | `ollama/ollama` | 8.5 GB | Every language model (chat, vision, embeddings); also runs `ollama-pull` |
| Sentia | `adminer` | 0.2 GB | The database page |
| Sentia | `neo4j` (5.26 Community) | 0.6 GB | The shared graph and Neo4j Browser; also runs `graph-init` |
| Visia, Lexia, Vibia | `luna-<app>-mcp` | 12–13 GB each | MCP server and jobs, with PyTorch for CUDA (SigLIP, Docling, CLAP) |
| Vita, Lumia, Fiora | `luna-<app>-mcp` | 0.3–0.5 GB each | MCP server and jobs |
| Every app but Socia | `luna-<app>-ui` | 0.25–0.3 GB each | The app's page |
| Socia | `luna-socia-ui` | 3.7 GB | Socia's page, with the runtime of her voice (Whisper, Kokoro) and face models, and CUDA 12 for them |

The models themselves are not in any image: Ollama's models (about 12 GB) and the image
model (31 GB downloaded, 13.4 GB kept once quantized) download into volumes the first time Sentia starts, and Socia's voice and face models
the first time they are used. `--build` also downloads the base images `python:3.12-slim`
and `node:22-slim`.

### How much a fresh start downloads

Starting from nothing (the code cloned, Docker empty) and running `./luna.sh start` with every app
downloads about 70 GB. Measured on 13 December 2026 with Sentia 2.5.0 and the releases in the table
above; image sizes are compressed, as the registry sends them, with shared layers counted once.

| What | Download | When |
| --- | --- | --- |
| The code (10 repositories) | 0.2 GB | `git clone` |
| Docker images (26) | 24.7 GB | the first `start` |
| Ollama's models | 11.7 GB | the first `start` (`ollama-pull`): the vision model 6.1, Socia's chat model 5.0, the embedding model 0.6 |
| The image model (Qwen-Image) | 31 GB | imagegen's first start; 13.4 GB kept once quantized |
| Socia's voice and face models | 2 GB | the first time they are used: Whisper 1.5, Kokoro 0.34, InsightFace 0.18 |
| Visia's and Vibia's starter packs | 0.6 GB | their first start: 215 pictures and 24 tracks |
| **Everything** | **about 70 GB** | |

Of the images, five make up 19 GB: the MCP images of Visia (4.6), Vibia (4.6) and Lexia (4.3), which
carry their models' PyTorch and CUDA, imagegen (3.2) and Socia's (2.3). Ollama's is 3.5 GB, and each
app's page under 0.1 GB. To download less:

- Without pictures (imagegen never started): about 39 GB.
- SonarQube and its scanner only check the code: 1.5 GB fewer.
- Start only some apps (`./luna.sh start vita lumia`): each of Visia, Vibia and Lexia left out saves
  about 4.5 GB.

Images unpack to about twice their download, so keep 120 GB or more free for everything.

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
volume and its data. Set `LUNA_APPS` to start a fixed list instead of every app found, for
example `LUNA_APPS="visia vita" ../luna.sh start`. The script expects each app
in a folder named `Luna_<App>` beside it and beside `Luna_Sentia`; a folder such as
`Luna_Socia-dev`, a second copy or worktree, is not started.

## Start Sentia only

No `.env` is needed (see [Shared PostgreSQL](https://github.com/pranjallk1995/Luna_Sentia/wiki/Architecture#shared-postgresql) for the passwords' defaults). Start Sentia and wait for it:

```sh
docker compose up -d --wait postgres graph ollama adminer
docker compose run --rm postgres-init
docker compose run --rm graph-init
docker compose up -d --build --wait auth
```

## Is Sentia healthy?

Start an app only once Sentia reports healthy:

```sh
docker compose ps        # postgres, graph, ollama, auth, monitor: "Up ... (healthy)"; adminer: "Up"
```

- `postgres (healthy)`: the server accepts connections (`pg_isready`).
- `graph (healthy)`: Neo4j answers on its HTTP port (7474).
- `ollama (healthy)`: the model server answers (`ollama list`).
- `auth (healthy)`: the sign-on service answers <http://127.0.0.1:19001/health>.
- `monitor (healthy)`: the model monitor answers <http://127.0.0.1:19002/health>. The
  apps reach Ollama through it, so while it is down their model calls fail.
- `postgres-init` printed `Ready: luna<app>` for every app with a password set, and `graph-init` did for every
  app with a graph (`lunalexia`).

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
onwards, and the apps' pages 18500 onwards, each in alphabetical order, except Scientia, which came later. The ports of apps on Docker Swarm
belong to Sentia's proxy, which passes them on (see [Operations](https://github.com/pranjallk1995/Luna_Sentia/wiki/Operations#docker-swarm-updates-without-downtime));
the addresses stay the same.

| Host port | Service | Typical tunnel hostname |
| --- | --- | --- |
| 19000 | Sentia: Adminer; through a tunnel, for the owner only (Sentia's sign-in checks every request) | `adminer.example.com` |
| 19001 | Sentia: auth (sign-on) | `auth.example.com` |
| 19002 | Sentia: model monitor page | `monitor.example.com` |
| 19003 | Sentia: SonarQube (every app's code quality) | `sonarqube.example.com` (the owner, through Luna's sign-in) |
| 19004 | Sentia: Neo4j Browser and its Bolt connection, for the owner only (Sentia's sign-in checks every request) | `neo4j.example.com` |
| 19474 | Sentia: Neo4j Browser (the shared graph) | (localhost only) |
| 19687 | Sentia: Neo4j Bolt, which Neo4j Browser connects to from your browser | (localhost only) |
| 18000 | Fiora MCP | `fiora-mcp.example.com` |
| 18001 | Lexia MCP | `lexia-mcp.example.com` |
| 18002 | Lumia MCP | `lumia-mcp.example.com` |
| 18003 | Sentia MCP (GPU and model calls) | `sentia-mcp.example.com` |
| 18004 | Vibia MCP | `vibia-mcp.example.com` |
| 18005 | Visia MCP | `visia-mcp.example.com` |
| 18006 | Vita MCP | `vita-mcp.example.com` |
| 18008 | Scientia MCP | `scientia-mcp.example.com` |
| 18500 | Fiora UI | `fiora.example.com` |
| 18501 | Lexia UI | `lexia.example.com` |
| 18502 | Lumia UI | `lumia.example.com` |
| 18503 | Socia UI | `socia.example.com` |
| 18504 | Vibia UI | `vibia.example.com` |
| 18505 | Visia UI | `visia.example.com` |
| 18506 | Vita UI | `vita.example.com` |
| 18508 | Scientia UI | `scientia.example.com` |
| 42069 | Unia UI (home page) | `example.com` |

Luna Vibia's speaker helper runs on the WSL host itself, on 18007, and is not routed.

