# ARCHITECTURE.md — ECPI 7-Layer Microkernel & Execution Blueprint

## Deep Dive: 7 Architecture Layers

### Layer 1: Deterministic Microkernel (Rust Core)
- Compiled as a single zero-dependency static Rust binary (`ecpi-kernel`).
- Uses Tokio async runtime and `tokio-rusqlite` embedded SQLite state store.
- Manages strict state transitions: `CREATED` → `CONTEXT_PREP` → `MODEL_TURN` → `POLICY_GATE` → `EXEC` → `VERIFY` → `COMMIT`.
- Includes automated loop/stall detection and token/cost circuit breakers.

### Layer 2: Isolated Execution & Tool Bus
- Pinned Model Context Protocol (MCP) gateway connecting agents to Git, Language Server Protocol (LSP), Playwright, and documentation servers.
- Sandbox execution using ephemeral container/microVM (Firecracker / gVisor) sandboxes for unverified code execution.

### Layer 3: Persistent Memory & Instinct Engine
- Append-only event log recording every tool invocation, diff, and test receipt for time-travel debugging and session replay.
- Instinct extractor generating human-readable repo conventions into `INSTINCTS.md` and `CONSTRAINTS.md`.

### Layer 4: ECPI-Shield Security Firewall
- Pre-flight scanner auditing prompt files, `AGENTS.md`, and `.mcp.json` for hidden prompt injections and excessive privileges.
- Real-time secret redaction and capability-based Access Control Lists (ACLs).

### Layer 5: Progressive Skill & Playbook Engine
- Modular playbooks in `.agents/skills/<skill-name>/` featuring `SKILL.md` (workflows + anti-rationalization tables), `references/` checklists, and `scripts/` validators.

### Layer 6: Specialist Subagent Orchestrator
- Spawns isolated specialist personas in parallel (`architect`, `spec-miner`, `tdd-builder`, `doubt-critic`, `release-panel`) to preserve context hygiene.

### Layer 7: Multi-Harness Adapter Surface & Telemetry Cockpit
- Single canonical `AGENTS.md` root with thin auto-generated shims (`CLAUDE.md`, `.cursorrules`, `GEMINI.md`).
- Live terminal UI (TUI) and local web dashboard monitoring real-time state machine transitions, context usage %, and token burn.
