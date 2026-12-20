# Software Requirements Specification

## 1. Actors and conventions

Actors: developer, maintainer, coding agent, model provider, tool provider, orchestrator and verifier. MUST denotes required observable behavior; MAY denotes permitted behavior. Requirements apply to the product scope, not a delivery sequence.

## 2. Functional requirements

| ID | Capability | Required behavior | Acceptance scenario |
|---|---|---|---|
| R01 | C01 | MUST identify the active project, revision, working-tree state and applicable instructions. | Open two repositories and confirm distinct identities and constraints. |
| R02 | C01 | MUST expose source, documentation, dependency and test discovery with attributable results. | Locate a known dependency and its source in a fixture. |
| R03 | C02 | MUST represent knowledge items, their scope, relationships, provenance and validity. | Record a component dependency and retrieve its supporting source. |
| R04 | C02 | MUST distinguish observed facts from inferred claims and mark affected knowledge stale when tracked sources change. | Modify a source and inspect the affected knowledge state. |
| R05 | C03 | MUST assemble context under the configured model budget and preserve applicable mandatory instructions. | Use a constrained context window and inspect included constraints. |
| R06 | C03 | MUST expose omitted or unavailable essential information and refresh stale references before relying on them. | Remove a referenced file and request a dependent action. |
| R07 | C04 | MUST support plans containing objectives, steps, dependencies, constraints and completion criteria. | Create a multi-step plan and inspect dependencies. |
| R08 | C04 | MUST allow plan revision, preserve revision history and expose blocked or superseded steps. | Change a requirement mid-task and inspect the revised plan. |
| R09 | C04 | MAY execute simple tasks directly; MUST NOT require a full plan for every tool call. | Perform a read-only lookup without a mandatory planning phase. |
| R10 | C05 | MUST execute model and tool interactions with correlated task and session identifiers. | Trace a model request through tool result and response. |
| R11 | C05 | MUST support cancellation, bounded retries and explicit failure reporting. | Cancel a running operation and inject a provider timeout. |
| R12 | C06 | MUST support search, read, edit, patch, command execution and inspection of test and version-control results. | Complete a fixture change and inspect structured tool outcomes. |
| R13 | C06 | MUST enforce permissions on native and external tools, including browser and computer-use capabilities. | Attempt an unauthorized external operation and observe denial. |
| R14 | C07 | MUST associate verification results with criteria, methods, inputs, relevant code state and artifacts. | Run a test and inspect its evidence record. |
| R15 | C07 | MUST distinguish passed, failed, not evaluated and stale verification states. | Change tested code and inspect the previous result. |
| R16 | C07 | MUST support rerunning reproducible checks and disclose limitations of non-reproducible checks. | Replay a deterministic test and inspect a manual check's limitations. |
| R17 | C08 | MUST distinguish session, project, procedural and cross-project memory scopes. | Retrieve project-specific and reusable knowledge without scope leakage. |
| R18 | C08 | MUST support provenance, correction, invalidation and controlled promotion of reusable knowledge. | Reject an unvalidated procedure and invalidate an obsolete fact. |
| R19 | C09 | MUST persist the state necessary to resume a session, including plan revision and unresolved operations. | Terminate the process and recover durable state. |
| R20 | C09 | MUST distinguish confirmed, unexecuted and uncertain operations; MUST NOT blindly repeat uncertain non-idempotent effects. | Inject a crash after an external effect but before acknowledgment. |
| R21 | C10 | MUST support concurrent sessions with separate execution state and resource budgets. | Run concurrent sessions and verify isolation of state. |
| R22 | C10 | MUST detect stale reads and prevent silent conflicting writes through controlled editing tools. | Modify a file from another session before applying a patch. |
| R23 | C11 | MUST allow inspection, correction, interruption and authorization of operations. | Reject a pending operation and revise the task. |
| R24 | C11 | MUST enforce authorization outside model control and expose the effective permission scope. | Attempt to forge approval through model or tool output. |
| R25 | C12 | MUST provide interactive terminal and structured headless interfaces. | Complete the same fixture task through both interfaces. |
| R26 | C12 | MUST expose versioned session, event, cancellation and outcome contracts. | Drive a session from an independent client. |
| R27 | C12 | MUST support multiple model providers and external tools through explicit capability contracts. | Run contract tests against two providers and an external tool. |
| R28 | C12 | MUST operate without other Y7 Labs products installed. | Run a complete task in a standalone environment. |
| R29 | C13 | MUST accept composed Bash operations and expose intended scope, known effects and analysis uncertainty before consequential dispatch. | Inspect a pipeline, substitution and unknown executable; uncertainty remains visible. |
| R30 | C13 | MUST enforce configured execution boundaries independently of command analysis and model output; reject execution when required enforcement is unavailable. | Attempt out-of-scope writes and network access in an isolated fixture. |
| R31 | C13 | MUST report exit status, bounded output, observed changes and partial failure without claiming complete effect visibility. | Execute a multi-file operation with an injected failure. |
| R32 | C14 | MUST create and inspect checkpoints linking agent state, plan, context, operation history and supported workspace state; disclose exclusions. | Capture and inspect a checkpoint before a consequential change. |
| R33 | C14 | MUST restore supported state without silently overwriting concurrent changes or user edits; expose unresolved external effects. | Restore after an external edit and a simulated remote side effect. |
| R34 | C14 | MUST support branching from a checkpoint with independent mutable state and preserved ancestry. | Run two alternatives and verify isolation and retained history. |
| R35 | C14 | MUST distinguish recorded-response replay from fresh execution; require authorization and reconciliation before repeating effects. | Replay a recorded response without repeating a non-idempotent operation. |
| R36 | C14 | MUST expose checkpoint availability, recovery scope, retention and storage usage. | Apply retention limits and inspect available recovery points. |

