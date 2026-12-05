# ECPI Agentic Operating System — Complete Repository Skeleton & Architecture Blueprint

## 1. System Structural Overview

The **Everything Community Partners International** (ECPI) repository is structured as a production-grade Rust workspace and multi-harness governance ecosystem. Combining deterministic microkernel state control with progressive context disclosure and zero-bloat Markdown playbooks, the repository architecture maps cleanly onto the 7 core functional layers of the ECPI Agentic Operating System.

```
ecpi/
├── AGENTS.md
├── CONSTRAINTS.md
├── SOUL.md
├── README.md
├── ARCHITECTURE.md
├── SECURITY.md
├── CONTRIBUTING.md
├── ROADMAP.md
├── CHANGELOG.md
├── LICENSE
├── ecpi.toml
├── Cargo.toml
├── mcp.json
├── .agents/
│   ├── skills/
│   │   ├── interview-scope/
│   │   │   └── SKILL.md
│   │   ├── spec-driven-dev/
│   │   │   └── SKILL.md
│   │   ├── tdd-vertical-slice/
│   │   │   └── SKILL.md
│   │   ├── doubt-driven-review/
│   │   │   └── SKILL.md
│   │   └── release-gate/
│   │       └── SKILL.md
│   ├── anti-rationalization/
│   │   └── tables.md
│   └── shims/
│       ├── CLAUDE.md
│       ├── .cursor/
│       │   └── rules/
│       ├── .gemini/
│       │   └── config.toml
│       ├── .opencode/
│       │   └── agents.json
│       └── .zed/
│           └── settings.json
├── crates/
│   ├── ecpi-cli/
│   │   ├── Cargo.toml
│   │   └── src/
│   │       ├── main.rs
│   │       └── commands/
│   ├── ecpi-kernel/
│   │   ├── Cargo.toml
│   │   └── src/
│   │       ├── lib.rs
│   │       ├── state.rs
│   │       ├── engine.rs
│   │       └── transitions.rs
│   ├── ecpi-memory/
│   │   ├── Cargo.toml
│   │   └── src/
│   │       ├── lib.rs
│   │       ├── event_store.rs
│   │       ├── instincts.rs
│   │       └── reducer.rs
│   ├── ecpi-shield/
│   │   ├── Cargo.toml
│   │   └── src/
│   │       ├── lib.rs
│   │       ├── scanner.rs
│   │       ├── redaction.rs
│   │       └── acl.rs
│   ├── ecpi-orchestrator/
│   │   ├── Cargo.toml
│   │   └── src/
│   │       ├── lib.rs
│   │       ├── subagent.rs
│   │       ├── persona.rs
│   │       └── router.rs
│   ├── ecpi-sandbox/
│   │   ├── Cargo.toml
│   │   └── src/
│   │       ├── lib.rs
│   │       ├── firecracker.rs
│   │       ├── gvisor.rs
│   │       └── isolation.rs
│   ├── ecpi-adapters/
│   │   ├── Cargo.toml
│   │   └── src/
│   │       ├── lib.rs
│   │       ├── claude.rs
│   │       ├── codex.rs
│   │       └── gemini.rs
│   └── ecpi-tui/
│       ├── Cargo.toml
│       └── src/
│           ├── main.rs
│           ├── app.rs
│           └── widgets/
├── hooks/
│   ├── pre-tool-use/
│   │   ├── path_acl.sh
│   │   └── secret_redact.py
│   ├── post-tool-use/
│   │   ├── syntax_check.sh
│   │   └── run_tests.sh
│   ├── stop/
│   │   └── verify_receipts.sh
│   └── session-start/
│       └── restore_state.sh
├── evals/
│   ├── README.md
│   ├── tier1_routing/
│   │   └── trigger_tests.json
│   ├── tier2_discipline/
│   │   └── anti_excuse_scenarios.json
│   └── tier3_sandbox/
│       └── e2e_verification.rs
└── .github/
    └── workflows/
        ├── ci.yml
        ├── evals.yml
        └── release.yml
```

## 2. Root Level Files & Global Governance Manifests

The root level contains the primary legal, operational, and architectural constitutions governing both human contributors and automated coding agents across all supporting AI harnesses.

