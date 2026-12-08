# AI-Assisted Personal Expense Tracker

**Design and Implementation of an AI-Assisted Personal Expense Tracking and Bank Transaction Categorisation System.** This is a BSc Computer Science final year project at Lagos State University (LASU).

Import CSV bank statements from several Nigerian bank accounts. The app cleans and categorises every transaction automatically, recognises transfers between your own accounts so they don't count as spending, and learns from your corrections.

## Structure

| Folder | What lives there |
|---|---|
| `frontend/` | React + TypeScript (Vite), Tailwind, Motion, Recharts. A responsive web app that can also be installed as a PWA. |
| `backend/` | FastAPI, SQLAlchemy 2.0, Alembic, PostgreSQL |
| `ml/` | Notebooks, `train.py` and `evaluate.py`. Only synthetic or anonymised data is committed. |
| `docs/` | Decision log, design notes, evaluation results (Chapters 3–4) |

See [CLAUDE.md](CLAUDE.md) for the full project brief and [docs/decisions.md](docs/decisions.md) for the design decisions.

## Privacy

Real bank statements are never committed. `.gitignore` blocks all `.csv`/`.xlsx` files except those under `ml/data/synthetic/`, `ml/data/labelled/` and `backend/tests/fixtures/`, and those folders must contain anonymised or synthetic data only.
