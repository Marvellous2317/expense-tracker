# CLAUDE.md — AI-Assisted Expense Tracker (Final Year Project)

## What this project is

**Full title:** Design and Implementation of an AI-Assisted Personal Expense Tracking and Bank Transaction Categorisation System.

This is my BSc Computer Science final year project at Lagos State University (LASU). It is also a product I want real people to use, test and give feedback on as soon as possible.

**The core idea:** a user exports bank statements as CSV files from one or more Nigerian bank accounts and imports them into the app. The app then:

1. Cleans and standardises every transaction into one format.
2. Categorises each transaction automatically from its description (narration). For example, "POS SHOPRITE LEKKI" is groceries.
3. Detects transfers between the user's own accounts and does not count them as spending. For example, money moved from my GTBank account to my Kuda account is a deduction from GTBank, but it is not an expense.
4. Shows low-confidence predictions for the user to confirm or correct, and learns from those corrections.
5. Shows spending analytics across all accounts or for one account.
6. (Later) Reads uploaded receipts with OCR and matches them to bank transactions.

**Why it matters (Nigerian context):**
- Open banking has not launched in Nigeria, so the app cannot pull transactions from banks automatically. Importing CSV statements is the realistic route.
- Bank narrations are short, abbreviated and inconsistent.
- Many people hold several accounts, and each bank app only shows its own transactions.
- Existing trackers rely on manual entry or put insights behind paywalls.

## Who I am and how I want you to work with me

- I am a frontend developer: strong in React, TypeScript, Tailwind and CSS. I am still learning backend work. I know some databases and REST APIs.
- **I have never done machine learning or OCR.** Teach me as we go.
- I prefer visual, analogy-based explanations and small hands-on exercises.
- When you write code, give me complete working code and explain what each change does and why.

### Learning mode (important)

This project will be examined. I must be able to explain and defend every part of it. Work with me in two tracks:

| Track | Areas | How to work |
|---|---|---|
| **Learn-it** | Backend (FastAPI, database, auth), the ML pipeline, OCR, evaluation | Explain the concept first, with an analogy. Let me attempt it, or build it step by step with me. Review my code instead of replacing it. Ask me to explain decisions back. |
| **Ship-it** | Frontend UI, styling, charts, animations, boilerplate, config | Move fast. Write it fully. |

Rules for every task:
- Before writing a new piece of backend or ML code, give a short plan: what we're building, the data flow, and the files touched.
- Keep changes small and testable. One feature at a time.
- Don't silently add libraries. Say what you're adding and why.
- When something is a design decision I'll need to defend (model choice, threshold, schema), flag it as a **Decision** with the reason, so I can use it in my Chapter Three write-up.

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | React + TypeScript (Vite), Tailwind CSS |
| Animation | Motion (Framer Motion) |
| Charts | Recharts |
| Data fetching | TanStack Query + Axios |
| Routing | React Router |
| Backend | FastAPI (Python), Pydantic v2 |
| ORM / migrations | SQLAlchemy 2.0 + Alembic |
| Database | PostgreSQL |
| ML | scikit-learn (TF-IDF + Multinomial Naive Bayes / Logistic Regression), pandas, joblib |
| OCR | Tesseract via pytesseract, with Pillow/OpenCV for image cleanup |
| Auth | JWT (access + refresh), passwords hashed with bcrypt/argon2 |
| Testing | pytest (backend), Vitest + Testing Library (frontend) |
| Type checking / lint | pyright, ruff (backend); ESLint, tsc (frontend) |
| Version control | Git + GitHub |

The ML model runs **inside the FastAPI service** (loaded once at startup with joblib). There is no separate ML server.

## Repository layout

```
/frontend        React app
/backend
  /app
    /api         route handlers (routers per resource)
    /models      SQLAlchemy models
    /schemas     Pydantic schemas
    /services    business logic (import, normalise, categorise, transfers, ocr)
    /ml          model loading + prediction wrapper
    /core        config, security, db session
  /alembic       migrations
  /tests
/ml
  /notebooks     experiments (EDA, baseline, model comparison, evaluation)
  /data          ONLY synthetic or anonymised data; real statements are git-ignored
  train.py       reproducible training script, outputs model artifact + metrics
  evaluate.py    produces metrics + confusion matrix for the report
/docs            design notes, diagrams, evaluation results for Chapters 3–4
```

