# 7code

**A high-performance, resource-efficient coding harness.**

7code brings project understanding, knowledge modeling, context management, planning, shell intelligence, execution, checkpointing, verification and memory into a single, fast and lightweight development environment. It supports interactive and programmatic workflows, concurrent sessions and integration with external development tools.

**Performance is a primary goal, not a footnote.** Low start-up latency, low total and marginal memory per concurrent session, responsive control under load, bounded overhead from indexing and services, and low time and resources per verified task. The aim is to match or beat the best open-source harnesses on these measures, with Jcode as the primary reference. Claims are made only from measurements taken under the protocol in the Research document.

7code is a Y7 Labs product that runs independently and integrates with the broader ecosystem.

## Core capabilities

- **Native code and Git tooling:** semantic navigation, structural edits, diagnostics, repository awareness and isolated changes.
- **Runtime:** bounded concurrency, resource budgets, responsive interfaces and durable execution.
- **Shell Intelligence:** compose and execute precise shell operations with explicit permissions, impact checks and observable effects. Bash is the initial target.
- **Checkpointing & Recovery:** navigate, restore, branch and replay supported execution states, preserving history and distinguishing recoverable changes from external effects.

## Documentation

| Document | Purpose |
|---|---|
| [Research](docs/00-Research.md) | Technical evidence, alternatives and evaluation methods |
| [Product Requirements](docs/01-PRD.md) | Product purpose, users, capabilities and scope |
| [Software Requirements](docs/02-SRS.md) | Required behavior, constraints and acceptance criteria |
| [System Design](docs/03-System-Design.md) | Domain model, responsibilities, workflows and invariants |
| [Software Architecture](docs/04-Software-Architecture.md) | Implementation structure, interfaces and technical decisions |
| [Assumptions and Open Questions](docs/05-Assumptions-and-Open-Questions.md) | Hypothesis register, tests and decisions awaiting the owner |
| [Delivery Plan](docs/06-Delivery-Plan.md) | Baseline, ordered slices, requirement coverage and exit evidence |
| [Capability Map](docs/07-Capability-Map.md) | One page: capability to requirements to slices |
| [Review](REVIEW.md) | Challenge of the set, what was changed, what is only recommended |

The documentation describes the product and its design, not an implemented release. Performance and reliability claims require experimental evidence.

## Design principle

Keep the default execution path lightweight. Activate additional capabilities when they improve task outcomes or are required for safety and correctness. Measure their benefit against their cost. Claude Code is a behavioral reference alongside the open-source and other research references documented in `docs/00-Research.md`.
