# ECPI — Next-Generation Agentic Operating System
**Version:** 1.0.0-alpha  
**Codename:** Execution-Controlled Progressive Intelligence (`ECPI`)  
**License:** MIT / Open-Core Reference Architecture  

---

## 1. Executive Summary & Product Vision

**ECPI** is a deterministic, cross-harness **Agentic Operating System** designed to transform probabilistic Large Language Models (LLMs) into reliable, auditable, and self-verifying software engineering systems.

Rather than relying purely on fragile prompt engineering or heavyweight proprietary wrappers, ECPI splits responsibilities cleanly:
* **The LLM is the Probabilistic Brain:** It proposes plans, writes code, and critiques designs.
* **The ECPI Kernel is the Deterministic OS:** It owns the execution state machine, context window budget, sandbox isolation, tool permissions, security firewall, and verifiable stop gates.

### Core Philosophy
1. **Optimize the Context Window; Persist Everything Else:** Never flood the prompt with hundreds of unused rules. Load routing metadata upfront, disclose domain playbooks progressively on demand, and store state, memory, and event logs on disk.
2. **Dual-Layer Guardrails (Psychological + Programmatic):** Pair explicit **Anti-Rationalization Tables** in Markdown skills (stopping LLM excuses before they happen) with **Deterministic Runtime Hooks** (`PreToolUse`, `PostToolUse`, `Stop`) that physically enforce security, formatting, and test gates.
3. **Open Standards First:** Built natively on the canonical `AGENTS.md` + `.agents/skills/` + Model Context Protocol (MCP) stack so a single repository configuration works seamlessly across Claude Code, OpenAI Codex, Cursor, Gemini CLI, OpenCode, Zed, and GitHub Copilot.
4. **Evidence-Based Completion:** No task is marked `DONE` without cryptographic/programmatic receipts—passing test suites, clean LSP diagnostics, or verified sandbox outputs.

---

## 2. Target Users & Ecosystem Scope

| Persona | Primary Need | How ECPI Solves It |
| :--- | :--- | :--- |
| **Solo Senior Engineers** | Fast execution without babysitting AI shortcuts | Automated TDD vertical slices, anti-rationalization gates, and zero-config multi-IDE portability. |
| **Engineering Teams** | Shared standards, security, and repeatable PR quality | Version-controlled `AGENTS.md`, `CONSTRAINTS.md`, parallel PR review panels, and `ECPI-Shield` secret/injection auditing. |
| **Platform & AI Architects** | Deterministic orchestration, cost control, and observability | Single-binary Rust microkernel, hard token/cost circuit breakers, append-only SQLite event logs, and live TUI/Web cockpit. |

---

## 3. System Architecture (7-Layer Stack)

```text
+-----------------------------------------------------------------------------+
| LAYER 7: MULTI-HARNESS & COCKPIT SURFACE                                    |
|  Canonical: AGENTS.md + .agents/skills/ | Adapters: Claude, Cursor, Codex,  |
|  Gemini CLI, OpenCode, Zed, Copilot | Live TUI & Local Telemetry Dashboard  |
+-----------------------------------------------------------------------------+
| LAYER 6: SPECIALIST SUBAGENT ORCHESTRATOR (Parallel & Isolated Contexts)    |
|  Interviewer • Spec-Miner • Architect • TDD-Builder • Doubt-Critic •        |
|  Language Reviewers • Parallel Release Panel (Sec, Perf, A11y, Coverage)    |
+-----------------------------------------------------------------------------+
| LAYER 5: PROGRESSIVE SKILL & DAG PLAYBOOK ENGINE (.agents/skills/)          |
|  YAML Workflow DAGs + SKILL.md (Process, Verification, Anti-Excuse Tables)  |
+-----------------------------------------------------------------------------+
| LAYER 4: SECURITY, POLICY & BUDGET FIREWALL (ECPI-Shield)                   |
|  Prompt/MCP Injection Scanner • Secret Redaction • Capability ACLs •        |
|  Token/Cost Circuit Breakers • Human-in-the-Loop (HITL) Approval Gates      |
+-----------------------------------------------------------------------------+
| LAYER 3: PERSISTENT MEMORY & INSTINCT ENGINE (SQLite + Markdown)            |
|  Append-Only Event Log • Cross-Session Instincts • Architectural ADRs       |
+-----------------------------------------------------------------------------+
| LAYER 2: ISOLATED EXECUTION & TOOL BUS (MCP + LSP + MicroVM/Containers)     |
|  Pinned MCP Gateway • Semantic LSP Code Nav • Ephemeral Sandbox Runners     |
+-----------------------------------------------------------------------------+
| LAYER 1: ECPI DETERMINISTIC MICROKERNEL (Single Static Rust Binary)         |
|  State Machine Controller • Idempotent Tool Receipts • Replay & Loop Guard  |
+-----------------------------------------------------------------------------+
```