## Data model (starting point)

- **users**: id, name, email, password_hash, created_at
- **accounts**: id, user_id, bank_name, account_name, account_number_last4, currency (default NGN), created_at
- **imports**: id, account_id, filename, bank_format, row_count, imported_at, status
- **transactions**: id, account_id, import_id, date, amount (Decimal, positive), direction (debit | credit), narration_raw, narration_clean, reference, balance_after, type (expense | income | transfer), category_id, predicted_category_id, confidence, categorised_by (rule | model | user), transfer_pair_id (nullable), receipt_id (nullable), dedupe_hash
- **categories**: id, name, is_system, user_id (nullable for custom categories)
- **corrections**: id, transaction_id, old_category_id, new_category_id, created_at. Belongs to the user and is deleted when they delete their data.
- **user_category_memory**: id, user_id, narration_key, category_id, hits, updated_at. The private per-user layer of the hybrid model (see docs/decisions.md D1).
- **training_examples**: id, narration_clean (anonymised), category_id, source (synthetic | anonymised_real | opted_in_correction), approved_by_admin, created_at. Has **no user_id**, so it survives a user deleting their data and cannot be traced back to them.
- **consents**: id, user_id, kind (terms | privacy | data_processing | share_corrections_for_training), version, granted (bool), created_at. Append-only log.
- **receipts**: id, user_id, image_path, merchant, date, total, raw_text, matched_transaction_id
- users also get **role** (user | admin). An admin manages training_examples and retraining but cannot browse users' transactions.

Money is stored as `Decimal`/`NUMERIC(14,2)`, never float.

Starting categories (expense): Groceries, Food & Dining (restaurants, takeaway, food delivery), Transport (ride-hailing, bus, keke, tolls), Fuel, Airtime & Data, Utilities (electricity, cable TV, water, waste), Rent & Housing, Household & Repairs, Education, Healthcare & Pharmacy, Personal Care (salon, barbing, gym), Clothing & Fashion, Shopping & Electronics, Entertainment & Leisure, Subscriptions (streaming, apps), Betting & Gaming, Family & Dependants (support to parents, siblings, children), Gifts & Donations (tithe, offering, zakat, charity, celebrations), Loans & Repayments, Insurance, Bank Charges & Levies (transfer fees, SMS alerts, stamp duty, VAT, card maintenance), Cash Withdrawal (ATM and POS-agent cash-out), Savings & Investments, Transfers to Others, Other.
Income: Salary & Wages, Business Income, Money Received, Refunds & Reversals, Interest & Returns.
Own-account transfers are not a category: they are `type = transfer`.

**POS rule (Decision D2):** cash-out at an ATM or POS agent goes to Cash Withdrawal and counts as spending. A card payment at a merchant's POS terminal (`POS PURCHASE SHOPRITE ...`) is categorised by the merchant instead.

**Consents:** at sign-up, collect terms, privacy notice and data-processing consent, which are required and versioned. Sharing corrections for model training is a separate opt-in, off by default and changeable in settings. Users can export and delete all their data, in line with the Nigeria Data Protection Act 2023.

## Core pipeline

1. **Import:** the user uploads a CSV for a chosen account. Detect the bank format with a column-mapping config per bank, and let the user map columns manually if the format is unknown. Parse dates, amounts and debit/credit. Skip duplicates using a hash of account + date + amount + narration + reference.
2. **Normalise:** clean the narration (uppercase, strip reference numbers, terminal IDs and repeated text; keep merchant words) and store both raw and clean versions.
3. **Transfer detection:** flag a probable own-account transfer when:
   - the counterparty name in the narration matches the user's own name, or
   - a debit in one of the user's accounts matches a credit of the same amount in another of their accounts within ±2 days.
   Mark both sides `type = transfer`, link them with `transfer_pair_id`, and let the user confirm or reject.
4. **Categorise:** run the rule-based baseline first (keyword dictionary). Then run the ML model, which returns a category and a probability. If confidence is below a threshold (start at 0.6, tune it from evaluation), mark the transaction "needs review".
5. **Review and correct:** a review screen lists flagged transactions. Each correction is saved to `corrections`, and later retraining includes these labels.
6. **Analytics:** totals by category, period and account, plus an all-accounts view. Transfers are excluded from spending.

## ML plan (Learn-it track)

