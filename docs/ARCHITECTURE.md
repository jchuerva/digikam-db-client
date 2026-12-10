# Architecture

## Boundary

`digikam-db-client` is a language-neutral client/access layer for native digiKam
database access. It owns typed database operations and compatibility checks,
but it does not own the databases, their lifecycle, or application-specific
meaning stored in them.

```mermaid
flowchart LR
  C[digikam-db-client]
  C --> D1[(digikam4.db)]
  C --> D2[(thumbnails-digikam.db)]
  C --> D3[(recognition.db)]
  C --> D4[(similarity.db)]
```

The public boundary should expose bounded operations, result types, and typed
errors. It should not expose database handles for arbitrary SQL or depend on a
remote service.

## Proposed capability layout

The layout below names conceptual responsibilities, not implementation packages,
modules, or a published API. The implementation language remains undecided.

| Area | Candidate responsibility |
|---|---|
| Catalog images | Image records and native media metadata |
| Catalog albums | Album and collection navigation |
| Catalog tags | Tag reads and later validated writes |
| Catalog comments | Comment reads and later validated writes |
| Catalog properties | Opaque, namespaced image-property access |
| Catalog relations | Native relation reads and later validated writes |
| Catalog history | Native history reads and later validated writes |
| Thumbnails | Read-only thumbnail lookup |
| Recognition | Read-only recognition mapping |
| Similarity | Read-only similarity data |
| Schema compatibility | Inspection and supported-version rules |
| Local SQLite | Opening, backup, and busy handling |
| Transactions | Short, bounded transaction policy |

The final organization and language-specific structure may change before the
first release. Candidate table names and semantics remain subject to validation
against real digiKam versions.

## Access path

1. Open explicitly configured native databases.
2. Enforce read-only mode when requested or when the database is initially
   supported for reads only.
3. Inspect enough schema/version information to accept or reject an operation.
4. Execute a typed operation with caller cancellation and a bounded busy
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
