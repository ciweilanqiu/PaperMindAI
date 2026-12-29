# Contributing to PaperMindAI

Thank you for your interest in contributing to **PaperMindAI**! Whether you are fixing a bug, improving RAG grounding, adding tests, polishing accessibility, or updating documentation, your contributions are welcome.

---

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [Local Development Setup](#local-development-setup)
- [Branch & Commit Conventions](#branch--commit-conventions)
- [Code Quality & Testing Checks](#code-quality--testing-checks)
- [Finding Issues to Work On](#finding-issues-to-work-on)
- [Issue Selection & Assignment Workflow](#issue-selection--assignment-workflow)
- [Pull Request Process](#pull-request-process)

---

## Code of Conduct

All contributors and maintainers are expected to follow our [Code of Conduct](CODE_OF_CONDUCT.md). Please keep discussions respectful, constructive, and welcoming.

---

## Getting Started

1. **Fork** the repository on GitHub (`sat-06/PaperMindAI`).
2. **Clone** your fork locally:
   ```bash
   git clone https://github.com/<your-username>/PaperMindAI.git
   cd PaperMindAI
   ```
3. **Add the upstream remote**:
   ```bash
   git remote add upstream https://github.com/sat-06/PaperMindAI.git
   ```
4. Read [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) to understand the backend, frontend, and memory-constrained AI pipeline.

---

## Local Development Setup

### Prerequisites

- Python 3.11+ (3.12 or 3.13 recommended)
- Node.js 20+ and npm
- Git
- Optional for live AI features: a Sarvam AI API key (`SARVAM_API_KEY`). **Note:** All unit/integration tests and Demo Mode run offline without an API key.

### 1. Backend Setup

```bash
cd backend
python -m venv .venv
# Linux/macOS:
source .venv/bin/activate
# Windows PowerShell:
.\.venv\Scripts\Activate.ps1

pip install -r requirements-dev.txt
cp .env.example .env
```

Download and verify the quantized ONNX embedding model (~23 MB):

```bash
python scripts/download_onnx_model.py --output-dir ./models/all-MiniLM-L6-v2-onnx
```

Run database migrations (defaults to local SQLite if `DATABASE_URL` is not PostgreSQL):

```bash
python -m alembic upgrade head
```

Start the FastAPI dev server:

```bash
uvicorn app.main:app --reload --port 8000
```

### 2. Frontend Setup

In a separate terminal:

```bash
cd frontend
npm install
cp .env.example .env
npm run dev
```

The Vite dev server runs at `http://localhost:5173` and proxies `/api` requests to `http://localhost:8000`.

---

## Branch & Commit Conventions

### Branch Naming

Create a descriptive branch from the default branch before making changes:

- `feat/<short-description>` — new features or enhancements (e.g. `feat/export-bibtex-citations`)
- `fix/<short-description>` — bug fixes (e.g. `fix/rag-citation-filtering`)
- `docs/<short-description>` — documentation updates (e.g. `docs/setup-troubleshooting`)
- `test/<short-description>` — test coverage additions (e.g. `test/ocr-fallback-cases`)
- `refactor/<short-description>` — internal code cleanup without behavior changes
- `ci/<short-description>` — CI/CD workflow improvements

### Commit Messages

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```text
<type>(<optional-scope>): <concise imperative summary>
```

Examples:
- `fix(rag): filter out low-similarity chunks below score threshold`
- `feat(frontend): add keyboard escape handling to modal dialogs`
- `test(backend): cover malformed Sarvam JSON responses`
- `docs(readme): align tech stack table with pypdf and Sarvam Doc AI`

---

## Code Quality & Testing Checks

Please run all checks locally before opening a Pull Request:

### Backend

```bash
cd backend
ruff check app tests scripts
pytest -v
```

### Frontend

```bash
cd frontend
npm run typecheck
npm test
npm run build
```

### Important Constraints for Contributors

- **Memory Budget Awareness:** The backend targets free-tier deployment (512 MB RAM). Avoid adding heavy ML frameworks (PyTorch, Transformers, SentenceTransformers) to `requirements.txt` or eager-importing heavy libraries at app startup (`test_lazy_startup_imports_without_heavy_libs` enforces this).
- **Secrets:** Never commit `.env` files, API keys, tokens, or local database/upload artifacts.
- **User Isolation:** All database queries and FAISS vector lookups must remain strictly scoped by `user_id`.

---

## Pull Request Process

## Pull Request Process

Before opening a Pull Request, ensure that:

1. The issue has been assigned to you by a maintainer.
2. Your implementation follows the approved approach or subsequent maintainer guidance.
3. Your branch is up to date with the latest changes from the main repository.
4. Your changes are focused and limited to the assigned issue.
5. You have run the relevant backend and frontend checks locally.

When opening a Pull Request:

1. Fill out the [Pull Request Template](.github/PULL_REQUEST_TEMPLATE.md).
2. Clearly describe the changes and their purpose.
3. Reference the assigned issue using `Closes #<issue-number>` or an appropriate issue reference.
4. Provide relevant screenshots or test results when applicable.
5. Ensure all GitHub Actions CI checks pass.

After submitting your PR:

- Respond to maintainer review feedback and push necessary corrections.
- Avoid opening additional issue-related PRs while your current contribution is still under review, unless a maintainer approves otherwise.
- Do not merge your own PR. Wait for maintainer review and approval.
- Maintainers will decide when a PR is ready to merge.

PRs that do not follow the repository's contribution and assignment workflow may be asked to make corrections or may not be considered for merging.

---

## Finding Issues to Work On

- Look for issues labeled **`good first issue`** if you are new to the codebase.
- Browse [docs/ROADMAP.md](docs/ROADMAP.md) for curated beginner, intermediate, and advanced contribution ideas across Backend, AI/ML, Frontend, Testing, and Documentation.

## Issue Selection & Assignment Workflow

To ensure fair contribution opportunities, avoid duplicate work, and maintain smooth coordination, all contributors must follow this workflow before starting an issue.

### Step 1: Find an Issue

- Browse the open issues in the repository.
- Look for issues labeled `good first issue`, `help wanted`, or other relevant labels.
- Read the complete issue description, requirements, and acceptance criteria before expressing interest.

### Step 2: Express Interest

Before starting any implementation, comment on the issue with:

1. A brief statement expressing your interest in working on the issue.
2. Your understanding of the problem.
3. Your proposed implementation approach.
4. Any relevant technical considerations or questions.

### Step 3: Wait for Maintainer Approval and Assignment

- Do not start implementation or submit a PR until a maintainer has reviewed your proposed approach and assigned the issue to you.
- Assignment confirms that the issue is reserved for you.
- Maintainers may request modifications to your proposed approach before approving the work.
- Expressing interest does not guarantee assignment.

### Step 4: Work on One Issue at a Time

- Each contributor should actively work on only one assigned issue at a time.
- Complete the implementation and address review feedback on your current PR before requesting another issue.
- If you are blocked or unable to continue, inform the maintainer.
- Do not start working on multiple assigned issues simultaneously without prior maintainer approval.

### Step 5: Submit Your Pull Request

- Create a focused PR addressing the assigned issue.
- Reference the assigned issue in the PR description using `Closes #<issue-number>` or an appropriate reference.
- Follow the repository's PR template and testing requirements.
- Respond to review feedback and make requested changes.

### Important Guidelines

- Issues are assigned based on the quality and feasibility of the proposed approach and maintainer approval.
- Do not submit unsolicited PRs for issues assigned to other contributors.
- Multiple contributors must not independently implement the same issue unless explicitly coordinated by a maintainer.
- Maintainers reserve the right to close duplicate, unapproved, or out-of-scope PRs.
- Maintainers may unassign an issue if a contributor is inactive or does not communicate progress.

**Remember:** Comment first, explain your approach, wait for approval and assignment, and only then start coding.