---

## 4. Technical Specification by Layer

### Layer 1: Deterministic Microkernel (`ecpi-core` in Rust)
* **State Machine Transitions:**
  `INIT → CONTEXT_PREP → MODEL_TURN → POLICY_GATE → TOOL_EXEC → VERIFY_GATE → CHECKPOINT → DONE`
* **Idempotent Tool Receipts:** Every tool invocation generates a deterministic SHA-256 receipt (`step_id`, `tool_name`, `args_hash`, `exit_code`, `diff_hash`). On crash or rate-limit, ECPI resumes cleanly from the last checkpoint without re-running destructive commands.
* **Stall & Thrash Detector:** Monitors consecutive file edits; if an agent produces 3 consecutive zero-progress diffs or fails the same build error 3 times, the kernel halts the loop and escalates to a fresh-context `root-cause-debugger`.
* **Context Budget Governor:** Tracks real-time token utilization and triggers automatic context compaction or subagent delegation when utilization crosses **80%**.

### Layer 2: Isolated Execution & Semantic Tool Bus
* **Semantic Code Intelligence (LSP Bridge):** Exposes Language Server Protocol primitives (`go_to_definition`, `find_references`, `get_diagnostics`) via MCP so agents navigate codebases with surgical precision instead of burning tokens on raw `grep` dumps.
* **Tiered Sandboxing:**
  * *Tier 0 (Read-Only):* Direct host workspace inspection.
  * *Tier 1 (Workspace-Scoped Write):* Host workspace restricted strictly to project root.
  * *Tier 2 (Ephemeral Sandbox):* Rootless container / microVM isolation for untrusted repositories, package installations, and E2E browser suites.

### Layer 3: Persistent Memory & "Instinct" Engine
* **Append-Only Event Store (`.ecpi/state.db`):** SQLite database recording every prompt, tool receipt, file diff, and verification metric (`State = reduce(events)`), enabling full session replay and cost attribution.
* **Instinct Extraction Pipeline:** At session end, a background reflection pass distills recurring bug patterns, user preferences, and repository quirks into human-readable Markdown rules inside `.ecpi/instincts.md` and `CONSTRAINTS.md`.

### Layer 4: Security & Governance Firewall (`ECPI-Shield`)
* **Supply-Chain & Prompt Injection Audit:** Scans all `SKILL.md` files, `AGENTS.md` instructions, and `mcp.json` configurations for hidden prompt injections, unpinned `@latest` packages, and malicious shell hooks before activation.
* **Hard `PreToolUse` ACLs:**
  * Blocks read/write access to `.env*`, `~/.ssh`, cloud credentials, and lockfile tampering unless explicitly approved.
  * Intercepts high-blast-radius commands (`git push --force`, `rm -rf`, `DROP TABLE`) for mandatory Human-in-the-Loop (HITL) confirmation.
* **Real-Time Secret Redaction:** Scrubs API keys, JWTs, and high-entropy tokens from stdout/stderr streams before they enter the LLM context window or telemetry logs.

### Layer 5: Progressive Skill & Playbook Engine
Every skill in `.agents/skills/<name>/` follows a strict schema:
1. `SKILL.md`: YAML frontmatter (`name`, `description`, `triggers`, `tools_allowed`) + Step-by-step workflow + **Anti-Rationalization Table** + Verification criteria.
2. `references/`: Deep domain checklists (`security.md`, `webperf.md`, `a11y.md`, `definition-of-done.md`) loaded only when requested.
3. `scripts/`: Deterministic validation scripts (linting, schema verification, AST checks).

