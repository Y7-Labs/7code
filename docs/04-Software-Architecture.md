# Software Architecture

## 1. Architectural direction

The initial implementation design uses Go and a modular local runtime. A shared service is selected as a candidate to amortize provider clients, indexes and session management across concurrent clients. The runtime can also be embedded for headless execution without a permanently running service. These choices require profiling; they are not established performance guarantees.

Linux is the initial implementation environment. Other platforms require explicit process, filesystem and authorization compatibility tests.

## 2. Components

```mermaid
flowchart TD
    CLI[CLI and TUI] --> API[Runtime API]
    EXT[External clients] --> API
    API --> RUN[Session and execution controller]
    RUN --> PLAN[Planning]
    RUN --> CTX[Context manager]
    CTX --> KNOW[Project knowledge]
    CTX --> MEM[Memory]
    RUN --> POLICY[Authorization]
    POLICY --> TOOLS[Tool adapters]
    TOOLS --> SHELL[Shell execution]
    RUN --> CHECK[Checkpoint manager]
    CHECK --> STORE
    CHECK --> WORK[Workspace adapter]
    SHELL --> WORK
    RUN --> MODEL[Model adapters]
    RUN --> VERIFY[Verification]
    RUN --> STORE[Durable state]
    KNOW --> STORE
    MEM --> STORE
    VERIFY --> STORE
    RUN --> EVENTS[Event stream]
    EVENTS --> EXT
```

| Component | Responsibility |
|---|---|
| Runtime API | Versioned commands, event subscriptions and outcome retrieval |
| Session controller | Lifecycle, cancellation, budgets, operation reconciliation |
| Planning | Plan validation, dependency readiness and revision history |
| Project knowledge | Discovery adapters, typed records, source tracking and invalidation |
| Context manager | Budget accounting, selection, progressive disclosure and snapshots |
| Memory | Scoped persistence, retrieval and validation lifecycle |
| Authorization | Policy evaluation, approval binding and enforcement |
| Shell execution | Bash analysis, command dispatch, isolation adapter and effect observations |
| Checkpoint manager | State manifests, ancestry, retention, restore and replay coordination |
| Workspace adapter | Capture, version checks, isolated branches and supported restoration |
| Tool adapters | Native development operations and external capability integration |
| Model adapters | Provider capability negotiation, streaming and normalized responses |
| Verification | Criterion-linked checks, evidence storage and freshness |
| Durable state | Transactional records, migrations and recovery |
| Event stream | Correlated local events and bounded subscriber delivery |

## 3. Source organization

```text
cmd/7code/
internal/
  runtime/
  session/
  project/
  knowledge/
  context/
  planning/
  memory/
  verification/
  policy/
  tools/
    shell/
  checkpoint/
  workspace/
  providers/
  storage/
  events/
  transport/
  tui/
api/
tests/
  contract/
  integration/
  fault/
  benchmarks/
```

Domain packages define behavior and narrow interfaces. Infrastructure adapters implement those interfaces. The composition root wires dependencies; domain packages do not import transport, TUI or concrete provider implementations. Avoid separate processes or packages without a demonstrated responsibility.

## 4. Runtime and persistence

Use Go contexts for cancellation, bounded worker pools for resource arbitration and per-session ownership of mutable execution state. Apply backpressure to event delivery; slow clients must not create unbounded queues. Measure goroutine, heap and process costs under load.

SQLite is the initial transactional storage candidate for session state, plans, operation records, knowledge metadata and evidence indexes. Store large artifacts separately with content hashes and references. Compare SQLite against an append-only journal with periodic snapshots for idle-session memory, write contention and recovery time before locking the choice (E-STORE). Use schema migrations and transactional updates for related state transitions. Record operation intent durably before dispatch; acknowledge durability only after commit. A database transaction cannot make external effects atomic, so recovery follows the reconciliation contract in System Design.

## 5. Knowledge, context and planning implementation

