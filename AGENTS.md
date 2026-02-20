# CS146S: The Modern Software Developer - Assignments Repository

This repository contains weekly assignments for the Stanford University course "CS146S: The Modern Software Developer" (Fall 2025). The course focuses on AI-accelerated software development using modern tools and techniques.

## Project Overview

This is a Python-based educational codebase with 8 weekly assignments, each exploring different aspects of AI-assisted development:

- **Week 1**: Prompting techniques (k-shot, chain-of-thought, tool calling, self-consistency, RAG, reflexion)
- **Week 2**: Building an Action Item Extractor with FastAPI + LLM integration
- **Week 3**: (Assignment documentation)
- **Week 4**: Autonomous coding with Claude Code features (slash commands, subagents)
- **Week 5**: Agentic development with Warp (multi-agent workflows)
- **Week 6**: Security scanning and fixing vulnerabilities with Semgrep
- **Week 7**: AI code review using Graphite
- **Week 8**: Multi-stack AI-accelerated web app build

## Technology Stack

### Core Technologies
- **Python**: 3.10+ (managed via Conda environment `cs146s`)
- **Package Manager**: Poetry (with `pyproject.toml` configuration)
- **Web Framework**: FastAPI
- **Database**: SQLite with SQLAlchemy 2.0+ ORM
- **Data Validation**: Pydantic v2
- **Frontend**: Static HTML/CSS/JavaScript (no Node.js toolchain)
- **LLM Integration**: Ollama (local) + OpenAI API

### Development Tools
- **Testing**: pytest with httpx for async testing
- **Formatting**: Black (line length: 100)
- **Linting**: Ruff (rules: E, F, I, UP, B; ignores: E501, B008)
- **Pre-commit**: Hooks for black, ruff, end-of-file-fixer, trailing-whitespace
- **Server**: uvicorn with reload support

## Repository Structure

```
modern-software-dev-assignments/
├── pyproject.toml              # Poetry dependencies and tool configuration
├── poetry.lock                 # Locked dependency versions
├── README.md                   # Setup instructions
├── .gitignore                  # Git ignore patterns
│
├── week1/                      # Prompting techniques
│   ├── k_shot_prompting.py
│   ├── chain_of_thought.py
│   ├── tool_calling.py
│   ├── self_consistency_prompting.py
│   ├── rag.py
│   ├── reflexion.py
│   └── data/
│
├── week2/                      # Action Item Extractor
│   ├── app/                    # FastAPI application
│   │   ├── main.py
│   │   ├── db.py
│   │   ├── routers/
│   │   │   ├── notes.py
│   │   │   └── action_items.py
│   │   └── services/
│   │       └── extract.py      # Extraction logic (heuristics + LLM)
│   ├── frontend/               # Static HTML/CSS/JS
│   │   └── index.html
│   └── tests/
│       └── test_extract.py
│
├── week4/                      # Claude Code automation
│   ├── backend/                # FastAPI backend
│   │   ├── app/
│   │   │   ├── main.py         # App entry point
│   │   │   ├── models.py       # SQLAlchemy models (Note, ActionItem)
│   │   │   ├── schemas.py      # Pydantic schemas
│   │   │   ├── db.py           # Database configuration
│   │   │   ├── routers/        # API endpoints
│   │   │   │   ├── notes.py
│   │   │   │   └── action_items.py
│   │   │   └── services/
│   │   │       └── extract.py
│   │   └── tests/              # pytest suite
│   │       ├── conftest.py     # Test fixtures
│   │       ├── test_notes.py
│   │       ├── test_action_items.py
│   │       └── test_extract.py
│   ├── frontend/               # Static frontend
│   │   ├── index.html
│   │   ├── app.js
│   │   └── styles.css
│   ├── data/                   # SQLite DB + seed.sql
│   ├── docs/
│   │   └── TASKS.md            # Assignment tasks
│   ├── Makefile                # Build automation
│   ├── writeup.md              # Assignment documentation
│   └── pre-commit-config.yaml  # Pre-commit hooks config
│
├── week5/                      # Warp agentic development (same structure as week4)
│   ├── backend/
│   ├── frontend/
│   ├── data/
│   ├── docs/TASKS.md
│   └── Makefile
│
├── week6/                      # Security scanning (vulnerable app)
│   ├── backend/
│   ├── frontend/
│   ├── data/
│   ├── requirements.txt        # Older pinned versions (intentionally vulnerable)
│   └── pre-commit-config.yaml
│
├── week7/                      # Graphite code review
│   ├── backend/
│   ├── frontend/
│   ├── data/
│   ├── docs/TASKS.md
│   └── Makefile
│
└── week8/                      # Multi-stack builds
    └── (Student creates 3 different stack implementations)
```

