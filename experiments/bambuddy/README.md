# bambuddy (experiment)

[Bambuddy](https://bambuddy.cool/) is a self-hosted print manager and archive for Bambu Lab printers: live status and camera, a print history archive, queues, AMS/filament tracking, and a "virtual printer" you can send jobs to from Bambu Studio or OrcaSlicer. It replaces the Bambu cloud for the printers in the shop.

Source: [maziggy/bambuddy](https://github.com/maziggy/bambuddy).

## Multiple printers

**Yes — one instance manages all of the shop's printers.** Bambuddy is built around print farms: it does multi-printer dispatch, per-printer queues and per-printer AMS mapping, and upstream describes it as covering "from one A1 to an entire print farm" (a 40-printer farm is cited). Upstream does not document a hard maximum.

Printers are added in the web UI (**Add Printer**), not from `.env` or a config file, so nothing printer-specific belongs in this directory. Three ways to add one:

- **SSDP discovery** on the LAN — needs the macvlan network below
- **Subnet scan** — also needs macvlan
- **Manual** — IP address + access code + serial number, for printers reached over a VPN

## Prerequisites

### Printers in LAN Developer Mode

On each printer: **Settings → Network → LAN Only Mode**, then enable **Developer Mode**. Record the **access code**, **IP address** (network settings) and **serial number** (device info).

Developer Mode disables Bambu's cloud features, the Handy app and the cloud model library. Plain LAN mode gives read-only monitoring only.

In Bambu Studio / OrcaSlicer, enable **Store Sent Files on External Storage**.

### Networks

- **`nginx-proxy-net`** (from `apps/nginx-proxy-manager`) — browser access via the proxy
- **`postgres-net`** (from `apps/postgresql`) — database
- **`mosquitto-net`** (from `apps/mosquitto`) — optional, only if MQTT publishing is enabled; commented out in `docker-compose.yml`
- **`lan_macvlan`** — printer discovery and the virtual printer; create it once from the repo root:

```bash
./bin/create-macvlan.sh
```

### Directories

```bash
mkdir -p ../../lib/bambuddy ../../log/bambuddy
sudo chown -R 1000:1000 ../../lib/bambuddy ../../log/bambuddy
```

Use the `PUID`/`PGID` from `.env` if you change them from `1000:1000`.

### Database

Bambuddy defaults to SQLite, but under Hackstack it uses the shared PostgreSQL (13 or later). From this directory:

```bash
../../apps/postgresql/bin/mkdb.sh bambuddy
```

That creates `bambuddy_db` / `bambuddy_user`, prints a generated password, and appends `BACKUP_DATABASE_URLS` to `.env`. Copy the password into **`DATABASE_URL`** in `.env`:

```
DATABASE_URL=postgresql+asyncpg://bambuddy_user:PASSWORD@postgresql:5432/bambuddy_db
```

The **`postgresql+asyncpg://`** scheme matters — Bambuddy connects with an async driver and will not accept a plain `postgresql://` URL. `BACKUP_DATABASE_URLS` keeps the `postgres://` form that `db-backup` expects; leave it as written.

Set `DATABASE_URL` before the first start. Switching from SQLite to PostgreSQL later means migrating the data by hand.

## Configuration

```bash
cp .env.example .env
```

`.env` is gitignored. Set at least:

| Variable | Purpose |
|----------|---------|
| `COMPOSE_FILE` | Ships set to `docker-compose.yml:docker-compose.macvlan.yml` — leave it |
| `IPV4_ADDRESS` | Bambuddy's own LAN address |
| `LAN_MAC_ADDRESS` | Locally administered MAC, stable across recreates |
| `DATABASE_URL` | Shared PostgreSQL, with the password from `mkdb.sh` |
| `TZ` | Timestamps in the archive |
| `PUID` / `PGID` | Owner of `../../lib/bambuddy` and `../../log/bambuddy` |
| `MFA_ENCRYPTION_KEY` | Only if you enable MFA — generate once with `openssl rand -base64 32` and never change it |

`IMAGE_VERSION` defaults to `latest`. Upstream publishes no stable version tags, only `latest` and beta tags such as `0.2.2b1`; betas are never tagged `latest`.

### LAN macvlan (required here, not optional)

Upstream's reference compose uses **`network_mode: host`**, because SSDP discovery needs L2 multicast and the virtual printer has to look like a real printer on the LAN. Hackstack does not use host networking, so this app ships **`docker-compose.macvlan.yml`** instead and `.env.example` enables it:

```bash
COMPOSE_FILE=docker-compose.yml:docker-compose.macvlan.yml
```

Bambuddy gets its own LAN IPv4 and MAC from `IPV4_ADDRESS` and `LAN_MAC_ADDRESS`, while staying on `nginx-proxy-net` and `postgres-net` for the proxy and the database. Pick an unused IP/MAC pair and record it in the registry; shared `MACVLAN_*` settings are described in [macvlan.md](../../docs/macvlan.md).

Running without the overlay (bridge only) does work, but you lose SSDP discovery and subnet scanning — every printer must be added by IP — and the virtual printer needs `VIRTUAL_PRINTER_ADVERTISE_ADDRESS` plus the published port ranges in `docker-compose.yml`.

Note the macvlan gotcha: the Docker **host** cannot reach a macvlan container on the same parent NIC. Reach Bambuddy through the proxy (which goes over `nginx-proxy-net`), not from the host by `IPV4_ADDRESS`.

### Virtual printers (how members send jobs)

A **virtual printer** is a fake printer that shows up in Bambu Studio / OrcaSlicer. Members print to it instead of to a real printer. There are four modes:

| | Immediate | Review | Print Queue | Proxy |
|---|---|---|---|---|
| Files stored in Bambuddy | yes | yes | yes | **no** |
| Sends to a real printer | no | no | no | yes |
| Needs a target printer | no | no | no | yes |
| Uses the **printer's** access code | no | no | no | **yes** |
| Uses **Bambuddy's** access code | yes | yes | yes | no |
| Send while the printer is busy | yes | yes | yes | **no** |
| Pause / resume / stop from the slicer | no | no | no | yes |
| Live progress in the slicer | with a target | with a target | with a target | yes |

For the shop, use a **server mode** (Immediate, Review or Print Queue) — most likely **Print Queue** with auto-dispatch. Members get Bambuddy's access code, never a printer's, and they can submit while a printer is busy. Set a **target printer** on the virtual printer and the slicer also sees live AMS slots, temperatures, lights and camera, mirrored from Bambuddy's existing session.

**Proxy mode is a different thing** — a per-printer transparent TCP relay so one slicer can print to one real printer across networks. It stores nothing, needs the printer's own access code, refuses jobs while the printer is busy, and needs the full 50000–50100 passive range plus its own bind IP per virtual printer. It is not what we want here; see [Keeping clients off the printers](#keeping-clients-off-the-printers).

The virtual printer binds privileged ports, so the compose file grants **`NET_BIND_SERVICE`**; without it the FTPS and RTSPS listeners fail silently. On the macvlan address it listens on 3000 and 3002 (bind/detect), 8883 (MQTT), 990 (FTPS control), 6000 (file transfer), 322 (RTSPS camera, X1/H2/P2), 2024–2026 (A1/P1S) and 50000–50029 (FTP passive, 10 ports per virtual printer, 3 by default).

Note that the FTP **data** channel is not encrypted on the slicer side.

### TLS and our wildcard certificate

Two separate things, and only one of them can use our real certificate:

- **Web UI — yes, use the wildcard cert.** Bambuddy serves plain HTTP on `PORT`; TLS is the reverse proxy's job, so nginx-proxy-manager terminates `*.pdxhackerspace.org` as usual. Nothing cert-related goes in `.env`.
- **Virtual printers — no.** There is no supported way to give Bambuddy your own certificate for the virtual printer listeners. Bambuddy generates its own CA and always regenerates the leaf certificate itself; a user-supplied leaf would be overwritten. Bambu Studio and OrcaSlicer also trust only the CA bundle in their own `resources/cert/printer.cer`, not the system trust store, and the **Add Printer dialog only accepts an IP address** — so a `*.pdxhackerspace.org` certificate would fail the name check against the IP the slicer connected to even if it were trusted.

So every member's slicer needs Bambuddy's CA appended to `printer.cer` once: **Settings → Virtual Printer → Slicer certificate**, download `bambuddy-virtual-printer-ca.crt`, append it to `resources/cert/printer.cer` (append — do not remove the existing Bambu certificates, or real printers stop working). It has to be redone after a slicer update.

Each Bambuddy install generates a *different* CA, so before onboarding anyone, back up **`../../lib/bambuddy/virtual_printer/certs/`** (`bbl_ca.crt` and `bbl_ca.key`). Restoring those two files onto a rebuilt or replacement install keeps the CA stable and saves re-importing on every laptop. The CA is valid 20 years but Bambuddy regenerates it if under 30 days remain.

`USE_SYSTEM_TRUST_STORE` and the `/usr/local/share/ca-certificates` mount are the *other* direction — they make Bambuddy trust self-signed certs on things it calls out to (e.g. Home Assistant). They do not change what Bambuddy serves.

## Keeping clients off the printers

The reason to run this: Bambuddy holds **one upstream connection per printer** and fans it out to everything else. Upstream: "Bambuddy opens **one** upstream connection per printer and fans it out to every viewer", and for the virtual printer mirror, "No second MQTT session is opened on the printer — the bridge fans out from Bambuddy's existing per-printer subscription". Most Bambu firmware allows only a single camera connection, which is why direct viewers fight each other.

**Proxy mode is not the mechanism for this** — it is a per-slicer relay, and upstream does not document whether it multiplexes several slicer clients into one printer session. Three documented paths instead:

- **Members** → the web UI, plus a virtual printer in Print Queue mode (above). Their slicer talks to Bambuddy, never to a printer.
- **Our printer-management software** → the **REST API** at `/api/v1`, authenticated with an `X-API-Key` header. Create keys in **Settings → API Keys** (shown once, scoped by toggles: Read Status, Manage Queue, Control Printer, Manage Library, …, and limited to the printers their creator can see). A key acts as the user who created it, so make a dedicated service account rather than issuing one from a person's login. There is an interactive API browser in that settings page. Useful endpoints: `GET /printers`, `GET /printers/{id}/status`, `GET /webhook/printer/{id}/status` (compact, for polling), `POST /webhook/printer/{id}/start|stop|cancel`, `GET /webhook/queue`, `POST /webhook/queue/add`, `POST /printers/{id}/clear-plate`, camera stream/snapshot. There is no general request rate limit. Pause/resume, temperature setting, chamber light and AMS commands are not documented — check the API browser.
- **Events** → **MQTT publishing** to our Mosquitto, configured in **Settings → Network → MQTT Publishing** (not `.env`): broker host, port, credentials, topic prefix (default `bambuddy`), optional TLS (certificates are not verified). Topics include `bambuddy/printers/{serial}/status` (retained, throttled to 1/s), `print/started|completed|failed`, `ams/changed`, `error`, `online|offline`, `queue/*`, `archive/*`. It is **publish-only** — no command topics; commands go over the REST API. Home Assistant discovery rides on the same settings. To reach the broker by its Docker name (`mosquitto`), uncomment the `mqtt` network in `docker-compose.yml`.

Two things upstream does not document, worth measuring on our own printers rather than assuming: the actual per-printer connection limit, and whether a proxy-mode virtual printer opens one printer-side connection per slicer.

## Reverse proxy

Point nginx-proxy-manager at **`bambuddy:8000`** and enable **Websockets Support** — the live status and camera views need it. Bambuddy itself speaks plain HTTP, so the proxy terminates TLS with our wildcard certificate. For temporary direct access, uncomment the `ports` block in `docker-compose.yml`.

## Usage

From the repo root:

```bash
bin/install-experimental.sh
bin/install-experimental.sh start
```

Or from here:

```bash
docker compose up -d
docker compose down
docker compose logs -f
```

## Healthcheck

`docker-compose.yml` requests `http://127.0.0.1:${PORT}/` with the image's `wget` every 30s, with a 60s start period for first-run database migrations.

## Backup

- **`../../lib/bambuddy`** — print archive, uploaded models, thumbnails, virtual printer state
- **`../../lib/bambuddy/virtual_printer/certs/bbl_ca.crt`** and **`bbl_ca.key`** — the CA every member's slicer trusts; losing it means re-importing on every laptop
- **`bambuddy_db`** in PostgreSQL — via `BACKUP_DATABASE_URLS`, written by `mkdb.sh`
- **`.env`** — gitignored, so back it up separately; it holds `DATABASE_URL` and `MFA_ENCRYPTION_KEY`
- `../../log/bambuddy` is not worth backing up

## Notes

- No Redis or other companion service is needed.
- Optional integrations Bambuddy can talk to, none required: Home Assistant (`HA_URL`/`HA_TOKEN`), Spoolman, Prometheus, and a separate server-side slicing sidecar (`SLICER_API_URL`).
- Camera streaming, not MQTT, is the real scaling cost on X1/X2/H2/P2 printers; Bambuddy never streams a camera in the background.
- Images are published for `amd64` and `arm64`.
- Upstream's license is listed as AGPL-3.0 on GitHub but MIT on Docker Hub; check `LICENSE` in the repo if that matters.
