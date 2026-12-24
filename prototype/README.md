# AI Data Guard: prototype

AI Data Guard checks the quality of a user's financial data **before** they see it in Pocket. Code finds the problems, a cheap LLM (Lite) explains them to the user, and every number shown to the user is calculated by code, not by the model.

Interactive demo: https://sites.google.com/view/pocketaidataguard/full-page-embed

Dashboard with the analysis (Tableau Public): https://public.tableau.com/app/profile/iryna.sukhoverkhova/viz/Pocket/PocketAIInsights

## Why this feature

Analysis of the Pocket dataset (355 paid users, 342 AI insights) showed:

- The team's finding "AI Insights users renew 10 pp more often" is a correlation, not an effect: users who opened Insights in their first 10 days renew no more often (66.7% vs 72.4%), and after controlling for data quality the effect is not significant (p = 0.16).
- The main retention problem is unreliable bank data: 32% of paid users had a sync failure or a duplicate, and they renew 26 pp less often (53% vs 79%).
- 29 of 82 cancellations are data-related (price: 16), and all 95 support tickets are about data.
- On incomplete data 54% of AI insights show a wrong amount (4% on complete data).

## Pipeline: input -> processing -> output

| Stage | What happens | Cost |
| --- | --- | --- |
| 1. Input | Transactions for the 14-day window (amount, merchant, category, operation date, import date), sync_failed events, the user's category corrections | - |
| 2. Rules (code) | Duplicate: same merchant and amount within one day. Sync gap: a sync_failed event in the window. Category: the merchant's dominant category (75%+ of its transactions) differs from the assigned one. Amount: code recalculates the window total | $0 |
| 3. LLM (Lite) | Called only when a rule finds something. Gets the findings and up to 20 transactions, returns JSON: a short message and one action per finding | ~$0.0011 per call |
| 4. Validator | Every number in an AI Insights text is checked against the code's calculation and replaced if it differs | $0 |
| 5. Output | A card with a one-tap action (merge duplicate / reconnect bank / change category). On incomplete data Insights show "at least $X" instead of an exact amount | - |

**The feature never changes data on its own.** The user confirms every fix and can undo it.

## Test cases (real Pocket data)

| Case | Data problem | Insight showed | Actual | What Data Guard does |
| --- | --- | --- | --- | --- |
| U0002 / I0002 | None (control) | $71.55 | $71.55 | Checks pass, no LLM call |
| U0048 / I0043 | Carrefour $53.42 imported twice | $106.84 | $53.42 | Asks to merge the duplicate, holds the insight |
| U0018 / I0022 | Sync gap: a $44.63 purchase arrived 11 days late | $45.56 | $90.19 | "At least $45.56" + reconnect bank |
| U0006 / I0005 | Sync gap, then a duplicate after reconnect | $46.07 | $83.26 | Reconnect -> missing transactions arrive -> finds the Zalando duplicate |
| U0255 / I0215 | Groceries (Carrefour, Auchan) recorded as Shopping | $37.76 | $21.05* | Suggests "Groceries", the "Shopping up" insight is not shown |
| U0004 / I0004 | Complete data, model error | $41.47 | $31.90 | Validator replaces the number |

\* After the user's own correction of Auchan; with Carrefour also moved to Groceries, Shopping = $0.

## Unit economics

| Option | AI cost per paid user / month | Share of AI budget (incl. current Insights) | Renewal uplift needed to pay back |
| --- | --- | --- | --- |
| **Data Guard (Lite)** | **$0.0032** | **7.4%** | **+0.01 pp** |
| Daily AI Coach (Lite) | $0.153 | 25% | +0.42 pp |
| Daily AI Coach (Pro) | $1.35 | 166% (over budget) | +4.4 pp |

Assumptions: ~3 calls per paid user per month (the data shows 1.23 problem days per user per month), 2,000 input + 250 output tokens per call. Full formulas are in the "Unit economics" tab of the case spreadsheet.

**Why Lite, not Pro:** Pro makes fewer amount errors (2% vs 4%), but here all amounts are calculated by code, so paying ~9x more brings no benefit.

## How to test the effect

A/B test on new paid users with a connected bank, 50/50 at the first payment. Primary metric: first renewal. Guardrails: share of rejected suggestions (false positives) under 20%, notification opt-outs, AI cost within budget. MDE of 3 pp at a 71% baseline needs about 3,500 users per group.

## Limitations

- 400 users in the dataset, so confidence intervals are wide; the data is synthetic.
- The expected effect (about +2 pp) is a hypothesis for the A/B test, not a forecast.
