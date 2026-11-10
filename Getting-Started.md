## Start everything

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
into one folder, copy each repository's `.env.example` to `.env` (its defaults are
for localhost), set the Google client and secrets in Sentia's `.env` (see
[Single sign-on](https://github.com/pranjallk1995/Luna_Sentia/wiki/Architecture#single-sign-on)), and run `./Luna_Sentia/luna.sh start`. Each app
then opens at `http://localhost:<port>`: Visia 18501, Vita 18502, Lumia 18503,
Fiora 18504, Lexia 18505, Vibia 18506, Socia 18507, and Unia 42069.

```sh
./luna.sh start                    # Sentia + visia, vita, lumia, fiora, lexia, vibia, socia, unia
./luna.sh start vita lumia         # Sentia + only the named apps
./luna.sh start --build            # build images from the local source instead
./luna.sh start --no-pull          # use the images already on this machine
./luna.sh start --watch            # then run Compose Watch for every app
./luna.sh status                   # containers of each stack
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

Each image is built and its tests run in GitHub Actions before anything is published, by
the steps in `.github/workflows/service-images.yml`, which every repository's `images.yml`
calls. The release the footers and Luna Unia's cards show comes from the git tag, so
publishing a release takes these steps: set the new tag in the `docker-compose.yaml`, commit,
tag, and push the commit and tag together (`git push --atomic origin main v1.2.3`).

`common/` holds the files every app shares. Change them there, run `common/sync.sh` to copy
them into each app, and commit each app. The image workflow warns when a copy differs.

With `--watch`, the script stays in the foreground and runs one
`docker compose watch` per app, prefixing each line with the app's name (for
example `[vita] Syncing service "ui"`). Press Ctrl+C to stop watching; the
containers keep running. Sentia itself has no source to watch.

`stop` runs `docker compose down`, which removes containers but keeps every
volume and its data. Set `LUNA_APPS` to change the default app list, for
example `LUNA_APPS="visia vita" ../luna.sh start`. The script expects each app
in a folder named `Luna_<App>` beside it and beside `Luna_Sentia`.

## Start Sentia only

Copy `.env.example` to `.env` and set the database passwords (see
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
- `auth (healthy)`: the sign-on service answers <http://127.0.0.1:19090/health>.
- `postgres-init` printed `Ready: luna<app>` for every app with a password set.

If `postgres` is not healthy, check `docker compose logs postgres`; an app
started now will restart until the database answers. Models can still be
downloading; that only delays the first model call, not startup.

The first start pulls every model in `SENTIA_MODELS` (`qwen3-vl:8b-instruct` and `qwen3-embedding:0.6b` by
default), which can take several minutes. Follow progress with:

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
