# Phantom's Dockerfiles

A collection of Docker Compose stacks for my self-hosted homelab, organized by host.
Each top-level directory contains the compose files, environment templates, and
Dockerfiles for one machine (or role).

> **Note:** This repo is tailored to my private setup. Images are pulled from a
> private registry mirror (`${LF_GIT}`), and several configs reference my own
> domains and storage paths. It will not run unmodified elsewhere — adjust the
> environment variables and image references first.

The top-level directories are named after the blocks of Tartarus, the dungeon from
*Persona 3*. My Proxmox host is also named Tartarus, and each directory groups the
services that run on one of its machines. Five of the six blocks are present today;
`harabah/` is a planned future addition.

## Layout

| Directory   | Role                                          |
|-------------|-----------------------------------------------|
| `thebel/`   | Edge, networking, and monitoring              |
| `arqa/`     | Self-hosted web applications                  |
| `yabbashah/`| Minecraft server                              |
| `tziah/`    | API Endpoints and Services                    |
| `harabah/`  | *Planned — not yet present*                   |
| `adamah/`   | Local AI / machine-learning services          |

## Services

### Garden of the Secular: Thebel
Edge & infrastructure

| Directory        | Service                        | Host port(s)      |
|------------------|--------------------------------|-------------------|
| `portainer/`     | Portainer server + agent       | 8000–8001, 9002   |
| `nginx/`         | Nginx Proxy Manager            | 80, 443, 8002     |
| `pihole/`        | DNS + ad blocking              | 53, 8003          |
| `wireguard/`     | WireGuard dashboard            | 8004, 51820/udp   |
| `smokeping/`     | Network latency monitoring     | 8005              |

### Garden of the Visages: Arqa
Web apps

| Directory      | Stack                                                   | Host port(s) |
|----------------|---------------------------------------------------------|--------------|
| `nextcloud/`   | Nextcloud + Collabora + MariaDB + Redis                 | 8000–8001    |
| `karakeep/`    | Karakeep + Meilisearch + headless Chrome                | 8002         |
| `jellyfin/`    | Media server                                            | 8003         |
| `romm/`        | RomM + MariaDB + Valkey                                 | 8004         |
| `suwayomi/`    | Suwayomi + helper + Byparr                              | 8005, 8014   |
| `vaultwarden/` | Password manager                                        | 8006         |
| `formrelay/`   | Custom tool for form submissions on static sites.       | 8007         |
| `excalidraw/`  | Excalidraw + realtime collaboration room                | 8008–8009    |
| `gitea/`       | Gitea + MySQL                                           | 8010, 2222   |
| `minio/`       | S3-compatible object storage                            | 8011–8012    |
| `rxresume/`    | Reactive Resume + PostgreSQL                            | 8013         |
| `vikunja/`     | Vikunja Task Manager                                    | 8015         |
| `immich/`      | Photo Gallery + Machine Learning + Redis + Posgres      | 8016         |
| `navidrome/`   | Music Player                                            | 8017         |
| `samba/`       | SMB file shares                                         | host network |
| `filebrowser/` | Web file browser                                        | 8099         |

### Garden of the Uncouth: Yabbashah
Minecraft

| Directory    | Service                                             | Host port |
|--------------|-----------------------------------------------------|-----------|
| `javamc/`    | Minecraft Java server + scheduled backups           | 25565     |
| `mcauth/`    | Custom Minecraft auth dashboard                     | 8080      |

Both attach to the external `mc-server` network.

### Garden of the Extravagant: Tziah 
API Services

| Directory      | Tool                                  | Port         |
|----------------|---------------------------------------|--------------|
| `meteo/`       | Open-Meteo Weather Forecasting        | 8000-8001    |
| `streetmap/`   | OpenStreetMap Location Services       | 8002         |


### Garden of the Scorched: Harabah 
Not Yet Implemented

### Garden of the Melancholy: Adamah
AI & ML

| Directory    | Service                                  | Host port |
|--------------|------------------------------------------|-----------|
| `controller/`| llama.cpp LLM server (CPU)               | 50504     |
| `converse/`  | llama.cpp chat server (CUDA)             | 50500     |
| `embedding/` | llama.cpp embeddings server              | 50501     |
| `vision/`    | llama.cpp vision model server (CUDA)     | 50505     |
| `whisper/`   | Whisper speech-to-text                   | 50502     |
| `kyutai/`    | Kyutai text-to-speech                    | 50503     |

All attach to the external `rheia` network.

## Conventions

- **Private registry mirror.** Every image is referenced as `${LF_GIT}/...`, where
  `${LF_GIT}` points at my registry (`git.lunarflame.dev/docker`). The upstream
  image is noted in a comment above each service, and commented-out GitHub
  fallbacks exist for a few critical ones.
- **Self-built services.** `arqa/formrelay`, `arqa/suwayomi/helper`, and `yabbashah/mcauth` are services I
  wrote myself rather than upstream images.
- **Shared environment variables.** A few values are expected to be exported in
  your shell rather than committed: `LF_GIT`, `DNS_SERVER`, `HDD_MNTS`, `PSX`,
  and `MODELS`.
- **Per-service config.** Each service ships an `env.example`; copy it to `.env`
  and fill it in. Real `.env` files and all runtime data/config volumes are
  gitignored.
- **External networks.** `rheia` (adamah) and `mc-server` (yabbashah) must exist
  before those stacks start.
- **Bulk control.** `adamah/`, `arqa/`, `thebel/`, and `yabbashah/` include a
  `Makefile` that runs `docker compose up -d` / `down` across every stack in the
  directory. `tziah/` does not (tools there are run individually).

## Quick start

Prerequisites: Docker Engine with Compose v2. The CUDA-based `adamah` services
also need the NVIDIA container toolkit.

```bash
# Registry + shared paths (example values; adjust to your system)
export LF_GIT=git.lunarflame.dev/docker
export DNS_SERVER=192.168.1.2
export HDD_MNTS=/mnt/hdd
export MODELS=/mnt/models
export PSX=/mnt/psx

# External networks used by some stacks
docker network create rheia
docker network create mc-server

# Configure and start one service
cd arqa/nextcloud
cp env.example .env
$EDITOR .env
docker compose up -d
```

Or bring up everything in a host group:

```bash
cd arqa
make up     # start all stacks
make down   # stop all stacks
```
