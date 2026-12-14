# llama-swap (experiment)

[llama-swap](https://github.com/mostlygeek/llama-swap) is an OpenAI-compatible
proxy that starts and stops [llama.cpp](https://github.com/ggml-org/llama.cpp)
servers on demand. Clients ask for a model by name; llama-swap starts the
`llama-server` command configured for that model, swapping out whichever one
was running. One endpoint can therefore serve many GGUF models on a single
GPU, unlike [llama-cpp](../../apps/llama-cpp/), which serves one.

It also has a web UI at `/ui` showing loaded models and their logs.

## Choosing compose files

`docker-compose.yml` is hardware-neutral and runs the CPU image by itself.
`COMPOSE_FILE` in `.env` is assembled from `COMPOSE_HARDWARE`,
`COMPOSE_ACCESS` and `COMPOSE_STORAGE`; set those and leave the `COMPOSE_FILE`
line alone. Never pass `-f docker-compose.yml`, which skips the overlays.

| Hardware | `COMPOSE_HARDWARE` | Image tag |
|----------|--------------------|-----------|
| NVIDIA discrete GPUs | `:docker-compose.nvidia.yml` | `cuda` (CUDA 12) |
| NVIDIA DGX Spark (GB10) | `:docker-compose.nvidia.yml:docker-compose.spark.yml` | `cuda13` |
| NVIDIA Jetson Thor | `:docker-compose.jetson.yml` | `cuda13`, `nvidia` runtime |
| AMD Strix Halo / Strix Point | `:docker-compose.strix.yml` | `vulkan` |
| Intel Arc | `:docker-compose.arc.yml` | `intel` (SYCL) |
| CPU only | *(empty)* | `cpu` |

The images are upstream's llama.cpp server images with llama-swap added, so
`/app/llama-server` matches the backend of the tag. `IMAGE_VERSION` overrides
the file's default tag: pin a build (`v166-cuda-b6795`), or switch backend
within a file (`cuda13` on `nvidia.yml`, `rocm` on `strix.yml`, `vulkan` on
`arc.yml`). The Jetson and Strix notes in [llama-cpp](../../apps/llama-cpp/README.md#choosing-compose-files)
apply here too.

## Configuration

```bash
cp .env.example .env
cp config/config.yaml.example config/config.yaml
mkdir -p ../../lib/llama-swap/models
```

Models are defined in `config/config.yaml`, not `.env`. Each entry is the
`llama-server` command for one model, using `${PORT}` for the port llama-swap
assigns; per-model `ttl`, `aliases`, macros, groups (several models loaded at
once) and API keys are all set there. llama-swap watches the file and reloads
when it changes. Full reference:
[docs/config.example.yaml](https://github.com/mostlygeek/llama-swap/blob/main/docs/config.example.yaml).

Put GGUF files in `../../lib/llama-swap/models/` (mounted as `/models`), or let
`llama-server -hf <repo>` download them with `HF_HUB_CACHE=/models/hf-cache`
set in `.env`.

| Variable | Description |
|----------|-------------|
| `COMPOSE_HARDWARE` / `COMPOSE_ACCESS` / `COMPOSE_STORAGE` | Overlays, see above |
| `IMAGE_VERSION` | Full image tag; leave unset for the file's default |
| `HF_HUB_CACHE`, `HF_TOKEN`, `HF_ENDPOINT` | Hugging Face downloads by `llama-server` |
| `LLAMA_SWAP_API_KEY` | Only if `apiKeys` in `config.yaml` refers to it |

Proxy target: `llama-swap:8080`.

### Authentication

llama-swap has no authentication unless `apiKeys` is set in `config.yaml`.
The web UI and the `/logs` and `/api/models/unload` endpoints are then open to
anyone who can reach the port, so put access control in front of it in
nginx-proxy-manager, or set `apiKeys`.

### Non-root images

The default tags run as root. Each tag has a `-non-root` variant
(`cuda-non-root`, `vulkan-non-root`, ...) that runs as uid 10001. With one of
those, make the models directory writable for downloads:

```bash
sudo chown -R 10001:10001 ../../lib/llama-swap/models
```

## Reaching the service

| `COMPOSE_ACCESS` | Effect |
|------------------|--------|
| `:docker-compose.networks.yml` | Joins `llama-net` and `nginx-proxy-net`; reached as `llama-swap:8080`. The default. |
| `:docker-compose.ports.yml` | Publishes port 8080 on the host (`PUBLISHED_PORT`, `PUBLISHED_ADDRESS`). |
| `:docker-compose.networks.yml:docker-compose.ports.yml` | Both. |

## Storage on NFS (optional)

```bash
COMPOSE_STORAGE=:docker-compose.nfs.yml
```

plus `LLAMA_SWAP_NFS_HOST`, `LLAMA_SWAP_NFS_PATH` and `NFS_MOUNT_OPTS` in
`.env`. Prefer `hard` mounts. If the server or path is wrong, fix `.env` and
remove the volume (`docker volume ls`, `docker volume rm …`) before retrying.

## Usage

```bash
docker compose up -d
docker compose down
docker compose logs -f
```

```bash
curl http://llama-swap:8080/v1/models
curl http://llama-swap:8080/running
```

Point openwebui (or any OpenAI client) at `http://llama-swap:8080/v1`; the
model names in `config.yaml` (and their aliases) appear in `/v1/models`.
Prometheus metrics are at `/metrics`.
