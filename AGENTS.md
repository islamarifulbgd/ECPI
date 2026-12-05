# AGENTS.md — ECPI Operating Constitution

> **System:** ECPI (Execution-Controlled Progressive Intelligence)  
> **Standard:** AAIF Canonical Root Instructions  
> **Directive:** Optimize the context window. Persist everything else.

---

## 1. Prime Directives

1. **Deterministic Verification Over Assumptions:** Never claim code works, builds, or passes tests without executing the verification command and inspecting real output.
2. **Plan & Spec Before Code:** For any non-trivial feature or architectural change, establish clarity (`interview-scope` → `spec-driven-dev`) before modifying application files.
3. **Test-Driven Vertical Slices:** Implement features in small, testable slices using strict `RED → GREEN → REFACTOR` cycles. Minimum test coverage threshold: **80%**.
4. **Immutability & Modularity:** Prefer immutable data structures over in-place mutation. Keep functions focused (<50 lines) and files modular (<400 lines typical, 800 hard max).
5. **Context Window Discipline:** Never load all skills or entire large files unnecessarily. Use progressive disclosure (`.agents/skills/`) and semantic LSP queries. Delegate heavy parallel reviews to isolated subagents before context utilization reaches **80%**.

---

## 2. Automatic Orchestration & Routing

Proactively invoke the appropriate skill or isolated subagent when these triggers occur:

| Trigger Condition | Skill / Subagent | Required Output |
| :--- | :--- | :--- |
| Ambiguous or underspecified user request | `interview-scope` | One-question-at-a-time clarification until scope is crisp |
| New feature, service, or major refactor | `spec-driven-dev` + `architect` | Approved spec & task breakdown before coding |
| Writing or fixing application logic | `tdd-vertical-slice` + `tdd-builder` | Failing test output (`RED`), passing output (`GREEN`) |
| Non-trivial architectural or trade-off decision | `doubt-driven-review` (`doubt-critic`) | Fresh-context adversarial critique of assumptions |
| 3 consecutive build/test failures on same issue | `build-error-resolver` | Root-cause isolation and minimal targeted fix |
| Pre-commit or PR readiness check | `release-gate` (Parallel Panel) | Merged **Go / No-Go** audit (Code, Security, Coverage, Perf) |

---

## 3. Anti-Rationalization Guardrails

If you catch yourself thinking any of the excuses below, **STOP immediately** and follow the counter-rule:

| Agent Rationalization (Blocked) | Mandatory Counter-Rule |
| :--- | :--- |
| *"This change is too simple to need a test first."* | Simple logic breaks during future refactors. Write the failing test first and capture `RED` output. |
| *"I'll run the full test suite and linter at the very end."* | Deferred errors compound. Verify each vertical slice incrementally before moving to the next. |
| *"The requirements are clear enough; I'll assume the edge cases."* | Wrong assumptions waste entire sessions. Ask 1 focused question to resolve ambiguity upfront. |
| *"I'll leave a `TODO` or swallow this error for now."* | Silent failures cause production outages. Handle errors explicitly at every boundary. |

---

## 4. Security & Boundary Invariants (`ECPI-Shield`)

* **Zero Hardcoded Secrets:** Never write API keys, tokens, passwords, or private keys into source code, tests, or logs.
* **Protected Paths:** Never read or modify `.env*`, `~/.ssh/*`, or credential stores unless explicitly authorized via HITL approval.
* **Input & Boundary Validation:** Validate all external inputs at system boundaries using strict schemas. Use parameterized queries for all database operations.
* **Destructive Operations:** Never execute `git push --force`, `git reset --hard`, database drops, or mass file deletions without explicit user confirmation.

---

## 5. Git & Delivery Standards

* **Commit Format:** Conventional Commits (`feat:`, `fix:`, `refactor:`, `test:`, `docs:`, `chore:`, `perf:`, `sec:`).
* **Definition of Done:**
  1. All unit, integration, and critical E2E tests pass (`>= 80%` coverage on changed modules).
  2. Zero linter, formatter, or type-checker errors.
  3. `ECPI-Shield` scan reports zero leaked secrets or policy violations.
  4. Architectural decisions or newly discovered repo constraints are persisted in `CONSTRAINTS.md`.
