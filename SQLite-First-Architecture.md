# Extend SQLite while preserving its architecture

Our design target is an embedded SQLite application platform with specialized
retrieval capabilities. We retain SQLite's SQL execution, pager, locking,
transactions, constraints and backup model. We add domain operations at its
extension boundaries and keep model execution and agent policy in the host.

This follows SQLite's emphasis on local application storage and simple operation,
rather than turning it into a mandatory database service.
[SQLite's appropriate-use guidance](https://www.sqlite.org/whentouse.html)
provides the upstream context; the boundaries below are this fork's choices.

## Layers and ownership

```mermaid
flowchart TD
    A[Application or agent] --> R[Optional read-only Rust CLI / MCP adapter]
    R --> Q[SQLite read connection]
    A -. experimental opt-in library .-> W[Separate Rust writer connection]
    W --> T[SQLite transactions]
    Q --> D[Ordinary application tables]
    Q --> F[FTS5]
    Q --> V[vec0 and native graph functions]
    T --> D
    T --> F
    T --> V
    V -. optional registered provider .-> L[Lance dataset and recorded version]
```

The diagram shows runtime composition. The native C core has no link-time
Rust/Lance dependency. The optional Rust hybrid build compiles the C core and
registers its storage provider through an explicit ABI.
[Build and storage boundaries](https://github.com/cercova-studios/sqlite-vec/blob/af718775a9bdd649fe75666a483e22eac3d42854/ARCHITECTURE.md).

The [optional Nix contributor environment](Nix-Onboarding) supplies pinned build
tools outside this runtime diagram. Make/bootstrap remain the build contract,
vendor setup stays explicit, and ordinary host tools remain supported. Neither
applications nor the C core acquire a Nix dependency.

## Five constraints guide the design

1. **SQLite owns database transactions.** Vector/metadata updates, version records
   and derived FTS/vec0 changes use SQLite transaction boundaries. Own writes,
   savepoint rollback, full rollback and reopen are acceptance cases. SQLite still
   serializes writers per database; agent coordination does not remove that limit.
   [Isolation](https://www.sqlite.org/isolation.html).
2. **Use SQL and extension interfaces before replacing machinery.** Virtual tables,
   scalar/table functions and shadow tables add specialized behavior without a
   new SQL parser, pager or general join optimizer. The published snapshot changes
   no tracked vendored SQLite source. A specialized algorithm inside a virtual
   table remains possible, but is distinct from changing SQLite's general planner.
   [Virtual-table contract](https://www.sqlite.org/vtab.html).
3. **Keep heavyweight dependencies optional.** The C-only build requires no Rust,
   model runtime, MCP SDK or remote service. Lance and the Rust adapter are separate
   build choices. Bundles record their distinct SQLite versions and exact artifacts;
   one successful host build does not establish cross-platform ABI compatibility.
4. **Keep canonical application data ordinary.** Versioned records, source text,
   model identity and saved vectors belong in explicit ordinary tables. Retrieval
   indexes are derived data. History and future merges operate on canonical values,
   then rebuild matching indexes; they do not merge opaque index shadow BLOBs.
5. **Keep host policy visible.** Trusted configuration selects files, schemas,
   corpus scope and extension loading. Models run outside the C core. The read-only
   adapter has no hidden embedding call, generic SQL endpoint or enabled writer.
   Tenant eligibility is retrieval policy, not authentication.

## External storage is an explicit exception

A Lance-backed table is not a promise that every byte lives in one SQLite file.
SQLite records the committed Lance version; the optional provider coordinates
pending state and maintenance with transaction callbacks. Old versions remain
available for rollback/readers. DROP removes SQLite metadata while retaining
external files, because filesystem deletion cannot be undone by SQLite rollback.
This costs retained storage and requires a separately designed cleanup policy.

The [schema-isolation repair](Lance-Schema-Isolation) keeps each virtual table's
version metadata in its owning SQLite database, including attached schemas and
`temp`. Database and table identifiers are quoted separately; reconnecting under
a different attachment alias uses that connection's schema identity.
Collation semantics and recovery of metadata misplaced by older builds remain
separate work. Fresh-fixture tests do not certify unrestricted existing-data writes.
[Storage implementation](https://github.com/cercova-studios/sqlite-vec/blob/af718775a9bdd649fe75666a483e22eac3d42854/lance/src/store.rs) ·
[DROP repair](https://github.com/cercova-studios/sqlite-vec/blob/f9abe0018512bd2c48db6b72e362c6e16ec04aaa/benchmarks-ann/experiments/2026-11-08-lance-drop/README.md) ·
[Current identity/conversion repair](https://github.com/cercova-studios/sqlite-vec/blob/f9abe0018512bd2c48db6b72e362c6e16ec04aaa/benchmarks-ann/experiments/2026-11-10-lance-identity/README.md).

## Extension state must obey SQLite's observable behavior

Write batching changes when bytes are written, not which writes become visible.
Rollback-aware buffers flush at required read/savepoint/commit boundaries.
Conservative zone maps may skip impossible chunks, but absent/invalid bounds must
fall back to normal filtering. Cached adjacency must not hide a connection's
writes or restored savepoint state.

Resource limits belong where work occurs: an output LIMIT is not a traversal
work bound, and a payload limit is not a process RSS guarantee. The bounded witness
helper and legacy BFS therefore have separate contracts.
[State and resource invariants](https://github.com/cercova-studios/sqlite-vec/blob/af718775a9bdd649fe75666a483e22eac3d42854/ARCHITECTURE.md).

## Research lifecycle

Completed experiment directories retain written instructions and results; large
outputs and generated tools are disposable. [Historical reproduction](Reproducing-Experiments)
uses a pinned isolated checkout and regenerated inputs. Current source/tests and
active experiments remain separate. This policy reduces development artifacts;
it is not a claimed reduction in the engine's runtime memory or database size.
