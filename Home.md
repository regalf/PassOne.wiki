# Welcome to the PassOne wiki

**PassOne** is a **self-hostable password manager** with **end-to-end encryption**: a Go server + a Flutter app (Linux desktop + Android). The server never sees your passwords: it only stores hashes and encrypted blobs (AES-256-GCM) that it cannot decrypt.

This wiki documents the whole project: architecture, server, API, app, build and release process.

## Index

### Project
- [[Architecture]] — tech stack and repository layout
- [[Security model]] — KDF, end-to-end encryption, recovery key

### Server
- [[Server]] — installation, configuration, CLI commands, deployment, backup
- [[API]] — REST v1 endpoints and authentication flows

### App
- [[App]] — client features (vault, entries, offline sync, import/export)

### Development
- [[Build]] — how to build the server, desktop and APK, including a single-command script
- [[Testing]] — how to run server, app and end-to-end tests
- [[Release]] — versioning, release notes and publishing on GitHub

## Useful links

- Repository: https://github.com/regalf/PassOne
- `README.md` — quick start
- `PLAN.md` — original project plan (in Italian)
