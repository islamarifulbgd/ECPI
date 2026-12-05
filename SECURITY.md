# SECURITY.md — ECPI-Shield Security Governance & Threat Model

## Threat Model & Governance Strategy

ECPI implements a zero-trust execution security layer called **ECPI-Shield** to protect developers and enterprise codebases when executing untrusted AI coding agents and third-party skills.

---

## Core Security Controls

### 1. Pre-Flight Prompt Injection & MCP Audit
- Scans `AGENTS.md`, `CLAUDE.md`, `.cursorrules`, and third-party `SKILL.md` files for hidden prompt injection payloads or unauthorized system override instructions.
- Audits `.mcp.json` configurations to ensure MCP tool servers do not use unpinned package dependencies or request wild-card filesystem access.

### 2. Secret Redaction & Protected Paths
- Automatically redacts API keys, JWT tokens, private SSH keys, and `.env` variables from agent logs, prompt contexts, and tool output streams.
- Enforces strict read/write boundaries blocking direct edits to protected infrastructure files (`.git/`, `.env`, `credentials.json`) without explicit human approval.

### 3. Ephemeral Sandbox Isolation
- Untrusted code, external package installations (`npm install`, `cargo build`), and test runs execute inside isolated ephemeral microVM containers (Firecracker) or userspace kernels (gVisor).

---

## Vulnerability Disclosure & Policy
If you discover a security vulnerability in ECPI or ECPI-Shield, please report it via encrypted disclosure to the core maintainers. All valid reports will receive confirmation within 24 hours.
