# Pocket: AI Insights & Retention Analysis

IT School 2027 case study. **Pocket** is a B2C personal-finance app: bank import or manual entry, spending categories, budgets and **AI Insights** (personal tips based on the last 14 days of spending). After a 7-day free trial the subscription costs **$9.99/month**.

**The business question.** The product team saw that users who open AI Insights renew about 10 p.p. more often. Their plan was to launch a **Daily AI Coach** that analyses every paid user's spending each day. Before building it, the case asks three things:

1. Is the claim true?
2. What is the real retention problem?
3. Which AI feature should come first?

> Data is synthetic: 400 users who signed up 1 Jul – 10 Aug 2026, 5,633 app events and 342 AI insights.

**Interactive dashboard (Tableau Public):** [Pocket: retention and data quality](https://public.tableau.com/app/profile/iryna.sukhoverkhova/viz/Pocket/PocketAIInsights)  
**Clickable prototype:** [AI Data Guard](https://sites.google.com/view/pocketaidataguard/full-page-embed) · pipeline and test cases: [prototype/README.md](prototype/README.md)

---

## Key findings

### 1. "AI Insights increase retention": not confirmed

| | Paid users | First renewal |
|---|---|---|
| Did not open AI Insights | 161 | 65.2% |
| Opened AI Insights | 194 | 75.8% |

The raw gap is **+10.6 p.p.**, but it is a correlation, not an effect:

- **Early openers do not renew more often.** Users who opened Insights in their first 10 days after payment (before any cancellation; the earliest cancellation is on day 10) renew at 66.7% vs 72.4% for the rest.
- **Reverse causality.** Nobody opens Insights after cancelling, so users who stay simply keep using the app.
- **Openers have fewer data problems** (24% vs 42% had a sync failure or a duplicate), and data problems are the strongest churn driver.
- **Controls remove significance.** In a logistic regression with data quality and bank connection as controls, the opener effect is no longer significant (**p = 0.16**).
- **Without a bank connection the gap reverses:** openers renew at 71.4%, non-openers at 80.8%.

This is observational data, so only an A/B test can prove a causal effect.

![Openers vs non-openers by data quality](images/insights_vs_data_quality.png)

### 2. The main retention problem: bank import data quality

**32% of paid users (113 of 355) had a sync failure or a duplicate transaction. They renew at 53% vs 79% for everyone else: a 26 p.p. gap.** Users with a connected bank renew less often than users who enter transactions manually (69.1% vs 78.1%).

![Churn drivers](images/churn_drivers.png)

- **29 of 82 cancellations** name a data problem in the exit survey (missing transactions, wrong categories, duplicates, an unreliable bank connection, a wrong balance, wrong insights). Price is named by 16.
- **All 95 support tickets are about data:** sync issues (40), duplicate charges (21), wrong categories (19), wrong insight amounts (15).

### 3. AI Insights are often wrong on incomplete data

I audited all 342 insights against the real spend in their 14-day window.

| Data at the moment of the insight | Insights | Wrong amount (≥5% off) |
|---|---|---|
| Complete | 279 | 4.3% |
| Incomplete (not yet imported, duplicate, wrong category, sync gap) | 63 | **54.0%** |

Wrong insights get 👎 in 46% of cases (6% for correct ones), and users who saw a wrong insight renew at 59% vs 80%. A Daily AI Coach built on the same data would send these errors to every user every day.

---

## Recommendation: AI Data Guard

**AI Data Guard** checks the quality of a user's data *before* they see it in Pocket. Code finds the problems, a cheap LLM (Lite) explains them to the user, and every number shown to the user is calculated by code, not by the model.

- **Audience.** Paid users with a connected bank: 79% of the paid base (39% of them had a sync failure or a duplicate in their first month).
- **What it does:**
  - code rules find duplicates (same merchant and amount within a day), sync gaps (a sync_failed event in the window) and suspicious categories;
  - only when something is found, Lite writes a short explanation with a one-tap action: merge the duplicate, reconnect the bank, change the category;
  - on incomplete data AI Insights show "at least $X" instead of an exact amount, and a validator checks every number in the insight text.
- **Main risk and guardrail.** The risk is that two real purchases get flagged as a duplicate or a correct category gets changed. **The feature never changes data on its own:** the user confirms every fix and can undo it; uncertain findings are phrased as questions.
- **How to validate it.** A/B test on new paid users with a connected bank, 50/50 at the first payment.
  - Primary metric: first renewal rate.
  - Secondary metrics: share of wrong insights, data-related tickets, 👎, data-related cancellations.
  - Guardrails: rejected suggestions (false positives) under 20%, notification opt-outs, AI cost within budget.
  - An MDE of 3 p.p. at a 71% baseline needs about 3,500 users per group.

### Unit economics (model base: 5,223 paid users)

| Scenario | AI cost / user / month | All AI as % of AI budget (limit: 10% of net revenue) | Cost for base / month | Renewal uplift needed to break even |
|---|---|---|---|---|
| **AI Data Guard (Lite)**, recommended | **$0.0032** | **7.4%** ✅ | **$17** | **+0.01 p.p.** |
| Daily AI Coach (Lite) | $0.153 | 25% ✅ | $799 | +0.42 p.p. |
| Daily AI Coach (Pro) | $1.350 | 166% ❌ over budget | $7,051 | +4.4 p.p. |

These figures use the following assumptions:
- **Revenue.** Net revenue is $8.49 per payment after the 15% platform fee; other variable costs are $0.90 per user per month.
- **Current AI cost.** The existing AI Insights spend of $0.06 per user per month is included in the budget share.
- **Lifetime value.** A user who passes the first renewal pays that renewal plus 4 more months.
- **AI Data Guard volumes are my own assumption:** about 3 Lite calls per user per month (the data shows 1.23 problem days per paid user per month), each with 2,000 input and 250 output tokens.
- **Why Lite, not Pro.** Pro makes fewer amount errors (2% vs 4%), but here all amounts are calculated by code, so paying ~9x more brings no benefit.

---

## Repository structure
```
├── data/
│   ├── users.csv              # 400 users: trial, payments, first renewal, cancel reason
│   ├── app_events.csv         # transactions, duplicates, sync failures, category fixes, insight opens, tickets
│   └── ai_insights.csv        # 342 insights shown to users with the claimed amount and feedback
├── notebooks/
│   └── pocket_retention_analysis.ipynb   # retention analysis and insight audit
├── results/
│   ├── churn_drivers.csv
│   ├── insight_audit.csv      # per-insight check: actual spend, error, data-quality flags
│   └── unit_economics.csv     # AI Data Guard (Lite) vs Daily AI Coach (Lite / Pro)
├── prototype/
│   └── README.md              # AI Data Guard: input → processing → output + 6 test cases
├── images/                    # charts used in this README
└── requirements.txt
```

## How to run
```bash
pip install -r requirements.txt
cd notebooks
jupyter notebook pocket_retention_analysis.ipynb
```

## Tools
Python (pandas, statsmodels, scipy, matplotlib), Google Sheets, Tableau Public, LLMs (Claude, Gemini).

I used the LLMs for the analysis code, the prototype and code review, and checked the results myself: amounts against the original data, test cases against the raw rows, and formulas in the case spreadsheet.
