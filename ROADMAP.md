# ECPI Engineering Roadmap

## Strategic Vision & Release Overview

**ECPI (Execution-Controlled Progressive Intelligence)** is a next-generation Agentic Operating System engineered to transform probabilistic AI coding assistants into disciplined, self-verifying, and deterministic software engineering systems. By fusing the deterministic runtime control, programmatic hooks, and persistent memory of **affaan-m/ECC** with the zero-bloat progressive context disclosure, anti-rationalization discipline, and universal Markdown portability of **addyosmani/agent-skills**, ECPI establishes an open, vendor-agnostic standard aligned with the **Agentic AI Foundation (AAIF)** governance guidelines.

The ECPI engineering lifecycle follows a strict 7-state deterministic machine transition model:

```text
[CREATED] ──> [CONTEXT_PREP] ──> [MODEL_TURN] ──> [POLICY_GATE] ──> [EXEC] ──> [VERIFY] ──> [COMMIT]
```

This roadmap outlines the phased execution path from initial specification and skill playbooks to a single-binary Rust microkernel, isolated subagent orchestrator, Firecracker/gVisor tool bus sandboxing, and live telemetry cockpit.

---

## 4-Phase System Development Matrix

| Release Phase | Scope & Objective | Core Architectural Focus | Key Verification Gate |
| :--- | :--- | :--- | :--- |
| **Phase 1: v0.1.0-alpha** | **Portable Spec & Skill Core** | Canonical `AGENTS.md`, `CONSTRAINTS.md`, `.agents/skills/`, and cross-harness sync shims. | 100% zero-dependency compatibility across 6 AI development environments. |
| **Phase 2: v0.2.0-beta** | **Hook Bus & Verification Firewall** | Dual-layer guardrails, `PreToolUse` secret/path filters, `PostToolUse` linters/tests, and `Stop` gates. | Automated blockage of unverified commits and secret leaks. |
| **Phase 3: v0.3.0** | **Rust Microkernel & Persistent Memory** | Static Rust binary (`ecpi-kernel`), async SQLite event log (`tokio-rusqlite`), budget caps, and ECPI-Shield. | Idempotent time-travel session replay & $2.50 USD cost circuit breaker enforcement. |
| **Phase 4: v1.0.0 GA** | **Parallel Subagents, Sandboxes & TUI** | Isolated subagent orchestrator, Firecracker microVM / gVisor sandbox integration, and TUI telemetry cockpit. | Tier 1–3 evaluation benchmark passing rates >=95%. |

---

## Phase 1: Portable Spec, Skill & Governance Core (v0.1.0-alpha)

### Objective
Establish the foundational AAIF open standards, root governance constitutions, and initial high-impact `.agents/skills/` playbooks. Phase 1 operates with zero binary dependencies, ensuring immediate portability across Claude Code, OpenAI Codex, Cursor, Gemini CLI, OpenCode, and Zed.

### Core Milestones & Deliverables

#### Milestone 1.1: Root Repository Constitutions & Manifests
*   **Deliverable 1.1.1**: Deploy `AGENTS.md` as the universal root constitution defining soft/hard guardrails, subagent delegation rules, and TDD development loops.
*   **Deliverable 1.1.2**: Establish `CONSTRAINTS.md` enforcing hard system boundaries: minimum 80% test coverage, $2.50 USD budget caps, 20% reserved context window, and zero hardcoded secrets.
*   **Deliverable 1.1.3**: Publish `SOUL.md` codifying ECPI's Staff-level systems architect persona, anti-sycophancy stance, and evidence-based completion requirements.
*   **Deliverable 1.1.4**: Define workspace root manifests: `ecpi.toml` (kernel runtime config), `Cargo.toml` (Rust workspace manifest), and `mcp.json` (pinned Model Context Protocol server bindings).

#### Milestone 1.2: First-Party Progressive Skill Playbook Catalog
*   **Deliverable 1.2.1**: Author core workflow playbooks in `.agents/skills/<name>/SKILL.md`:
    *   `interview-scope`: Structured one-question-at-a-time requirements clarification.
    *   `spec-driven-dev`: Formal PRD and structural specification authoring.
    *   `tdd-vertical-slice`: Red-Green-Refactor test-driven vertical slice development.
    *   `doubt-driven-review`: Adversarial fresh-context verification of non-trivial decisions.
    *   `release-gate`: Definition-of-done launch readiness checklists.
*   **Deliverable 1.2.2**: Integrate explicit **Anti-Rationalization Tables** within every `SKILL.md` to block common AI excuses (e.g., *"tests can be added later"* or *"this change is too trivial to verify"*).

