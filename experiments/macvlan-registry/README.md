# macvlan-registry (experiment)

Hands out IPv4 address and MAC address pairs for Docker macvlan containers, so
two containers on the LAN never end up sharing an address. Each pair is a lease
with an expiry (six months by default) that can be paused, renewed or left to
expire. Members sign in through Authentik and manage their own leases; admins
manage everyone's. There is also a JSON API with bearer API keys, and a
credential-provider script for MemberZone.

Upstream: [pdxhackerspace/macvlan-registry](https://github.com/pdxhackerspace/macvlan-registry).
Rails 8 on Ruby 4, talking to the shared PostgreSQL and to Authentik. Nothing else.

This is the registry that `docs/macvlan.md` tells you to record addresses in, and
the values in its address pool are the same ones `bin/create-macvlan.sh` uses for
the `lan_macvlan` network. The registry itself is an ordinary web app behind the
proxy — it does not join the macvlan network.

## Services

| Service | Container | What it does |
|---------|-----------|--------------|
| `macvlan-registry` | `macvlan-registry` | Puma, web UI and JSON API on port 3000 |
| `migrate` | `macvlan-registry-migrate` | One-shot `bin/rails db:prepare`; in the `tools` profile, so it never starts with `docker compose up` |

## Configuration

### Environment variables

```bash
cp .env.example .env
# Edit .env with your settings
```

Everything is configured through `.env`; there are no config files. The app reads
its settings once at boot and refuses to start — naming the variable — if one is
missing or invalid.

Must be set:

| Variable | What it is |
|----------|-----------|
| `SECRET_KEY_BASE` | Rails signing key. `openssl rand -hex 64` |
| `APP_URL` | Public https URL; builds the OIDC redirect URI |
| `MACVLAN_SUBNET` | The LAN macvlan segment, e.g. `10.0.1.0/24` |
| `MACVLAN_BASE_MAC` | MAC for the first address in the pool; unicast and locally administered (first octet ends in 2, 6, a or e) |
| `MACVLAN_GATEWAY` | Router for the segment; never handed out |
| `DB_PASSWORD` | From `mkdb.sh` below |
| `OIDC_ISSUER`, `OIDC_CLIENT_ID`, `OIDC_CLIENT_SECRET`, `OIDC_ADMIN_GROUP` | Authentik sign-in. The first three are set together or not at all |

At least one sign-in method must be configured — Authentik, or the
`LOCAL_ADMIN_USERNAME` / `LOCAL_ADMIN_PASSWORD_HASH` pair — or nobody can log in.
`.env.example` documents the optional lease, pool-range and Rails settings.

Full reference: [docs/configuration.md](https://github.com/pdxhackerspace/macvlan-registry/blob/main/docs/configuration.md) upstream.

### Database

Uses the shared PostgreSQL. From this directory:

```bash
../../apps/postgresql/bin/mkdb.sh macvlan-registry
```

That creates `macvlan-registry_db` / `macvlan-registry_user`, prints the password
and appends `BACKUP_DATABASE_URLS` to `.env`. Put the password in `.env` as
`DB_PASSWORD`.

Then create the schema:

```bash
docker compose run --rm migrate
```

Run that again after every image upgrade.

### Authentik

Create an OAuth2/OpenID provider with a confidential client, scopes
`openid email profile`, and redirect URI `<APP_URL>/auth/authentik/callback`.
Put the issuer URL, client ID and secret in `.env`, and the name of the admin
group in `OIDC_ADMIN_GROUP` — it is matched against the `groups` claim at every
sign-in, so admin rights follow Authentik.

### Local admin password hash

```bash
docker compose run --rm migrate bin/rails local_admin:hash
```

It prompts for a password and prints a bcrypt hash for
`LOCAL_ADMIN_PASSWORD_HASH`. Keep it in single quotes — bcrypt hashes contain `$`.

### Reverse proxy

Point nginx-proxy-manager at **`macvlan-registry:3000`**. The app serves plain
HTTP; the proxy terminates TLS. Set `APP_URL` to the public https URL, which
turns on secure cookies, HSTS and an HTTP-to-HTTPS redirect inside the app
(`/up`, the health endpoint, stays plain so the container healthcheck works).

### Data

No data directories to create. The only persistent state is in the shared
PostgreSQL, which is backed up through `BACKUP_DATABASE_URLS`. The container
runs with a read-only root filesystem, no capabilities and tmpfs for
`/rails/tmp` and `/tmp`, so it writes nothing to the host; logs go to stdout.

### Keep one worker

Leave `WEB_CONCURRENCY=1`. The API rate limiter counts requests in process
memory, so a second worker doubles the allowance.

## Usage

### Starting the service

```bash
docker compose up -d
```

### Stopping the service

```bash
docker compose down
```

### Viewing logs

```bash
docker compose logs -f
```
