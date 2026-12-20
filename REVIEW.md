# Review of the 7code documentation set

**Position.** The uploaded set is the authority and its scope is unchanged: 18 problems, 16 capabilities, requirements R01 to R50 and non-functional requirements N01 to N14, all with their original identifiers. Nothing was demoted, merged or removed. This review separates what was **applied** (it removes nothing) from what is only **recommended** (it would change scope or wording and is your decision).

## 1. Applied

| Change | Where | Effect on scope |
|---|---|---|
| DeskDive reference points to the official repository (`lymvista/DeskDive`); deskdive.org is an independent site that lagged it (v0.2.0 there, v0.4.0 in the repository on 2026-12-19) | Research | none |
| "No external review" replaced by an accurate statement, plus §1.1 with pinned revisions of Jcode, DeskDive and 7SWE-TF and the observed Jcode benchmark scripts | Research | none |
| Non-functional table repaired (N11 to N14 were split by prose) | SRS | none |
| Additive requirements: R51 (resume events from a position), R52 (optional change notifications, never replacing R22), R53 (harness never approves an external tool's own confirmation), N15 (no plaintext credentials in durable state) | SRS, Design, Architecture | adds four; **you can drop them** |
| Experiments E-STORE, E-RESUME, E-NOTIFY | Research | adds three; optional |
| Assumptions and Open Questions: 12 hypotheses with tests, 8 decisions that are yours | new doc 05 | none |
| Delivery Plan: baseline B0, slices S1 to S9, every requirement assigned to a slice (checked by script), conditional Jcode parity track | new doc 06 | **order only**; nothing excluded |
| Capability Map: capability to requirements to slices on one page, generated from the documents | new doc 07 | none |

## 2. Recommended, not applied

Each of these is a call for you. They are listed with the cost of not doing them.

| # | Recommendation | Why | If ignored |
|---|---|---|---|
| 1 | State the north star in the PRD's opening: resources per **verified** task, with no regression in quality or safety. It exists today as a cross-cutting note. | It ties cost to quality and gives every ablation a common score. | Ablations are judged on different axes. |
| 2 | Split the bundled requirements into atomic ones: R13, R19, R20, R24, R32, R33 each bundle three or more behaviors. | A bundled requirement cannot be marked passed or failed. | Evidence reports will show partial passes that cannot be attributed. |
| 3 | Give every acceptance test an explicit pass/fail oracle where it currently describes a scenario. | Verification must be reproducible. | Two reviewers can disagree on the same result. |
| 4 | Decide the default host: shared service, with the in-process host as a thin wrapper over the same API and one contract test suite. | Two hosts without a primary double the test matrix silently. | Both get half-tested. |
| 5 | Keep all sixteen capabilities in scope and use N14 (overhead and benefit measured per optional capability) as the **release criterion** per capability. | Scope stays whole; the evidence still decides what ships enabled. | Nothing breaks; this is a way to reconcile the "resource-efficient" headline with the breadth. |
| 6 | Decide whether a Jcode port is in scope (Q-01). The PRD says parity is not required; you have said you want a full rewrite in Go. | One option is about a thousand times larger than the other. | The plan keeps Track B open and conditional. |
| 7 | Define or remove "TAK Research" (cited once in the PRD without a definition). | An undefined source weakens an evidence-first set. | A reader cannot trace it. |
| 8 | Merge overlapping problems (P01, P16, P18 on overhead; P02, P03, P04, P14 on knowledge and context) only if you want a shorter list. | Reduces repetition. | None technically; they stay distinct as written. |

## 3. Corrections after self-review (v1.1.1)

- SRS pointed to a CHANGELOG that no longer exists; now points to this review.
- Research said DeskDive's IPC "changed" between versions; only the version number was observed to move, so the claim is reworded.
- Hypothesis H11 was marked refuted on thin evidence; now unconfirmed with the contrary signal noted.
- E-SHARED was cited but not defined in Research; defined.
- S1 included command execution while enforcement arrives in S6; S1 to S5 now run commands only with per-operation approval and offer no unattended mode.

## 4. What is strong and untouched

Four evidence states with history retained; operation lifecycle with uncertain effects and no automatic replay; enforcement separate from command analysis; authorization outside the model; no numbers before a baseline; joint cost and quality reporting; Claude Code as a behavioral reference through public interfaces only.

## 5. Not verified

Hronika and its claims; the Claude Code links copied from the original; every third-party benchmark figure (reported, none reproduced); Jcode size counts are local counts at one revision.
