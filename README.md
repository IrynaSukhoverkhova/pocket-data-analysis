# Pocket: AI Insights & Retention Analysis

IT School 2027 case study. **Pocket** is a B2C personal-finance app: bank import or manual entry, spending categories, budgets and **AI Insights** (personal tips based on the last 14 days of spending). After a 7-day free trial the subscription costs **$9.99/month**.

**The business question.** The product team saw that users who open AI Insights renew about 10 p.p. more often. Their plan was to launch a **Daily AI Coach** that analyses every paid user's spending each day. Before building it, the case asks three things:

1. Is the claim true?
2. What is the real retention problem?
3. Which AI feature should come first?

> Data is synthetic: 400 users who signed up 1 Jul – 10 Aug 2026, 5,633 app events and 342 AI insights.
>
> **Interactive dashboard (Tableau Public):** [Pocket: retention and data quality](https://public.tableau.com/app/profile/iryna.sukhoverkhova/viz/Pocket/PocketAIInsights)

---

# Key findings
1. "AI Insights increase retention": not confirmed
| Paid users | First renewal |
|---|---|---|
| Did not open AI Insights | 161 | 65.2% |
| Opened AI Insights | 194 | 75.8% |

The raw gap is **+10.6 p.p.**, but it is mostly about *who* opens insights:
- **Without a bank connection the gap reverses.** Openers renew at 71.4%, non-openers at 80.8%.
- **Non-openers hit data problems more often** (58% vs 43%), and data problems are the strongest churn driver.
- **Controls remove significance.** In a logistic regression with data quality and bank connection as controls, the opener effect is no longer significant (**p ≈ 0.16**).

This is observational data, so only an A/B test can prove a causal effect.

![Openers vs non-openers by data quality](images/insights_vs_data_quality.png)

### 2. The main retention problem: bank import data quality
Users with a connected bank renew **less often** than users who type transactions in manually (69.1% vs 78.1%). The cause is broken data.

![Churn drivers](images/churn_drivers.png)

- **Every data problem cuts renewal by 20–28 p.p.** This holds for sync failures, duplicate transactions, wrong categories and support tickets.
- **35.4% of cancellations (29 of 82)** name a data problem in the exit survey: missing transactions, wrong categories, duplicates, an unreliable bank connection or a wrong balance.

### 3. AI Insights are often wrong on incomplete data
I audited all 342 insights against the real spend in their 14-day window.

| Data at the moment of the insight | Insights | Wrong amount (≥5% off) | 👎 rate |
|---|---|---|---|
| Complete | 279 | 4.3% | 6.8% |
| Incomplete (not yet imported, duplicate, wrong category, sync gap) | 63 | **54.0%** | **30.2%** |

A Daily AI Coach built on the same data would send these errors to every user every day.

---

## Recommendation: AI Data Guard
**AI Data Guard** is a background check of financial data quality that runs *before* the balance and AI insights are shown.

- **Audience.** Paid users with a connected bank: 79% of the paid base.
- **What it does:**
  - finds and hides duplicate transactions;
  - flags sync gaps (more than 48 hours) and shows the user a banner about them;
  - suggests the correct category;
  - **blocks AI insights until the data is complete.**
- **Main risk and guardrail.** The risk is that two real purchases get merged as a duplicate. To prevent it, the system changes data automatically only at confidence ≥ 0.92. At 0.70–0.91 it asks the user to confirm in one tap.
- **How to validate it.** Run an A/B test on new paid users with a connected bank.
  - Primary metric: first renewal rate.
  - Secondary metrics: support tickets, manual category fixes and 👎 on insights.

Pipeline and test cases on real Pocket users: [prototype/README.md](prototype/README.md).

### Unit economics (model base: 5,223 paid users)
| Scenario | AI cost / user / month | All AI as % of net revenue (limit 10%) | Cost for base / month | Renewal uplift needed to break even |
|---|---|---|---|---|
| **AI Data Guard (Pro)**, recommended | $0.102 | 1.91% ✅ | $533 | **+0.34 p.p.** |
| AI Data Guard (Lite) | $0.011 | 0.84% ✅ | $58 | +0.04 p.p. |
| Daily AI Coach (Lite) | $0.153 | 2.51% ✅ | $799 | +0.52 p.p. |
| Daily AI Coach (Pro) | $1.350 | 16.6% ❌ over budget | $7,051 | +5.46 p.p. |

These figures use the following assumptions:
- **Revenue.** Net revenue is $8.49 per payment, after the 15% platform fee.
- **Current AI cost.** The existing AI Insights spend of $0.06 per user per month is included.
- **Lifetime value.** A user who passes the first renewal pays 4 more months.
- **AI Data Guard volumes are my own assumption:** 8 checks per user per month, each with 2,500 input and 350 output tokens.

---

## Repository structure
```
├── data/
│   ├── users.csv              # 400 users: trial, payments, first renewal, cancel reason
│   ├── app_events.csv         # transactions, duplicates, sync failures, category fixes, insight opens, tickets
│   └── ai_insights.csv        # 342 insights shown to users with the claimed amount and feedback
├── notebooks/
│   └── pocket_retention_analysis.ipynb   # full analysis, reproduces every number above
├── results/
│   ├── churn_drivers.csv
│   ├── insight_audit.csv      # per-insight check: actual spend, error, data-quality flags
│   └── unit_economics.csv
├── prototype/
│   └── README.md              # AI Data Guard: input → processing → output + 3 test cases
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
Python (pandas, statsmodels, scipy, matplotlib), Google Sheets, LLMs (Claude, Gemini).

I used the LLMs to design the prototype and for code review. Every number in this README is recalculated in the notebook from the raw tables.
