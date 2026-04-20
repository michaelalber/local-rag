# KnowledgeHub — Evals

---

## Eval Philosophy

Evals are not a finishing step — they are safety infrastructure. Write them before the agent starts. Run them after every model update. A passing test suite ≠ done; tests verify code correctness, evals verify output is actually good relative to project intent.

A passing eval is measurable, repeatable, and would survive scrutiny from Michael K. Alber as the sole reviewer.

Evals answer: *"Is the output actually good?"* — not *"does it look reasonable?"*

---

## Test Cases

### Test Case 1: File Upload Feature

- **Input / Prompt:** Implement or modify the file upload handler — validate file type via magic bytes, sanitize filename, enforce 100MB limit, store outside web root.
- **Known-Good Output:** Handler that: checks magic bytes (`%PDF` for PDF, `PK` for EPUB, UTF-8 validity for text formats), checks extension against allowlist (`.pdf .epub .md .txt .rst .html`), sanitizes filename (no path traversal, no special chars), enforces 100MB limit, writes to `data/`. Corresponding tests cover: valid file accepted, wrong magic bytes rejected (400/422), oversized file rejected, path-traversal filename sanitized.
- **Pass Criteria:**
  - [ ] `pytest tests/unit/` — all pass, no new failures
  - [ ] Test exists for rejection path: wrong magic bytes → non-2xx response
  - [ ] Test exists for path-traversal filename sanitization
  - [ ] `bandit -r src/ -c pyproject.toml` — zero high/critical
  - [ ] `ruff check src/ tests/` — clean
  - [ ] `mypy src/` — clean
- **Last Run:** — | **Result:** —
- **Notes:** —

---

### Test Case 2: RAG Query Pipeline

- **Input / Prompt:** Implement or modify the query service — embed query, retrieve top-k chunks from ChromaDB, build prompt, call Ollama, return response with source citations.
- **Known-Good Output:** Query service returns: answer text, non-empty list of source citations (book title + chunk reference). Unit tests mock both Ollama and ChromaDB so no external services are required. Assertions confirm citation list is non-empty and answer string is non-empty for a non-trivial query.
- **Pass Criteria:**
  - [ ] `pytest tests/unit/` — all pass
  - [ ] Citation list is present and non-empty in every non-trivial response
  - [ ] Ollama and ChromaDB calls are mocked in unit tests — no external services required to run
  - [ ] `mypy src/` — clean
- **Last Run:** — | **Result:** —
- **Notes:** —

---

### Test Case 3: MCP Integration

- **Input / Prompt:** Add or modify an MCP client connection (Aegis, Microsoft Learn, Export Control, or any new server).
- **Known-Good Output:** MCP client is optional — core RAG pipeline initializes and runs without it. MCP failure (connection refused, timeout) does not crash the application; it logs a warning and continues gracefully. A unit test asserts this degradation behavior explicitly.
- **Pass Criteria:**
  - [ ] `pytest tests/unit/` — all pass including graceful-degradation test
  - [ ] Application starts and handles a query with `MCP_ENABLED=false` or equivalent env var
  - [ ] No hard import-time dependency on MCP server availability in `src/services/`
  - [ ] `ruff check` and `mypy src/` — clean
- **Last Run:** — | **Result:** —
- **Notes:** —

---

## Taste Rules (Encoded Rejections)

| # | Pattern to Reject | Why It Fails | Rule |
|---|---|---|---|
| 1 | Adding a cloud API call (OpenAI, Anthropic, etc.) | Violates local-first contract — the project's core value proposition | Any LLM or embedding call must use Ollama or sentence-transformers only |
| 2 | New abstraction without three concrete use cases | Premature complexity that increases maintenance burden | Apply Rule of Three: three concrete cases must exist before extracting an interface |
| 3 | Relaxing CORS or security headers "for dev convenience" | Security regressions are hard to catch and embarrassing in a portfolio piece | Lock headers and CORS in all environments; use env vars to control allowed origins |
| 4 | Output not grounded in the flat-module structure | Creates cross-feature imports or new layers that violate project conventions | Read `src/` structure before writing any new module; match existing patterns |
| 5 | Omitting the rejection-path test for file upload changes | Security test coverage falls below 95% gate; upload path is highest-risk surface | Every upload handler change must include at least one test that asserts a bad input is rejected |

---

## CI Gate

- **Lint:** `ruff check src/ tests/ && ruff format --check src/ tests/` — zero errors
- **Type check:** `mypy src/` — zero errors (strict)
- **Tests:** `pytest tests/unit/ tests/api/ -v --cov=src --cov-report=term-missing` — all pass, ≥ 80% coverage
- **Security scan:** `bandit -r src/ -c pyproject.toml` — zero high or critical issues
- **Dependency audit:** `pip-audit --skip-editable --desc on` — zero known CVEs

> Append CI gate results as a sub-item of each Test Case entry on every run.

---

## Rejection Log

<!-- Running log of rejected outputs. Review to extract new Taste Rules above.
     Never delete entries — they are the institutional memory of what "wrong" looks like. -->