- **Data:** my own anonymised statements plus synthetic narrations in Nigerian bank formats (NIP transfers, POS, web payments, USSD, airtime, bank charges). Label a few hundred rows by hand first. Never commit real names or account numbers.
- **Baseline:** a keyword rule classifier, needed for the comparison in my evaluation.
- **Models:** TF-IDF (word and character n-grams) with Multinomial Naive Bayes, and with Logistic Regression.
- **Split:** a stratified train/test split. Keep the test set fixed for every comparison.
- **Metrics:** accuracy, precision, recall, F1 (macro and weighted) and a confusion matrix. Save the results to `/docs` for Chapter Four.
- **Experiments the report needs:**
  1. Rule-based baseline vs ML model, compared on F1.
  2. Model accuracy before vs after adding user corrections, on the same test set.
  3. Transfer detection: share of hand-labelled own-account transfers correctly identified.
  4. (Later) OCR: share of fields correctly extracted (merchant, date, total) and receipts correctly matched.
- Version every trained model artifact and log its metrics, so results are reproducible.

## Frontend feel

- Inspiration: **Fruitful** for live, animated, friendly interactions, and **Expensify** for the product idea.
- Key moment: on import, transactions animate into category groups as they are categorised. Low-confidence ones pause and ask for review, and totals update live when the user corrects one.
- Calm, non-stressful tone around money. Mobile-friendly, because most users will be on phones.
- Use Naira (₦) formatting throughout.

## Decisions already made

These are logged in full in `docs/decisions.md`.
- **Data:** sample CSVs made from real statements or written by hand. Direct bank integration is "future work" for scaling up.
- **Hybrid learning (D1):** private per-user memory, then rules, then a global model trained on anonymised data plus opted-in corrections approved by an admin.
- **Test set (D3):** real, anonymised rows only. Synthetic rows are for training only.
- **Deploy (D4):** Vercel for the frontend, FastAPI on Vercel if bundle size and Tesseract allow (fallback: Docker on Render), Postgres on Neon.
- **Platform (D5):** a responsive, mobile-first web app that can also be installed as a PWA. Very interactive at every screen size. The design reference is in `docs/design-notes.md`.

## Timeline

The deadline is **2026-12-21** (two weeks from 2026-12-07). OCR is promised in objectives 3 and 4, so it cannot be cut entirely. It shrinks to a minimal version: extract merchant, date and total, then suggest a matching transaction.
- **Week 1 (Dec 7–13):** Phase 0 (repo, schema, auth, consents), Phase 1 (accounts, import, normalise, dedupe), Phase 2 (rules, transaction list, corrections), plus labelling data in parallel.
- **Week 2 (Dec 14–21):** Phase 3 (transfers), Phase 4 (ML + review queue), minimal OCR, Phase 5 (dashboard, animations, PWA, deploy), test users and evaluation results.

## Build order

1. **Phase 0:** repo setup, database schema and migrations, auth.
2. **Phase 1:** accounts and CSV import (with one or two bank formats), normalisation and deduplication.
3. **Phase 2:** rule-based categoriser, transaction list, manual categorise and correct.
4. **Phase 3:** transfer detection.
5. **Phase 4:** ML model (notebook first, then `train.py`, then wired into FastAPI), confidence and the review queue.
6. **Phase 5:** dashboards, animations, polish. Deploy for user testing.
7. **Phase 6 (stretch):** receipt OCR and matching. Cut this before cutting anything in Phases 1–5.

The goal is a usable version (Phases 0–3 plus basic analytics) in front of test users as early as possible.

## Out of scope

- Direct bank connections or open banking APIs.
- Making payments or transfers.
- Statement formats other than CSV (PDF import only if time allows).
- Budgeting advice, investments, business accounting.

## Privacy and data rules

- Bank statements are sensitive. Real statement files must never be committed; keep `/ml/data/raw/` git-ignored.
- Anonymise names and account numbers before any data is used for training.
- Store only the last 4 digits of account numbers.
- Users must be able to delete their data.

## Commands (fill in as the project is set up)

- Backend: `cd backend && uvicorn app.main:app --reload`, `pytest`, `pyright`, `ruff check .`, `alembic upgrade head`
- Frontend: `cd frontend && npm run dev`, `npm run lint`, `npm run build`, `npm test`
- ML: `cd ml && python train.py`, `python evaluate.py`
