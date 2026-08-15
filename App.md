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

### Other features
- **Online/offline indicator** and last-sync in the vault header; offline warning on the login/unlock screens.
- **Info section** in settings with the exact app version and build timestamp (injected at build time, see [[Build]]).
- Language: Italian/English (forced or following the system).

## Platforms

- **Linux desktop**: Flutter release bundle, AppImage.
- **Android**: APK (release and debug).

See [[Build]] for compilation and [[Testing]] for tests.
