![Docker required](https://img.shields.io/badge/Docker-required-2496ED?logo=docker&logoColor=white)
![Docker Compose v2](https://img.shields.io/badge/Docker_Compose-v2-2496ED?logo=docker&logoColor=white)
![Ollama included](https://img.shields.io/badge/Ollama-included-111111?logo=ollama&logoColor=white)
![PostgreSQL included](https://img.shields.io/badge/PostgreSQL-included-4169E1?logo=postgresql&logoColor=white)
![NVIDIA GPU optional](https://img.shields.io/badge/NVIDIA_GPU-optional-76B900?logo=nvidia&logoColor=white)
![Status: v1.9](https://img.shields.io/badge/Status-v1.9-2EA043)

## The shared models, database, sign-in, and network for the Luna apps

Luna Sentia runs the services every Luna app depends on: one PostgreSQL server
holding each app's database, one Ollama server and its models, single sign-on
for every app, one Adminer for browsing the databases, and the private Docker
network the apps share. The apps bundle none of these: they join
`luna_sentia_network`, keep their data in `luna-sentia-db`, sign people in
through `luna-sentia-auth`, and call `http://luna-sentia-ollama:11434`.

> **Sentia must be running and healthy before any app starts.** Every app
> stores its data in Sentia's PostgreSQL, signs people in through Sentia's auth
> service, and joins Sentia's network; an app started without them cannot reach
> its database and keeps restarting until Sentia is up. `luna.sh start` handles the order for you; see
> [Is Sentia healthy?](https://github.com/pranjallk1995/Luna_Sentia/wiki/Getting-Started#is-sentia-healthy) to check by hand.

| App | Uses Sentia for |
| --- | --- |
| [Luna Visia](https://github.com/pranjallk1995/Luna_Visia) | Its database (pgvector); image captions and tags (`VISION_MODEL`); embeds images with its own SigLIP 2 model on the GPU, not through Sentia's Ollama |
| [Luna Fiora](https://github.com/pranjallk1995/Luna_Fiora) | Its database; parsing ambiguous bank messages (`OLLAMA_MODEL`) |
| [Luna Lexia](https://github.com/pranjallk1995/Luna_Lexia) | Its database; classifying documents and extracting their details (`DOCUMENT_MODEL`); semantic search (`EMBEDDING_MODEL`, pgvector) |
| [Luna Vibia](https://github.com/pranjallk1995/Luna_Vibia) | Its database (pgvector); captions and tags for music (`CAPTION_MODEL`); listens to and embeds tracks with its own CLAP model on the GPU, not through Sentia's Ollama; reaches Luna Visia for cover art; plays tracks on the host's speakers through its own PulseAudio mount, not Sentia |
| [Luna Scientia](https://github.com/pranjallk1995/Luna_Scientia) | Its database (pgvector), which also keeps its images; search by meaning (`EMBEDDING_MODEL`); its chapters are written by the AI assistant, not by Sentia's models |
| [Luna Unia](https://github.com/pranjallk1995/Luna_Unia) | Single sign-on and the shared network, over which it checks every app's and Sentia's health; no database |
| [Luna Vita](https://github.com/pranjallk1995/Luna_Vita) | Its database and the shared network (reaches Luna Visia through it) |
| [Luna Lumia](https://github.com/pranjallk1995/Luna_Lumia) | Its database and the shared network (reaches Luna Vibia through it, so the lights follow the mood of the music Vibia plays) |

> **GPU requirement for the default model:** `huihui_ai/qwen3-vl-abliterated:8b-instruct`, which Visia,
> Lexia, Fiora, Vibia and Socia's photos all use, is larger than 6 GB and, with the default `gpus: all` setting, needs an NVIDIA GPU with at least
> 8 GB of VRAM. See [CPU fallback](https://github.com/pranjallk1995/Luna_Sentia/wiki/Operations#cpu-fallback) to run without one.

## In this wiki

- [Getting Started](https://github.com/pranjallk1995/Luna_Sentia/wiki/Getting-Started)
- [Architecture](https://github.com/pranjallk1995/Luna_Sentia/wiki/Architecture)
- [Operations](https://github.com/pranjallk1995/Luna_Sentia/wiki/Operations)