| File Name	| Functional Purpose & Technical Scope | Operational Role & Guardrails |
| --- | --- | --- |
| AGENTS.md	| Universal Agent Constitution adhering to Agentic AI Foundation (AAIF) open standards.	| Enforces soft guardrails, persona identity, TDD development loops, subagent delegation rules, and step-by-step verification protocols. |
CONSTRAINTS.md	Non-negotiable system invariants and hard operational boundaries.	Mandates >=80% test coverage, $2.50 USD session spending cap, 20% context window safety reserve, zero hardcoded secrets, and immutable file ACLs.
SOUL.md	Identity specification and behavioral mindset definition.	Establishes the Staff-level systems architect persona, anti-sycophancy directive, evidence-based verification stance, and concise communication style.
README.md	Primary open-source front door and developer landing page.	Provides executive architectural diagrams, 7-layer system breakdown, multi-harness compatibility matrix, and cargo/npm quickstart commands.
ARCHITECTURE.md	Formal technical specification of system internal design.	Details the 7-layer architecture, 7-state Rust microkernel transition cycle, SQLite append-only event store schema, and Firecracker/gVisor sandboxing models.
SECURITY.md	Vulnerability reporting guidelines and ECPI-Shield threat model.	Outlines threat mitigation strategies for prompt injection, secret exfiltration, malicious tool execution, and protected path isolation.
CONTRIBUTING.md	Human developer onboarding guide and pull request protocol.	Specifies Rust code formatting (cargo fmt), strict clippy linter passes, TDD commit rules, and 3-tier evaluation submission prerequisites.
ROADMAP.md	Phased engineering timeline and strategic release matrix.	Tracks development milestones across Phase 1 (v0.1.0-alpha), Phase 2 (v0.2.0-beta), Phase 3 (v0.3.0), and Phase 4 (v1.0.0 GA).
CHANGELOG.md	Version history and release release tracking document.	Records additions, modifications, deprecations, and security fixes adhering to Semantic Versioning (SemVer 2.0.0) guidelines.
LICENSE	Formal open-source licensing agreement.	Standard MIT License granting open distribution, modification, and commercial reuse rights.
ecpi.toml	Root operational configuration file for the ECPI kernel.	Defines SQLite database storage locations, token/budget spending thresholds, model routing strategies, gVisor sandboxing options, and ECPI-Shield policies.
Cargo.toml	Root Cargo workspace manifest for Rust crates.	Configures workspace member crates (ecpi-cli, ecpi-kernel, ecpi-memory, ecpi-shield, etc.), profile optimizations, and shared dependency versions.
mcp.json	Pinned Model Context Protocol server configuration.	Declares audited tool server integrations (Git, Filesystem, Rust-Analyzer LSP, Playwright) with strict parameter scopes and version pinning.

## 3. Workspace Rust Crates (crates/)

The core execution engine is organized into modular, single-responsibility Rust crates inside crates/. This modular crate design isolates kernel state management from security scanning, persistence, and external adapter harnesses.

## 3.1 `crates/ecpi-cli/`

The primary binary entry point providing the developer interface and interactive terminal commands.

* `Cargo.toml`: Manifest declaring dependencies on ecpi-kernel, clap CLI parser, and tokio runtime.
* `src/main.rs`: Application entry point initializing logging, loading ecpi.toml, and dispatching subcommand handlers.
* `src/commands/`: Command handlers for ecpi init, ecpi run, ecpi sync, ecpi status, and ecpi evals.

## 3.2 `crates/ecpi-kernel/` (Layer 1)

The deterministic microkernel enforcing strict state transitions and preemption rules.

* `Cargo.toml`: Microkernel crate configuration with minimal, zero-bloat dependencies.
* `src/lib.rs`: Core crate exports and public state engine traits.
* `src/state.rs`: Enum definitions for the 7 deterministic states (CREATED, CONTEXT_PREP, MODEL_TURN, POLICY_GATE, EXEC, VERIFY, COMMIT).
* `src/engine.rs`: Main execution loop managing turn iteration, preemption signals, and stall detection.
* `src/transitions.rs`: Pure state transition functions verifying preconditions before allowing state shifts.

## 3.3 crates/ecpi-memory/ (Layer 3)

Persistent event-sourcing store and automated instinct extraction engine.

