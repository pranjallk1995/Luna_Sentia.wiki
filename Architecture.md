## Architecture

### Luna ecosystem

![Luna ecosystem architecture](https://github.com/pranjallk1995/Luna_Sentia/raw/main/assets/luna-ecosystem.svg)

Every Luna app but Luna Socia is a React UI plus a FastMCP service on Luna Sentia's
`luna_sentia_network`; Socia, the owner's chat with Luna, is one service with no MCP
server of its own. Each app's data lives in Sentia's PostgreSQL (Lexia's documents and their extracted details in
Sentia's Neo4j graph), people sign in through Sentia's
`auth`, and model calls go through Sentia's model monitor, which times each one, samples
the GPU and keeps Socia's chat model resident, to its Ollama. Socia's pictures come from
Sentia's image service (Qwen-Image 2.1 with diffusers), which takes turns with Ollama on the GPU. Visia's SigLIP 2, Vibia's CLAP
and Lexia's Docling run inside those apps instead, each in a process that exits when idle.
Orange lines are Visia image URLs that other apps use: food images for Vita, room images
for Lumia, and cover art for Vibia. The rose line is lab reports: Vita reads the health reports Lexia stores,
with their results and PDFs, for its Health reports page. Grey dashed lines are planned: links into Fiora (tax
details from Lexia, transaction image and icon URLs from Visia). Luna Unia is the one home
for the other apps, on port 42069: it checks which Luna stacks are running and opens each
one with the shared sign-in. Luna Eurekia keeps
chapters of AI conversations: a LangGraph workflow asks the assistant for each part over MCP, and
Sentia's embedding model makes them searchable by meaning. The purple line is the mood and beats of the track Vibia
plays, which Lumia's lights follow. The green line is Socia using the other apps' MCP tools (Eurekia's not yet)
and Sentia's, as the owner: it signs in to them with OAuth like any MCP client, so Luna can
play music, dim the lights or find a photo from the chat.

| Component | Technology | Purpose |
| --- | --- | --- |
| Database | PostgreSQL 17 + pgvector (`luna-sentia-db`) | One server; each app has its own role and database, with the `vector` extension; never published on a host port |
| Database setup | `postgres-init` (one-shot) | Creates each app's role and database and syncs role passwords, then exits |
| Graph | Neo4j 5 Community (`luna-sentia-graph`) | Linked facts for the apps that keep them: Luna Lexia's documents, their extracted details and passage vectors; Neo4j Browser on localhost port 19474 (Bolt 19687), through the proxy |
| Graph setup | `graph-init` (one-shot) | Creates each app's graph user and syncs its password, then exits |
| Accounts and sign-on | Starlette (`luna-sentia-auth`) | One Google sign-in for every app, the list of people, and sign-in for MCP connectors; host port 19001 |
| Model server | Ollama (`luna-sentia-ollama-engine`) | Serves local models to every Luna app; never published on a host port |
| Model monitor | Starlette (`luna-sentia-ollama`, `luna-sentia-monitor`) | Passes every app's Ollama call through, timing it, samples the GPU, and stores both; the owner's page is on host port 19002, and the owner's MCP server (GPU and model calls) on 18003 |
| Model pull | Ollama CLI (one-shot) | Pulls every model in `SENTIA_MODELS` at startup, then exits |
| Image model | diffusers + Qwen-Image 2.1 Turbo (`luna-sentia-imagegen`) | Makes pictures for the apps (Socia, and Vita, Vibia, Visia and Eurekia when asked to draw), one at a time; takes the GPU from Ollama for each and gives it back; no host port |
| Database UI | Adminer | Browses every app's database, on port 19000 through the proxy: directly on localhost, for the signed-in owner only on a public hostname |
| Graph UI | Neo4j Browser (part of `luna-sentia-graph`) | Explores and queries the graph, on localhost port 19474 |
| Code quality | SonarQube (`luna-sentia-sonarqube`) and `sonar-scanner` | Every app's bugs, vulnerabilities, smells, duplication and test coverage side by side, on localhost port 19003; scanned nightly and with `./luna.sh sonar`; data in the `lunasonar` database |
| Proxy | Caddy (`luna-sentia-proxy`) | Holds the localhost ports of the apps on Docker Swarm: each page goes to its master copy, and to its backup only while the master is down or being replaced |
| Storage | `luna_sentia_postgres_data`, `luna_sentia_graph_data`, `luna_sentia_ollama_data`, `luna_sentia_imagegen` volumes | Every app's data and the downloaded models, kept across restarts |
| Network | `luna_sentia_network` | Shared private network every Luna app joins as an external network: an attachable overlay, so Compose containers and Swarm services find each other by name |

```text
Luna Visia / Vita / Lumia / Fiora / Lexia / Vibia / Eurekia
        -> luna_sentia_network
        -> luna-sentia-db:5432 (PostgreSQL: lunavisia, lunavita, lunalumia, lunafiora, lunalexia, lunavibia, lunaeurekia)
        -> luna-sentia-graph:7687 (Neo4j, Bolt: Lexia as the user lunalexia)
        -> luna-sentia-ollama:11434 (model monitor) -> luna-sentia-ollama-engine:11434 (Ollama)
        -> luna-sentia-auth:8000 (who is signed in)
```

Every service on the network uses a unique, project-prefixed alias, such as
`luna-sentia-db`, `luna-sentia-ollama`, or `luna-visia-mcp`, so the apps never
collide.

## Models

| Model | Served by | Used by | Before changing it |
| --- | --- | --- | --- |
| `huihui_ai/qwen3-vl-abliterated:8b-instruct` (Qwen3-VL 8B, uncensored) | Ollama, at 16k context for every app; in Socia's chat model's place while Luna looks at a photo | Lexia (`DOCUMENT_MODEL`), Visia (`VISION_MODEL`), Vibia (`CAPTION_MODEL`), Fiora (`OLLAMA_MODEL`), Socia's photo replies (`LUNASOCIA_VISION_MODEL`) | `model_checks/check_model.py`, then Lexia's, Visia's and Vibia's `model_evaluations/` and Socia's cat game |
| `huihui_ai/qwen3-abliterated:8b` (Qwen3 8B, uncensored) | Ollama, resident at `SENTIA_RESIDENT_CONTEXT` | Socia's chat (`LUNASOCIA_CHAT_MODEL`) | `model_checks/check_model.py --context 8192`, then Socia's `model_evaluations/` |
| `qwen3-embedding:0.6b` (Qwen3-Embedding 0.6B) | Ollama, resident beside Socia's chat model (1 GB, at 4k) | Lexia's semantic search and Eurekia's search (`EMBEDDING_MODEL` in each); what Socia remembers by herself, and the lines of her memory a message is about (`LUNASOCIA_EMBED_MODEL`) | Re-embed with Lexia's `reindex_semantic_search`; train Socia's neurons again (her notebook 03, Part B) |
| Qwen-Image 2.1 Turbo (4-bit text encoder, int8 diffusion model) | Sentia's imagegen (diffusers), GPU, one picture at a time | Socia's pictures of Luna; pictures drawn on request in Vita (food), Vibia (covers), Visia (new images) and Eurekia (entries) | A few pictures by hand |
| SigLIP 2 (`google/siglip2-base-patch16-224`) | Visia itself, GPU only | Visia's meaning search | Pinned in Visia's image; `backfill_metadata` re-embeds |
| CLAP (`laion/clap-htsat-unfused`) | Vibia itself, GPU or CPU | Vibia's listening and search | Pinned in Vibia's image; every track is heard again |
| Docling (layout, tables, OCR) | Lexia itself, GPU or CPU | Lexia's page reading | Pinned in Lexia's image |
| Whisper `large-v3-turbo`, Kokoro 82M | Socia itself, GPU (about 1.5 GB, and 0.2 GB for CUDA, loaded at start) or CPU | Socia's voice messages and Luna's voice (`LUNASOCIA_STT_MODEL`, `LUNASOCIA_TTS_VOICE`, `LUNASOCIA_VOICE_DEVICE`) | Listen to a few replies; downloaded on first use |
| InsightFace `buffalo_l` (SCRFD, ArcFace) | Socia itself, GPU (about 0.4 GB, loaded with the vision model for a photo) or CPU | Whose faces are in a photo, Luna's or the owner's, told to her vision model | Socia's `model_evaluations/self_recognition.py`; non-commercial licence |

See [Changing a model](https://github.com/pranjallk1995/Luna_Sentia/wiki/Architecture#changing-a-model) for what each check catches.

`SENTIA_MODELS` is a space-separated list of the models to pull. To change it,
copy `.env.example` to `.env` and edit it:

```dotenv
SENTIA_MODELS=qwen3-embedding:0.6b huihui_ai/qwen3-abliterated:8b huihui_ai/qwen3-vl-abliterated:8b-instruct llama3.2-vision:11b
```

Restart with `docker compose up -d` to pull the new models. Each app then
selects which served model it uses in its own `.env` (`VISION_MODEL` in Visia,
`OLLAMA_MODEL` in Fiora, `DOCUMENT_MODEL` and `EMBEDDING_MODEL` in Lexia, `CAPTION_MODEL` in Vibia, `EMBEDDING_MODEL` in Eurekia).
The default list includes `qwen3-embedding:0.6b` (about 640 MB), the embedding
model behind Lexia's semantic search and what Socia remembers by herself. A model an app asks for that is not listed here fails
when that app first calls it. Two embedding models are not served here, and each is baked into
its app's image: Visia's SigLIP 2 (`google/siglip2-base-patch16-224`, GPU only, about 0.75 GB of
VRAM) and Vibia's CLAP (`laion/clap-htsat-unfused`, GPU or CPU, about 0.85 GB of VRAM on the GPU).
Both share the GPU with Ollama, so they count against the VRAM left for its models.

Ollama loads models on demand, so apps sharing one model share its memory, while
different models compete for VRAM.
A model is also reloaded whenever a request asks for a different context size,
so every app asks for the same 16,384 tokens and one copy of Qwen3-VL serves
them all.

### GPU residency

The 12 GB GPU holds Luna Socia's chat model (`huihui_ai/qwen3-abliterated:8b`, an uncensored Qwen3 8B, about 5.2 GB at 8k context)
and the embedding model her memory reads with every turn (`qwen3-embedding:0.6b`, 1 GB at 4k), with her voice (about 1.75 GB, in Socia itself), or the apps' working models (Qwen3-VL 8B with SigLIP 2, CLAP or Docling), not both. The
monitor, which every Ollama call passes through, decides who stays:

- The resident models, `SENTIA_RESIDENT_MODEL`, are asked to stay loaded for good: a
  comma-separated list, by default Socia's chat model and her embedding model
  (`huihui_ai/qwen3-abliterated:8b,qwen3-embedding:0.6b`). `SENTIA_RESIDENT_CONTEXT` is
  one context for all, or one per model in the same order (`8192,4096`). A resident asked
  without a context (an embedding call) is given its own, so Ollama never reloads it. Each
  missing one is loaded back on its own.
- Every other model stays only `SENTIA_GUEST_KEEP_ALIVE` (2 minutes) after its last
  request, whatever the app asked. A request that asks a model to leave (`keep_alive` 0)
  passes unchanged.
- Once no model has been used for `SENTIA_RESIDENT_IDLE_SECONDS` (30), the image service is
  not making a picture, and the GPU has room, the monitor loads the resident models back at
  `SENTIA_RESIDENT_CONTEXT` (8192, the context Socia asks for; any other would reload it).

When Luna looks at a photo, Socia's vision model (`huihui_ai/qwen3-vl-abliterated:8b-instruct`,
about 5.7 GB) takes the chat model's place for that reply, and Socia asks for the chat model
back right after (about 4 s), before the monitor would. Her face models (about 0.4 GB, in Socia)
load beside it while it swaps in, and leave with it. Measured on the RTX 5070: 8.3 GB at rest
with her chat model and voice, about 10.5 GB while she looks at a photo.

The apps' own models leave too: Visia's SigLIP 2, Vibia's CLAP, and Lexia's Docling each
run in a child process that exits after `GPU_MODEL_IDLE_SECONDS` (120) unused
(`common/gpu_worker.py`), which also frees its CUDA context (about 300 MB a process).

So a bulk upload to Visia evicts the resident model once; Qwen3-VL and SigLIP 2 then
process the whole batch side by side, and about two minutes after the last image both
leave and the resident model is back. Measured on the RTX 5070: 10.6 GB with the
resident model, 10.1 GB during a Visia batch, 1.4 GB in between.

Three settings in `.env` tune the server for a 12 GB GPU:

| Variable | Value | Why |
| --- | --- | --- |
| `OLLAMA_FLASH_ATTENTION` | `1` | Needed for a quantized KV cache; less memory per token |
| `OLLAMA_KV_CACHE_TYPE` | `q8_0` | Halves the KV cache: Qwen3-VL 8B at 16k takes about 6.1 GB instead of 7.8 GB |
| `OLLAMA_NUM_PARALLEL` | `1` | Ollama does not run Qwen3-VL requests in parallel ("model architecture does not currently support parallel requests"), so requests from the apps queue |

### Changing a model

**Last changed:** the vision model of Lexia, Visia, Vibia and Fiora, `qwen3-vl:8b-instruct` to
`huihui_ai/qwen3-vl-abliterated:8b-instruct`, the model Socia already used for photos, on
2026-11-19, so one vision model serves every app at one context (16k, 6.1 GB). On Lexia's 89
documents it raised fewer review flags (17, not 21), filled more fields (90.0 %, not 89.2 %)
and was 20 % faster, and none of the fields `qwen3.5:9b` emptied changed. On Visia's images
it tied, and on Vibia's tracks it was slightly worse (tags grounded 0.91, not 0.94). See each
app's `model_evaluations/README.md`.

**Changed before that:** Socia's chat model, `huihui_ai/qwen3-abliterated:14b` to
`huihui_ai/qwen3-abliterated:8b`, and her photos from descriptions by `qwen3-vl:8b-instruct`
to `huihui_ai/qwen3-vl-abliterated:8b-instruct` seeing them, on 2026-11-16, after Socia's
evaluation: the 8B calls her tools as well as the 14B, answers about twice as fast, and leaves
room on the GPU for her voice and for a vision model that sees the photos themselves, which
told photos apart far better than her chat model reading descriptions of them.

**Last tried:** `qwen3.5:9b` for `qwen3-vl:8b-instruct`, on 2026-11-10. Not adopted: on
Lexia's 89 documents it fixed PF amounts on payslips and ID numbers, but left Form 16
employer PANs, two payslips' net pay and most rent-agreement dates empty. See
`Luna_Lexia/model_evaluations/README.md`.

Before a model replaces another in `SENTIA_MODELS` (and in the apps' `.env` settings that
name it), run these checks. Each app that uses the model has its own evaluation in its
`model_evaluations/` folder: it runs the old and the new model over the same stored items
inside the app's container, through the app's own prompt and settings, without writing to
its database, and scores the two runs. Results hold personal data and stay out of git.

| Check | What it catches | How |
| --- | --- | --- |
| Smoke test | A model that cannot see images, answer in a JSON schema, call a tool, or turn thinking off, or does not fit on the GPU at the apps' context | [`model_checks/check_model.py`](https://github.com/pranjallk1995/Luna_Sentia/blob/main/model_checks/check_model.py) `<model>` in the monitor container (about a minute); `--context 8192` for Socia's resident model |
| Lexia's documents | Worse extraction: values not found in the document's text, empty fields, malformed PAN, TAN, GSTIN and IFSC numbers, review flags, crashes, slower documents, and the known regressions of the last change | `Luna_Lexia/model_evaluations/` (`DOCUMENT_MODEL`) |
| Visia's images | Captions and tags that match their image less well in SigLIP 2's space (what meaning search uses), failed replies, captions not in English | `Luna_Visia/model_evaluations/` (`VISION_MODEL`) |
| Vibia's tracks | Captions that match the track's sound less well in CLAP's space, tags the evidence does not support, failed replies | `Luna_Vibia/model_evaluations/` (`CAPTION_MODEL`) |
| Socia's photos | Telling photos apart (the cat game), and taking women who look like her for herself | `Luna_Socia/model_evaluations/` (`LUNASOCIA_VISION_MODEL`): the cat game and `self_recognition.py` |
| Socia's chat | Texting style (length, lists, emoji), saying she is an AI, the wrong language, `create_image` called when it should not be or not called when it should, wrong tool arguments | `Luna_Socia/model_evaluations/` (`LUNASOCIA_CHAT_MODEL`), on a fixed set of made-up conversations |
| Fits beside the others | A model that leaves no room for SigLIP 2, CLAP or Docling during a batch | `ollama ps` shows `100% GPU` while an evaluation runs; the monitor's page shows VRAM; Luna Socia's chat model is resident again afterwards |
| One context size | Ollama reloading a model on every call | The vision model is asked for 16k by every app, Socia's photos included (`LUNASOCIA_VISION_CONTEXT_TOKENS`); Socia's chat asks for `SENTIA_RESIDENT_CONTEXT` (8k) |
| Unit tests | Code that breaks with the new setting | Each app's tests in CI; they use fake models, so they say nothing about a model's answers |

The scores cannot judge everything: read the examples each `report.md` lists (the biggest
drops, and every Socia reply) before deciding. Not covered: Fiora's parsing of bank messages
its rules cannot read, and Socia's descriptions of photos for her later replies; check a
few by hand after a change.

## Image model

`imagegen` makes pictures for the apps: Luna Socia's pictures of Luna, and what Vita, Vibia, Visia and Eurekia
are asked to draw. Qwen-Image 2.1 Turbo with
[diffusers](https://github.com/huggingface/diffusers), 8 steps, one picture at a time. It has
no host port; the apps call it on the private network:

| Request | What it does |
| --- | --- |
| `POST /pictures` | Queues a picture: `{"prompt", "references": [base64], "resolution"?, "aspect"?, "seed"?}`, up to 16 references; answers `202 {"id"}`. A picture without references is about resolution × resolution pixels in the shape `aspect` (width / height, 0.25 to 4); with references it takes the last one's shape |
| `GET /pictures/{id}` | `queued`, `reading`, `drawing`, `done`, `failed` or `cancelled` |
| `GET /pictures/{id}/image` | The PNG once done, given once |
| `DELETE /pictures/{id}` | Takes it out of the queue, or stops it |
| `GET /status` | Whether it is ready and busy, and its weights on disk, for the monitor |

The GPU (12 GB) cannot hold Luna's resident models and the image model together, nor the
image model's two big parts at once, so each picture takes three turns:

1. It unloads every model Ollama holds, Socia's resident ones too.
2. **read**: one process loads the text encoder (Qwen3-VL 8B, 4-bit NF4, 6 GB), which reads
   the prompt and the reference pictures into a small file (about 25 MB), then exits.
3. **draw**: another process loads the diffusion model (int8, 6.7 GB) and the VAE, draws
   from that file and the references' latents, decodes in tiles, and exits.

Each pass gives its GPU memory and RAM back when its process exits, so nothing is left behind
between pictures (ComfyUI, before it, kept about 15 GB of RAM). The monitor sees the picture
in `/status` and waits until it is done to load the resident models back. Measured on the RTX
5070: a picture with Luna's references in about 1.5–4 minutes, at most 9.8 GB of the GPU and 7.7 GB
of RAM.

All the references of one picture share two pictures' worth of pixels (2 × 1024 × 1024): each
becomes tokens for the text encoder and latents beside the picture's, so five at full size read
in 12 GB and spilled out of the card (more than 10 minutes a picture), while five sharing them
draw in 80 s. The picture's own size stays as asked. While a picture is made, `/status` and the
monitor's **What is on the GPU** card show how much of the GPU the running pass holds.

The apps draw through `common/local_images.py`, which `common/sync.sh` copies into each
(`mcp/app/integrations/local_images.py`): it queues the picture, waits in the background, and
stores it in Luna Visia as the person who asked. An app's `SENTIA_IMAGEGEN_URL` (default
`http://luna-sentia-imagegen:8000`) points at it; blank turns drawing off in that app.

The weights are not in the image. On its first start, `app/weights.py` downloads Qwen's
release (31 GB, at a pinned revision) into `luna_sentia_imagegen`, quantizes the text encoder
and the diffusion model, and deletes their bf16 files, keeping 13.4 GB; until then it refuses
pictures with a 503 saying so. An 8-bit text encoder follows the scene a little better, but at
13.4 GB it does not fit on a 12 GB card and spills into shared memory (2–4 minutes a picture).

## Model monitor

<p align="center">
  <img src="https://github.com/pranjallk1995/Luna_Sentia/raw/main/assets/luna-sentia-monitor.webp" alt="The model monitor's Live tab: GPU, VRAM, requests and power with sparklines; a bar of the GPU's memory split into Ollama's models, Socia's voice models and everything else, with a card for each and the models not loaded grouped by where they run; app chips; model-check calls in their lane, split into reading input and writing output; recent calls one line each; and the vLLM verdict beside them" width="900">
</p>

<p align="center"><em>The Live tab during a few model checks: what is on the GPU, the checks' calls in their lane,
each one a line in Recent calls, and the verdict beside them.</em></p>

Every app still calls `http://luna-sentia-ollama:11434`. That name belongs to the
monitor, which passes each request to Ollama at `luna-sentia-ollama-engine`
unchanged and times it on the way back. It never stores prompts, images, or
replies, only their sizes, token counts, and timings. Its page shows, live and over
stored history:

- **Now**: GPU utilisation (with memory bandwidth and SM clock), VRAM (with the share
  Ollama's models hold), requests in flight and waiting, and power (with temperature and
  fan), each with a sparkline of the chosen window (1, 5 or 10 minutes). Under WSL the
  driver cannot split VRAM by process, so the total includes Visia's SigLIP, Lexia's
  Docling, Vibia's CLAP, and Windows.
- **What is on the GPU**: one bar of the card's memory, split into Ollama's loaded models,
  the image model while it makes a picture, each app's own models (Socia's measured one by
  one, the others as their process's share), and everything else. A card for each says who
  uses it, its VRAM, and whether it stays loaded or when it unloads; click one to pick it out.
  Below, the models not loaded now, one row per place they run (Ollama, the image model,
  each app) with their size. Visia, Lexia and Vibia report a model's VRAM only while it is
  loaded, so theirs show the size the monitor last saw, or none until they first load after
  a restart.
- **Calls, app by app**: one lane per app, each call split into waiting (queued behind
  other requests, as Ollama runs Qwen3-VL one at a time), loading, reading the input, and
  writing the output. **Recent calls** are one line each with the same split, its phases as
  separate blocks so a short wait or output still shows; click one (or its bar in a lane) for
  its tokens, speeds, images and context.
- **Apps to show**: chips above the calls, one per app with its calls, pick some and the
  lanes, recent calls and History show only theirs (History asks the database
  for just those). The GPU stays whole, as every app shares the card. The choice is kept in
  the browser.
- **History** over 1 hour to 30 days: totals (calls, problems, GPU busy time, the typical
  and slowest 5% of calls, output speed, peak VRAM), **when the GPU was busy and for whom**
  (24 bars split by app, with VRAM over them), **each app's calls** (typical and slowest
  on one scale, per app and model), Ollama's model loads and unloads, and the
  disk each app takes (its database and volumes, the same report as `get_storage`).
- **Models outside Ollama**, which four apps run themselves: on the same GPU, Visia's
  SigLIP 2 (image and text embeddings), Lexia's Docling (layout, table-structure, and
  OCR models that read each document), and Vibia's CLAP (which hears each track); on the
  GPU or CPU, Socia's Whisper (voice messages), Kokoro (her voice) and face recognition. Their
  work never passes through the monitor, so each app counts it and reports it at
  `GET /api/models`, for the owner only. Every ten seconds the monitor asks, with the
  app's `LUNA<APP>_API_TOKEN` from this `.env`, and shows whether each model is loaded
  and where, its calls and busy time since the app started, and the GPU memory it holds:
  the app's process as torch reports it, or, for Socia's ONNX and CTranslate2 models, each
  model's own share, measured as it loads.
- **Signals for a batching server such as vLLM** (how often requests overlap, how much of
  their time is spent waiting, and how much VRAM stays free) are no longer a panel on the
  page (since 2.3.1); `get_model_usage` still reports them to an assistant.

The data goes into its own `lunamonitor` database: `gpu_samples` (five-second
averages and peaks, kept `MONITOR_SAMPLE_DAYS`, 30 by default), `model_calls` (kept
`MONITOR_CALL_DAYS`, 365), and `model_events` (model loads and unloads). It takes at most
`MONITOR_MAX_GB` on disk, 10 by default: checked every hour, and past it the oldest rows of
each table go until it is back under 8 GB, the space then given back to the disk (`0` turns
the limit off). A year of normal use takes well under 1 GB.

The page is for the owner only and signs in through Sentia, so like the apps it must
be reached at an address under `SENTIA_AUTH_COOKIE_DOMAIN`. Route
`SENTIA_MONITOR_PUBLIC_URL` (such as `https://monitor.example.com`) to
`http://localhost:19002` in your tunnel. An app can name itself in an `X-Luna-App`
header; otherwise the monitor names it from its container.
The page names its stylesheet and script by their contents, so an update shows at once,
without a hard refresh, even through Cloudflare's cache.

### MCP tools

The monitor also serves an MCP server on `127.0.0.1:18003` (`monitor/app/mcp_server.py`),
so an MCP client such as Claude can read the GPU and the model calls. Like the page, it
is for the owner only: it signs in through Sentia like the apps' servers, and accepts
only the owner's access token. Every tool reads; none changes anything, and none sees a
prompt or a reply. Times are UTC.

| Tool | What it answers |
| --- | --- |
| `get_gpu_status` | The GPU now: utilisation, VRAM (used, free, Ollama's share), temperature, power, clocks; last-minute averages and peaks; calls running and waiting; the models Ollama has loaded and when each unloads; the models Visia, Lexia, and Vibia run themselves; the resident model's state |
| `get_gpu_history` | The stored samples over `hours` (up to 31 days) ending at `until`: a summary and about 360 points, with Ollama's model loads and unloads |
| `list_model_calls` | Model calls, newest first, with their waiting, loading, reading, and writing times and token counts; filter by `app`, `model`, or `problems_only` |
| `get_model_usage` | Totals per app and model (calls, p50 and p95 times, busy, waiting, and loading time, tokens per second) and the signals for a batching server such as vLLM |
| `get_storage` | The disk each app takes, largest first: its database (records, captions, tags, embeddings) and its Docker volumes (the images, documents, tracks and models themselves), with totals. Databases are measured when asked, volumes every 10 minutes from the host's volumes folder, mounted read-only (only sizes are read) |
| `get_ui_link` | The monitor page's address |

With a tunnel, route a hostname under `SENTIA_AUTH_COOKIE_DOMAIN` (such as
`sentia-mcp.example.com`) to `http://localhost:18003`, set it as `SENTIA_MCP_PUBLIC_URL`,
restart the monitor, and add `<SENTIA_MCP_PUBLIC_URL>/mcp` as a custom connector.

## Shared PostgreSQL

One PostgreSQL 17 server, `luna-sentia-db`, holds every app's data. Each app
gets its own login role and database of the same name (`lunavisia`, `lunavita`,
`lunalumia`, `lunafiora`, `lunalexia`, `lunavibia`, `lunaeurekia`) and owns only that database, so apps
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
| `LUNAVISIA_DB_PASSWORD`, `LUNAVITA_DB_PASSWORD`, `LUNALUMIA_DB_PASSWORD`, `LUNAFIORA_DB_PASSWORD`, `LUNALEXIA_DB_PASSWORD`, `LUNAVIBIA_DB_PASSWORD`, `LUNAEUREKIA_DB_PASSWORD` | Each app's role password; **must equal `POSTGRES_PASSWORD` in that app's `.env`** |

An app whose password is unset is skipped. After changing a password in both
places, run `docker compose run --rm postgres-init` and restart that app.

Back up and restore one app's database:

```sh
docker compose exec -T postgres pg_dump -U sentia -Fc lunavita > lunavita.dump
docker compose exec -T postgres pg_restore -U sentia -d lunavita --clean --if-exists \
    --no-owner --role=lunavita < lunavita.dump
```

Open a SQL shell: `docker compose exec postgres psql -U sentia -d lunavita`.

## Shared graph (Neo4j)

One Neo4j 5 Community server, `luna-sentia-graph`, holds the apps' linked facts. Today that is Luna Lexia: every
person's documents, their extracted details as nodes (every card transaction linked to its counterparty, every
lab result to its test), their pages, and the passages semantic search embeds, with a vector index for them.

Neo4j Community has **one database and no roles**, so it cannot keep apps apart the way PostgreSQL does. Each app
signs in as its own user, which lets Sentia change one app's password without touching the others, but every user
can read and write the whole graph. Each app keeps to its own nodes: Lexia puts the person's id on every node and
names it in every query.

`graph-init` (`graph/init-users.sh`, mounted into a one-shot `neo4j` container) creates any missing app user and
resets its password from Sentia's `.env`, so it is safe to run on every start; `luna.sh start` runs it after
`postgres-init`. Set in `.env`:

| Variable | Purpose |
| --- | --- |
| `SENTIA_GRAPH_PASSWORD` | The `neo4j` admin; used by `graph-init` and for Neo4j Browser. Set when the graph is first created |
| `LUNALEXIA_GRAPH_PASSWORD` | Lexia's user, `lunalexia`; **must equal `GRAPH_PASSWORD` in Lexia's `.env`** |

The admin's password only takes effect when the graph is first created. To change it later, change it in Neo4j,
then in `.env`:

```sh
docker compose exec graph cypher-shell -u neo4j -p '<old password>' -d system \
    "ALTER CURRENT USER SET PASSWORD FROM '<old password>' TO '<new password>'"
```

After changing an app's password in both places, run `docker compose run --rm graph-init` and restart that app.

**Neo4j Browser** is at <http://localhost:19474> (also the Graph link on Sentia's card in Luna Unia). Sign in as
`neo4j` with `SENTIA_GRAPH_PASSWORD`, or as an app's user; the connect URL is `bolt://localhost:19687`. Sentia's
proxy serves both ports: the Browser page, and the Bolt connection it opens from your browser over a WebSocket.
To see one person's Lexia data, filter on `user`, for example
`MATCH (d:Document {user: 'owner'}) RETURN d.title, d.doc_type ORDER BY d.document_date DESC`.

Back up the graph (Community dumps only a stopped database):

```sh
docker compose stop graph
docker run --rm -v luna_sentia_graph_data:/data -v "$PWD":/backups neo4j:5.26.35-community \
    neo4j-admin database dump neo4j --to-path=/backups
docker compose up -d --wait graph
```

**Upgrading from Lexia 3.0's own graph:** Lexia's pre-release builds ran their own Neo4j (`luna-lexia-graph`, volume
`luna_lexia_graph_data`). To keep that graph, stop it and copy the volume before Sentia's graph first starts:
`docker run --rm -v luna_lexia_graph_data:/from:ro -v luna_sentia_graph_data:/to alpine cp -a /from/. /to/`. Its
`neo4j` user keeps the old password: change it as above, then run `graph-init`.

## Single sign-on

`auth` gives every Luna app one shared sign-in. The first app you open sends you
to Sentia, which signs you in with Google once (or, with no Google client set, offers
the owner a one-click sign-in on localhost) and sets an HTTP-only, secure
`luna_sso` cookie for the parent domain of all the apps (`lunaapps.fyi`). Every
app then reads that cookie, asks Sentia over `luna_sentia_network` whose session
it is (`GET /session`), and applies its own `LUNA<APP>_ALLOWED_EMAILS`; Sentia's owner
is always allowed, so a blank list means the owner only. Opening
another app needs no second sign-in, and **Sign out** in any app ends the session
for all of them (other open apps notice within a minute). Sessions last
`SENTIA_AUTH_SESSION_DAYS` (30) and are stored, hashed, in the `lunaauth`
database.

| Route | Purpose |
| --- | --- |
| `/login?next=<app url>` | Sign in with Google (skipped when already signed in), then return to the app; without Google, the owner's one-click sign-in on localhost |
| `/login/owner` | The one-click sign-in's form, accepted only without Google, with Sentia and the request both on localhost and no cookie domain |
| `/callback` | Google's redirect back to Sentia |
| `/logout?next=<app url>` | End the session for every app, then return |
| `/session` | For app servers: the account behind the `X-Luna-Session` token |
| `/` | Who is signed in, with a sign-out link |

Only addresses under `SENTIA_AUTH_COOKIE_DOMAIN` (or localhost, when it is
blank) are accepted as `next`, so the service cannot be used to redirect
anywhere else.

A fresh clone works without any of the steps below: the owner signs in with one click
on localhost, as `owner@localhost`, and the secrets keep their localhost defaults. To
let other people in, sign in from other devices, or go through a tunnel, set up once:

1. **Public address.** Without a tunnel, keep the defaults:
   `SENTIA_AUTH_PUBLIC_URL=http://localhost:19001` and a blank
   `SENTIA_AUTH_COOKIE_DOMAIN`. Every app at `http://localhost:<port>` then shares
   the sign-in, since cookies ignore ports. With a tunnel, route a public hostname
   to `http://localhost:19001`, for example `auth.lunaapps.fyi` as a Public Hostname
   of your Cloudflare tunnel, and set it as `SENTIA_AUTH_PUBLIC_URL`. It must share
   the apps' parent domain, set as `SENTIA_AUTH_COOKIE_DOMAIN`, and each app's
   `LUNA_SSO_URL` and `UI_PUBLIC_URL` change to their public addresses.
2. **Google client.** Use a Google OAuth "Web application" client (one of the
   apps' UI clients works) and add `<SENTIA_AUTH_PUBLIC_URL>/callback` to its
   authorized redirect URIs (`http://localhost:19001/callback` without a tunnel). Set `SENTIA_AUTH_GOOGLE_CLIENT_ID` and
   `SENTIA_AUTH_GOOGLE_CLIENT_SECRET`.
3. **Secrets and accounts.** Set `SENTIA_AUTH_SECRET` (`openssl rand -hex 32`),
   `LUNAAUTH_DB_PASSWORD`, `SENTIA_AUTH_OWNER_EMAIL` (required with Google), the
   account that manages everyone else at `/admin`, and each app's `LUNA<APP>_API_TOKEN`, equal to that app's,
   so deleting a person reaches its data. Each app can narrow who uses it with `LUNA<APP>_ALLOWED_EMAILS`; `*` allows
   everyone with an account, and blank allows the owner only. If the Google client's consent screen is in Testing, add
   each person as a test user there too.
4. **Apps.** In each app's `.env`, set `LUNA_SSO_URL` to the public address and
   `LUNA_SSO_INTERNAL_URL` to `http://luna-sentia-auth:8000`.

For use only on localhost, leave `SENTIA_AUTH_COOKIE_DOMAIN` blank and set
`SENTIA_AUTH_PUBLIC_URL` and every `LUNA_SSO_URL` to `http://localhost:19001`;
browsers share localhost cookies across ports, so the apps still share one
sign-in. Tests: `docker compose run --rm --no-deps -v "$PWD/auth/tests:/workspace/auth/tests" auth python -m unittest discover -s tests -t .`

## Users and separate storage

Every person has an account in Sentia and their own space in every app. The `users`
table in `lunaauth` holds the accounts. The owner (`SENTIA_AUTH_OWNER_EMAIL`, whose id is
always `owner`) adds, disables, and deletes everyone else at `<SENTIA_AUTH_PUBLIC_URL>/admin`.
Disabling someone ends their sessions and connector tokens at once; apps notice within a
minute. Their data is kept.

**Deleting** someone is permanent. It shuts them out, then asks each app to remove their
schema, folder, and download archives, which also ends their public links. The account
goes once every app confirms; until then `/admin` lists the apps still holding data, with
**Retry delete**, so a stopped app cannot silently keep someone's data. Access they gave a
Gmail or Drive connection stays on their Google account until they revoke it there.

**Hiding an app** at `/admin` removes it from everyone but the owner: it leaves Unia's home
page, and its UI and connector refuse them within a minute. Their data stays, and other
apps can still use it, such as Vita storing food photos in Visia. Sentia's own tile on
the home page is shown only to the owner.

| Where | One person's space |
| --- | --- |
| Each app's database | The schema `u_<id>`, created the first time they use the app |
| Visia, Vibia, and Lexia files | The folder `u_<id>` in the app's volume |
| `public` schema | Only the pgvector extension: no tables, so no query can fall through to one |

Each app's backend sets the current person for every request and job, and picks the
schema and folder from that. Nothing has a default: code that does not say who it acts
for raises `NoUserError`.

- **UIs:** the gateway checks the `luna_sso` session, then sends the person's id to its
  backend as `X-Luna-User` beside the app's private token. Browsers cannot set it.
- **MCP connectors:** see below. Each person adds them to their own client.
- **Public links** (`/api/public/...`) work without signing in, by unguessable ID, so
  anyone holding a link can open that file, as before.
- **The home's hardware is the owner's alone.** Only the owner can find or add lights in
  Lumia and play on Vibia's speakers. Lumia's schedules and automations run for the owner
  only, and nobody else can see what the lights or speakers are doing.
- **Shared and first-come:** everyone shares Ollama, which runs one model request at a
  time, so analysis can queue. There are no per-person storage limits yet.

To check or back up one person: `\dn` in `psql` lists schemas, and
`pg_dump -n u_<id>` dumps one. Each person's tables are in their schema, and the owner's in `u_owner`, so manual SQL names it, as in `SELECT * FROM u_owner.lights`.

### Hidden-items PIN

Visia, Lexia, and Vibia keep hidden images, documents, and tracks out of every gallery,
search, and MCP tool. Their Hidden tabs also ask for a PIN, so a signed-in browser left
open, or a copied session cookie, is not enough to open them. Each person has one PIN for
all three apps, which they set at `<SENTIA_AUTH_PUBLIC_URL>/pin`, linked from the sign-in
page and from each Hidden tab.

- **Setting or forgetting it:** setting a first PIN, or a new one without the old one,
  needs a Google sign-in from the last 10 minutes; the page offers one. Changing it
  otherwise needs the current PIN. Hidden items are never deleted either way.
- **Guessing:** a PIN is 6 to 12 digits, stored only as a salted PBKDF2 hash in
  `hidden_pins`. Five wrong PINs lock it for 15 minutes, and after that each wrong one
  locks it again until a right one is typed. Every attempt is counted before it is
  checked, so parallel guesses cannot get past the limit.
- **In the apps:** typing the PIN unlocks that app's hidden items for this sign-in only,
  until the person leaves the tab, presses **Lock**, or stays idle for 10 minutes (an
  hour at most). Until then the gateway also refuses a hidden item's files and
  thumbnails, and it never lets the browser cache them.
- **Deleting someone** removes their PIN with their account.

**Starter images and tracks:** Luna Visia and Luna Vibia can give everyone the images and tracks the owner chooses, as their own copy; see Visia's and Vibia's [Starter library](https://github.com/pranjallk1995/Luna_Visia/wiki/Architecture#starter-library) ([Vibia's](https://github.com/pranjallk1995/Luna_Vibia/wiki/Architecture#starter-library)).

### Connecting an MCP client

Add a server's address, such as `https://vita-mcp.lunaapps.fyi/mcp`, as a custom connector. Sentia's own,
`https://sentia-mcp.lunaapps.fyi/mcp`, reads the GPU and the model calls, for the owner only
(see [MCP tools](https://github.com/pranjallk1995/Luna_Sentia/wiki/Architecture#mcp-tools)).
The client registers itself, sends the person to sign in with Google, and shows an
approval page; the tools then act on that person's data alone. An MCP server without a
valid token answers 401. A token asked for one server (with `resource`) is valid only
there; one asked for without a `resource` is valid on every Luna MCP server.

Luna Socia is such a client inside the network: choosing **Connect Luna apps** in Socia
registers it and asks for one token without a `resource`, so Luna can use every app's
tools, and Sentia's, as the owner, from the chat. See Socia's
[Her phone: your Luna apps](https://github.com/pranjallk1995/Luna_Socia#her-phone-your-luna-apps).

| Route | Purpose |
| --- | --- |
| `/.well-known/oauth-authorization-server` | How clients find the routes below |
| `/oauth/register` | A client registers itself (RFC 7591) |
| `/oauth/authorize` | The person signs in and approves the client (PKCE required) |
| `/oauth/token` | Codes and refresh tokens become access tokens (one hour; refresh tokens last 30 days and rotate) |
| `/oauth/introspect` | For MCP servers: whose access token this is |
| `/admin` | The owner adds and disables people |
| `/pin` | Each person sets or changes their hidden-items PIN |
| `/pin/status`, `/pin/verify` | For Visia, Lexia, and Vibia: whether a PIN is set, and whether a typed one is right |

## Data model

Sentia's own databases, drawn from the live database (`public` schema). Lines are foreign keys; `PK` marks primary keys, `FK` foreign keys, `UK` unique columns. Each app's tables are in its own README.

### `lunaauth`: sign-in, people, and connectors

```mermaid
erDiagram
    hidden_apps {
        text app PK
    }
    hidden_pins {
        text user_id PK, FK
        bytea salt
        bytea pin_hash
        int4 iterations
        int4 failed_attempts
        timestamptz locked_until
        timestamptz updated_at
    }
    oauth_clients {
        text client_id PK
        text client_name
        text_array redirect_uris
        bpchar secret_hash
        timestamptz created_at
        timestamptz last_used_at
    }
    oauth_codes {
        bpchar code_hash PK
        text client_id FK
        text user_id FK
        text redirect_uri
        text code_challenge
        text resource
        text scope
        timestamptz expires_at
    }
    oauth_tokens {
        bpchar token_hash PK
        text kind
        text client_id FK
        text user_id FK
        text resource
        text scope
        timestamptz expires_at
    }
    sessions {
        bpchar token_hash PK
        text email
        text name
        text picture
        timestamptz created_at
        timestamptz last_seen_at
        timestamptz expires_at
    }
    users {
        text id PK
        text email UK
        bool active
        timestamptz created_at
        text_array removing
    }
    oauth_clients ||--o{ oauth_codes : "client_id"
    users ||--o{ oauth_codes : "user_id"
    oauth_clients ||--o{ oauth_tokens : "client_id"
    users ||--o{ oauth_tokens : "user_id"
    users ||--o{ hidden_pins : "user_id"
```

### `lunamonitor`: model calls and GPU samples

```mermaid
erDiagram
    gpu_samples {
        timestamptz at PK
        float4 gpu_util_avg
        float4 gpu_util_max
        float4 mem_util_avg
        float4 vram_used_mb_max
        float4 vram_total_mb
        float4 ollama_vram_mb_max
        float4 power_w_avg
        float4 temp_c_max
        float4 sm_clock_mhz_avg
        float4 mem_clock_mhz_avg
        float4 fan_pct_avg
        int4 in_flight_max
        int4 waiting_max
        float4 busy_pct
    }
    model_calls {
        int8 id PK
        timestamptz started_at
        timestamptz finished_at
        text app
        text endpoint
        text model
        int4 status
        text outcome
        bool streamed
        bool structured
        int4 images
        int4 num_ctx
        int4 request_bytes
        int4 response_bytes
        int4 ahead
        float4 wall_ms
        float4 ttfb_ms
        float4 wait_ms
        float4 load_ms
        float4 prompt_ms
        float4 output_ms
        int4 prompt_tokens
        int4 output_tokens
        text error
    }
    model_events {
        timestamptz at
        text model
        text event
        float4 vram_mb
        int4 context
    }
```

