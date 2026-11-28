# MultiStore CRM

Windows CRM for multiple CodeCart PRO, ocStore and OpenCart stores. Store access is read-only; local data resides in SQLite.

## Source and CI

Upload the reviewed source distribution as `incoming/MultiStore_CRM_source.zip` (no database, customer data, credentials or runtime logs). The Windows CI workflow builds and tests the WebView2 host and Go executable using Node.js, Vite, Lucide and Vitest. Successful build artifacts are available under Actions. A successful compilation alone does not establish real Windows desktop or live store compatibility.

## Release policy

Versions use X.Y.Z. Do not publish a release as production-ready before Windows UI, tray, shutdown, export and read-only synchronization acceptance checks. Never commit customer records, tokens, backups or SQLite databases.
