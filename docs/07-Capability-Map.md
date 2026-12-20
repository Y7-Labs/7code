# Capability Map

One-page view of the whole product: what each capability is, which requirements define it and in which slice each requirement is delivered. Generated from the PRD, SRS and Delivery Plan; if they change, regenerate it. Nothing here adds or removes scope.

## Capability to requirements to slices

| Capability | Requirements (slice) |
|---|---|
| **C01** Project understanding | R01 (S5), R02 (S5) |
| **C02** Knowledge modeling | R03 (S5), R04 (S5) |
| **C03** Context management | R05 (S1), R06 (S5), R48 (S5) |
| **C04** Planning | R07 (S4), R08 (S4), R09 (S1), R47 (S1) |
| **C05** Agent execution | R10 (S1), R11 (S1), R45 (S1), R46 (S2), R47 (S1), R51 (S1) |
| **C06** Development tools | R12 (S1), R13 (S1/S9), R53 (S9) |
| **C07** Verification | R14 (S4), R15 (S4), R16 (S4), R53 (S9) |
| **C08** Memory and knowledge retention | R17 (S9), R18 (S9) |
| **C09** Session management | R19 (S2), R20 (S2) |
| **C10** Concurrent execution | R21 (S3), R22 (S3), R43 (S3), R44 (S1), R49 (S3), R52 (S3) |
| **C11** Human-agent collaboration | R23 (S1), R24 (S1) |
| **C12** Interfaces and extensibility | R25 (S1/S3), R26 (S1), R27 (S2), R28 (S2), R50 (S9), R51 (S1) |
| **C13** Shell intelligence | R29 (S6), R30 (S6), R31 (S6) |
| **C14** Checkpointing & recovery | R32 (S7), R33 (S7), R34 (S7), R35 (S7), R36 (S7) |
| **C15** Native code intelligence | R37 (S8), R38 (S8), R39 (S8) |
| **C16** Native Git integration | R40 (S8), R41 (S8), R42 (S8) |

A requirement that names two capabilities appears under both.

## Slice to capabilities

| Slice | Capabilities touched |
|---|---|
| S1 | C03, C04, C05, C06, C10, C11, C12 |
| S2 | C05, C09, C12 |
| S3 | C10, C12 |
| S4 | C04, C07 |
| S5 | C01, C02, C03 |
| S6 | C13 |
| S7 | C14 |
| S8 | C15, C16 |
| S9 | C06, C07, C08, C12 |

Requirements without a slice: none.

## Reading order

1. PRD (problems, capabilities) 2. SRS (requirements, with the capability column above) 3. System Design (lifecycles, invariants) 4. Software Architecture (components, decisions) 5. Research (evidence status, experiments) 6. Assumptions and Open Questions 7. Delivery Plan 8. This map. REVIEW.md records the challenge of the set and the status of each recommendation.
