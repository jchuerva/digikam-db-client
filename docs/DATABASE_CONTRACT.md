# Native database contract

## External ownership

The SQLite files are native digiKam databases and external systems of record.
The client borrows access to them; it does not define or migrate their schema.
The contract below describes how this client/access layer may interact with
them.

| Database | Contract |
|---|---|
| `digikam4.db` | Read catalog records. Writes are disabled until version checks, native lifecycle behavior, and concurrency are proven safe. |
| `thumbnails-digikam.db` | Read-only initially. |
| `recognition.db` | Read-only initially. |
| `similarity.db` | Read-only initially. |

The client must accept explicit file locations. It must not discover a catalog
implicitly, modify digiKam configuration, or change journal settings as part of
normal operation.

## Candidate catalog mapping

The following native table families are candidates for catalog support:
`Images`, `Albums`, `ImageMetadata`, `VideoMetadata`, `Tags`, `ImageTags`,
`ImageComments`, `ImageRelations`, `ImageHistory`, and `ImageProperties`.

This is not a verified schema declaration. Exact columns, constraints,
triggers, joins, and behavior vary by digiKam version and must be inspected
before implementation claims compatibility.

## Read guarantees

Supported reads should:

- use typed results for known native concepts;
- preserve the distinction between a missing record and an unsupported or
  unreadable schema;
- allow caller cancellation;
- use read-only connections where writes are not allowed;
- reject cross-database joins that rely on an unverified identifier mapping;
  and
- surface database integrity and compatibility failures as explicit errors.

## Write guarantees

No write is supported until its version, lifecycle, and concurrency behavior is
validated. Validated writes must:

- modify only documented native records;
- never add or alter a table, trigger, or index;
- preserve unrelated and manually created metadata;
- use a checked source identity before changing records;
- keep transactions short and never span long-running caller work;
- use bounded busy retries; and
- reject unsupported schema versions rather than attempt an automatic migration.

Namespaced image properties are a candidate mechanism for opaque
application-specific values. Key ownership, payload format, retention, and
lifecycle semantics must be defined by the application using the property.
This client/access layer must not interpret those values unless a future typed
contract is explicitly added and versioned.

## Compatibility and identity

Compatibility is database-version and schema dependent. A digiKam application
version alone is not proof that a native database is supported.

Numeric image IDs may change after a delete and reimport. IDs from auxiliary
databases are not assumed to match catalog IDs. Collection paths, source
fingerprints, and native relations all need version-specific investigation
before the client can offer an identity or reconciliation guarantee.

## Backup boundary

Back up native SQLite databases with a consistent SQLite backup mechanism, not
by copying a live main database file. The caller is responsible for also backing
up any original media and external resources that are not stored in these
databases. Restore behavior is unproven until it is covered by the validation
plan.

## Open questions

- Which digiKam versions and SQLite schema revisions can be supported?
- Are proposed catalog joins stable across those versions?
- How do supported external writes behave while digiKam is open?
- Which catalog events make numeric image IDs change?
- How do thumbnail, face-recognition, and similarity records map to catalog
  items?
- What are the lifecycle and size limits of native image properties?
- Which operations require a native bridge instead of direct SQL?

No answer above should be inferred from the schema names or assumed to be
supported until validation records evidence for it.
