# CONSTRAINTS.md — Hard Architectural Invariants & System Boundaries

## 1. System Invariants
- **Zero Hardcoded Secrets**: All API keys, tokens, and credentials must be injected via environment variables or secret vaults. Scanned by ECPI-Shield prior to commit.
- **Minimum Test Coverage**: Overall project test coverage must remain **>= 80%** across unit, integration, and end-to-end test suites.
- **Context Budget Ceiling**: The final **20%** of the LLM context window is strictly reserved for reasoning stability. If context utilization exceeds 80%, subagent context compaction is triggered automatically.

## 2. File & Function Constraints
- **File Length Limits**: Target 200–400 lines per source file; absolute maximum of 800 lines. Split sprawling modules immediately.
- **Function Scope**: Functions must stay under 50 lines, adhere to single-responsibility principles, and maintain immutability where applicable.
- **Deterministic Imports**: All dependencies in Rust (`Cargo.toml`) and MCP configurations (`.mcp.json`) must use exact, pinned version numbers. Floating `@latest` imports are forbidden.

## 3. Circuit Breakers & Financial Caps
- **Max Token Spend Per Run**: 500,000 tokens (configurable in `ecpi.toml`).
- **Max Cost Cap Per Execution**: $2.50 USD per task execution.
- **Loop & Stall Detection**: If an agent edits the same file path 3 consecutive times with an unchanged diff or failing build, execution pauses and escalates to a human approval gate.
