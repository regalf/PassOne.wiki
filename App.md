# App

PassOne Flutter client (Linux desktop + Android). State managed with Riverpod; local storage with drift (SQLite) and shared_preferences.

## First setup

1. Enter the **server URL** (e.g. `https://passone.example.com` or `http://192.168.1.10:8321`).
2. If the user already exists (created by an admin): username + master password + **invite token**. If direct registration is active: just username + master password.
3. Enable the **recovery key** (recommended): it is shown only once, save it.
4. The vault is ready: add your first entries with the **New** button.

## Features

### Vault and entries
- CRUD of entries (name, URL, username, password, notes) and **folders** to organize them.
- Advanced entry types:
  - **TOTP/2FA**: TOTP secret on entries, with a 6-digit code shown in the app.
  - **SSH**: private/public keys + passphrase.
  - **Passkey (WebAuthn)**: credentialId, keys, RP ID and counter.
- **Password generator** (length, uppercase/lowercase, digits, symbols).
- **QR scanner** to import TOTP secrets.

### Sync and offline (v4.0 "Offline Update")
- **Offline-first vault**: edits made without a connection are stored in the **encrypted local cache** and pushed to the server as soon as the connection returns, with an "unsaved changes" banner and a retry button.
- **Manual sync**: button in the vault (next to Lock) that pulls the latest vault from the server and pushes pending changes.
- **When sync happens**: on every save, at startup/unlock, on return to foreground, and manually (sync button or Retry). There is no periodic timer.
- **Cache expiry**: the local cache is wiped if no sync with the server happens within the configured period; the login screen explains what happened. Options: never, 12h, 1, 5, 15, 30, 90, 120 days (default 30).
- **Conflict resolution**: if the same entry is edited on two devices (or a duplicate is added), a dedicated screen lets you keep the device version, the server version, or both.
- **Correct deletions on pull**: when there are no pending local edits, the server is authoritative and entries deleted elsewhere actually disappear (no "resurrection" from LWW merge).

### Access and security
- **Auto-lock**: 1/2/5/10 minutes or "always" (with a "highly discouraged" warning). Lock is client-side only.
- **Offline unlock**: the vault opens even without network, thanks to the local cache.
- **Biometrics** (optional, where supported) to unlock.
- **Change master password**, **device management / logout all devices**.
- **Recovery key**: enable, voluntary rotation, disable.

### Import/export
- Import/export in **CSV** and **JSON**.
- **`.passone` format**: encrypted file (AES-256-GCM) with a self-describing JSON envelope — a password-protected full vault export.

### Server trust / pairing — *implemented*
When the server runs in `tls_mode: selfsigned` (see [[Server]]), the client cannot authenticate it via a public CA, so a one-time **pairing** establishes the trust anchor.

- **Mode detection is implicit in the TLS handshake**, not a plaintext flag:
  1. certificate verifies against a public CA → `public HTTPS`, no pin;
  2. certificate matches the **pinned fingerprint** stored for this server URL → `private TLS (self-signed)`;
  3. certificate fails verification (self-signed, not yet pinned) → the app shows the **pairing screen** instead of an error.
- **Pairing flow**: the login screen detects the failed handshake (self-signed, not yet pinned) and opens the **pairing screen**. The user enters the pairing code — the fingerprint (SHA-256 of the certificate's **SPKI**) shown by the server at startup or via `passone tls fingerprint` — either by typing it or by scanning a QR. The client then **pins** the fingerprint in `shared_preferences` (key `serverPin`), bound to the server URL (the pin is dropped automatically when the server URL changes).
- **After pairing**: every HTTPS connection to that URL is checked against the pin; a mismatch is refused with a clear *server certificate changed* error, and a certificate that still fails verification (no pin, or DNS rebinding elsewhere) re-opens the pairing screen. The certificate may be renewed (10-year validity, same private key) without re-pairing — the SPKI stays identical; re-pairing is only needed after a `passone tls rotate`.
- **Pairing QR**: the app accepts as pairing content either a plain fingerprint or a `passone://pair/<fingerprint>` URI. The server shows the QR (and the fingerprint string) in the **admin web UI** (panel *fingerprint / QR*), so the admin can display it to the user for in-app scanning.
- The server optionally echoes `server_tls: selfsigned` (and the fingerprint) in `POST /auth/prelogin` responses after a successful handshake, so the app can display the active transport mode — cosmetic only, the handshake is the source of truth.
- The fingerprint is a trust anchor and stays **client-only** (never synced), like the recovery key.

### Other features
- **Online/offline indicator** and last-sync in the vault header; offline warning on the login/unlock screens.
- **Info section** in settings with the exact app version and build timestamp (injected at build time, see [[Build]]).
- Language: Italian/English (forced or following the system).

## Platforms

- **Linux desktop**: Flutter release bundle, AppImage.
- **Android**: APK (release and debug).

See [[Build]] for compilation and [[Testing]] for tests.
