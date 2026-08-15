# REST API v1

Base path: `/api/v1`. Authentication via `Authorization: Bearer <token>` (opaque 32-byte token, stored as SHA-256 in the DB, 30-day expiry by default, with `device_name` for "logout all devices").

Error responses:

```json
{ "error": "message", "code": "optional_code" }
```

## Authentication

| Method | Path | Description | Auth |
|---|---|---|---|
| POST | `/auth/prelogin` | Pre-login info (KDF, whether the account exists) | — |
| POST | `/auth/setup` | Registration or first access with invite token | — |
| POST | `/auth/login` | Login → opaque token | — |
| POST | `/auth/logout` | Revoke current session | Token |
| POST | `/auth/logout-all` | Revoke all sessions | Token |
| POST | `/auth/change-password` | Change master password (re-wraps KEK + recovery) | Token |
| POST | `/auth/recover` | Password reset with recovery key (atomic, burns the key, revokes sessions) | — |
| POST | `/auth/recover-payload` | Payload for the reset screen | — |

## Vault

| Method | Path | Description | Auth |
|---|---|---|---|
| GET | `/vault` | Fetch blob + revision | Token |
| PUT | `/vault` | Update blob (optimistic locking, `409` on revision conflict) | Token |

## Admin

| Method | Path | Description | Auth |
|---|---|---|---|
| GET | `/admin/users` | List users | Admin token |
| POST | `/admin/users` | Create `pending` user → returns invite token | Admin token |
| DELETE | `/admin/users/{id}` | Disable/delete user | Admin token |
| POST | `/admin/users/{id}/reset-invite` | Regenerate the invite token | Admin token |

The admin token is sent via the same `Authorization: Bearer <admin_token>` header.

## Other

| Method | Path | Description |
|---|---|---|
| GET | `/health` | Health check (no auth) |

## Sync and conflicts

- `GET/PUT /vault` use an incremental server-side `vault_revision`.
- **Optimistic locking**: the PUT carries the base revision → mismatch = `409` → the client re-fetches.
- Content conflicts (an entry edited on two devices, or a duplicate added) are detected **client-side** via fingerprints and resolved through the app's conflict-resolution screen.
- Middleware: rate limiting (20 req/min per IP on login/recover/prelogin/setup), 10 MiB body limit, security headers.

## Notes

- `prelogin`, `setup`, `login` and `recover` are rate-limited per IP.
- Authenticated routes require a valid session token; admin routes require the admin token.
- Vault payload format: encrypted JSON (AES-256-GCM) — the server cannot read it.
