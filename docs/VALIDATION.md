# Validation plan

The native database contract is unproven until an isolated environment produces
repeatable evidence. This repository currently contains no validation results.
Do not use the plans below as proof of compatibility, safety, or performance.

## Environment

The first validation target should use the official Apple Silicon macOS digiKam
distribution and local SQLite, because that is the intended initial deployment
environment. Record:

- macOS and architecture;
- digiKam and library versions or commits;
- database and application paths;
- fixture contents;
- test commands; and
- relevant logs and screenshots.

Use a disposable catalog with a matching backup and disposable media copies.
Never attach production collections or originals. Keep private media, database
copies, and credentials out of Git.

The fixture should cover ordinary images, image metadata, tags, ratings,
comments, matched original/derivative pairs, Live Photo-style pairs, and
independent videos where the installed digiKam version supports them.

## Evidence format

Record every check as `PASS`, `FAIL`, `BLOCKED`, or `NOT RUN`. Each record needs
the tested version or commit, command, expected result, observed result, and a
path to retained logs or artifacts. Compilation or a successful unit test is not
evidence for native database behavior.

Retain a baseline schema and database copy. Restore that baseline before
destructive tests, and capture an isolated database copy when a failure occurs.

## Test matrix

| Area | Required evidence |
|---|---|
| Schema inspection | Exact digiKam version, schema objects, integrity result, and any rejected unsupported shape |
| Catalog reads | Expected paths, types, tags, ratings, comments, albums, and native groups |
| Safe writes | Only intended records changed; manual metadata preserved; behavior while digiKam is open is documented |
| Property persistence | Values survive restart, rescan, metadata reread, maintenance, and backup/restore; failures are recorded |
| Lifecycle | Rename, move, copy, delete/reimport, rescan, and temporary original-media disconnect are understood |
| Concurrency | digiKam plus multiple external writers produce no corruption, lost updates, or unbounded lock waits |
| Auxiliary reads | Thumbnail, recognition, and similarity identifiers and formats are inspected without writes |
| Payload behavior | Native value and operation behavior is measured from small to large payloads; no size claim is made without evidence |
| Performance | Representative catalog sizes measure latency, storage, memory, and rebuild behavior; synthetic fixtures are not treated as real-world proof |
| Integrity | Native schema stays unchanged, `integrity_check` passes, original hashes remain unchanged, and no unintended files appear |
| Recovery | A consistent backup restores successfully, including recovery after native identifier changes |

## Gates

1. Unsafe external writes or routine property loss blocks catalog writes and
   requires either a revised design or a native-bridge investigation.
2. Unsupported or unbounded concurrent access blocks production adoption even
   when read-only tests pass.
3. Failure to read an auxiliary database does not block the initial catalog-only
   client, but that auxiliary API must remain unavailable or unclaimed.
4. Direct SQL remains a candidate implementation until native schema, write
   lifecycle, and concurrency gates pass.
5. Support for a new digiKam version requires a fresh compatibility record;
   earlier evidence cannot be copied forward.

## Baseline commands

The exact paths must be supplied by the person running the validation. The
following read-only checks establish a starting point:

```bash
sqlite3 -readonly "$DATABASE_DIR/digikam4.db" 'PRAGMA integrity_check;'
sqlite3 -readonly "$DATABASE_DIR/digikam4.db" \
  'SELECT type,name,sql FROM sqlite_master ORDER BY type,name;' \
  > "$EVIDENCE_DIR/schema.txt"
find "$LIBRARY_DIR" -type f -exec shasum -a 256 {} \; \
  > "$EVIDENCE_DIR/originals.sha256"
```

Close digiKam before taking a file-level baseline copy. Use SQLite backup APIs
for any backup made while digiKam is running.
