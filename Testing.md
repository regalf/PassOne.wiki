# Testing

## Server (Go)

```bash
cd server
go test ./...
```

## App (Flutter)

```bash
cd app
flutter analyze
flutter test
```

Main test files:
- `conflicts_test.dart` — conflict detection and resolution, sync.
- `pending_sync_test.dart` — offline edits and push when the network returns.
- `cache_expiry_test.dart` — local cache expiry.
- `unlock_restores_token_test.dart` — unlock with a restored token.
- `totp_test.dart`, `csv_import_test.dart`, `folder_test.dart`, `passone_file_test.dart`, `navigation_test.dart`, `widget_test.dart`.

## End-to-end tests

`app/test/` contains e2e tests (`recovery_e2e_test.dart`, `totp_e2e_test.dart`) that require a **running PassOne server**. Without a server these tests fail for environmental reasons and should be treated as "not run", not as a defect.

## Operational notes

- Do not start/test the production server during development: use a dedicated test instance.
- `flutter analyze` clean and `flutter test` green are the acceptance criteria before every release.