#### Milestone 1.3: Multi-Harness Sync Engine (`ecpi sync`)
*   **Deliverable 1.3.1**: Build initial TypeScript/Shell compilation script that auto-generates lightweight shims (`CLAUDE.md`, `.cursor/skills/`, `.gemini/`, `.opencode/`) referencing canonical root `AGENTS.md`.

---

## Phase 2: Programmatic Hook Bus & Verification Firewall (v0.2.0-beta)

### Objective
Layer hard programmatic guardrails over soft prose instructions. Implement event-driven lifecycle hooks (`PreToolUse`, `PostToolUse`, `Stop`, `SessionStart`) to intercept file mutations, redact credentials, enforce type-safety, and block unverified task completion.

### Core Milestones & Deliverables

#### Milestone 2.1: Lifecycle Event Bus Implementation
*   **Deliverable 2.1.1**: Construct POSIX/Node.js hook execution harness intercepting AI tool call triggers.
*   **Deliverable 2.1.2**: Standardize input/output JSON event schemas passed across hook boundaries.

#### Milestone 2.2: Security & Path Isolation Guardrails (`PreToolUse`)
*   **Deliverable 2.2.1**: Enforce file system ACLs blocking unapproved reads or writes to protected paths (`.env`, `.git/`, credential stores).
*   **Deliverable 2.2.2**: Implement real-time secret redaction engine sanitizing API keys, tokens, and passphrases from agent logs and prompts.
*   **Deliverable 2.2.3**: Intercept dangerous shell commands (`rm -rf`, force-push, unpinned curl-pipe-bash executions), escalating to human approval gates.

#### Milestone 2.3: Automated Post-Execution Verification (`PostToolUse`)
*   **Deliverable 2.3.1**: Trigger immediate AST/LSP syntax checking, language-specific linters (`clippy`, `eslint`), and type-checkers on modified files.
*   **Deliverable 2.3.2**: Execute targeted unit test suites immediately following code edits, feeding failures directly back into the context window.

#### Milestone 2.4: Evidence-Based Stop Gate (`Stop`)
*   **Deliverable 2.4.1**: Implement hard `Stop` hook blocking session conclusion unless passing test receipts, linter logs, and build outputs are present in state.

---

## Phase 3: Rust Microkernel State Machine & Persistent Memory Engine (v0.3.0)

### Objective
Replace script-based execution logic with a single, zero-dependency static Rust binary (`ecpi-kernel`). Implement an asynchronous SQLite event store (`tokio-rusqlite`), real-time token/cost circuit breakers, continuous instinct extraction, and the `ECPI-Shield` security firewall.

### Core Milestones & Deliverables

#### Milestone 3.1: Deterministic Microkernel Runtime (`crates/ecpi-kernel`)
*   **Deliverable 3.1.1**: Architect core Tokio async state machine enforcing deterministic state transitions (`CREATED` → `CONTEXT_PREP` → `MODEL_TURN` → `POLICY_GATE` → `EXEC` → `VERIFY` → `COMMIT`).
*   **Deliverable 3.1.2**: Implement loop and stall detection algorithms that catch infinite refactoring loops or identical file diffs, forcing preemption to a fresh-context critic.

#### Milestone 3.2: Asynchronous Event Store & Memory Engine (`crates/ecpi-memory`)
*   **Deliverable 3.2.1**: Embed `tokio-rusqlite` database engine to maintain an append-only event log of every turn, tool call, diff, and verification receipt.
*   **Deliverable 3.2.2**: Implement state-reduction engine (`State = reduce(events)`) enabling full session time-travel replay and crash recovery.
*   **Deliverable 3.2.3**: Deploy background session analyzer extracting recurring project conventions and bug fixes into `INSTINCTS.md`.

#### Milestone 3.3: Budget Accounting & Circuit Breakers
*   **Deliverable 3.3.1**: Track token burn and estimated cost per step in real time across model calls.
*   **Deliverable 3.3.2**: Enforce hard circuit breakers halting session execution upon reaching $2.50 USD or 500,000 cumulative tokens without user override.

#### Milestone 3.4: Security Firewall (`crates/ecpi-shield`)
*   **Deliverable 3.4.1**: Build pre-flight scanner auditing prompt files (`AGENTS.md`) and `.agents/skills/` for hidden prompt injection attacks.
*   **Deliverable 3.4.2**: Audit `mcp.json` configurations for overly permissive tool scopes and unpinned package versions.

