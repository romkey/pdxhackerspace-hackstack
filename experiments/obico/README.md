# obico (experiment)

[Obico](https://github.com/TheSpaghettiDetective/obico-server) (formerly The Spaghetti Detective) watches 3D printer camera snapshots and spots failed prints with a trained model. We mainly run it so other services can ask its model whether a print is failing. Its web UI, printer links (OctoPrint, Klipper/Moonraker) and notifications work too, but they aren't the focus.

| Service | Container | Purpose |
|---------|-----------|---------|
| `web` | `obico` | Django web UI and API, port 3334 |
| `tasks` | `obico-tasks` | Celery worker and scheduler |
| `ml-api` | `obico-ml-api` | Failure-detection model, port 3333 |
| `redis` | `obico-redis` | Cache and Celery broker |

## Configuration

```bash
cp .env.example .env
```

| Variable | Notes |
|----------|-------|
| `DJANGO_SECRET_KEY` | `openssl rand -base64 48 \| tr -d '\n/+='`. Don't change it later. |
| `DATABASE_URL` | Password from `mkdb.sh` (below) |
| `CSRF_TRUSTED_ORIGINS` | JSON list with the URL the UI is served from |
| `ML_API_TOKEN` | Optional, recommended: bearer token for the model API |
| `COMPOSE_HARDWARE` | Where the model runs; see the next section |

Don't put quotes around values in `.env`; Obico reads them literally.

Create the database (PostgreSQL), then put the printed password into `DATABASE_URL`:

```bash
../../apps/postgresql/bin/mkdb.sh obico
```

Create the data directories:

```bash
mkdir -p ../../lib/obico/media ../../lib/obico/redis ../../run/obico/static ../../run/obico/beat
```

Proxy the UI in nginx-proxy-manager to `obico:3334`, with websockets enabled. Then create the admin account:

```bash
docker compose exec web python manage.py createsuperuser
```

Sign-up is off (`ACCOUNT_ALLOW_SIGN_UP=False`); add more users from `/admin/`.

### Hardware for the model

`COMPOSE_HARDWARE` in `.env` picks the ml-api image. Run `docker compose up -d` after changing it.

| `COMPOSE_HARDWARE` | Image | Hardware |
|--------------------|-------|----------|
| `:docker-compose.openvino.yml` (default) | `obico-ml-api-intel` | Intel iGPU or Arc through OpenVINO. x86_64 only. |
| `:docker-compose.nvidia.yml` | `obico-ml-api-gpu` | NVIDIA through CUDA 11.4. x86_64 only, needs the NVIDIA Container Toolkit. |
| *(empty)* | `obico-ml-api-cpu` | CPU only. Also the only choice on arm64. |

**OpenVINO** passes `/dev/dri` into the container and needs the host's i915 or xe kernel driver. `ML_API_OPENVINO_DEVICE` picks the device: `GPU`, `GPU.1` on hosts with two, or `CPU` to use OpenVINO's CPU plugin. If the GPU can't be used, it falls back to plain CPU inference. The Intel image only has the `release` and `latest` tags, so it has its own `OPENVINO_IMAGE_VERSION`.

**NVIDIA** reserves `GPU_COUNT` GPUs (default 1).

Check what it loaded:

```bash
docker compose logs ml-api | grep -E 'execution providers|Trying to load|Succeeded|Failed'
```

## Using the model from other services

`ml-api` is on `llama-net`, so containers there reach it as `obico-ml-api:3333`. It fetches the image itself, so the snapshot URL must be reachable from inside the container (a camera's snapshot URL, for example).

```bash
curl -H "Authorization: Bearer $ML_API_TOKEN" \
  "http://obico-ml-api:3333/p/?img=http%3A%2F%2Fcamera.local%2Fsnapshot.jpg"
```

```json
{"detections": [["failure", 0.574, [2212.7, 1361.6, 329.7, 354.0]]]}
```

- Each detection is `[label, confidence, [center_x, center_y, width, height]]` in pixels of the snapshot. Boxes under 0.08 confidence are dropped; `{"detections": []}` means nothing found.
- Add up the confidences of all boxes for a snapshot's score. Don't alert on one snapshot: Obico itself takes about one every 10 seconds and smooths the scores over time, with thresholds around 0.38 (warning) and 0.78 (failure). See upstream's [ml_api README](https://github.com/TheSpaghettiDetective/obico-server/tree/release/ml_api).
- `Authorization: Bearer <ML_API_TOKEN>` is only needed when `ML_API_TOKEN` is set. `GET /hc/` returns `ok` once the model is loaded and needs no token.
- Optional `X-Deadline: <unix time>` header: after that time it gives up with HTTP 503.
- Errors: 400 if the image can't be downloaded or decoded, 401 for a bad token, 422 if `img` is missing.
- Each gunicorn worker handles one image at a time. Raise `ML_API_WORKERS` if callers queue up; each worker loads its own copy of the model.

## Notes

- Notifications (email, Telegram, Pushover, Slack, Twilio) are optional and commented out in `.env.example`. `web` and `tasks` join `postfix-net`, so `EMAIL_HOST=postfix` works if you want email.
- Static files in `../../run/obico/static` are rebuilt every time `web` starts. Snapshots, timelapses and uploads in `../../lib/obico/media` are backed up.
- The first start runs database migrations and takes a minute or two.

## Usage

```bash
docker compose up -d
```

```bash
docker compose down
```

```bash
docker compose logs -f
```

Don't pass `-f docker-compose.yml`; that skips the overlay chosen in `.env`.