## Build and Test Commands

### Initial Setup
```bash
# Create and activate Conda environment
conda create -n cs146s python=3.12 -y
conda activate cs146s

# Install Poetry
curl -sSL https://install.python-poetry.org | python -

# Install dependencies
poetry install --no-interaction
```

### Running Applications

**Week 2:**
```bash
poetry run uvicorn week2.app.main:app --reload
# Access at http://127.0.0.1:8000/
```

**Weeks 4-7 (each has its own Makefile):**
```bash
cd week4  # or week5, week6, week7
make run  # Starts server on http://localhost:8000
```

### Testing
```bash
# From week4/, week5/, week6/, or week7/ directory
make test                 # Run pytest suite

# Or manually
PYTHONPATH=. pytest -q backend/tests
```

### Code Quality
```bash
# Install pre-commit hooks (optional but recommended)
pre-commit install

# Run formatters/linters
make format               # Run black and ruff --fix
make lint                 # Run ruff check

# Or from repo root
black .
ruff check . --fix
```

### Database Seeding
```bash
make seed                 # Apply seed.sql if database is new
```

## Code Style Guidelines

### Python
- **Line Length**: 100 characters (configured in `pyproject.toml`)
- **Target Python**: 3.10, 3.11, 3.12
- **Import Style**: Use `from __future__ import annotations` for type hints
- **Type Hints**: Encouraged; use modern syntax (e.g., `list[str]` instead of `List[str]`)
- **String Quotes**: Double quotes preferred

### FastAPI Patterns
- Routers use `APIRouter` with `prefix` and `tags`
- Database sessions injected via `Depends(get_db)`
- Pydantic schemas in `schemas.py` separate from SQLAlchemy models
- Models use `model_validate()` for ORM-to-schema conversion

### SQLAlchemy Patterns
- Models inherit from `declarative_base()` (stored as `Base`)
- Columns use type annotations with SQLAlchemy types
- Relationships defined with explicit foreign keys
- Database path configurable via `DATABASE_PATH` environment variable

## Testing Instructions

### Test Structure
Tests use pytest with FastAPI's `TestClient`:

```python
# conftest.py provides the client fixture
def test_example(client):
    response = client.get("/notes/")
    assert response.status_code == 200
```

### Test Database
- Tests use a temporary SQLite database (created via `tempfile.mkstemp`)
- Database is created fresh for each test session
- `get_db` dependency is overridden in tests to use test database

### Running Specific Tests
```bash
pytest backend/tests/test_notes.py -v
pytest backend/tests/test_extract.py::test_specific_function -v
```

## Key Configuration Files

### `pyproject.toml`
- Poetry dependencies (FastAPI, SQLAlchemy, Pydantic, pytest, black, ruff)
- Black configuration (line-length: 100)
- Ruff configuration (lint rules)

### `pre-commit-config.yaml`
Located in `week4/`, `week5/`, `week6/`, `week7/`:
- black 24.4.2
- ruff v0.4.8
- end-of-file-fixer
- trailing-whitespace

### `Makefile` (weeks 4-7)
```makefile
run:      Start uvicorn with reload
test:     Run pytest
format:   Run black and ruff --fix
lint:     Run ruff check
seed:     Apply database seed
```

## Security Considerations

- **Week 6** intentionally contains vulnerable dependencies and code patterns for educational purposes
- Run `semgrep ci --subdir week6` to scan for security issues
- Common issues to fix: SQL injection, XSS, dependency vulnerabilities, unsafe deserialization

## Development Workflow Tips

1. **Always activate the Conda environment first**: `conda activate cs146s`
2. **Work in the specific week directory** when running make commands
3. **Environment variables**: Create `.env` files in week directories for `DATABASE_PATH` or API keys
4. **Database**: SQLite files are created in `data/` directory; safe to delete for fresh start
5. **Frontend**: Static files served from `frontend/` directory at `/static/` URL path

## LLM/AI Integration Points

- **Ollama**: Local LLM server (default models: mistral-nemo:12b, llama3.1:8b)
- **OpenAI**: API client configured via `OPENAI_API_KEY` environment variable
- **Extraction Service**: `extract.py` files show both heuristic and LLM-based approaches

## Assignment-Specific Notes

- **Week 4-7**: Share similar FastAPI architecture; differences are in tooling focus
- **Week 6**: Uses older pinned dependencies (see `requirements.txt`) with known vulnerabilities
- **Week 8**: Student creates three separate implementations; no starter code provided
