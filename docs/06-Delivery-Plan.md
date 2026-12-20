# Delivery Plan

## 1. Status and purpose

The SRS describes required behavior for the whole product and deliberately states no sequence. This plan orders the work so that each increment is small enough to verify, builds on evidence from the previous one and keeps the default execution path light. It is an intention, not evidence: no slice is complete until its exit evidence exists and is reported as passed, failed or not evaluated.

## 2. Principles

1. **Measure before optimizing.** Nothing is claimed about performance until the baseline B0 exists and thresholds are fixed (Q-08).
2. **Reliability before intelligence.** Durability, cancellation, authorization and concurrency come before knowledge modeling, memory and checkpointing, because the later capabilities depend on them.
3. **Enforcement before autonomy.** Execution boundaries (R30, slice S6) exist before any mode that runs commands without per-operation approval. Until S6, commands run only with per-operation approval (R13, R24), and no unattended mode is offered.
4. **One slice, one verifiable outcome.** Each slice names requirements, a fixture scenario and exit evidence.
5. **Optional capabilities are activated per task, and their overhead is measured.** Planning, indexing, language services and knowledge modeling follow R47 to R49 and N14. This plan orders the work; it removes nothing from scope.
6. **Update the register.** Each slice updates the hypotheses in `05-Assumptions-and-Open-Questions.md` that it touches.

## 3. Baseline B0 (before S1)

| Step | Output |
|---|---|
| Pin revisions of Jcode, Pi, OpenCode and DeskDive; record hardware, OS, toolchains and provider settings | Environment manifest |
| Build Jcode and run its published scripts (headless memory, start-up, swarm, resume, reload storm, memory regression gate) | Raw measurements and a reproducibility note, including failures |
| Define the simulated-provider trace format and a pinned fixture repository set | Trace tool and fixtures |
| Write down the comparison method, metrics and uncertainty reporting; fix numeric thresholds only after seeing the baseline (Q-08) | Frozen evaluation protocol |
| Estimate verification capacity: time to review and verify one slice (H12) | Capacity note that sizes later slices |

Exit evidence: manifest, raw data and protocol committed. Reported third-party numbers are not substituted for measured ones.

## 4. Slices

| Slice | Scope | Requirements | Exit evidence |
|---|---|---|---|
| **S1 Walking skeleton** | Runtime API with versioned commands and events, one provider adapter, session controller, native tools (search, read, edit, patch, command; commands only with per-operation approval until S6), permission enforcement outside the model, cancellation, bounded queues, headless client, mandatory-instruction context assembly. Default path stays direct, with no planning requirement. | R05, R09, R10, R11, R12, R13 (native tools), R23, R24, R25 (headless), R26, R44, R45, R47, R51 | A fixture task completes headlessly; forged approvals fail; cancellation works during large output; a reconnecting client resumes events without gaps; start-up and memory measured against B0. |
| **S2 Durability** | Persistent sessions, operation intent and outcome records, reconciliation of uncertain operations, second provider, credential handling, standalone operation, store experiment E-STORE. | R19, R20, R27, R28, R46, N04, N15 | Crash injection before and after external effects: no repeated uncertain non-idempotent operation, durable state recovered, store choice recorded with measurements. |
| **S3 Concurrency and supervision** | Multiple sessions with separate state and budgets, stale-read detection, resource admission including child processes, backpressure, interactive terminal client, optional file-change notifications. | R21, R22, R25 (interactive), R43, R49, R52, N02, N13 | N = 1, 10, 50 session sweep with marginal memory and queue-delay curves; overlapping-edit scenarios reject stale writes; control latency under saturation. |
| **S4 Planning and verification** | Versioned plans with dependencies and revision history, criterion-linked evidence with passed, failed, not evaluated and stale states, replayable checks. | R07, R08, R14, R15, R16 | Changed-requirement and failed-dependency scenarios; seeded incorrect changes and stale evidence measure false acceptance (Research §2). |
| **S5 Project understanding and context** | Project identity, discovery with provenance, knowledge records with staleness, context assembly and compaction that keep mandatory constraints. | R01, R02, R03, R04, R06, R48, N03 | Context ablations on matched tasks; knowledge invalidation on changed sources; H05 and H07 updated from results. |
| **S6 Shell intelligence and isolation** | Bash analysis as advisory, enforced boundaries on Linux, fail-closed when enforcement is unavailable, observed effects and partial-failure reporting. | R29, R30, R31, N09 | Negative tests for out-of-scope writes, network access, secret exposure and permission bypass in disposable fixtures; composed versus granular tool comparison. |
| **S7 Checkpointing and recovery** | State manifests, workspace adapter, restore with version checks, branches, recorded-response replay versus fresh execution, retention. | R32, R33, R34, R35, R36, N10 | Crash and concurrent-edit injection during capture and restore; branch isolation; no automatic replay of uncertain effects. |
| **S8 Native tooling** | On-demand language services with budgets and freshness, structured Git state, isolated task worktrees, validated workspace edits. | R37, R38, R39, R40, R41, R42, N11, N12 | Multi-language cold and warm fixtures with child-process RSS; dirty-repository fixtures verify preservation of user changes. |
| **S9 Memory, extensions, integrations** | Scoped memory with validation, bounded extensions, MCP adapter behind authorization, DeskDive adapter over MCP with its confirmations untouched. | R17, R18, R50, R53, R13 (external tools) | Scope-leak and invalidation tests; slow and failing extension injection; destructive external action cannot be approved by the harness. |

