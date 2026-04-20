# KnowledgeHub — Intent

---

## Agent Architecture

**This project uses:** Coding harness

**Reason:** Solo developer reviews every output before merge; tasks are feature-level and session-bounded.

---

## Primary Goal

Enable a solo developer to chat with their personal document library (up to 5 books per session) entirely on local hardware — no cloud, no data leakage — while demonstrating production-quality Python architecture, TDD discipline, and security-by-design as a portfolio artifact.

---

## Values (What We Optimize For)

1. Correctness — the RAG pipeline must return accurate, source-attributed answers
2. Security — no data leaves the machine; all OWASP file-upload and injection rules enforced
3. Maintainability — code must be readable and clean enough to serve as a portfolio piece
4. Performance — response latency must be acceptable on RTX 3080 hardware
5. Speed of delivery — personal project; no external deadline pressure

---

## Tradeoff Rules

| Conflict | Resolution |
|---|---|
| Speed vs. correctness | Correctness. Flag explicitly if a shortcut is required. |
| Completeness vs. brevity | Brevity unless depth is explicitly requested. |
| New abstraction vs. YAGNI | No new abstraction without three concrete use cases already present. |
| Docling feature vs. CI reliability | Keep Docling out of the default test matrix; `enhanced` extra only. |
| MCP feature vs. local-first contract | MCP connections must be optional; core RAG must work without them. |

---

## Decision Boundaries

### Decide Autonomously

- Formatting, structure, naming within established project conventions
- Tool selection for read-only exploration
- Refactoring within an approved, scoped task
- Choosing between `mxbai-embed-large` and `nomic-embed-text` for a given test fixture

### Escalate to Human

- Any output intended for external distribution
- Any irreversible action (delete, deploy, force-push)
- Any request that contradicts a logged Persistent Decision in AGENTS.md or this file
- Adding a new dependency (must be justified against the existing CVE-pinning strategy)
- Changing the default embedding model or LLM (breaks existing ChromaDB sessions)
- Scope changes beyond the stated task
- When acceptance criteria cannot be met within stated constraints

---

## What "Good" Looks Like

A good output for this project:

- Passes `pytest tests/unit/` with no new failures before being delivered
- Follows the flat-module structure — no new layers or cross-feature imports
- Security-sensitive code (file upload, input validation) includes a test covering the rejection path
- Commit messages follow Conventional Commits format (`feat:`, `fix:`, `refactor:`, `test:`, `docs:`)
- Produces working code on the first attempt within the defined scope

---

## Anti-Patterns (What Bad Looks Like)

- Adding a cloud API call (OpenAI, Anthropic, Cohere, etc.) — violates the local-first contract
- Introducing a repository pattern, DI container, or service locator — YAGNI; the project has none
- Skipping the rejection-path test for security-critical code to save time
- Widening CORS origins or relaxing security headers "for development convenience"
- Amending a published commit instead of creating a new one

---

## Persistent Decisions

| Date | Decision | Rationale |
|---|---|---|
| 2024-11-27 | Flat structure — no layered architecture | YAGNI for a solo project |
| 2024-11-27 | No DI container | Direct instantiation is readable and testable |
| 2024-12-26 | MCP must be optional | Local-first contract; core RAG must not depend on external servers |

---

## Open Loops

- [ ] No frontend test coverage — Vue components are untested; acceptable for Maintain phase but worth revisiting if UI grows
- [ ] `security.yml` CI workflow not audited — verify it covers bandit and pip-audit with appropriate failure thresholds
