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
| NVIDIA DGX Spark (GB10) | `:docker-compose.nvidia.yml:docker-compose.spark.yml` | `unified-cuda13`, see [DGX Spark](#dgx-spark) |
| NVIDIA Jetson Thor | `:docker-compose.jetson.yml` | built locally, see [Jetson Thor](#jetson-thor) |
| AMD Strix Halo / Strix Point | `:docker-compose.strix.yml` | `vulkan` |
| Intel Arc | `:docker-compose.arc.yml` | `intel` (SYCL) |
| CPU only | *(empty)* | `cpu` |

The images are upstream's llama.cpp server images with llama-swap added, so
`llama-server` matches the backend of the tag. `IMAGE_VERSION` overrides
the file's default tag: pin a build (`v166-cuda-b6795`), or switch backend
within a file (`cuda13` on `nvidia.yml`, `rocm` on `strix.yml`, `vulkan` on
`arc.yml`). The Jetson and Strix notes in [llama-cpp](../../apps/llama-cpp/README.md#choosing-compose-files)
apply here too.

### DGX Spark

The plain `cuda13` image is amd64-only, so `spark.yml` uses upstream's
`unified-cuda13` image, whose arm64 build is compiled for GB10 (sm_121). It
needs CUDA 13.3 or newer on the host; check with `nvidia-smi`. That image keeps
its programs in `/usr/local/bin` instead of `/app`; the overlay points the
entrypoint there, and model commands call plain `llama-server` (found on the
PATH), so every `config.yaml` example works on it.

Write model commands as `llama-server ...`, not `/app/llama-server ...`: the
path differs between images, and a wrong one fails with
`fork/exec ...: no such file or directory`.

### Jetson Thor

None of upstream's images run on a Thor: the `cuda13` image is amd64-only,
the arm64 `unified-cuda13` image is compiled only for the DGX Spark's GPU
(sm_121), and they need CUDA 13.3 or 13.5 where JetPack 7.0 has 13.0.
`docker-compose.jetson.yml` therefore builds its own image from
`Dockerfile.jetson`: llama.cpp compiled against CUDA 13.0 for Thor's GPU
(sm_110), plus the arm64 llama-swap binary, laid out like upstream's images.

The first `docker compose up` builds it, which takes 10-30 minutes. Versions
are set in `.env` (`LLAMA_CPP_VERSION`, `LLAMA_SWAP_VERSION`,
`JETSON_CUDA_VERSION`); run `docker compose build` after changing them, then
`docker compose up -d`. Watchtower doesn't update this image, so bump
`LLAMA_CPP_VERSION` when a new model needs a newer llama.cpp. After a JetPack
upgrade, set `JETSON_CUDA_VERSION` to the CUDA version `nvidia-smi` reports.

To check the build sees the GPU:

```bash
docker compose run --rm --entrypoint llama-server llama-swap --list-devices
```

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

On a Jetson Thor, start from `config/config.jetson-thor.yaml.example`
instead (with `COMPOSE_HARDWARE=:docker-compose.jetson.yml`). It sets up
Qwen4 35B-A3B, Qwen3.8 27B, Inkling 2 Mini and Muse Glimmer 1.5 30B, tuned for
Thor's 128 GB of unified memory. It uses llama-swap's capacity router to keep
several models loaded at once within a memory budget: Qwen4 and Qwen3.8 are
loaded (and downloaded, the first time) at startup, and the others load on
request, unloading one of those to make room.

On a DGX Spark, use `config/config.dgx-spark.yaml.example` the same way, with
`COMPOSE_HARDWARE=:docker-compose.nvidia.yml:docker-compose.spark.yml`. It has
the same models and routing, with settings and a memory budget for GB10.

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
