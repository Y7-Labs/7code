# Product Requirements Document

## 1. Product definition

7code is a resource-efficient coding harness.

The harness provides the environment in which agents access models, project knowledge, development tools and execution state. It supports developers working with agents directly and systems invoking agents programmatically.

## 2. Problem

Model capability alone does not determine the quality of agent-assisted software engineering. The surrounding system determines what information an agent receives, which operations it can perform, how work survives interruptions and how results are evaluated.

| ID | Product problem |
|---|---|
| P01 | Process startup, tool dispatch, indexing, serialization and I/O introduce latency and consume resources independently of model inference. |
| P02 | File access alone does not provide a coherent understanding of project behavior, architecture or domain constraints. |
| P03 | Project knowledge is difficult to represent, maintain and retrieve as software evolves. |
| P04 | Irrelevant, incomplete or stale context degrades decisions and consumes inference resources. |
| P05 | Complex tasks require decomposition, dependency awareness, adaptation and explicit completion criteria. |
| P06 | Interruptions and tool failures can leave progress or external effects uncertain. |
| P07 | Agent declarations do not establish that software changes satisfy requirements. |
| P08 | Useful knowledge and validated procedures may be lost between executions. |
| P09 | Unbounded parallel work causes contention, queue growth, resource exhaustion and conflicting mutations; independent work may be unnecessarily serialized. |
| P10 | Developers need effective supervision without continuous intervention. |
| P11 | Provider and tool differences complicate integration into existing workflows. |
| P12 | Shell operations can be inefficient, imprecise or unsafe when command effects and execution boundaries are poorly understood. |
| P13 | Session history alone cannot restore a coherent agent and workspace state or safely explore alternative approaches. |
| P14 | Text-only navigation misses symbol identity, references, types and language-specific diagnostics, increasing search cost and edit risk. |
| P15 | Treating Git as an opaque shell command obscures repository state, user changes, conflicts and branch ownership. |
| P16 | Background language servers, indexes and concurrent sessions can exceed CPU, memory and storage budgets even when inference is remote. |
| P17 | Cancellation, permission checks and workspace mutations can race; command prediction alone cannot enforce safety. |
| P18 | Slow or noisy tools and event streams can block interactive control and inflate context without improving task success. |

These problems define the product's investigation and evaluation scope; their prevalence and severity across competing products are not assumed.

## 3. Users

- Developers: collaborate with agents on implementation, debugging, refactoring and investigation.
- Maintainers: review changes and assess their compatibility with project constraints.
- Engineering teams and platform engineers: integrate agent execution into automated workflows.
- Agent system developers: extend and integrate the harness through stable interfaces.

## 4. Capabilities

### C01 — Project understanding
Explore source code, documentation, configuration, dependencies, tests, history and runtime observations. Help agents identify relevant behavior, architecture, domain concepts and constraints.

### C02 — Knowledge modeling
Represent acquired knowledge and relationships between components, symbols, domain concepts, requirements and decisions. Preserve provenance and account for changes to the underlying project.

### C03 — Context management
Select and assemble information relevant to the current objective, plan, execution state and model capabilities. Manage context budgets and continuity without silently losing essential constraints.

### C04 — Planning
Translate objectives into actionable steps, identify dependencies and completion criteria, and revise plans when observations, requirements or execution outcomes change. Support direct execution for simple tasks without imposing unnecessary planning overhead.

### C05 — Agent execution
Support interactive and autonomous development tasks through model interactions, controlled tool calls, feedback and execution state. Allow cancellation and recovery from failures.

### C06 — Development tools
Provide code exploration, editing, command execution, testing, debugging and version-control capabilities. Extend these through external tools, browser interaction and computer use.

### C07 — Verification
Evaluate intermediate and final outcomes against requirements and relevant quality criteria, including correctness, security, reliability, performance and maintainability. Expose evidence and distinguish verified, failed and unevaluated results.

### C08 — Memory and knowledge retention
Retain relevant session history, project knowledge, reusable procedures and cross-project experience. Support retrieval, correction, invalidation and controlled reuse.

