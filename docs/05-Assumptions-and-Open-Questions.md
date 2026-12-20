# Assumptions and Open Questions

## 1. Purpose

The PRD defines the problems and the SRS defines required behavior. This document records what is **assumed** rather than known, how each assumption will be tested and what changes if it is false, together with decisions that only the product owner can make. It keeps the Frame activity visible after the first design pass.

Status values: **unconfirmed** (no evidence yet), **partially observed** (documented by a source, not reproduced), **confirmed** (reproduced under recorded conditions), **refuted**. Nothing below is confirmed at the time of writing.

## 2. Hypothesis register

| ID | Hypothesis | Problems / requirements | Status | Test | If false |
|---|---|---|---|---|---|
| H01 | Marginal per-session memory is a binding constraint for the intended users, on their real hardware. | P01, P16, N02 | unconfirmed | User interviews on typical concurrent sessions and machines; measure the process tree of a representative workload. | Weight reliability, verification and checkpointing above memory optimization. |
| H02 | A Go runtime can approach the marginal session memory and start-up latency reported for Jcode. | P01, N01, N02 | partially observed (reported by Jcode, reproducible with its scripts) | Run Jcode's benchmark scripts at a pinned revision, then the same simulated provider trace against 7code slices (Delivery Plan B0, S1, S3). | Keep the shared-service design but rank the memory target below other outcomes, or revisit language and runtime choices. |
| H03 | A shared local service with an embedded mode lowers marginal cost versus process-per-session without hurting isolation. | P01, P09, N02 | unconfirmed | E-SHARED (Research §2): process-per-session baseline versus shared service, total and marginal RSS, failure isolation. | Prefer embedded execution and simpler orchestration. |
| H04 | SQLite in WAL mode meets the durability, contention and idle-memory needs of many sessions. | P06, R19, N04 | unconfirmed | E-STORE (Research §2). | Use an append-only journal with snapshots, or a hybrid. |
| H05 | Task-aware context improves verified success per token compared with fixed retrieval. | P04, R05, R48, N03, N14 | unconfirmed | Matched-task ablations. | Keep simple retrieval and progressive disclosure. |
| H06 | Composed Bash operations reduce calls and tokens without raising unintended effects. | P12, C13, N09 | unconfirmed | Matched multi-file tasks with negative tests. | Prefer granular structured tools. |
| H07 | Typed relational knowledge with provenance is worth its maintenance cost compared with text search plus symbol indexes. | P02, P03, R03, R04 | unconfirmed | Retrieval accuracy and invalidation cost on fixtures with known dependencies. | Defer the knowledge model; rely on discovery and indexes. |
| H08 | Users will rely on checkpoints whose effect coverage is explicit. | P13, C14 | unconfirmed | Fault injection for correctness; usability observation for adoption. | Reduce checkpointing to workspace-only recovery points. |
| H09 | Jcode's protocol is decoupled enough from its client to serve as an oracle for differential testing. | Track B only | unconfirmed | Read the protocol and server crates; drive a scripted session against a Jcode daemon without its terminal client. | Compare through recorded traces and end-state fixtures instead. |
| H10 | Target users prefer an independent harness to contributing to an existing open-source one. | Positioning | unconfirmed | Interviews with prospective users and maintainers. | Reposition 7code as a research testbed rather than a product. |
| H11 | DeskDive's local IPC is stable enough for a native adapter beyond MCP. | C06, R13, R53 | unconfirmed (contrary signal: the version moved from v0.2.0 on an independent site to v0.4.0 in the repository within days; IPC changes not checked) | Track releases and protocol diffs; keep MCP as the surface. | MCP only. |
| H12 | One developer with agent assistance can verify the work this scope produces. | All | unconfirmed | Measure review and verification throughput during B0 and S1. | Reduce scope per slice; raise the bar for evidence before adding capabilities. |

## 3. Decisions awaiting the owner

| ID | Question | Why it matters | Options | Needed before |
|---|---|---|---|---|
| Q-01 | Is a port of Jcode in scope? The PRD states that feature parity with existing harnesses is not a requirement, while the owner has stated a goal of rewriting Jcode in Go. | Changes scope, order and the evidence needed. | (a) No port. (b) Scenario-based parity as an evaluation instrument. (c) Full port tracked as Track B. | Slice S1 |
| Q-02 | Who are the first users and on what hardware? | Sets the meaning of "resource-efficient" and the realistic budgets. | Named interview targets and one reference machine. | B0 |
| Q-03 | Which license will 7code use? | Determines obligations for translated or adapted code (N08). | MIT, Apache-2.0 or other; consistent with reused code. | First publication |
| Q-04 | What durability promise is made? | Defines "acknowledged durable state" (R19, N04) and the fsync policy. | Per-operation, per-turn or time-windowed acknowledgement. | S2 |
| Q-05 | Which authentication modes are supported? | Provider terms limit subscription use by third-party tools. | API keys first; others only after reading provider terms. | S1 |
| Q-06 | Which platforms after Linux, and when? | Isolation mechanisms differ per platform (N07). | Linux only until a named milestone, then macOS, then Windows. | S6 |
| Q-07 | What does opt-in telemetry export, if anything? | N05 requires opt-in; contents must be inspectable. | None, local metrics only, or documented export. | First publication |
| Q-08 | What does "better than Jcode" mean operationally? | Prevents unfalsifiable claims. | Named metrics, baselines and thresholds fixed after B0 and before confirmatory runs. | End of B0 |

## 4. Constraints carried forward

- Licenses and attribution for reused or translated code (N08): Jcode is MIT; DeskDive is MIT OR Apache-2.0.
- Do not reverse-engineer proprietary products; Claude Code is a behavioral reference through public documentation only.
- Comparative claims require pinned revisions, matched conditions and reported uncertainty (Research §4 and its comparative protocol).
- Reported third-party measurements are not 7code results.

## 5. How this document is maintained

Each experiment result updates the status of the hypotheses it touches and links to the raw measurements and environment manifest. A hypothesis moves to **confirmed** or **refuted** only with reproducible evidence. Decisions in section 3 are recorded with date and owner when taken, and the affected requirements or architecture decisions are updated in the same change.
