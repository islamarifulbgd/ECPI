# CONTRIBUTING.md — ECPI Contribution & Evaluation Guidelines

## How to Contribute

We welcome contributions to the ECPI Rust microkernel, security modules, subagent definitions, and progressive skill playbooks!

---

## Development Standards

### 1. Code Quality & Test Coverage
- All Rust code must pass `cargo clippy` and `cargo fmt`.
- Every pull request must maintain or increase overall test coverage (minimum threshold **>= 80%**).

### 2. 3-Tier Evaluation Requirement for New Skills
Any new skill added to `.agents/skills/` must pass ECPI's 3-tier benchmark suite before merging:
1. **Tier 1: Trigger Routing Accuracy**: Ensures the skill triggers on relevant user prompts without colliding with existing skills.
2. **Tier 2: Anti-Rationalization Compliance**: Verifies the AI agent follows the step-by-step playbook without taking shortcuts.
3. **Tier 3: End-to-End Trace Verification**: Validates tool receipts, build status, and verifiable outputs.

---

## Pull Request Checklist
- [ ] Added/updated unit and integration tests.
- [ ] Updated `AGENTS.md` and documentation if introducing new skills/subagents.
- [ ] Verified clean ECPI-Shield security scan output.
