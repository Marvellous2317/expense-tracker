# Decision log

Each entry is a design decision to defend in Chapter Three. Format: what was decided, why, and what alternatives were rejected.

## D1. Hybrid learning: a shared base model plus private per-user memory

**Decision:** categorisation runs in three layers, in this order:

1. **Per-user memory** (private): when a user corrects a transaction, the app remembers *their* mapping for that cleaned narration or merchant ("ADEBAYO STORES → Groceries"). The next matching transaction for that user is categorised by this memory with high confidence. Only that user's own data is used.
2. **Rule-based baseline** (shared, no user data): a keyword dictionary.
3. **Global ML model** (shared): TF-IDF + Naive Bayes / Logistic Regression, trained only on synthetic and anonymised data.

User corrections reach the **global** model only when the user has **opted in**. They are first anonymised (names and account numbers removed, only the cleaned narration and category kept), and an **admin approves the batch** before retraining.

**Why:** users improve right away (layer 1) and everyone improves over time (layer 3), while no user can ever see another user's data. The global model only ever sees anonymised narration text, never raw rows. An admin role is needed for the retraining pipeline but cannot read users' transactions through the app.

**Rejected:** a single shared model trained directly on all corrections (it mixes user data, and one user's mistakes affect everyone). Purely per-user models (each user has too little data to train a model).

## D2. Cash withdrawal at POS agents is spending (category: Cash Withdrawal)

**Decision:** cash taken out at an ATM or a POS agent is classed as **Cash Withdrawal**, type `expense`. Once money becomes cash it is treated as spent, because the app cannot see what the cash buys.

**Note:** a *card payment at a merchant's POS terminal* (e.g. `POS PURCHASE SHOPRITE LEKKI`) is not a withdrawal. It is categorised by the merchant (Groceries). Only cash-out (ATM, or a transfer to a POS agent for cash) counts as Cash Withdrawal.

## D3. The fixed test set contains only real, anonymised rows

**Decision:** synthetic narrations can be used for training but never for testing. The fixed test set is real statement rows with names and account numbers replaced.

**Why:** template-generated narrations are easier than real ones, so testing on them would inflate the accuracy numbers.

## D4. Deployment target: Vercel (to verify during Phase 5)

**Decision:** the frontend goes on Vercel. The backend tries Vercel's Python (FastAPI) runtime, with PostgreSQL hosted on Neon (available through the Vercel Marketplace).

**Risks to check before relying on it:**
- the size limit on serverless function bundles (scikit-learn, numpy and scipy are large);
- Tesseract is a system binary, which a serverless function cannot easily install.

**Fallback:** run the FastAPI backend as a Docker container on Render (or a similar host), and keep the frontend on Vercel.

## D5. Responsive web app plus PWA

**Decision:** one React codebase, designed mobile-first and fully responsive, and installable as a Progressive Web App (PWA) on desktop and mobile.
