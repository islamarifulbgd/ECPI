# ECPI — Execution-Controlled Progressive Intelligence

> **Deterministic Microkernel. Progressive Skills. Universal Agentic Operating System.**

**ECPI** is an open-source, cross-harness **Agentic Operating System** that transforms probabilistic LLMs into reliable, auditable, and self-verifying software engineering engines.

Instead of relying purely on fragile prompt instructions or vendor-locked wrappers, ECPI cleanly separates the **Probabilistic Brain** (the LLM) from the **Deterministic OS Kernel** (a single static Rust binary that owns state transitions, context budgets, sandboxing, security policies, and verifiable completion gates).

```text
  [User / CI]
       │
       ▼
┌─────────────────────────────────────────────────────────────┐
│  ECPI KERNEL (Rust Deterministic State Machine)             │
│  INIT ─► CONTEXT ─► MODEL ─► SHIELD ─► EXEC ─► VERIFY ─► OK │
└──────┬──────────────────────────┬───────────────────────────┘
       │                          │
       ▼                          ▼
┌─────────────────────┐   ┌───────────────────────────────────┐
│ .agents/skills/     │   │ ECPI-Shield & Memory (.ecpi/)     │
│ • Progressive Load  │   │ • Secret & Prompt-Injection Audit │
│ • Anti-Excuse Gates │   │ • SQLite Append-Only Event Store  │
│ • Parallel Subagents│   │ • Cross-Session Instincts         │
└─────────────────────┘   └───────────────────────────────────┘
```

---

## Key Capabilities

* **Deterministic Rust Microkernel (`ecpi-kernel`):** Checkpoints every execution step in SQLite with idempotent SHA-256 tool receipts, stall/thrash loop detection, and an **80% context window circuit breaker**.
* **Progressive Skill & Playbook Engine (`.agents/skills/`):** Loads lightweight metadata upfront and discloses full `SKILL.md` playbooks and checklists on demand—complete with **Anti-Rationalization Tables** that block common LLM shortcuts.
* **`ECPI-Shield` Security Firewall:** Pre-scans third-party skills, MCP servers, and prompts for injection attacks, blocks access to `.env` or credential files, and redacts secrets from stdout/stderr before they enter the model's context.
* **Parallel Subagent Orchestration:** Spawns isolated subagents (`interviewer`, `architect`, `tdd-builder`, `doubt-critic`, and a parallel `release-gate` panel) with least-privilege tool ACLs.
* **Universal Multi-Harness Portability (`ecpi sync`):** Compiles a single canonical source of truth (`AGENTS.md` + `CONSTRAINTS.md` + `.agents/skills/`) into native configs for **Claude Code**, **OpenAI Codex**, **Cursor**, **Gemini CLI**, **OpenCode**, **Zed**, and **GitHub Copilot**.

---

## Quickstart

### 1. Install the ECPI Binary
```bash
cargo install --path crates/ecpi-cli
```

### 2. Initialize & Sync Your Workspace
```bash
# Scaffold AGENTS.md, CONSTRAINTS.md, ecpi.toml, and core skills
ecpi init

# Compile canonical rules & skills for Claude Code, Cursor, Codex, and Gemini CLI
ecpi sync
```

### 3. Audit & Run
```bash
# Run ECPI-Shield security audit on skills, hooks, and .mcp.json
ecpi shield audit

# Execute a deterministic SDLC playbook or open the live telemetry TUI
ecpi run --playbook default-sdlc "Implement OAuth2 PKCE login flow"
ecpi top
```

---

## Core Architecture

| Layer | Component | Responsibility |
| :--- | :--- | :--- |
| **Layer 7** | **Multi-Harness & Cockpit** | `ecpi sync` adapters + `ecpi top` live terminal observability UI |
| **Layer 6** | **Subagent Orchestrator** | Isolated parallel specialists (`tdd-builder`, `doubt-critic`, `release-gate`) |
| **Layer 5** | **Skill & DAG Engine** | Progressive `.agents/skills/` playbooks & YAML workflow pipelines |
| **Layer 4** | **`ECPI-Shield` Firewall** | Prompt/MCP injection scanning, path ACLs, secret redaction & HITL gates |
| **Layer 3** | **Memory & Instincts** | Append-only SQLite event log (`.ecpi/state.db`) & cross-session learning |
| **Layer 2** | **Execution & Tool Bus** | Pinned MCP gateway, semantic LSP navigation & tiered sandboxes |
| **Layer 1** | **Rust Microkernel** | State machine controller, idempotent receipts & stall/budget governors |

---

## Repository Layout

```text
ecpi/
├── AGENTS.md           # Canonical root agent constitution (AAIF standard)
├── CONSTRAINTS.md      # Hard architectural invariants, budgets & boundaries
├── ecpi.toml           # Runtime configuration, model routing & security rules
├── Cargo.toml          # Rust microkernel workspace manifest
├── crates/             # Core Rust crates (cli, kernel, shield, memory, adapters)
├── .agents/
│   ├── skills/         # Progressive-disclosure SKILL.md playbooks
│   └── subagents/      # Isolated specialist agent roles & tool permissions
├── playbooks/          # Deterministic YAML workflow DAGs
├── hooks/              # PreToolUse, PostToolUse & Stop verification gates
├── mcp/                # Pinned, audited MCP server definitions
└── evals/              # 3-tier benchmark suite (routing, compliance, trace)
```

---

## License

Released under the **MIT License**. Built on open standards (`AGENTS.md`, `.agents/skills/`, and Model Context Protocol).
