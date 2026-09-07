# Release

## Versioning

The version lives in **`app/pubspec.yaml`** (format `x.y.z+build`), e.g. `5.0.0+8`. This is the single source of truth: `scripts/build.py` reads it and injects `APP_VERSION`/`APP_BUILD_TIME` into the build.

```yaml
version: 5.0.0+8
```

## Workflow

1. **Feature work** is committed in focused commits (`feat:`, `fix:`, `chore:`...).
2. **Bump the version** in `app/pubspec.yaml` (`x.y.z` for features, `x.y.z` + "hotfix" style for bug-fix releases).
3. **Run the quality gates**: `flutter analyze` clean, `flutter test` green, `go test ./...` green.
4. **Build all artifacts**:

   ```bash
   python3 scripts/build.py
   ```

   Artifacts land in `server/dist/`: AppImage, release APK, debug APK, Linux tarball, server binary.
5. **Commit and push** (including the version bump).
6. **Create the GitHub release** (see below).
7. **Install** the release APK on the test device:

   ```bash
   export PATH="$HOME/Android/Sdk/platform-tools:$PATH"
   adb install -r server/dist/passone-android-<version>.apk
   ```

## Release notes template

The title of the release must follow the template in `RELEASE_MODEL.txt` (a local, gitignored file):

```
(NOME APP/PROGETTO) (NUMERO VERSIONE [senza la v]) (HOTFIX si/no, only if specified)
(UPDATE TITLE, for major changes such as UI refactors or important code changes)
```

Examples of titles:
- `PassOne 3.5.0`
- `PassOne 3.5.1 HOTFIX`
- `PassOne 4.0.0 Offline Update`
- `PassOne 5.0.0 Trust on First Use`

Notes are written in **English**, typically organized in sections like `### New`, `### Fixed`, `### Build`.

## Creating the release

```bash
gh release create v<version> \
  --repo regalf/PassOne \
  --title "PassOne <version> <Update Title>" \
  --notes-file /path/to/notes.md \
  server/dist/passone-<version>-x86_64.AppImage \
  server/dist/passone-android-<version>.apk \
  server/dist/passone-android-<version>-debug.apk \
  server/dist/passone-linux-x64-<version>.tar.gz \
  server/dist/passone-server-linux-x64
```

Tags follow the `vX.Y.Z` convention (e.g. `v4.0.0`). Five assets are uploaded (AppImage, release APK, debug APK, Linux tarball, server binary).