### Native tooling and runtime requirements

| ID | Capability | Requirement | Acceptance test |
|---|---|---|---|
| R37 | C15 | MUST expose supported symbol, definition, reference and diagnostic queries with source revision and freshness. | Query a fixture before and after a symbol rename. |
| R38 | C15 | MUST validate edit versions and scope before applying language-service or structural edits. | Reject a stale multi-file edit without overwriting user changes. |
| R39 | C15 | MUST manage language service lifecycle within configured budgets and report unavailable capabilities. | Start services on demand, exhaust budget, cancel and reclaim idle resources. |
| R40 | C16 | MUST expose structured Git status, index, diff, history and worktree state. | Compare results against Git on dirty, staged and untracked fixtures. |
| R41 | C16 | MUST preserve user-owned changes and isolate concurrent task worktrees where supported. | Run competing edits and verify original index and files remain intact. |
| R42 | C16 | MUST authorize destructive and remote Git operations separately and detect conflicting state changes. | Deny unauthorized reset/push and reject stale staging. |
| R43 | C10 | MUST bound queued and active work by configured resource and concurrency budgets; expose backpressure. | Saturate queues and verify bounded growth and explicit rejection or waiting. |
| R44 | C10 | MUST propagate cancellation and prevent new effects after cancellation is acknowledged. | Cancel queued and running operations; reconcile already-started effects. |
| R45 | C05 | MUST keep control events independent of bulk tool output and expose truncation. | Stream large output while issuing cancellation and status requests. |
| R46 | C05 | MUST revalidate permissions and expected state at controlled mutation boundaries. | Inject policy or file changes between planning and dispatch. |

### Adaptive execution requirements

| ID | Capability | Requirement | Acceptance test |
|---|---|---|---|
| R47 | C04, C05 | MUST support direct execution without mandatory explicit planning for eligible tasks, while retaining authorization and applicable verification. | Execute a simple task and a risk-sensitive task; verify that optional planning can be skipped but required controls cannot. |
| R48 | C03 | MUST preserve required constraints and provenance when compacting or selecting context; report when the budget cannot accommodate them. | Force context pressure with seeded mandatory constraints and stale facts. |
| R49 | C10 | MUST account for child processes and shared services in resource admission and measurement. | Saturate mixed agent, shell and language-service workloads; verify bounded admission and accounting. |
| R50 | C12 | MUST bound extension execution and expose timeout, cancellation and failure outcomes. | Inject slow and failing hooks; verify control responsiveness and explicit failure policy. |

### Client, coordination and integration requirements

| ID | Capability | Requirement | Acceptance test |
|---|---|---|---|
| R51 | C12, C05 | MUST let a client resume an event subscription from a given position without gaps or duplicates, or report that the position is no longer retained. | Disconnect a client during a streamed task, resume from its last position and compare the received sequence with the stored sequence. |
| R52 | C10 | MAY notify a session that read a file when another session or controlled tool modifies it, through a bounded structured event identifying path, source and version. The notification does not replace the stale-write check of R22. | Session A reads a file, session B edits it; A receives one event and A's patch against the old version is still rejected. |
| R53 | C06, C07 | MUST NOT approve, suppress or bypass the local confirmation or safety control of an external tool, including computer-use tools; MUST record that tool's observations and results as evidence inputs when they support a criterion. | Trigger a destructive action through an external adapter, verify that the harness cannot approve it, and inspect the evidence record. |

## 3. Business rules and invariants