### C09 — Session management
Maintain persistent, resumable sessions with inspectable progress, configuration and execution history.

### C10 — Concurrent execution
Support multiple sessions and agents with independent state and budgets. Detect conflicting changes and expose coordination events without assuming responsibility for general-purpose distributed orchestration.

### C11 — Human-agent collaboration
Allow developers to communicate objectives, provide corrections, inspect plans and progress, authorize sensitive operations and review outcomes. Maintain human authority over permissions and consequential decisions.

### C12 — Interfaces and extensibility
Provide interactive terminal and programmatic interfaces, interchangeable model providers, external tool integration and contracts for other agentic systems.

### C13 — Shell intelligence
Help agents compose, analyze and execute complex shell operations with precision, resource efficiency and controlled side effects. Expose expected scope, uncertainty, actual results and relevant changes. Bash is the initial shell target; unsupported or unpredictable effects must remain explicit.

### C14 — Checkpointing & recovery
Enable users and agents to create, inspect, restore, branch and replay supported execution states while preserving context, plans, project changes and history. Support recovery without unnecessary repetition. Distinguish reversible, compensable and irreversible effects; never imply that arbitrary external effects can be restored.

### C15 — Native code intelligence

Navigate definitions, references, implementations and symbols; obtain diagnostics and apply supported structural or semantic edits. Integrate language tooling on demand, expose freshness and capability gaps, and fall back to bounded text search when semantic services are unavailable.

### C16 — Native Git integration

Expose repository, index, working tree, history and worktree state as structured capabilities. Preserve user changes, isolate concurrent tasks, inspect and selectively stage changes, and require explicit authorization for destructive or remote operations.

### Cross-cutting product objectives

Reduce time and resources per successfully verified task, not merely tool count. Keep interactive control responsive under load; bound concurrency and background services; preserve correctness and authorization under cancellation, conflicts and recovery. Compare against minimal and feature-rich harnesses using matched models, tasks and environments.

### Adaptive execution and efficiency

The harness must not impose planning, indexing, subagents or verification steps indiscriminately. Simple tasks should admit a lightweight execution path; complex tasks may activate additional capabilities when justified by dependencies, uncertainty, risk or expected benefit. Required safety controls and completion criteria remain applicable on every path. Evaluate useful work per unit of resources rather than feature count or maximum concurrency.

## 5. Product workflows

A developer can request a change in an existing repository, inspect the agent's understanding and plan, authorize operations, observe progress, and receive changes with verification results. The agent may revisit understanding or planning at any point.

A developer can inspect a proposed multi-file shell operation, authorize its scope, preserve recoverable state, execute it and verify the resulting changes. An agent can explore alternative approaches from a checkpoint in isolated workspaces, retaining failed attempts without contaminating the active branch.

An interrupted task can be resumed with its durable state and unresolved effects visible. A maintainer can inspect the exact revision and environment associated with a verification result. An orchestrator can start, observe and cancel concurrent sessions and retrieve structured outcomes.

## 6. Scope and ecosystem

7code owns coding-agent execution and its supporting capabilities. It does not replace an IDE, train foundation models, manage an operating system or provide general-purpose distributed orchestration. Feature parity with existing harnesses is not a product requirement.

| Project | Integration purpose |
|---|---|
| 7prompt | Instruction and context intelligence |
| 7lens | External review and evaluation |
| 7orch | Cross-agent orchestration |
| 7orchbridge | Runtime interoperability |
| YAKACH | Execution observation and analysis |
| DANOS | Agent-oriented execution environments |

TAK Research informs investigation and evaluation. No ecosystem component is a mandatory runtime dependency.

## 7. Success criteria

Evaluate harness latency and resource overhead, task success, context efficiency, plan adaptation, recovery correctness, evidence validity, knowledge reuse, conflict handling and human intervention. Evaluate shell precision, unintended effects, tool-call and token savings, checkpoint overhead, restoration accuracy and branch isolation. Compare against relevant baselines under equivalent conditions. Improvement in one dimension must not conceal regressions in task quality or safety.
