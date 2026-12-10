# digikam-db-client

A language-neutral client/access layer for typed access to native digiKam
SQLite databases.

## Status

This project is at the design and validation stage. Its implementation language
and public API have not been selected, and it does not yet contain
implementation code or proven compatibility with a specific digiKam version.
Schema, API, and write-safety details remain proposals until an isolated
compatibility test verifies them.

## Scope

The client/access layer is intended to:

- read catalog data from `digikam4.db`;
- add auxiliary readers for `thumbnails-digikam.db`, `recognition.db`, and
  `similarity.db`;
- provide bounded, validated catalog writes after they pass safety testing; and
- expose typed operations and errors instead of arbitrary SQL.

The client/access layer does not own digiKam databases. It must not add or alter
tables, triggers, or indexes. Native metadata remains digiKam's responsibility,
while application-specific property values remain opaque to this component.

Local SQLite is the initial target. Network database files, digiKam's MariaDB
backend, a digiKam plugin or fork, and remote SQL access are outside the current
scope.

## Database access

| Database | Initial role |
|---|---|
| `digikam4.db` | Catalog reads; validated writes only after the write-safety gate |
| `thumbnails-digikam.db` | Read-only |
| `recognition.db` | Read-only |
| `similarity.db` | Read-only |

Database identifiers and file locations must not be inferred or shared across
databases without evidence. In particular, an image ID in one native database
must not be assumed to identify the same record in another.

## Safety rules

- Require explicit database paths and an explicit read-only mode when writes are
  not intended.
- Inspect compatibility before permitting supported operations.
- Keep transactions short and outside application inference, rendering, or
  other long-running work.
- Preserve existing manual metadata and reject unsupported writes.
- Use bounded SQLite busy handling and support caller cancellation.
- Never copy only the live main database file as a backup; use SQLite's
  consistent backup mechanism.
- Never run destructive validation against a production catalog or originals.

## Documentation

- [Architecture](docs/ARCHITECTURE.md) describes the proposed component boundary
  and access path.
- [Native database contract](docs/DATABASE_CONTRACT.md) records access,
  compatibility, and safety expectations.
- [Validation plan](docs/VALIDATION.md) defines the evidence required before
  expanding support.
