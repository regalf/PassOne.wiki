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

# 3. Start (default: http://127.0.0.1:8321)
./passone serve
```

If `admin_token` is not in `config.yaml`, the server generates one at startup and logs only a prefix: **save it**, it is required for the admin web UI.

## CLI commands

```
passone serve [--config config.yaml] [--no-ui] [--addr :8321]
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
| `addr` | `127.0.0.1:8321` | Listen address |
| `db_path` | `passone.db` | SQLite file path |
| `allow_registration` | `true` | Enable direct registration from the app |
| `enable_ui` | `true` | Enable the admin web UI |
| `admin_token` | *(generated)* | Secret token for admin calls |
| `tls_cert` / `tls_key` | — | Enable direct TLS when both are set |
| `session_ttl` | `720h` | Session duration |
| `max_kdf_memory_mb` | `2048` | Accepted KDF memory limit |
| `max_kdf_iterations` | `10000000` | Accepted KDF iteration limit |

Supported environment variables: `PASSONE_ADDR`, `PASSONE_DB_PATH`, `PASSONE_ADMIN_TOKEN`, `PASSONE_TLS_CERT`, `PASSONE_TLS_KEY`, `PASSONE_CONFIG`.

### Exposing on the local network / publicly

```yaml
addr: "0.0.0.0:8321"
allow_registration: false   # recommended: manage users via invite
```

### HTTPS

Direct TLS (config.yaml) or a reverse proxy. With Caddy:

```
example.com {
    reverse_proxy 127.0.0.1:8321
}
```

## Admin web UI

Available at `http://<server>:8321/admin/` (when `enable_ui: true`); authenticate with the **admin token**. Features: user list (pending/active status), user creation + invite token display, disable, reset-invite, configuration summary. No cryptographic features.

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
