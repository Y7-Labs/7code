# System Design

## 1. System boundary

7code transforms a developer or external client's objective into controlled agent work and inspectable outcomes. Models propose actions; the harness manages context, state, permissions, execution and evidence. External providers, tools, repositories and ecosystem services remain outside the trust boundary.

## 2. Domain model

| Responsibility | Core concepts | Owned state |
|---|---|---|
| Project understanding | Project, Revision, Source, Observation | Project identity and observed source state |
| Knowledge modeling | KnowledgeItem, Relationship, Provenance | Typed claims, links and validity |
| Context management | ContextRequest, ContextSnapshot, Budget | Selected information and selection metadata |
| Planning | Objective, Plan, Step, Criterion | Versioned intentions and dependencies |
| Execution | Session, Task, Operation, ToolResult | Operation lifecycle and task progress |
| Shell intelligence | CommandIntent, EffectAssessment, ExecutionBoundary | Proposed scope, uncertainty and observed effects |
| Checkpointing | Checkpoint, StateManifest, Branch, RecoveryResult | Versioned recovery points and ancestry |
| Verification | Check, Evidence, Assessment | Criterion-specific results and validity |
| Memory | MemoryRecord, Scope, Procedure | Retained experience and reuse policy |
| Supervision | Permission, Approval, Intervention | Authorized scope and user decisions |

These are logical responsibilities, not a requirement for separate services. Project understanding discovers facts; knowledge modeling represents them; memory governs retention and reuse. Context management selects information from these sources for a particular interaction.

## 3. Workflow

```mermaid
flowchart TD
    A[Objective] --> B[Project understanding]
    B --> C[Knowledge modeling]
    C --> D[Context management]
    D --> E[Planning]
    E --> F[Execution]
    F --> G[Verification]
    G --> H{Criteria satisfied?}
    H -->|Yes| I[Outcome]
    H -->|No| E
    F --> B
    G --> J[Memory]
    J --> D
    K[Human supervision] --> E
    K --> F
```

The workflow is iterative. Simple tasks can bypass explicit planning; discovery and verification can occur during execution. A failed check can trigger investigation or replanning. Human intervention may occur whenever authorized policy or uncertainty requires it.

## 4. Knowledge and context

A knowledge item carries identity, project scope, type, content, source references, observed revision, origin (observed or inferred), validation status and freshness. Relationships are typed links with their own provenance. Source changes invalidate dependent claims conservatively; unrelated claims need not be rebuilt. Unknown dependencies require refresh or qualification.

Context requests carry objective, active step, model budget and required constraints. The context manager includes mandatory instructions first, then relevant project knowledge, recent execution observations and applicable memory. Optional content is ranked and bounded. Large tool outputs remain available by reference. A context snapshot records selected references and omissions. If mandatory content cannot fit, the interaction fails explicitly rather than silently dropping constraints.

## 5. Planning and execution

A plan contains a revision, objective, steps, dependency links and acceptance criteria. Steps have pending, ready, running, blocked, completed, failed or superseded states. A step is ready when required dependencies and permissions are satisfied. Plan revisions preserve historical execution links; completed work is not rewritten as unexecuted.

Operations follow intent recorded, authorized, dispatched, confirmed or uncertain. The execution controller records intent before consequential dispatch and records the observed outcome afterward. On restart, unresolved operations are reconciled using tool-specific evidence or human input. Non-idempotent uncertain operations are not automatically replayed.

## 6. Shell intelligence

A command intent records shell dialect, command or structured arguments, working directory, environment references, expected scope and relevant plan step. Analysis identifies syntax, expansions, redirections, pipelines and known command effects without executing the command. Unknown programs and dynamic expressions remain uncertain. Authorization evaluates the requested scope; runtime controls enforce it independently of analysis. A preview is not a guarantee of safety.

Before consequential dispatch, establish whether a recoverable checkpoint is required and available. Execute within the authorized boundary, capture bounded output and observable changes, and reconcile partial failures. Verification compares actual effects with the intent and task criteria. Do not infer success solely from an exit code. Direct read-only operations need not incur full checkpoint overhead.

## 7. Checkpointing & recovery

A checkpoint is an immutable manifest linking a session and branch to a plan revision, context snapshot, knowledge references, operation journal position and supported workspace state. Record exclusions, capture status and recovery capabilities. A checkpoint is available for restoration only after its referenced durable state has been committed and validated.

Classify effects as reversible, compensable, irreversible or unknown. Restore supported state only after checking current workspace versions and concurrent modifications. Compensation is a new authorized operation; irreversible or unknown effects remain visible. Never represent agent-state rewind as reversal of external effects.

Branching creates a new execution lineage from a checkpoint with independent mutable state and isolated workspace changes. Shared immutable records may be reused. Integrating branch changes is an explicit operation subject to conflict checks and verification. Recorded-response replay does not dispatch tools; fresh execution uses current permissions and preconditions. A failed restore retains a recoverable record of its progress and does not report success.

