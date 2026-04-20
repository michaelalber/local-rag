# KnowledgeHub — Constraints

---

## Must Do

- Load and confirm context (AGENTS.md, intent.md, constraints.md) before every session.
- Write at least two verifiable acceptance criteria before implementing any new feature or fix.
- Run `pytest tests/unit/` before declaring a task complete.
- Run `ruff check src/ tests/ && mypy src/` before any commit.
- Validate file uploads via magic bytes AND extension allowlist — both checks are required, neither alone is sufficient.
- Store uploaded files in `data/` (outside the web root); never under `src/` or `frontend/`.
- Add a `# VERIFY:` comment rather than guess when uncertain about a function signature, API, or behavior.

---

## Must NOT Do

- Do not introduce cloud API calls (OpenAI, Anthropic, Cohere, Google AI, etc.) — violates local-first contract.
- Do not add a new abstraction (interface, base class, DI container) without three concrete use cases already present in the codebase.
- Do not add a new dependency without documenting the CVE-minimum version rationale inline in `pyproject.toml`.
- Do not hardcode secrets, tokens, or credentials — use `.env` / environment variables.
- Do not commit `.env`, build artifacts, or generated files.
- Do not widen CORS origins or relax security headers without explicit justification logged as a Persistent Decision.
- Do not re-litigate decisions already logged in AGENTS.md or intent.md Persistent Decisions.
- Do not make MCP connections required for core RAG functionality.

---

## Preferences

- Prefer brevity over completeness unless depth is explicitly requested.
- Prefer editing an existing file over creating a new one.
- Prefer `pathlib.Path` over `os.path`.
- Prefer `async def` / `asyncio` for all I/O-bound operations.
- Prefer the grounded-code-mcp knowledge base (`collection="python"`) over training data for FastAPI and Pydantic idioms.
- Prefer flagging a problem before executing a workaround.
- Prefer specific exceptions over bare `except:` — never swallow errors silently.

---

## Escalate Rather Than Decide

- Adding or upgrading a dependency (weigh against CVE-pinning strategy and supply-chain risk).
- Changing the default embedding model or LLM (breaks existing ChromaDB sessions for active users).
- Any security-relevant decision not explicitly covered by existing constraints.
- Any action that conflicts with a logged Persistent Decision.

---

## Code Quality Gates

- **Test coverage (business logic):** ≥ 80% — `pytest --cov=src --cov-report=term-missing`
- **Test coverage (security-critical paths — file upload, input validation):** ≥ 95%
- **Cyclomatic complexity (per method):** < 10
- **Code duplication:** ≤ 3%
- **Commit format:** Conventional Commits — `feat:`, `fix:`, `refactor:`, `chore:`, `test:`, `docs:`
- **Commit scope:** Atomic — one logical change per commit; no bundling of unrelated changes
- **Linting:** `ruff check src/ tests/` — zero errors
- **Type checking:** `mypy src/` — zero errors (strict mode enabled in `pyproject.toml`)
- **Security scan:** `bandit -r src/ -c pyproject.toml` — zero high or critical issues
- **Dependency audit:** `pip-audit --skip-editable --desc on` — zero known CVEs
