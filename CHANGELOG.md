# Changelog

## 0.4.0

- Added a **＋ Row** action to insert new rows into the source table.
- Added a duplicate action per result row that prefills the insert form from an existing row.
- Both insert forms show a live SQL preview of the `INSERT` statement as values are filled in; auto-increment columns are skipped and `NULL` can be set explicitly.
- The edit-row form now also shows a live `UPDATE` preview.

## 0.3.0

- Added inline row editing: edit a result row and save it as a parameterized `UPDATE` matched by primary key.
- Added client-side pagination in a sticky results footer, with a configurable page size.
- The results table header now stays visible while scrolling.

## 0.2.0

- Added Microsoft SQL Server (MSSQL) connections with optional TLS.
- Added per-column result filters that build `LIKE '%value%'` conditions in the SQL editor and combine with `AND`.
- Added a clear-filters action to the results toolbar.
- Added `npm run package` to produce a clean `release/` folder for local installs.
- Added the plugin cover image.

## 0.1.0

- First public release.
- Connection profiles for PostgreSQL, MySQL/MariaDB/Percona, SQLite and Redis.
- Add, edit and delete connections, with optional database/schema selection.
- Passwords stored through Orca plugin secrets; connection metadata stored in plugin storage.
- Collapsible object browser grouped by database/schema.
- CodeMirror SQL editor with dialect-aware highlighting and completion.
- Query results with CSV and JSON export through Orca's save dialog.
- Redis command console.
- Optional TLS for network connections.