## 8. Verification and memory

A verification record links a criterion to method, inputs, relevant source state, environment and output artifacts. Results are passed, failed, not evaluated or stale. Evidence validity is distinct from task completion. A changed relevant input invalidates current certification without deleting historical evidence.

Memory records have session, project, procedural or cross-project scope. A candidate procedure can be retained as an observation but requires explicit validation before being treated as a reusable validated method. Retrieval respects scope and freshness; current instructions and verified facts take precedence. Corrections and invalidations are inspectable.

## 9. Concurrency and supervision

Each session owns its plan, context, operation state and budget. Shared project knowledge is versioned. Controlled writes include expected source versions and reject stale preconditions. Isolated workspaces can reduce conflicts; unrestricted shell or external processes cannot be assumed to obey harness-level locks. Report this boundary and reconcile observed changes.

Events are ordered per session and carry a position; a reconnecting client resumes from its last position, or is told that the position is no longer retained (R51). Authorization is evaluated by the harness, not the model. Approval binds an operation to its parameters and scope; material changes require reevaluation. External tools and retrieved content cannot grant permissions, and an external tool's own local confirmation is outside harness authority: the harness never approves or bypasses it, and records the tool's observations as evidence inputs where they support a criterion (R53). Interested sessions may receive a bounded notification when a file they read changes; it supplements, never replaces, the stale-write check (R52). Cancellation stops new dispatch and attempts to terminate active work; uncertain external effects remain visible.

## Native tooling and resource coordination

A project revision binds repository identity, working-tree observations and document versions. Language queries return typed symbols, locations, diagnostics, provenance and freshness; syntax and text results remain distinct from resolved semantic facts. Workspace edits carry expected versions and affected paths. The mutation coordinator checks scope, authorization and versions, captures a checkpoint when required, applies supported edits and records partial outcomes. External writers cannot be assumed to honor internal locks.

Git state separates HEAD, index, working tree and task worktree. Task isolation preserves the original working tree and index; integration requires conflict inspection and explicit selection. Shared Git metadata is coordinated separately. Checkpoints record Git references and non-Git state exclusions; Git history is not a complete execution snapshot.

The scheduler admits ready operations according to dependency readiness, priority and resource budgets. Separate bounded queues for control, model, read and mutation work prevent bulk output from blocking cancellation. Mutations use resource ownership or expected-version checks; independent reads may run concurrently. Cancellation stops admission, propagates to workers and reconciles effects already started. Resource accounting includes child processes, indexes and language servers. Idle services may be reclaimed; unavailable semantic capabilities degrade explicitly to bounded alternatives.

Contracts: QueryCode(project revision, query, budget) → observations (R37–R39); InspectGit(repository) → state (R40); ApplyChange(expected state, scope, authorization) → effects or conflict (R38, R41–R42, R46); Admit/Cancel(operation, budget) → lifecycle events (R43–R45).

## Adaptive capability activation

A task may proceed directly or activate planning, retrieval, language services and parallel execution as needed. The runtime evaluates task dependencies, uncertainty, effect risk and available budgets; the model may propose activation but cannot bypass policy. Capability activation and its reason are recorded as events. Required verification remains tied to completion criteria, not to a fixed sequence of steps.

Resource admission accounts for the complete controlled process tree, shared services and queued work. Context reduction preserves mandatory constraints and source references or reports an unsatisfied budget. Extension failures follow explicit timeout and failure policies; mandatory policy hooks fail closed. These refinements implement R47–R50 and support N14.

## 10. Contracts and traceability

| Contract | Inputs | Outputs | Requirements |
|---|---|---|---|
| Discover / model | Project, source query | Observations, knowledge references | R01–R04 |
| Assemble context | Objective, step, budget | Context snapshot or explicit failure | R05–R06 |
| Plan / revise | Objective, observations, criteria | Versioned plan | R07–R09 |
| Execute / cancel | Session, operation, authorization | Events, outcome or uncertainty | R10–R13, R19–R20 |
| Analyze / execute shell | Command intent, policy, workspace version | Effect assessment, observed outcome | R29–R31 |
| Capture / restore / branch / replay | State manifest, scope, authorization | Checkpoint, branch or recovery result | R32–R36 |
| Verify | Criterion, source state, method | Evidence and assessment | R14–R16 |
| Retain / retrieve | Scope, knowledge, validation | Memory records | R17–R18 |
| Coordinate | Session, expected version, budget | Conflict or execution events | R21–R22 |
| Supervise / integrate | Client request, policy | Authorized response and structured outcome | R23–R28 |
| Subscribe / resume | Session, last position | Ordered events or explicit gap | R26, R51 |