**Standard SDLC Playbook DAG (`default-sdlc.yaml`):**
```text
[interview-scope] ──► [spec-architect] ──► [task-planner]
                                                  │
      ┌───────────────────────────────────────────┘
      ▼
[tdd-vertical-slice] ◄──► [doubt-critic] (Fresh Context Adversarial Check)
      │
      ▼
[parallel-release-panel] (Code + Security + Perf + A11y + Coverage >= 80%)
      │
      ▼
[ship-and-verify] ──► [instinct-distiller]
```

### Layer 6: Specialist Subagent Orchestrator
Subagents run in isolated context windows with least-privilege tool permissions:
* **Discovery & Design:** `interviewer`, `spec-miner`, `system-architect`
* **Build & Verification:** `tdd-builder`, `build-error-resolver`, `doubt-critic`, `silent-failure-hunter`
* **Release Audit Panel (Parallel Fan-Out):** `code-reviewer`, `security-auditor`, `coverage-auditor`, `perf-a11y-auditor`

### Layer 7: Multi-Harness Compiler & Telemetry Cockpit
* **Single Source of Truth Compiler (`ecpi sync`):** Compiles `AGENTS.md`, `CONSTRAINTS.md`, and `.agents/skills/` into native configurations for Claude Code (`.claude/`), Cursor (`.cursor/`), OpenAI Codex (`.codex/`), Gemini CLI (`.gemini/`), OpenCode (`.opencode/`), and Zed (`.zed/`).
* **Live TUI Cockpit (`ecpi top`):** Terminal dashboard displaying active state-machine phase, subagent tree, context window meter, token cost, and live HITL approval queue.

---

## 5. Canonical Repository Structure

```text
ecpi/
├── AGENTS.md                        # Canonical root constitution (AAIF standard)
├── CONSTRAINTS.md                   # Hard project invariants, budgets & boundaries
├── ecpi.toml                        # Kernel runtime, model routing & sandbox config
├── crates/                          # Rust Microkernel Workspace
│   ├── ecpi-cli/                    # CLI entrypoint (`ecpi init`, `sync`, `run`, `top`, `shield`)
│   ├── ecpi-kernel/                 # Deterministic state machine, receipts & loop guard
│   ├── ecpi-shield/                 # Prompt injection, MCP audit & secret redaction engine
│   ├── ecpi-memory/                 # SQLite event store & instinct distiller
│   └── ecpi-adapters/               # Multi-harness & multi-LLM provider compilers
├── .agents/
│   ├── skills/                      # Progressive-disclosure SKILL.md playbooks
│   │   ├── interview-scope/
│   │   ├── spec-driven-dev/
│   │   ├── tdd-vertical-slice/
│   │   ├── doubt-driven-review/
│   │   └── release-gate/
│   └── subagents/                   # Isolated specialist personas & tool ACLs
├── playbooks/                       # Deterministic YAML workflow DAGs
├── hooks/                           # PreToolUse, PostToolUse & Stop verification scripts
├── mcp/                             # Pinned, audited MCP server definitions
└── evals/                           # 3-tier benchmark suite (routing, execution, trace)
```

---

## 6. Phased Engineering Roadmap

* **Phase 1 — Foundation & Canonical Spec (Weeks 1–2):** Ship `AGENTS.md`, `CONSTRAINTS.md`, the core SDLC `.agents/skills/` pack, and `ecpi sync` multi-harness compiler.
* **Phase 2 — Hook Runtime & `ECPI-Shield` (Weeks 3–4):** Implement deterministic `PreToolUse`/`PostToolUse`/`Stop` hooks, secret redaction, and the MCP/skill security scanner.
* **Phase 3 — Rust Microkernel & Event Store (Weeks 5–7):** Build `ecpi-kernel` state machine, SQLite append-only event log, idempotent tool receipts, and the 80% context budget governor.
* **Phase 4 — Parallel Orchestration, Sandboxes & TUI (Weeks 8–10):** Add parallel release-panel fan-out, ephemeral container sandboxing, `ecpi top` live TUI dashboard, and automated 3-tier skill evals.
