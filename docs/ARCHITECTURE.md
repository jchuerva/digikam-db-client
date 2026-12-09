# Architecture

## Boundary

`digikam-db-go-client` is a Go library for native digiKam database access. It
owns typed database operations and compatibility checks, but it does not own the
databases, their lifecycle, or application-specific meaning stored in them.

```mermaid
flowchart LR
  C[digikam-db-go-client]
  C --> D1[(digikam4.db)]
  C --> D2[(thumbnails-digikam.db)]
  C --> D3[(recognition.db)]
  C --> D4[(similarity.db)]
```

The public boundary should expose bounded operations, result types, and typed
errors. It should not expose database handles for arbitrary SQL or depend on a
remote service.

## Proposed layout

The package layout is a proposal, not a published API:

| Area | Candidate responsibility |
|---|---|
| `catalog/images` | Image records and native media metadata |
| `catalog/albums` | Album and collection navigation |
| `catalog/tags` | Tag reads and later validated writes |
| `catalog/comments` | Comment reads and later validated writes |
| `catalog/properties` | Opaque, namespaced image-property access |
| `catalog/relations` | Native relation reads and later validated writes |
| `catalog/history` | Native history reads and later validated writes |
| `thumbnails` | Read-only thumbnail lookup |
| `recognition` | Read-only recognition mapping |
| `similarity` | Read-only similarity data |
| `internal/schema` | Compatibility inspection and supported-version rules |
| `internal/sqlite` | Local SQLite opening, backup, and busy handling |
| `internal/transactions` | Short, bounded transaction policy |

The final layout may change before the first release. Candidate table names and
semantics remain subject to validation against real digiKam versions.

## Access path

1. Open explicitly configured native databases.
2. Enforce read-only mode when requested or when the database is initially
   supported for reads only.
3. Inspect enough schema/version information to accept or reject an operation.
4. Execute a typed operation with context cancellation and a bounded busy
   policy.
5. Return typed results and typed errors without leaking SQL implementation
   details.

Direct SQL is only a candidate implementation. If testing finds it cannot
preserve native behavior or safe concurrency, a native bridge must be
investigated instead. Neither approach changes the no-schema-modification rule.

## Initial limits

- `digikam4.db` reads come before writes.
- Auxiliary databases remain read-only until their identifiers and formats are
  understood.
- Cross-database identifier mapping is unknown.
- A thumbnail, recognition, or similarity read must never imply a write to its
  source database.
- A failed optional auxiliary database read does not invalidate catalog reads.
- Retry counts, supported digiKam versions, and transaction details are
  undecided until validation produces evidence.
