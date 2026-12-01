# Job board applications: Jul–Sep 2026 work sample

Answers three questions about 1,206 (made-up) applications: hires by source, the effect of finishing all application steps, and reply speed for paid vs unpaid roles.

## What's here

| File | What it is |
|---|---|
| `NOTE.md` | The ~200-word note to the manager: answers, recommendation, data caveats |
| `analysis.ipynb` | All the work: load → clean → Q1 → Q2 → Q3 → chart, with outputs saved |
| `output/chart_reply_time_paid_vs_unpaid.png` | The chart (answers Q3) |
| `output/applications_clean.csv` | Cleaned data (1,200 rows) written by the notebook |
| `data/job-board-applications.csv` | The raw dataset as provided |
| `requirements.txt` | Python packages |

## Re-run it

```bash
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace analysis.ipynb
```

The notebook reads only `data/job-board-applications.csv`, uses no randomness, and stops with an error if the data
breaks any sanity check, so a re-run reproduces the same numbers. Tested with Python 3.13, pandas 3.0, matplotlib 3.11 and scipy 1.18.

## Key results

| Question | Answer |
|---|---|
| Q1: best source (hires per 100 applications) | Referral 10.7, email 8.1, search 5.7, college 3.4, social 2.3. **Not consistent by role:** referral leads in Design and Marketing, email in Software, search in Data and Finance, college in Operations. Hire counts per role are small (1–16). |
| Q2: all 4 steps vs fewer | Shortlisted 48.4% vs 9.3%: **+39.1 percentage points (5.2×)**, holds in every role |
| Q3: reply time, paid vs unpaid | Median **3 vs 7 days**. Never heard back: **13.1% vs 29.6%** (19.5% overall). Stable across months; worth acting on. |

## Data cleaning

| Issue | Fix |
|---|---|
| 6 exact duplicate rows | Dropped, leaving 1,200 rows |
| `work_mode` spelling (`On-site`, `Hybrid`, `Remote`) | Lower-cased and `-` changed to `_` |
| 15 blank `source` values | Labelled `unknown`; kept in totals, not ranked |
| Blank `days_to_first_reply` | Treated as "no reply (yet)" |
| 11 applicants shortlisted with 0 steps done | Kept, flagged in `flag_shortlisted_0_steps` |

## Method notes

- Rates come with 95% Wilson intervals because counts are small (64 hires in total). Differences are tested with Fisher's exact test (Q1), chi-square (Q2, Q3 no-reply share) and Mann-Whitney (Q3 reply times).
- Reply speed is measured on replied applications only, using the median because the data is skewed. The no-reply share is reported separately.
- To check whether "no reply" is just "not yet", I compared no-reply shares by application month. September is no higher than July.

