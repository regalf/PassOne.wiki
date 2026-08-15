# Security model

Core principle: **the server can never decrypt the user's data**. It only stores hashes and AEAD-encrypted blobs.

## Key derivation (KDF)

- **Default algorithm**: Argon2id (`t=3, m=64MiB, p=4`).
- **Fallback**: PBKDF2-HMAC-SHA256 (600k iterations) when native libraries are unavailable.
- KDF parameters and salt are stored **per user** in the database, so parameters can be migrated without breaking existing accounts.
- The server enforces sanity limits (`max_kdf_memory_mb`, `max_kdf_iterations`) to reject logins with abusive parameters.

## Vault encryption flow

1. **KEK**: `Argon2id(master_password, salt)` — derived ONLY on the client, never sent.
2. **Vault key**: a random 256-bit key generated at account creation. The vault (JSON of entries and folders) is encrypted with **AES-256-GCM** using the vault key; a random nonce per blob.
3. **Envelope**: the vault key is wrapped with `AEAD(KEK, vault_key)`. Changing the master password = re-wrapping the key, no data re-encryption.
4. **Double wrapper (recovery key)**: if enabled, the vault key is also wrapped with `AEAD(recovery_key, vault_key)`. The recovery key lets you reset a forgotten password only if it was enabled.

## Password-less authentication

- The client sends `authHash = SHA-256(KEK)`.
- The server stores **only** this hash and verifies it at login: it knows neither the password nor the KEK.
- For recovery-key reset, the server stores `SHA-256(recovery_key)`: it can verify the reset without ever knowing the key.

## Recovery key (single-use)

- At sign-up (optional) the client generates a 256-bit recovery key and shows it **once**, requiring a save confirmation.
- **Password reset**: `POST /auth/recover` — the client sends `SHA-256(recovery_key)` plus the new password. In one atomic transaction the server replaces auth-hash, salt/KDF and wrapped keys, **burns** the previous recovery material and **revokes all sessions**.
- **Voluntary rotation** (settings): same mechanism, without a reset.
- Users who never enable the recovery key: forgotten password = wiped vault (like Bitwarden).

## Transport

- **HTTPS**: recommended, via direct TLS (`tls_cert`/`tls_key`) or a reverse proxy (e.g. Caddy).
- **Plain HTTP**: works because the blob is AEAD-encrypted, but metadata (username, timestamps, sizes) stays exposed. The server logs a warning at startup.
- **Rate limiting**: per-IP on login and recover (in-memory), to mitigate offline brute-force on the auth hash.

## Client-side lock

- **Lock is client-side only**: on timeout the KEK/vault key are dropped from memory and the app shows the lock screen. The server session stays valid (lock ≠ logout).
- Configurable per device: **1 / 2 / 5 / 10 minutes / always**.
- Auto-lock protects against device theft, not against the server.

## Operational notes

- `passone backup` exports the encrypted blobs plus the auth material: keep it on a safe medium. Restoring requires re-inserting into the SQLite database (a dedicated command will come later).