* `Cargo.toml`: Crate configuration importing tokio-rusqlite for non-blocking SQLite database handling.
* `src/lib.rs`: Exports memory handle interfaces and transaction types.
* `src/event_store.rs`: Asynchronous SQLite event log driver maintaining append-only execution history.
* `src/reducer.rs`: Pure state reduction logic rebuilding runtime context snapshots from historical events (State = reduce(events)).
* `src/instincts.rs`: Automated background analyzer converting repetitive execution patterns and bug fixes into reusable `INSTINCTS.md` rules.

## 3.4 `crates/ecpi-shield/` (Layer 4)

The security and governance firewall auditing inputs, tool calls, and credential exposures.

* `Cargo.toml`: Security crate manifest importing regex scanners and AST security parsers.
* `src/lib.rs`: Firewall pipeline entry point.
* `src/scanner.rs`: Pre-flight scanner auditing prompt templates and .agents/skills/ playbooks for hidden prompt injection attacks.
* `src/redaction.rs`: Streaming regex and entropy scanner redacting secret tokens, passwords, and private keys from model context logs.
* `src/acl.rs`: File system and environment access control list enforcer blocking unauthorized reads or writes to protected paths.

## 3.5 `crates/ecpi-orchestrator/` (Layer 6)

Subagent delegation engine spawning and managing specialized execution personas.

* `Cargo.toml`: Orchestrator manifest coordinating multi-agent message routing.
* `src/lib.rs`: Orchestrator service interface.
* `src/subagent.rs`: Subagent process manager handling isolated thread pools and execution handles.
* `src/persona.rs`: Persona loader parsing specific tool permissions and prompt boundaries for architect, tdd-builder, and doubt-critic.
* `src/router.rs`: Context-aware task router assigning incoming development goals to the optimal specialist subagent.

## 3.6 crates/ecpi-sandbox/ (Layer 2)

Isolation driver providing hardware microVM and userspace container sandboxing.

* `Cargo.toml`: Platform isolation manifest referencing Linux KVM and system call abstraction interfaces.
* `src/lib.rs`: Pluggable sandbox trait abstraction.
* `src/firecracker.rs`: Hardware-level KVM isolation driver spawning ephemeral Firecracker microVMs for untrusted code execution.
* `src/gvisor.rs`: Lightweight userspace kernel driver utilizing gVisor (Sentry) for low-latency system call filtering.
* `src/isolation.rs`: Network egress rule enforcer and secret-swapping proxy manager outside the sandbox boundary.

## 3.7 `crates/ecpi-adapters/` (Layer 7)

Universal compatibility shim compiler translating canonical AGENTS.md into tool-native formats.

* `Cargo.toml`: Adapter manifest supporting multi-harness translation schemas.
* `src/lib.rs`: Synchronization engine entry point.
* `src/claude.rs`: Generator targeting Anthropic Claude Code (CLAUDE.md) formatting requirements.
* `src/codex.rs`: Generator targeting OpenAI Codex and Cursor rule definitions.
* `src/gemini.rs`: Generator compiling Gemini CLI and OpenCode context structures.

## 3.8 crates/ecpi-tui/ (Layer 7)

Terminal User Interface cockpit delivering real-time telemetry and state monitoring.

* `Cargo.toml`: TUI manifest built on ratatui and crossterm.
* `src/main.rs`: TUI executable initialization and event loop listener.
* `src/app.rs`: Application state store mapping active kernel transitions, subagent statuses, token burn rates, and financial spending.
* `src/widgets/`: Modular UI widgets rendering the live 7-state machine graph, active subagents list, system logs, and human-in-the-loop approval dialogs.

## 4. Progressive Skill Playbooks & Agent Shims (.agents/)

The `.agents/` directory houses progressive context disclosure playbooks and cross-harness compilation targets.

## 4.1 .agents/skills/

Targeted workflow playbooks that are dynamically loaded into model context only when triggered by specific task requirements.

* interview-scope/SKILL.md: Guided requirements gathering protocol enforcing one-question-at-a-time user interaction.
* spec-driven-dev/SKILL.md: Architecture specification blueprinting workflow prior to code generation.
* tdd-vertical-slice/SKILL.md: Strict Red-Green-Refactor development loop requiring failing test creation before feature implementation.
* doubt-driven-review/SKILL.md: Adversarial verification workflow spawning an independent critic persona to challenge design choices.
* release-gate/SKILL.md: Verification gate checklist confirming test coverage, linting compliance, and documentation sync.

