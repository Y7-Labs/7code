# Research

## 1. Purpose and evidence

Research informs product requirements, design decisions and verification. It distinguishes reported observations, hypotheses, candidate mechanisms and measured results. The original 7code investigation supplied comparative observations. No benchmark has been run for this documentation. A documentation- and structure-level review of the Jcode and DeskDive repositories was performed on 2026-12-19 (§1.1); implementations were not audited.

| Reference | Reported observation from the initial investigation | Implication |
|---|---|---|
| [Jcode](https://github.com/1jehuang/jcode) | Shared server, concurrent sessions, stale-read notifications; reported marginal session memory of approximately 3.3 MB and startup input latency of 19.1 ms. | Investigate shared runtime costs and conflict detection. |
| [Pi](https://github.com/badlogic/pi-mono) | Minimal default tool set and compact instructions, as described in secondary sources. | Compare context and tool overhead against a minimal baseline. |
| [OpenCode](https://github.com/anomalyco/opencode) | Client-server organization and persistent storage, as reported in the initial investigation. | Study interface separation and session continuity. |
| [DeskDive](https://github.com/lymvista/DeskDive) | Separation of local execution and perception/decision, with local safety controls, as reported in its documentation. deskdive.org is an independent guide, not the official site, and lagged the repository (v0.2.0 reported there, v0.4.0 in the repository on 2026-12-19). | Evaluate external computer-use integration and authorization boundaries. |
| [Hronika](https://www.hronika.io/) · [SDK and source](https://github.com/jigjoy-ai/hronika) | Reported agent-state versioning, granular checkpoints, undo/redo and replay. | Investigate state history and recovery independently of workspace restoration. SDK adoption is not required. |

### 1.1 Source review of 2026-12-19

Observed in cloned repositories and their documentation; not independently benchmarked.

| Item | Observation | Revision |
|---|---|---|
| Jcode size | About 1.17 M lines of Rust over 96 crates by local count, including about 50k vendored lines; the largest crates are the application core, the base crate and the terminal UI. Recount at the pinned revision before relying on it. | `88003edb29e8` (2026-12-19) |
| Jcode benchmarks | Reported figures come with reproduction scripts in `scripts/` (headless memory, startup, swarm, resume, reload storm, memory regression gate, terminal-bench campaign). First-session memory reported at 71.3 MB; the marginal-session figure applies to sessions beyond the first. | same |
| Jcode protocol | Line-delimited JSON with a version field, correlation identifier and request variants including message, cancel, soft interrupt, background tool and tool result; variant list not yet fully read. | same |
| Jcode recovery | Its harness documentation states that session environment overrides are lost on daemon restart. | same |
| Jcode telemetry | A telemetry document and a telemetry worker exist in the repository; defaults and contents not audited. | same |
| DeskDive | Rust, MIT OR Apache-2.0, v0.4.0 in `Cargo.toml`; resident daemon with local IPC, single-writer desktop claim, local confirmation for destructive actions that MCP calls cannot approve, MCP stdio tools for observe, act, annotate and session control. Its published performance figures were measured by the project on its own hardware. | `c5db6f5ed8a6` (2026-12-19) |
| 7SWE-TF | Framework with Frame, Design, Build and Verify activities, version 1.0.0. | `26e4e495c9ce` (2026-12-16) |

Consequences: Jcode scripts can serve as a reproducible comparison instrument (see Delivery Plan, B0). DeskDive's IPC is not documented as stable, and its version number moved from v0.2.0 (independent site, reported 2026-12-16) to v0.4.0 (repository, 2026-12-19); whether the IPC itself changed was not checked. Treat MCP as the stable integration surface.

Exact revisions, hardware, benchmark scripts and provider configurations must be recorded before reproducing comparisons. Reported measurements are not 7code results. 7code uses these projects as references rather than targets for feature parity.

## Claude Code: behavioral reference

[Claude Code](https://github.com/anthropics/claude-code) is a public repository for a proprietary product, not an available implementation baseline. Consult its [license](https://github.com/anthropics/claude-code/blob/main/LICENSE.md), [agent loop](https://code.claude.com/docs/en/how-claude-code-works), [extensions](https://code.claude.com/docs/en/features-overview), [hooks](https://code.claude.com/docs/en/hooks), and [changelog](https://code.claude.com/docs/en/changelog). These are reference locations for the next evidence collection pass; exact revisions and feature availability remain to be verified. No internal algorithm or measured performance is inferred from product behavior.

| Investigation | Candidate 7code mechanism | Evaluation |
|---|---|---|
| Adaptive agent loop and context compaction | Task-specific context compilation, progressive retrieval and optional planning | Compare direct execution and explicit planning; measure success, tokens and latency. |
| Subagents and parallel sessions | Resource-aware admission, shared read-only indexes, isolated mutable state | Sweep concurrency under fixed memory budgets; measure throughput, queue delay and total process-tree RSS. |
| File checkpoints and session continuity | Versioned state manifests, explicit effect coverage and reconciliation | Inject crashes, concurrent edits and external effects; verify restoration boundaries. |
| Permissions and shell execution | Separate advisory command analysis from enforceable policy and runtime isolation | Measure false denials, unauthorized effects and dispatch overhead in disposable fixtures. |
| Hooks, plugins and language tooling | Bounded extension lifecycle, lazy language services and explicit capabilities | Measure startup, hook latency, cancellation and failure isolation. |

Collect changelog and issue evidence with version, date, source URL, observed symptom and reproduction status. Separate documented behavior, reproduced behavior and hypotheses. Compare Claude Code through supported interfaces only; do not assume access to its internals. Where provider or tool configurations cannot be matched, report the confound rather than attribute differences to the harness.

## 2. Investigation questions

| Question | Candidate approaches | Discriminating experiment |
|---|---|---|
| What runtime overhead can be avoided? | Independent processes versus shared service; bounded queues and shared read-only indexes. | Measure cold/warm latency, total and marginal RSS, CPU and throughput with identical simulated provider traces. |
| How can agents understand a project efficiently? | Text search, syntax/symbol indexes, dependency extraction, source-linked knowledge records. | Compare retrieval recall and task success on repositories with known dependencies and constraints. |
| How should knowledge be represented? | Typed relational records, graph traversal, optional semantic retrieval. | Compare query accuracy, invalidation cost, storage and retrieval latency. |
| Does adaptive context improve outcomes? | Fixed retrieval, task-aware ranking, progressive disclosure, compaction. | Matched tasks with token cost, missing constraints and success as joint outcomes. |
| When does planning help? | Direct execution, explicit dependency plans, incremental replanning. | Compare simple and complex tasks; inject changed requirements and failed dependencies. |
| What evidence supports completion? | Criterion-linked test records, revision fingerprints, replayable checks. | Seed incorrect changes and stale evidence; measure false acceptance and coverage. |
| How can sessions recover safely? | Durable checkpoints, operation intent/result journal, reconciliation. | Inject failures before and after external effects; measure lost state and duplicate effects. |
| Does retained knowledge improve future work? | Scoped retrieval, validated procedural records, expiration and source invalidation. | Repeated tasks with memory enabled/disabled and deliberately outdated knowledge. |
| Does a shared local service lower marginal cost per session without weakening isolation? (E-SHARED) | Process-per-session versus shared service versus in-process host. | Same simulated trace; N = 1, 10, 50 sessions; total and marginal RSS, CPU, failure isolation. |
| Which store minimizes idle-session memory and recovery time? (E-STORE) | SQLite with WAL versus append-only journal with periodic snapshots; hybrid. | Same simulated trace with N = 1, 10, 50 idle and active sessions; measure RSS, write latency, contention, recovery time after injected crashes. |
| Can a client resume events without gaps or duplicates? (E-RESUME) | Per-session positions with bounded retention; snapshot plus tail. | Disconnect clients during streaming under load; compare received and stored sequences; report gaps explicitly. |
| Do proactive stale-read notifications reduce conflicts versus write-time rejection alone? (E-NOTIFY) | Rejection only; rejection plus bounded notification events. | Overlapping edit scenarios; measure rejected writes, wasted tokens and success. |
| How can concurrent work remain safe? | Optimistic revision checks, isolated worktrees, explicit conflict events. | Controlled overlapping edits, external writes and concurrent load. |
| What improves collaboration? | Explicit approval boundaries, progress events, targeted intervention. | Measure necessary and avoidable interventions, denied effects and task success. |

## 3. Shell intelligence and checkpointing

| Question | Candidate approaches | Discriminating experiment |
|---|---|---|
| Can shell composition reduce overhead without reducing correctness? | Individual tools versus composed Bash operations; structured arguments and bounded output. | Matched multi-file edits, configuration migrations and searches; measure calls, tokens, elapsed time, unintended changes and success. |
| How accurately can effects be predicted? | Shell syntax analysis, command-specific effect descriptions, runtime isolation and observed filesystem changes. | Exercise quoting, expansions, pipelines, substitutions, symlinks, generated commands and unknown executables; measure missed effects and false blocks. |
| What checkpoint granularity is useful? | Per interaction, per consequential operation and adaptive checkpoints; incremental versus full workspace capture. | Measure capture/restore latency, storage growth, lost progress and recovery correctness. |
| How can agent and workspace state remain consistent? | Versioned state manifests, isolated workspaces, reconciliation and explicit recovery boundaries. | Inject crashes and concurrent edits during capture, dispatch and restore. |
| When is replay or branching beneficial? | Recorded-response replay, fresh inference, isolated alternative execution and explicit compensation. | Compare repeated inference cost, task success, duplicate effects and branch isolation. |

Hronika is a reference for agent history, not evidence that arbitrary shell effects can be undone. Its internal algorithms, storage costs and restoration guarantees have not been independently audited here. Bash analysis cannot determine all effects of arbitrary programs; evaluate enforcement separately from prediction. Include negative tests for secret exposure, permission bypass and destructive effects in disposable fixtures. Compare checkpoint-enabled and disabled runs to quantify overhead.

## Native development tooling and systems investigation

The following primary documentation and repositories are research starting points, not newly audited implementations or measured results.

| Area and reference | Mechanism and trade-off | Experiment |
|---|---|---|
| [LSP](https://microsoft.github.io/language-server-protocol/) | JSON-RPC, document versions, capabilities, workspace edits; server startup and indexing can dominate memory and latency. | Compare cold/warm definition and reference queries; reject stale edits; measure server RSS and cancellation. |
| [Tree-sitter](https://tree-sitter.github.io/tree-sitter/) | Incremental concrete syntax trees; syntax does not resolve types or cross-file symbols. | Compare incremental parsing with full parsing and text search on changed files. |
| [SCIP](https://github.com/scip-code/scip), [LSIF](https://lsif.dev/) | Persistent symbol/reference indexes; build cost and revision freshness versus live queries. | Compare index size, lookup recall, update latency and stale-result rate. |
| [ast-grep](https://ast-grep.github.io/), [Semgrep](https://semgrep.dev/) | Structural patterns and static analysis; language and rule coverage vary. | Compare structural edits and findings with textual baselines; measure false matches and regressions. |
| [DAP](https://microsoft.github.io/debug-adapter-protocol/) | Debug sessions, stack frames and variables; process lifecycle and sensitive data exposure. | Reproduce a failing fixture with bounded debug output and explicit permissions. |
| [Git](https://git-scm.com/docs), [go-git](https://github.com/go-git/go-git), [libgit2](https://libgit2.org/) | CLI fidelity versus in-process access and native dependencies; worktrees share repository metadata. | Compare status, diff, history and worktree operations on dirty and large repositories; test conflicts and cancellation. |
| [Go runtime](https://go.dev/doc/diagnostics), [Go memory model](https://go.dev/ref/mem) | Goroutines, bounded queues, synchronization, profiling; goroutines do not guarantee resource isolation. | Profile queue delay, allocation, contention, throughput and cancellation under mixed workloads. |
| [Linux cgroup v2](https://docs.kernel.org/admin-guide/cgroup-v2.html), [Landlock](https://docs.kernel.org/userspace-api/landlock.html) | Resource limits and filesystem access controls; platform support and coverage differ. | Attempt denied writes, process escape and resource exhaustion; fail closed where required controls are unavailable. |
| [Bash](https://www.gnu.org/software/bash/manual/), [ShellCheck](https://www.shellcheck.net/) | Syntax, expansions and static diagnostics; dynamic effects cannot be fully predicted. | Compare composed commands against granular tools with injected failures and prohibited effects. |

### Comparative protocol

Pin competitor revisions (Pi, Jcode, OpenCode), model settings, tool permissions, task corpus and machine configuration. Separate simulated-provider runtime benchmarks from end-to-end model trials. Include cold/warm starts, large repositories, multi-language navigation, dirty Git worktrees, concurrent tasks, cancellation, crashes and recovery. Record p50/p95/p99 latency, peak and idle RSS, CPU time, disk growth, queue depth, throughput, tokens, cost and verified success. Report failures and uncertainty; compare cost and time per successful task. Establish numeric targets after baseline measurement and before confirmatory trials. No comparative superiority is established.

## 4. Evaluation protocol

Use pinned repository fixtures with tasks covering investigation, bug fixes, multi-file changes, refactoring, testing and graphical validation. Establish expected outcomes independently of agent declarations. Record repository revision, task, model/version, provider settings, permissions, hardware, OS, harness revision and repetitions. Separate simulated-provider runtime benchmarks from real-model task evaluations.

Report latency distributions (p50/p95/p99 with sample sizes), CPU time, peak and marginal memory, tokens, cost, task success, evidence validity, recovery outcomes and intervention counts. Report failures and missing observations rather than excluding them silently. Compare against relevant baselines with equivalent capabilities and conditions; disclose differences that cannot be controlled.

Freeze acceptance thresholds and scoring before confirmatory trials. Preserve raw measurements, scripts and environment manifests. Use ablations to distinguish the contribution of the harness from model capability. No empirical superiority or novelty claim is established by this document.

## 5. Design implications

Go is the preferred candidate for the runtime, subject to profiling and compatibility checks. A shared local service, SQLite persistence, typed knowledge records and incremental planning are candidates chosen for a testable initial design, not demonstrated optimizations. DeskDive remains an external computer-use candidate. Research continues throughout implementation and verification.