---

## Phase 4: Parallel Subagent Orchestration, MicroVM Sandboxing & Telemetry Cockpit (v1.0.0 GA)

### Objective
Scale ECPI into an enterprise-ready Agentic Operating System. Support parallel subagent execution, hardware-isolated Firecracker microVMs and userspace gVisor sandboxes for untrusted code execution, a live TUI cockpit, and formal 3-tier benchmark evaluation suites.

### Core Milestones & Deliverables

#### Milestone 4.1: Specialist Subagent Orchestrator Layer (`Layer 6`)
*   **Deliverable 4.1.1**: Build parallel orchestrator managing isolated worker personas (`architect`, `spec-miner`, `tdd-builder`, `doubt-critic`, `security-auditor`, `release-panel`).
*   **Deliverable 4.1.2**: Enforce granular per-subagent tool ACLs and restricted context windows to prevent token waste.

#### Milestone 4.2: Isolated Execution & Tool Bus (`Layer 2`)
*   **Deliverable 4.2.1**: Integrate pluggable sandboxing backend supporting **Firecracker MicroVMs** (hardware KVM isolation for untrusted tenant code execution).
*   **Deliverable 4.2.2**: Support **gVisor (Sentry userspace kernel)** for rapid, low-latency containerized execution.
*   **Deliverable 4.2.3**: Implement egress network filtering and secret-swapping proxies outside the sandbox boundary.

#### Milestone 4.3: Telemetry Cockpit & Dashboard (`Layer 7`)
*   **Deliverable 4.3.1**: Build `ecpi-tui` terminal cockpit rendering real-time state machine transitions, active subagents, context usage %, cost metrics, and interactive approval gates.
*   **Deliverable 4.3.2**: Expose local HTTP/WebSocket telemetry daemon for web-based dashboard visualization.

#### Milestone 4.4: 3-Tier Evaluation & Benchmark Suite (`evals/`)
*   **Deliverable 4.4.1**: Implement **Tier 1 (Trigger Routing Accuracy)** benchmark testing skill selection precision across ambiguous user prompts.
*   **Deliverable 4.4.2**: Implement **Tier 2 (Anti-Rationalization Compliance)** benchmark testing agent adherence to process discipline when tempted by excuses.
*   **Deliverable 4.4.3**: Implement **Tier 3 (End-to-End Sandbox Verification)** benchmark measuring task resolution rates, diff correctness, and build verification under isolated execution.

---

## Release Schedule & Milestone Timeline

The following timeline details the targeted delivery schedule, crate milestones, and release gates leading to the v1.0.0 General Availability release.

```text
2026-Q4                       2026-Q4                       2026-Q4                       2026-Q4
[ Phase 1: v0.1.0-alpha ] ──> [ Phase 2: v0.2.0-beta ]  ──> [ Phase 3: v0.3.0 ]       ──> [ Phase 4: v1.0.0 GA ]
 Portable Spec & Skills        Hook Bus & Firewall           Rust Kernel & SQLite Memory   Subagents, MicroVMs & TUI
```

| Version Tag | Targeted Quarter | Primary Focus Crates / Modules | Key Metric / Verification Gate |
| :--- | :--- | :--- | :--- |
| **v0.1.0-alpha** | **2026 Q4** | `AGENTS.md`, `.agents/skills/`, `ecpi.toml` | Zero-dependency execution on 6 major AI harnesses. |
| **v0.2.0-beta** | **2026 Q4** | `hooks/`, `PreToolUse`, `PostToolUse`, `Stop` | 100% interception of dangerous commands & zero unverified commits. |
| **v0.3.0** | **2026 Q4** | `ecpi-kernel`, `ecpi-memory`, `ecpi-shield` | Zero state corruption across simulated crash recovery & hard budget caps. |
| **v1.0.0 GA** | **2026 Q4** | `ecpi-orchestrator`, `ecpi-sandbox`, `ecpi-tui` | >=95% pass rate on 3-tier benchmark evaluation suite. |

---

## Risk Governance & System Invariants

1.  **Context Window Safety Reserve**: The microkernel strictly reserves the final 20% of the LLM context window. If reasoning space drops below 20%, the system forces progressive context summarization or subagent preemption.
2.  **Zero Unverified Commits**: No task can transition to `COMMIT` state without verifiable execution logs, clean linter outputs, and passing unit test receipts.
3.  **Strict Capability ACLs**: Untrusted subagent execution must occur inside Firecracker or gVisor sandboxes with outbound network egress restrictions and secret redaction enabled by default.
