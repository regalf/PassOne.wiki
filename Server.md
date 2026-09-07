# Server

The server is a single Go binary (`passone`) with a CLI, exposing:
- the **REST v1 API** (`/api/v1/*`) for the client app;
- an embedded **admin web UI** (`/admin/`) for user management;
- a **health check** (`/health`).

## Requirements

- Go 1.26+ (to compile). The resulting binary needs nothing else at runtime (SQLite via `modernc.org/sqlite`, no CGO).

## First run

```bash
cd server

# 1. Build
go build -o passone ./cmd/passone

# 2. Generate the configuration (config.yaml + random admin token)
./passone config init

# 3. Start (default: http://0.0.0.0:8321 — reachable on the LAN)
./passone serve
```

The default listen address `0.0.0.0` makes the server reachable from every interface (including the LAN, so the mobile app connects out of the box). That means your OS firewall must allow incoming TCP on the chosen port (e.g. `ufw allow 8321/tcp`). Set `addr` to a specific host when the server must be reachable only from this machine.

If `admin_token` is not in `config.yaml`, the server generates one at startup and logs only a prefix: **save it**, it is required for the admin web UI.

## CLI commands

```
passone serve [--config config.yaml] [--no-ui] [--addr :8321]
passone tls gen [--force]               # ensure/generate self-signed cert + key
passone tls fingerprint                 # print SPKI fingerprint + validity
passone tls rotate                      # new key + cert → re-pair all clients
passone user create <username>          # create pending user → prints invite token
passone user list
passone user disable <username>
passone user reset-invite <username>    # regenerate the invite token
passone config init [--out config.yaml]
passone backup --out backup.json        # encrypted blobs + auth material
passone help
```

CLI commands (`user`, `backup`) read `config.yaml` from the current directory, or the path from `PASSONE_CONFIG`.

## Configuration

YAML file (default `config.yaml`), with environment overrides via `PASSONE_*`.

| Key | Default | Description |
|---|---|---|
| `addr` | `0.0.0.0:8321` | Listen address (all interfaces, so LAN/mobile clients can connect) |
| `db_path` | `passone.db` | SQLite file path |
| `allow_registration` | `true` | Enable direct registration from the app |
| `enable_ui` | `true` | Enable the admin web UI |
| `admin_token` | *(generated)* | Secret token for admin calls |
| `tls_cert` / `tls_key` | — | Certificate/key paths. Used by `tls_mode: custom`; optional defaults for `selfsigned` (`tls-cert.pem`/`tls-key.pem`) |
| `tls_mode` | `none` | `none` (plain HTTP), `custom` (use `tls_cert`/`tls_key`), `selfsigned` (auto-generated, see below) |
| `session_ttl` | `720h` | Session duration |
| `max_kdf_memory_mb` | `2048` | Accepted KDF memory limit |
| `max_kdf_iterations` | `10000000` | Accepted KDF iteration limit |

Supported environment variables: `PASSONE_ADDR`, `PASSONE_DB_PATH`, `PASSONE_ADMIN_TOKEN`, `PASSONE_TLS_CERT`, `PASSONE_TLS_KEY`, `PASSONE_TLS_MODE`, `PASSONE_CONFIG`.

### Exposing on the local network / publicly

Since `0.0.0.0` is already the default, the server is reachable on the LAN out of the box — just make sure the OS firewall allows the port (e.g. `ufw allow 8321/tcp`):

```yaml
addr: "0.0.0.0:8321"
allow_registration: false   # recommended: manage users via invite
```

For public exposure, pair it with `tls_mode: selfsigned` or an HTTPS reverse proxy (below); on Android, plain HTTP also requires `usesCleartextTraffic="true"` in the app manifest (already set in the shipped app).

### HTTPS

Direct TLS (config.yaml) or a reverse proxy. With Caddy:

```
example.com {
    reverse_proxy 127.0.0.1:8321
}
```

## Private TLS (self-signed) — *implemented*