Start with filesystem and Git discovery, text search and typed source-linked records. Add language-aware symbol and dependency adapters where evaluation demonstrates value. Represent relationships in indexed relational tables initially; introduce specialized graph or vector storage only if measured needs justify it.

Context assembly uses deterministic mandatory-instruction inclusion, task-aware retrieval, token estimates and bounded output references. Provider-specific token accounting is exposed where available. Compare ranking and compaction strategies against simple retrieval before adopting more complex mechanisms.

Plans use versioned records and dependency validation. The controller exposes ready steps and records outcomes; the model can propose revisions, but cannot rewrite historical effects. Parallel dispatch requires satisfied dependencies, authorization and resource availability.

## 6. Shell execution and checkpoint implementation

Use a Bash-compatible parser as an analysis candidate, with command-specific effect descriptions for common development utilities. Prefer structured argument execution when shell composition is unnecessary. Never execute substitutions to analyze a command. Run composed commands through an explicit Bash adapter with bounded output, cancellation and process-group handling. Evaluate Linux isolation mechanisms for filesystem, network and process restrictions; fail closed when required restrictions cannot be established. Filesystem observations are not complete monitoring of external effects.

Store checkpoint manifests and ancestry in SQLite and immutable workspace artifacts in content-addressed storage. Evaluate Git worktrees for branch isolation and incremental capture for tracked and untracked files within the declared scope. Git alone is insufficient for ignored files, external services and process state. Exclude secrets by policy and disclose unsupported state. Capture under a controlled workspace boundary; detect changes during capture and reject inconsistent manifests. Commit manifests only after referenced artifacts are durable. Restore through staged, version-checked operations with a recovery journal; do not assume filesystem and database updates are atomic together.

Expose checkpoint list, capture, restore, branch and replay contracts through the runtime API. Recorded-response replay uses stored interaction records without dispatching tools. Fresh execution uses the normal authorization path. Retention must preserve referenced artifacts and active recovery points. Hronika informs the history model; no hosted service or SDK is required. DANOS may supply additional environment capture capabilities through an optional adapter with explicit guarantees.

## 7. Interfaces and integrations

The local service exposes a versioned request/response API and streaming events over a local transport. Unix-domain sockets are the initial Linux transport candidate; remote access is not enabled by default. Events carry a monotonic per-session position with bounded retention so clients can resume (R51). Headless output is structured and independent of terminal rendering. TUI clients consume the same contracts as external clients.

Provider adapters normalize text, tool calls, usage, errors and completion while preserving capability differences. Initial provider candidates are Anthropic and OpenAI-compatible APIs. External tools may use MCP through an authorization-enforcing adapter. DeskDive is evaluated through an external adapter, first over MCP; its local safety controls must remain intact and the harness never answers its confirmations (R53). Its IPC is not documented as stable (v0.4.0 reviewed), so pin the version and keep MCP as the fallback surface.

7orch and 7orchbridge consume session lifecycle contracts; 7prompt supplies instruction/context capabilities; 7lens consumes change and evidence records; YAKACH consumes execution events; DANOS provides optional execution environments. No integration is assumed implemented.

## 8. Security and failure boundaries

Keep credentials outside ordinary session records and redact known secrets from logs and exports. Local transport access is restricted to the authorized user. Tool permissions are enforced at dispatch; OS isolation is a separate control and must be documented. Unrestricted shell access weakens controlled-write guarantees. External telemetry is disabled by default.

Persist confirmed outcomes and uncertain operations separately. On cancellation or crash, stop new work, recover durable state and reconcile external effects before retry. Use fault injection to test each transition.

## Native tooling and runtime implementation candidates

