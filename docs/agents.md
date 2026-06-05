# AGENTS.md — InfraOS Codebase Conventions

This document is the **single source of truth for how the code is organised** in this repository. Read it before adding a new domain, package, or feature so that the structure stays consistent and the architecture described in `docs/layer1.md` is preserved.

> If you change the conventions here, update every existing package in the same PR.

---

## 1. Repository Layout

```text
casperV2/
├── docs/                  # Architecture, design docs, this file
│   ├── idea.md            # High-level vision for InfraOS
│   ├── layer1.md          # State Engine specification (Layer 1)
│   └── agents.md          # ← you are here
├── state/                 # Layer 1: State Engine implementation
│   ├── mission/           # Domain: Mission   (the "why")
│   ├── world/             # Domain: World     (the "what exists")        [TODO]
│   ├── knowledge/         # Domain: Knowledge (the "what we learned")    [TODO]
│   └── activity/          # Domain: Activity  (the "what happened")      [TODO]
└── go.mod
```

Each **domain inside `state/` is its own Go package**. Domains never import each other directly at this stage — cross-domain relationships will be wired up by a higher-level coordinator added in a later layer.

---

## 2. Domain Package Convention

Every domain under `state/` follows the same file layout. Use this as a template when adding a new domain.

```text
state/<domain>/
├── <domain>.go        # Domain types, enums, validation, pure helpers
├── store.go           # Store interface + in-memory implementation
├── errors.go          # Sentinel errors (var Err... = errors.New(...))
└── store_test.go      # Unit tests for the store
```

### Why this split?

- **`<domain>.go`** holds the *what* — types and rules that are independent of storage. State machines (e.g. `Status.canTransitionTo`) live here so the rules travel with the type.
- **`store.go`** holds the *where* — an interface defining persistence and an in-memory implementation. The interface lets us swap backends (BoltDB, Postgres, etc.) without touching call sites.
- **`errors.go`** centralises sentinel errors. Callers use `errors.Is` to compare.
- **`store_test.go`** tests the store against the public interface only.

---

## 3. Mission Package — Reference Implementation

`state/mission/` is the first domain implemented. Use it as the model when adding new domains.

### Key types

| Type / Symbol             | File         | Purpose |
|---------------------------|--------------|---------|
| `Mission`                 | `mission.go` | The domain object — fields are exported but mutation goes through the store. |
| `Status` (typed string)   | `mission.go` | Lifecycle enum: `pending → active → {completed, failed, cancelled}`. |
| `Status.IsValid`          | `mission.go` | Guard against unknown enum values entering the system. |
| `Status.IsTerminal`       | `mission.go` | Terminal missions are immutable. |
| `Status.canTransitionTo`  | `mission.go` | Encodes the state machine. **Do not bypass.** |
| `Store` (interface)       | `store.go`   | Persistence contract. |
| `MemoryStore`             | `store.go`   | V1 in-memory implementation, concurrency-safe via `sync.RWMutex`. |
| `ListFilter`              | `store.go`   | Query parameters for `List`. Zero value = no filter. |
| `Err*` sentinels          | `errors.go`  | Compare with `errors.Is`. |

### Behavioural rules (must be preserved across changes)

1. **Stores hand out clones, never internal pointers.** This protects the source-of-truth invariant from accidental mutation. See `Mission.clone()`.
2. **Every public store method accepts `context.Context` and honours `ctx.Err()` immediately.** Required for parity with future I/O-bound backends.
3. **Timestamps are always UTC.** Use `s.now().UTC()`; never `time.Now()` directly inside the store.
4. **Time is injected** via the unexported `now func() time.Time` field. Tests override it with a `fakeClock` for deterministic assertions.
5. **State transitions are validated by the type, not the store.** When adding a new status, update `Status.canTransitionTo` — do not add ad-hoc checks inside `UpdateStatus`.
6. **IDs are generated with `crypto/rand`** (see `newID`). Do not introduce a UUID dependency for V1; `go.mod` must stay free of third-party packages until a layer genuinely needs one.

---

## 4. Concurrency

- All in-memory stores use `sync.RWMutex`.
- Reads (`Get`, `List`) take `RLock`; writes take `Lock`.
- Critical sections are kept as short as possible — clone outside the lock when feasible.

---

## 5. Error Handling

- Every package defines its sentinels in `errors.go`.
- Wrap with `fmt.Errorf("%w: ...", ErrFoo)` when adding context; callers still match via `errors.Is`.
- Never return raw `errors.New(...)` from a public function — always go through a sentinel so callers can branch programmatically.

---

## 6. Testing Conventions

- Tests live next to the code, in the same package (white-box where helpful).
- Use a `fakeClock` (see `store_test.go`) instead of real time.
- Test the **public API + invariants**, not implementation details (e.g. assert "store returns a clone", not "map contains pointer X").
- Run tests with `go test ./...` from the repo root.

---

## 7. Adding a New Domain (checklist)

When implementing `world`, `knowledge`, or `activity`:

1. Create `state/<domain>/` with the four files listed in section 2.
2. Define the domain object and any enums in `<domain>.go`. Encode state-machine rules as methods on the enum type.
3. Declare a `Store` interface in `store.go`, then provide a `MemoryStore` that implements it. Add the compile-time check:
   ```go
   var _ Store = (*MemoryStore)(nil)
   ```
4. Add sentinel errors in `errors.go`.
5. Mirror the Mission test suite: success path, validation errors, clone-not-pointer, context cancellation, concurrency-safe operations.
6. Update this file: mark the domain as implemented in section 1's tree.

---

## 8. Non-Goals (V1)

Per `docs/layer1.md`, the State Engine **must not**:

- Execute tools / call LLMs / plan actions
- Persist to disk (in-memory only for V1)
- Perform risk analysis or permission checks
- Store embeddings or implement memory systems

If a feature request crosses these lines, it belongs to a future layer — push back or open a design doc first.

---

## 9. Commands

```bash
go build ./...    # compile everything
go test ./...     # run all tests
go vet ./...      # static checks
```

Run all three before opening a PR.
