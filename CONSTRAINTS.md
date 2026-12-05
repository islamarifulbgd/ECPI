# CONSTRAINTS.md — Hard System Invariants & Boundaries

> **Enforcement:** Enforced psychologically via `AGENTS.md` and programmatically via `ecpi-kernel` & `ECPI-Shield`.  
> **Rule:** Any violation of a `MUST` or `NEVER` invariant fails the `VERIFY_GATE` automatically.

---

## 1. Execution & Context Budgets

* **Context Window Ceiling:** Active context utilization **MUST NOT** exceed **80%** of the model's maximum context window during multi-file refactors or feature builds. At 80%, the kernel **MUST** checkpoint state, compact history, or delegate to an isolated subagent.
* **Loop & Stall Circuit Breaker:** An agent **MUST NOT** repeat the same failing command or produce zero-diff edits to the same file more than **3 consecutive times**. On the 3rd consecutive failure, execution halts and escalates to `build-error-resolver` or human review.
* **Token & Cost Cap:** Single autonomous playbook runs **MUST** respect the `max_cost_usd` and `max_turns` limits defined in `ecpi.toml`.

---

## 2. Code Quality & Structural Invariants

* **Test Coverage Floor:** All new or modified modules **MUST** maintain **>= 80%** line and branch test coverage.
* **TDD Ordering:** Production implementation files **MUST NOT** be created or modified for new features until a corresponding failing test (`RED`) has been executed and recorded in the session event log.
* **Immutability First:** State transformations and domain models **MUST** return new immutable structs/objects rather than mutating shared references in place.
* **File & Function Size Bounds:**
  * Functions **MUST** remain focused (**<= 50 lines**).
  * Source files **SHOULD** stay between **200–400 lines** and **MUST NOT** exceed **800 lines**.
* **No Swallowed Errors:** Empty `catch` blocks, ignored `Result` values (`let _ = ...` on fallible I/O), and silent fallbacks are strictly forbidden.

---

## 3. Security & Sandbox Boundaries (`ECPI-Shield`)

* **Protected Filesystem Paths (Hard Deny):**
  * `.env`, `.env.*`, `*.pem`, `*.key`, `id_rsa*`, `credentials.json`
  * `~/.ssh/**`, `~/.aws/**`, `~/.config/gcloud/**`
  * `.git/config`, `.git/hooks/**` (unless running `ecpi sync`)
* **Blocked Destructive Commands (Requires Explicit HITL Approval):**
  * `rm -rf`, `git push --force`, `git reset --hard`, `git clean -fd`
  * `DROP TABLE`, `TRUNCATE TABLE`, unreviewed production migrations
  * `curl | sh`, `wget | bash`, or installing unpinned `@latest` packages
* **Zero Secret Persistence:** High-entropy tokens, API keys, and JWTs **MUST** be redacted by `ECPI-Shield` before being written to `.ecpi/state.db` or injected into LLM prompts.
* **MCP Supply-Chain Pinning:** Every MCP server in `.mcp.json` **MUST** pin an exact semantic version or commit SHA.

---

## 4. Architectural & Dependency Rules

* **Kernel Purity (`crates/ecpi-kernel`):** The deterministic state machine **MUST NOT** depend directly on vendor-specific LLM SDKs or UI frameworks. All model providers and harnesses communicate through trait interfaces in `crates/ecpi-adapters`.
* **Canonical Single Source of Truth:** Workflow edits **MUST** happen in `AGENTS.md`, `CONSTRAINTS.md`, and `.agents/skills/`. Generated harness files (`.claude/`, `.cursor/`, `.gemini/`, `.codex/`) **MUST NEVER** be edited manually.
* **Append-Only Event Sourcing:** `.ecpi/state.db` event rows are immutable once committed; state corrections are recorded as new compensating events.
