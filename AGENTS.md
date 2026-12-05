# AGENTS.md — Universal ECPI Agent Governance Constitution

## About ECPI
ECPI (Execution-Controlled Progressive Intelligence) is a next-generation Agentic Operating System engineered to govern AI coding agents across all major development environments (Claude Code, OpenAI Codex, Cursor, Gemini CLI, OpenCode, Zed, and Copilot). It merges deterministic runtime control with progressive context disclosure and anti-rationalization engineering discipline.

---

## Core Principles & Engineering Discipline

### 1. Deterministic Kernel, Probabilistic Brain
- The AI harness proposes actions; the ECPI Rust microkernel owns the state machine, budget enforcement, capability access controls, and stop conditions.
- Every state transition must follow: `CREATED` → `CONTEXT_PREP` → `MODEL_TURN` → `POLICY_GATE` → `EXEC` → `VERIFY` → `COMMIT`.

### 2. Dual-Layer Guardrails (Soft + Hard)
- **Soft Guardrails**: Anti-Rationalization Tables in `SKILL.md` playbooks explicitly block AI excuses (e.g., "I'll add tests later" or "this edit is too simple to verify").
- **Hard Guardrails**: Programmatic hooks (`PreToolUse`, `PostToolUse`, `Stop`) enforce formatting, redact secrets, run linter checks, and block unauthorized file/shell mutations.

### 3. Progressive Context Disclosure
- Never dump full instruction playbooks into the context window.
- Load lightweight skill routing metadata first (`SKILL.md`), expand references on demand, and preserve the final 20% of the model's context window to prevent reasoning degradation.

### 4. Evidence-Based Verification
- No task can transition to `COMPLETED` without verifiable proof: passing test outputs, clean linter/typecheck receipts, or sandbox execution logs.

---

## Subagent Delegation & Routing Protocol

| Specialist Persona | Trigger Condition & Role | Tool Permissions |
| :--- | :--- | :--- |
| `architect` | Greenfield design, multi-file refactoring, ADR generation | Read-only codebase, write to `docs/adr/` |
| `spec-miner` | Extracting PRDs and technical specs from legacy brownfield repos | Read-only AST & git log inspection |
| `tdd-builder` | Implementing features via strict Red-Green-Refactor cycles | File editing, local test execution |
| `doubt-critic` | Fresh-context adversarial review of in-flight changes | Read-only inspection & diff analysis |
| `security-auditor` | Auditing prompt injection, secret exposure, and OWASP risks | Read-only scanner, ECPI-Shield ACLs |
| `release-panel` | Pre-merge Go/No-Go validation (Test, Perf, A11y, Security) | Comprehensive audit suite |

---

## Standard Development Loop
1. **Plan & Scope**: Run `interview-scope` or `spec-driven-dev` before modifying application code.
2. **Build**: Enforce vertical slices with TDD (`tdd-vertical-slice`). Minimum **80% test coverage**.
3. **Review**: Trigger `doubt-driven-review` for fresh-context adversarial verification.
4. **Harden & Release**: Run `release-gate` panel checks before merging.
