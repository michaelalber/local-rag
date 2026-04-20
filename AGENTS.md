# KnowledgeHub — Project Context

> This is the project-level AGENTS.md for OpenCode.
> It supplements your global `~/.config/opencode/AGENTS.md` — it does NOT replace it.
> Global standards (TDD, security rules, quality gates, Python conventions) live in the global file.
> This file contains only what is specific to THIS project.

---

## Project Overview

- **Name:** KnowledgeHub (package: `localbookchat`)
- **Purpose:** Privacy-focused, local-first RAG application for chatting with documents (PDF/EPUB/MD/TXT/RST/HTML) using a local LLM. All processing runs on the developer's machine — no cloud services. Serves as a personal project and portfolio demonstration.
- **Phase:** Maintain
- **Jira project key:** N/A — solo project; tasks tracked in conversation context
- **Confluence space:** N/A
- **Definition of success:** A reliable, privacy-first RAG app that demonstrates clean Python architecture, TDD discipline, security-by-design, and MCP integration — suitable as a portfolio piece.

---

## Technology Stack

- **Language:** Python 3.10+ (CI matrix: 3.10, 3.11, 3.12)
- **Backend framework:** FastAPI (async)
- **Frontend:** Vue 3 + TypeScript, Vite 6.x, Tailwind CSS 3.x
- **Vector database:** ChromaDB ≥0.5.0
- **Embeddings:** `mxbai-embed-large` via Ollama (primary); sentence-transformers (CPU fallback)
- **LLM:** Ollama — recommended `gemma3:12b`; alternatives `llama3.1:8b`, `mistral:7b-instruct`
- **Document parsing:** pypdf (PDF), EbookLib (EPUB), BeautifulSoup4/lxml (HTML), optional Docling
- **MCP integration:** `mcp>=1.0.0` SDK — connects to optional external knowledge servers
- **Test framework:** pytest + pytest-asyncio + pytest-cov + httpx
- **Linting / typing:** ruff, mypy (strict), bandit
- **CI/CD:** GitHub Actions — `.github/workflows/ci.yml` (lint → type-check + test matrix → dep-audit), `security.yml`
- **Package manager:** pip / pyproject.toml
- **Hardware target:** Intel i7-12700K, 64GB RAM, RTX 3080 10GB VRAM

---

## Architecture

- **Pattern:** Flat vertical slices — no layered architecture; add abstractions only after Rule of Three
- **Entry points:**
  - Backend: `src/api/main.py` (FastAPI app, uvicorn)
  - Frontend: `frontend/src/` (Vue 3 SPA, served separately via Vite dev server)
  - Both together: `start-servers.sh`
- **Key directories:**
  - `src/models/` — Book, Chunk, Query, Response, exceptions (Pydantic models)
  - `src/parsers/` — PDF, EPUB, MD, TXT, HTML, RST parsers + DocumentParser interface + chunker
  - `src/embeddings/` — Ollama and SentenceTransformer embedding providers
  - `src/vectorstore/` — ChromaDB wrapper
  - `src/llm/` — Ollama client and prompt builder
  - `src/services/` — Ingestion, Query, Session service layer
  - `src/api/` — FastAPI routes, schemas, middleware
  - `src/mcp/` — MCP client integrations
  - `tests/unit/` — Unit tests mirroring `src/` structure
  - `tests/integration/` — Integration tests (require running Ollama + ChromaDB)
  - `docs/phases/` — Phase-by-phase implementation plan (PHASE_0 through PHASE_8)
- **Non-obvious constraints:**
  - DocumentParser is the only interface in the codebase; 6 file-type implementations exist
  - No cross-feature imports — modules are siblings, not parents
  - Upload storage lives in `data/` (outside the web root) — never under `src/` or `frontend/`
  - MCP connections are optional; core RAG must initialize and run without them

---

## Key Files

| File | Why It Matters |
|---|---|
| `src/api/main.py` | FastAPI app entry point — middleware, CORS, security headers, router registration |
| `src/services/ingestion.py` | Book upload pipeline — parse → chunk → embed → store |
| `src/services/query.py` | RAG query pipeline — embed query → vector search → LLM prompt → response with citations |
| `src/parsers/__init__.py` | DocumentParser interface — the one sanctioned abstraction |
| `src/vectorstore/` | ChromaDB integration — session isolation and similarity search |
| `pyproject.toml` | Dependencies with CVE-minimum version pins; ruff / mypy / bandit config |
| `.github/workflows/ci.yml` | CI gates: lint → type-check + test matrix (3.10–3.12) → dep-audit |

---

## Persistent Decisions

| Date | Decision | Rationale |
|---|---|---|
| 2024-11-27 | Flat structure over layered architecture | YAGNI — solo project; no need for layer boundaries |
| 2024-11-27 | DocumentParser as the only interface | Rule of Three — 6 parsers exist; one interface is justified |
| 2024-11-27 | ChromaDB for vector store | Local-first; no server infrastructure required |
| 2024-11-27 | Ollama for LLM and embeddings | Privacy-first; all inference on local hardware |
| 2024-11-27 | No DI container | Not needed; direct instantiation is readable and testable |
| 2024-12-26 | MCP SDK integration added | Extend knowledge base without breaking local-first contract |
| 2025-02-09 | Dependency minimum versions pinned to CVE fixes | Security-by-design; `pyproject.toml` documents specific CVEs inline |

---

## Open Loops

- [ ] Docling integration (`enhanced` extra) is not tested in CI — requires system-level dependencies; keep out of default matrix
- [ ] Frontend has no automated tests — Vue components are untested; acceptable for Maintain phase
- [ ] `security.yml` contents not audited in this session — verify scan targets and failure thresholds

---

## Team

| Name | Role | Notes |
|---|---|---|
| Michael K. Alber | Solo developer | All decisions, reviews, and merges |

---

## Available Tools

- **grounded-code-mcp** — local knowledge base; use `collection="python"` for FastAPI/Pydantic patterns, `collection="edge_ai"` for RAG/embeddings, `collection="internal"` for XP/TDD/security standards
- **Bash** — run tests, linters, formatters
- **Read / Write / Edit** — file operations
- **Grep / Glob** — code search

---

## Commands

### Setup
```bash
python -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"
```

### Tests
```bash
pytest                                          # All tests
pytest tests/unit/ -v                           # Unit only
pytest tests/unit/test_chunker.py               # Single file
pytest -k "test_upload_book" --show-capture=all # Single test
pytest --cov=src --cov-report=term-missing      # With coverage
```

### Lint and Type Check (activate venv first)
```bash
ruff check src/ tests/
ruff format --check src/ tests/
mypy src/
bandit -r src/ -c pyproject.toml
```

### Run
```bash
./start-servers.sh                             # Both servers
uvicorn src.api.main:app --reload --port 8000  # Backend only
cd frontend && npm run dev                     # Frontend only
```

### Ollama
```bash
ollama serve
ollama pull gemma3:12b        # LLM (recommended)
ollama pull mxbai-embed-large # Embeddings
```

---

## Project Boot Ritual

At the start of every session:

1. Read this file (`AGENTS.md`), `intent.md`, and `constraints.md`.
2. Check `docs/phases/` for any phase currently in progress.
3. Confirm context — state: current phase (Maintain), active task (if any), top 3 constraints, open loops.
4. Do NOT begin work until context is confirmed.