A defense-in-depth option for when the server cannot use a public CA (LAN-only, IP address, no domain). It does **not** replace public HTTPS when available — it is the recommended alternative when plain HTTP is the only option. When enabled, the server stops speaking plain HTTP entirely and serves the same API over TLS, exactly like a public-HTTPS setup; the only difference is the trust anchor (the server's own certificate instead of a public CA).

### Configuration (opt-in)

```yaml
tls_mode: selfsigned   # none | selfsigned | custom (default: none)
```

`tls_mode` uses one of:
- `custom` — the existing `tls_cert` / `tls_key` pair (today's behavior);
- `selfsigned` — the server generates its own certificate + private key on first start (if missing), saves them next to `config.yaml`, and serves **only** TLS from then on;
- `none` — plain HTTP with the existing startup warning.

### Client-side trust & pairing

- The client cannot "detect" the mode over plain HTTP (once TLS is on there is no HTTP listener). Detection happens in the **TLS handshake**: the client opens `https://…`, the certificate chain fails normal verification (self-signed), and the app enters a **pairing flow**.
- **Pairing**: the server exposes a **fingerprint** (SHA-256 of the certificate's public key — SPKI) as a short string in `passone serve` logs, via the `passone tls fingerprint` command, and in the **admin web UI** (`GET /api/v1/admin/pairing` → also renders the fingerprint as a scannable **QR code** of `passone://pair/<fingerprint>`). The user transfers it out-of-band (reads it on the server) and confirms it in the app. From then on the client **pins the fingerprint**: any different certificate on later connections is refused as a potential MITM. Optionally the whole `.pem` certificate can be shipped physically and imported instead, which is the same trust bootstrap.
- The server echoes `server_tls: {mode, fingerprint_spki}` in `POST /auth/prelogin` responses (read live from disk, so it also reflects a `tls rotate` without restart), so the client can display the active mode after a successful handshake — cosmetic only, the authoritative check is the handshake.

### Certificate lifecycle

- Generated certificates are valid for a **long but finite** period (10 years).
- **Automatic renewal** keeps the same private key and signs a new certificate near expiry (last 90 days), so the **SPKI fingerprint never changes** and already-paired clients keep working.
- The admin can explicitly run `passone tls rotate` (or `tls gen --force`) to regenerate the **key** too — this *changes* all pairings and requires re-pairing every client (treated as a key-compromise event). The CLI prints a warning and the new fingerprint.
- At first start in `selfsigned` mode (and on every `tls gen`/`tls rotate`), the server logs a prominent reminder to **back up the certificate + private key** (like the recovery key); losing the private key forces re-pairing of all devices.

### Backup

The `passone backup` command additionally bundles the certificate + private key when `tls_mode: selfsigned` (backup format v2 envelope: `{format, version, created_at, tls, users}`), so a single backup file covers the auth material and the TLS session keys.

## Admin web UI

Available at `http://<server>:8321/admin/` (when `enable_ui: true`); authenticate with the **admin token**. Features: user list (pending/active status), user creation + invite token display, disable, reset-invite, and — when `tls_mode: selfsigned` — a **pairing** panel (button *fingerprint / QR*) showing the SPKI fingerprint, the `passone://pair/<fingerprint>` URI and its QR code (endpoint `GET /api/v1/admin/pairing`) to hand to clients. No cryptographic features.

## User management

```bash
# Create the user (status "pending") and print the one-time invite token
./passone user create <username>

# If allow_registration: true, users can sign up directly from the app
```

On first access the app asks for username + master password (+ invite token when the user was created by an admin). The password never passes through the admin.

## Backup

```bash
./passone backup --out backup.json
```

Exports per user: status, KDF, salt, auth_hash, recovery_hash, wrapped keys, encrypted vault blob, nonce and revision. The file can only be read with keys the server does not possess.

## Health check

`GET /health` → `{"status":"ok","time":...}` (or `degraded` if the database is unreachable).
