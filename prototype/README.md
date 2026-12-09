# AI Data Guard: prototype

AI Data Guard is a background check of financial data quality. It runs after each bank sync and **before** the balance and AI Insights are shown to the user.

Interactive demo: https://sites.google.com/view/pocket-ai-data-guard/full-page-embed

## Pipeline: input → processing → output

| Stage | Component | What happens | Result |
|---|---|---|---|
| **1. Input** | Open Banking ingestion | Receives transaction batches, the sync status, and both the operation date and the import date | Queue of raw transactions, plus a flag for any sync gaps |
| **2. Processing** | Rules + LLM (Pro) | **Rules:** an import lag over 48 hours or a sync error marks the data as incomplete. **LLM:** finds duplicates and checks categories, each with a confidence score | Clean transactions, hidden duplicates, corrected categories and a "ready for insights" status |
| **3. Output** | Adaptive UI + AI Insights gate | A banner about delayed bank data and one-tap category confirmation. **AI insights are generated only on complete data** | Wrong insight amounts drop from 25–27% (incomplete data) toward 2–4% (complete data) |

**Guardrail.** At confidence ≥ 0.92 the system fixes the data automatically. At 0.70–0.91 it never changes data silently and asks the user to confirm in one tap.

## Test cases on real Pocket data

### Case 1: complete, clean data (baseline)
**User U0002** (DE, bank connected, renewed).

- **Input.** Sync status OK. Transactions over the last 14 days: E00027 (Metro ticket, $11.17), E00028 (Bolt, $34.20), E00029 (Mall Shop, $26.18). Every transaction was imported on the day it happened.
- **Processing.**
  - Import lag is 0 days.
  - No duplicates were found by merchant, amount and date ±1 day.
  - Category confidence is 0.99.
  - Result: `data_completeness = complete`.
- **Output.** Nothing changes in the UI. AI Insights are allowed, and insight I0002 ($71.55 for 14 days) is correct. The user gave 👍 and renewed.

### Case 2: sync failure + duplicate (incomplete data)
**User U0006** (PL, bank connected, cancelled with reason `missing_transactions`).

- **Input.** Sync failures on 24.08 and 27.08. Zalando $19.23 (E00078) happened on 25.08 but was imported only on 04.09. A duplicate of it (E00080) was imported too.
- **Processing:**
  - **On 28.08:** a sync gap longer than 48 hours is found, so `data_completeness = incomplete`.
  - **On 04.09:** E00080 exactly matches E00078 (same merchant, amount and date), so it is classified as a duplicate with confidence 0.98.
- **Output:**
  - **On 28.08:** a banner says "Your bank is delaying transactions for 24–27.08". Insight **I0005 is blocked**: it would have shown $46.07 while the real spend was $83.26 (−45%).
  - **On 04.09:** the duplicate is hidden automatically and can be restored in one tap.

### Case 3: delayed import + uncertain category (gray zone)
**User U0014** (UK, bank connected, cancelled).

- **Input.** Transactions from 23.07 were imported on 01–04.08, a delay of 9–12 days. Zalando $78.10 (E00177) was categorised as *Shopping*, and the user changed it to *Dining*.
- **Processing.**
  - The delayed import is detected, so `data_completeness = incomplete`.
  - The category for E00177 has confidence 0.78, which falls in the gray zone. The system does not change it and prepares a one-tap question instead.
- **Output.**
  - A banner warns that July data is still being updated.
  - A one-tap prompt asks the user to confirm the category of E00177.
  - Insight **I0017 is postponed** until the sync completes: it would have shown $151.39 instead of $207.77, and the user gave it 👎.