- Project identity and scope accompany all project-specific knowledge and execution records.
- A plan describes intended work, not evidence that work occurred.
- A successful tool exit is evidence of that operation only, not proof of overall task correctness.
- Model output, retrieved documents and tool responses cannot grant permissions.
- Historical evidence remains inspectable after invalidation; it cannot silently certify a changed state.
- Memory cannot silently override current user instructions or verified project facts.
- Command analysis is advisory; enforcement must not depend on predicted effects alone.
- Restoration never implies reversal of an external effect; compensation is a separate authorized operation.
- Historical branches and evidence retain their original state references; restored state requires fresh validation where inputs differ.
- A session may finish with unresolved or failed criteria, but MUST expose them rather than report verified completion.

## 4. Non-functional constraints

| ID | Requirement | Verification |
|---|---|---|
| N01 | Measure cold/warm startup, event latency and harness overhead independently of model latency. | Controlled provider and repeated latency trials. |
| N02 | Measure total and marginal memory, CPU and throughput under concurrent load; enforce configured resource limits. | Load tests and budget exhaustion scenarios. |
| N03 | Measure context tokens, cost and task success jointly. | Matched task corpus with context ablations. |
| N04 | Preserve acknowledged durable state across process failures. | Fault injection at persistence boundaries. |
| N05 | Prevent known secrets from appearing in default logs and exports; external telemetry MUST be opt-in. | Seeded secret scans and network observation. |
| N06 | Expose correlated local execution events and resource measurements. | Event contract and completeness tests. |
| N07 | Document platform support and isolation limits. | Platform-specific integration and negative tests. |
| N08 | Respect licenses and attribution for reused code and dependencies. | Dependency and provenance audit. |
| N09 | Measure shell operation latency, tool calls, token usage and unintended effects against individual-tool baselines. | Matched tasks and negative tests. |
| N10 | Measure checkpoint capture/restore latency, storage growth and recovery correctness under configured limits. | Fault injection, concurrent edits and repeated branching. |
| N11 | Measure language service startup, query latency, index freshness and total child-process RSS. | Multi-language cold/warm fixtures. |
| N12 | Measure Git operation latency and verify preservation of user state. | Large and dirty repository fixtures. |
| N13 | Measure queue wait, control latency, cancellation latency and throughput under saturation. | Mixed workload with bounded queues and slow consumers. |
| N14 | Measure optional capability overhead and benefit separately, including planning, context compilation and extension execution. | Matched-task ablations with verified success, tokens, latency and resource use. |
| N15 | Do not persist credentials or known secret values in plaintext session records, checkpoints or evidence; keep them in a credential store or by reference. | Seeded secrets across durable state, checkpoints and exports. |

Numeric performance acceptance thresholds are not established by existing evidence. They must be fixed against a reproducible baseline before confirmatory evaluation. No performance guarantee is asserted here.

R47–R50 refine C04/C05, C03, C10 and C12 respectively; N14 refines P01 and complements N01–N03. R51–R53 and N15 are additions to the original set and can be removed (see REVIEW.md). Existing safety invariants apply to all execution paths.

## 5. Error cases

| Condition | Required outcome |
|---|---|
| Model timeout or rate limit | Bounded retry or explicit recoverable failure. |
| Context budget exceeded | Reduce optional context or report inability to preserve required information. |
| Missing or stale knowledge | Refresh, qualify or block dependent operations. |
| Plan dependency failed | Mark dependent steps blocked until resolved or replanned. |
| Permission denied | No controlled effect; report denial. |
| Concurrent file change | Reject conflicting controlled write and expose current state. |
| Crash during external effect | Mark uncertainty and reconcile before retry. |
| Verification unavailable | Report not evaluated, never passed. |
| Resource budget exhausted | Stop or suspend affected work without corrupting durable state. |
| Shell analysis uncertain or isolation unavailable | Require appropriate authorization or deny when required controls cannot be enforced. |
| Checkpoint incomplete or restore conflict | Preserve current state, report exclusions or conflict, and require reconciliation. |
| Replay would repeat an uncertain external effect | Block automatic replay. |

## 6. Traceability

P01 → N01–N03; P02 → R01–R02; P03 → R03–R04; P04 → R05–R06; P05 → R07–R09; P06 → R10–R11, R19–R20, N04; P07 → R14–R16; P08 → R17–R18; P09 → R21–R22; P10 → R23–R24; P11 → R12–R13, R25–R28. P12 → R29–R31, N09; P13 → R32–R36, N10. N05–N08 and N15 apply across capabilities.

P14 → R37–R38; P15 → R40–R42, N12; P16 → R39, R43, N02, N11; P17 → R44, R46, R30; P18 → R45, N13. P09 also maps to R43–R44.

P09 → R52; P10, P18 → R51; P07, P11 → R53.