## 4.2 .agents/anti-rationalization/

Behavioral enforcement rules designed to neutralize common AI shortcut excuses.

* tables.md: Explicit mapping of AI rationalizations (e.g., "testing can be skipped for minor edits") to mandatory corrective actions.

## 4.3 .agents/shims/

Auto-generated harness compatibility configurations compiled from root AGENTS.md by ecpi sync.

* `CLAUDE.md`: Symlink or compiled instruction set for Anthropic Claude Code CLI.
* `.cursor/rules/`: Localized rule files for the Cursor IDE workspace.
* `.gemini/config.toml`: Context configuration file for Gemini CLI.
* `.opencode/agents.json`: Agent delegation and tool binding specification for OpenCode.
* `.zed/settings.json`: Assistant context configuration for the Zed editor.

## 5. Lifecycle Hook Bus & Firewall Scripts (hooks/)

Programmatic hook scripts intercepting execution events to enforce hard security boundaries and post-execution verification.

```
hooks/
├── pre-tool-use/
│   ├── path_acl.sh          # Enforces file system access control lists on protected paths
│   └── secret_redact.py     # Redacts secrets, API keys, and credentials from inputs
├── post-tool-use/
│   ├── syntax_check.sh      # Triggers AST/LSP syntax verification on modified files
│   └── run_tests.sh         # Executes localized unit test suite following code edits
├── stop/
│   └── verify_receipts.sh   # Blocks session end unless passing test receipts are present
└── session-start/
    └── restore_state.sh     # Loads event store state and reinstates active context
```


## 6. Benchmark Evaluation Suite (evals/)

Automated evaluation frameworks measuring system routing accuracy, discipline compliance, and sandbox safety.

* `evals/README.md`: Formal specification of evaluation tiers, scoring metrics, and execution steps.
* `evals/tier1_routing/trigger_tests.json`: Dataset evaluating skill trigger accuracy against ambiguous user prompts.
* `evals/tier2_discipline/anti_excuse_scenarios.json`: Test suite measuring agent resistance to shortcut temptations.
* `evals/tier3_sandbox/e2e_verification.rs`: End-to-end integration benchmark measuring task resolution rates inside Firecracker sandboxes.

## 7. Continuous Integration & Release Pipelines (.github/)

Automated GitHub Actions workflows managing repository quality, evaluation benchmarks, and cross-platform releases.

* `.github/workflows/ci.yml`: Executes cargo check, cargo test, cargo clippy -- -D warnings, and cargo fmt --check on every commit.
* `.github/workflows/evals.yml`: Automated weekly run of Tier 1–3 evaluation benchmarks ensuring zero regression in agent performance.
* `.github/workflows/release.yml`: Cross-compiles static ecpi microkernel binaries for Linux (x86_64, aarch64) and macOS (x86_64, apple-silicon) upon tag creation.

## 8. Layer-to-Directory Mapping Matrix

| Layer ID & Name	| Architectural Focus	| Primary Directory Location |	Key Files & Modules |
| --- | --- | --- | --- |
| Layer 1: Microkernel Core |	Deterministic State Machine	| `crates/ecpi-kernel/`	| `state.rs`, `engine.rs`, `transitions.rs` |
Layer 2: Isolated Execution	MicroVM / Sandbox Tool Bus	crates/ecpi-sandbox/	firecracker.rs, gvisor.rs, isolation.rs
Layer 3: Persistent Memory	SQLite Log & Instinct Engine	crates/ecpi-memory/	event_store.rs, reducer.rs, instincts.rs
Layer 4: Security & Governance	Injection & Secret Firewall	crates/ecpi-shield/, hooks/	scanner.rs, redaction.py, path_acl.sh
Layer 5: Progressive Skills	Context Playbooks & Rules	.agents/skills/, .agents/anti-rationalization/	SKILL.md, tables.md
Layer 6: Subagent Orchestration	Isolated Persona Delegation	crates/ecpi-orchestrator/	subagent.rs, persona.rs, router.rs
Layer 7: Adapter & Telemetry	Universal Sync & TUI Cockpit	crates/ecpi-adapters/, crates/ecpi-tui/, .agents/shims/	claude.rs, app.rs, CLAUDE.md
