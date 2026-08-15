# Architecture

PassOne consists of two separate components: a **server** written in Go and a **Flutter client app**, communicating over a REST JSON API.

```
PassOne/
├── PLAN.md                  # original project plan
├── README.md                # quick start
├── scripts/build.py         # one-command full build
├── server/                  # Go — single `passone` binary
│   ├── cmd/passone/         # CLI: serve, user, config, backup
│   └── internal/
│       ├── api/             # REST handlers + rate limiting + middleware
│       ├── auth/            # opaque token sessions, auth-hash verification
│       ├── store/           # SQLite: users, sessions, vault blob
│       ├── config/          # YAML + env overrides (PASSONE_*)
│       ├── crypto/          # Argon2id verify, AEAD, key generation
│       └── webui/           # embedded admin SPA (embed.FS)
└── app/                     # Flutter (Linux desktop + Android)
    └── lib/
        ├── crypto/          # KDF, AEAD, vault-key envelope, recovery key, .passone
        ├── api/             # REST client + revision-based sync
        ├── state/           # Riverpod: session, vault, lock timer, settings
        ├── ui/              # auth, vault, settings, conflict-resolution screens
        ├── l10n/            # EN/IT translations (gen-l10n)
        └── platform/        # platform-specific abstractions
```

## Stack

| Component | Technology | Reason |
|---|---|---|
| Server | Go 1.26+, `modernc.org/sqlite` (no CGO), `net/http` | Single binary, easy self-hosting |
| Client app | Flutter (Dart) | One codebase for desktop + Android |
| App state | Riverpod | Modern, testable |
| Client crypto | `argon2_ffi` (pure-Dart PBKDF2 fallback), `cryptography` (AES-256-GCM) | Robust KDF + AEAD |
| Local storage | `drift` (SQLite) + `shared_preferences` | Offline cache + settings |

## Server-side data model (per user)

```
username, status, salt, kdf_params, auth_hash, recovery_hash (opt),
vault_key_wrapped (KEK), vault_key_wrapped_recovery (opt),
vault_blob, vault_nonce, vault_revision, created/updated, last_login
```

Everything lives in a single SQLite file (`passone.db`), which makes backups trivial.

## End-to-end encryption (in short)

1. `KEK = Argon2id(master_password, salt)` — derived client-side only, never sent.
2. Vault data is encrypted with AES-256-GCM using a random `vault_key`.
3. The `vault_key` is wrapped (`AEAD(KEK, vault_key)`): changing the password re-wraps the key only.
4. If the recovery key is enabled, the `vault_key` is also wrapped with `AEAD(recovery_key, vault_key)`.
5. The client only sends `authHash = SHA-256(KEK)`: the server knows neither the password nor the keys.

Full details in [[Security model]].
