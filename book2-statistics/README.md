# Book 2 · Statistics for Bankers and Finance Professionals

Put these five files in one folder, beside your notebooks (setup step 3 in the book).

| File | What it holds | Used in |
| --- | --- | --- |
| `loan_book.csv` | Book 1's 300 invented loans | Part I, Lessons 9, 13 |
| `applications.csv` | 5,000 invented personal loan applications with a twelve-month outcome | Parts II to V |
| `card_txns.csv` | 20,000 invented card transactions, a few of them frauds | Lessons 4, 7, 8, 12, 27 and others |
| `cash_demand.csv` | Invented daily cash paid out at a currency chest's linked branches, 2023 to 2026 | Lessons 3, 13, 22, 25, 26 |
| `account_opening.csv` | Invented turnaround times at three account-opening centres | Lessons 3, 17, 19, 29 |

**Check it worked.** In a new notebook in the same folder, run:

```python
import pandas as pd
apps = pd.read_csv("applications.csv")
print(apps.shape, f"default rate {apps['default_12m'].mean():.2%}")
```

It should print `(5000, 10) default rate 5.80%`.

`data/make_data.py` is the script that made the four Book 2 files (seed 2026). Running it writes identical copies into its own folder.

All rows are invented practice data. The shapes follow what such data looks like (skewed amounts, rare frauds and defaults, weekly and festival cycles in cash); they are not copies of any bank's figures.