Cross-cutting from S1 on: N01, N05, N06, N07, N08, N14, N15. Measurements for N01 to N03 and N14 are repeated at the end of every slice and compared with B0 and with the previous slice, so a regression in cost or quality is visible when it appears.

## 5. Requirement coverage

Every functional requirement is assigned to exactly one primary slice above, except where a requirement is split (R13 native tools in S1, external tools in S9; R25 headless in S1, interactive in S3). A coverage check is run whenever the SRS changes; a requirement without a slice is reported as unassigned.

## 6. Track B: Jcode parity (conditional on Q-01)

The PRD does not require parity. If the owner chooses scenario parity (Q-01 b) or a full port (Q-01 c), the following track runs alongside the slices and uses the same evidence rules.

| Step | Output |
|---|---|
| B1 Inventory | Pin the Jcode revision; recount crates and lines; build the crate dependency layers; classify crates as kernel, tooling, interface or peripheral. |
| B2 Parity corpus | Derive behavioral scenarios from Jcode's tests, scripts and documented behavior; record for each scenario the expected observable outcome. |
| B3 Differential harness | Drive Jcode and 7code with the same simulated provider traces and compare event streams and end states (depends on H09; otherwise compare recorded traces and fixtures). |
| B4 Parity statements | For each ported unit, state what is guaranteed, what is explicitly not evaluated and where behavior intentionally differs, so confidence follows the quality and coverage of evidence rather than the volume of code produced. |
| B5 Order | Port by dependency layer from foundations upward, but only when the slice that needs the behavior is under way; the terminal interface comes last. |

Rules for translated code: keep the original copyright notice (N08); port tests before implementation; a unit is not reported as at parity until its scenarios pass in the differential harness; peripheral features (voice, ambient, mobile, productivity integrations) are labeled out of scope unless Q-01 (c) is chosen.

## 7. Working method for each slice

Frame the slice (expected outcome, assumptions touched), design only what the slice needs, build in small reversible increments linked to requirement IDs, then verify against the exit evidence with passed, failed and not evaluated reported separately. Decisions that are costly to reverse (storage format, protocol shape, isolation mechanism) get a recorded alternative comparison before they are locked.

## 8. Risks

| Risk | Effect | Response |
|---|---|---|
| Verification capacity of a single developer limits throughput (H12) | Unverified code accumulates | Size slices from the B0 capacity note; stop adding scope when evidence lags |
| Memory target missed by the runtime | A headline goal fails | E-SHARED and E-STORE early; allow the claim to change instead of tuning the test |
| Comparisons contaminated by provider, prompt or tool differences | Misleading conclusions | Pinned configurations; simulated-provider runtime benchmarks separated from model trials |
| Breadth of sixteen capabilities for one developer | Late first usable release | Slice order above; every requirement keeps its place, only the order is fixed; first usable release after S4 |
| Unstable external interfaces (DeskDive IPC, provider APIs) | Broken adapters | Version pins; MCP and contract tests as the integration surface |
| Treating generated code volume as progress | False confidence | Evidence gates and parity statements per unit |

## 9. Review points

Re-read this plan at the end of B0 and of every slice. Update the order if evidence changes it, record the reason, and keep a short history of changes so earlier decisions remain inspectable.