- **Language service manager:** per-workspace/language/configuration process identity, negotiated LSP capabilities, request IDs, document versions, cancellation, bounded caches and idle eviction. Start only on demand. Account for server subprocesses; do not share incompatible workspaces. Use gopls, rust-analyzer, Pyright, TypeScript Language Server, clangd or other installed servers through adapters. SCIP indexes and Tree-sitter parsers are optional complementary providers; DAP is a separately authorized debugging adapter.
- **Code query and edit adapters:** normalize symbols and locations without discarding provider semantics. Key caches by project revision and configuration; invalidate on observed changes. Validate workspace edits before dispatch; use staged writes and recovery records for partial multi-file failures rather than claim filesystem-wide atomicity.
- **Git adapter:** evaluate CLI first for coverage and compatibility, then go-git/libgit2 for measured hot paths. Use structured or NUL-delimited output where available, explicit argument arrays and repository identity. Coordinate index/ref mutations, inspect worktree ownership and preserve dirty user state. Disable implicit destructive operations and authorize network effects. Git hooks and configuration are part of the execution trust boundary.
- **Scheduler:** candidate bounded worker pools and dependency-ready queues, weighted resource admission and per-resource mutation coordination. Separate control events from bulk streams; use bounded buffers, output spill with quotas and explicit truncation. Propagate Go contexts and terminate supported subprocess groups; reconcile external effects before retry. Profile with pprof and race tests. OS resource enforcement is distinct from cooperative accounting.
- **Persistence and recovery:** evaluate SQLite WAL contention, a serialized write path and content-addressed checkpoint artifacts with retention. Record intent before consequential dispatch and durable outcomes afterward; recover uncertain operations through reconciliation. Validate snapshot consistency and garbage collection under concurrent readers.

These are candidate implementation mechanisms for R37–R46 and N11–N13. Selection requires benchmarks and negative tests; native integration means first-class harness contracts, not rewriting existing language servers or Git.

## Adaptive runtime implementation candidates

Keep the default execution path small. Evaluate lazy initialization, capability admission, bounded extension workers and shared read-only services against a minimal baseline. Use explicit cancellation and deadlines across model calls, shell processes, language servers and hooks. Candidate process-tree accounting on Linux includes cgroup v2; other platforms require documented equivalents or limitations. Measure shared service memory once and report both total and marginal session cost.

Instrument optional capability activation with reason, duration, resource usage and outcome. Preserve mandatory context separately from optional retrieval and summaries. Do not introduce a new service or dependency solely for feature parity with Claude Code. Validate R47–R50 and N14 through ablations and fault injection before locking implementation choices.

## 9. Technical decision register

| Decision | Rationale | Validation |
|---|---|---|
| Go runtime | Concurrency primitives, deployment simplicity and ecosystem fit | Profile startup, memory and throughput |
| Shared local service with embedded mode | Reuse resources without requiring a resident service for every workflow | Compare process-per-session baseline |
| SQLite and artifact files | Transactional state with bounded operational complexity | Crash recovery, contention and migration tests |
| Typed relational knowledge | Inspectable provenance and incremental updates | Retrieval accuracy and invalidation benchmarks |
| Versioned plans | Explicit dependencies and adaptation history | Changed-objective and failed-step scenarios |
| Local transport and structured events | Separate UI from execution and enable integration | Contract, access-control and backpressure tests |
| Per-session event positions with bounded retention | Reconnecting clients resume without gaps or duplicates | Disconnect and slow-consumer fault tests (E-RESUME) |
| Store selection deferred to experiment | Idle-session memory and recovery time are unknown for SQLite WAL at target concurrency | E-STORE benchmark before S2 exit |
| Bash adapter and independent isolation | Preserve shell expressiveness without treating analysis as enforcement | Parser fixtures, boundary tests and matched tasks |
| Versioned checkpoint manifests and workspace adapter | Separate agent history from recoverable workspace state | Crash injection, branch isolation, restore accuracy and storage benchmarks |

These are design decisions for implementation and evaluation, not verified guarantees. Replace a selection when evidence demonstrates a better fit.

## 10. Build and verification boundary

Implement traceable behavioral increments covering runtime, project knowledge, context, planning, execution, shell intelligence, checkpointing, verification, persistence, memory, concurrency and interfaces. Each increment links to SRS requirements and produces tests and observable evidence. No implementation or benchmark results are claimed by this architecture document.
