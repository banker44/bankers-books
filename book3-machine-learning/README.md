# Book 3 · Machine Learning for Bankers and Finance Professionals

All the practice files for the book, with a data card for each: what a row is, what each column means, and which published figures its numbers were set to match.

## Download

| Download | What is inside | Size |
| --- | --- | --- |
| [Book3_ML_practice_files.zip](https://github.com/banker44/bankers-books/releases/download/book3-v1/Book3_ML_practice_files.zip) | 18 CSV files, the SQLite database `bank.db`, and all data cards as one PDF. Everything Lessons 1 to 30 and 33 to 40 need | about 25 MB |
| [Book3_ML_deep_learning_files.zip](https://github.com/banker44/bankers-books/releases/download/book3-v1/Book3_ML_deep_learning_files.zip) | `kyc_images.npz` and `card_sequences.npz`, for Lessons 31, 32 and 40 | about 115 MB |

Unzip both into one folder, for example `ML_Book` in your Documents, and keep your notebooks beside the files. Then run the first test in *Before you begin*. It should print `(50000, 16) bad rate 2.60%`.

## The files

| File | What a row is | Lessons | Data card |
| --- | --- | --- | --- |
| `retail_loans.csv` | One personal loan application that was approved and booked, January 2024 to June 2025 | 1, 2, 3, 4, 5, 7, 8, 9, 39 | [card](data_cards/retail_loans_csv.md) |
| `retail_loans_raw.csv` | The same loans as they might arrive in a raw extract, before cleaning (Lesson 6) | 5, 6, 39 | [card](data_cards/retail_loans_raw_csv.md) |
| `loan_performance.csv` | One booked loan from retail_loans.csv, with what happened to it after booking | 2, 3 | [card](data_cards/loan_performance_csv.md) |
| `bureau_pulls.csv` | One credit bureau enquiry result the bank holds for a customer; several per customer, dated | 3 | [card](data_cards/bureau_pulls_csv.md) |
| `bank.db` | A small SQLite database shaped like three bank systems (Lesson 3) | 3 | [card](data_cards/bank_db.md) |
| `account_months.csv` | One borrower's savings account in one of the six months before the loan application | 8, 9, 39 | [card](data_cards/account_months_csv.md) |
| `casa_branches.csv` | One branch, with 30 facts an MIS team might send and its CASA balance at March 2026 | 11, 13 | [card](data_cards/casa_branches_csv.md) |
| `casa_branch_months.csv` | One branch in one month: month-end CASA balance, April 2023 to March 2026 | 13 | [card](data_cards/casa_branch_months_csv.md) |
| `npa_recoveries.csv` | One NPA account whose resolution began between 2020 and 2023, with what was recovered within 36 months | 12, 18 | [card](data_cards/npa_recoveries_csv.md) |
| `msme_loans.csv` | One MSME working-capital or term loan sanctioned April 2023 to March 2025, with what was known at sanction | 15, 34 | [card](data_cards/msme_loans_csv.md) |
| `card_transactions.csv` | One card transaction on 6,000 invented cards, January to June 2025 | 16, 19, 34 | [card](data_cards/card_transactions_csv.md) |
| `collections.csv` | One overdue retail account at the start of a month, July 2025 to June 2026, and whether it paid within 30 days | 2, 3, 4, 7, 17, 18, 26 | [card](data_cards/collections_csv.md) |
| `customers_360.csv` | One retail liability customer: balances, behaviour and products held, and the next product taken in January to June 2026 | 22, 26 | [card](data_cards/customers_360_csv.md) |
| `atm_cash_daily.csv` | One ATM on one day: cash withdrawn, April 2024 to March 2026 | 23, 27 | [card](data_cards/atm_cash_daily_csv.md) |
| `aml_accounts.csv` | One savings account with three months of transfer behaviour; a few are money mules | 25, 40 | [card](data_cards/aml_accounts_csv.md) |
| `aml_transfers.csv` | One transfer between two of the accounts in aml_accounts.csv, April to June 2026 | 25, 40 | [card](data_cards/aml_transfers_csv.md) |
| `gsec_yields.csv` | One month-end: government securities yields by tenor and the repo rate, January 2022 to November 2026, per cent | 24 | [card](data_cards/gsec_yields_csv.md) |
| `complaints_text.csv` | One customer complaint, April 2025 to March 2026, with the category a grievance officer assigned | 28, 33 | [card](data_cards/complaints_text_csv.md) |
| `kyc_images.npz` | 4,800 synthetic 64 x 64 greyscale 'scans' of six document layouts, drawn from simple shapes with noise, tilt and fading | 31 | [card](data_cards/kyc_images_npz.md) |
| `card_sequences.npz` | For each card transaction from 1 March 2025 in card_transactions.csv, that card's previous 20 transactions as a short sequence of numbers | 32, 40 | [card](data_cards/card_sequences_npz.md) |

## Make them yourself

The `scripts` folder holds the programs that made every file, with fixed random seeds. Run them in this order, each with the folder to write into, for example `python make_data.py ML_Book`: `make_data.py`, `make_part2.py`, `make_part3.py`, `make_part4.py`, `make_part5.py`, `make_part6.py` (the last reads `card_transactions.csv` made by `make_part3.py`). They need numpy and pandas.

## About the data

Every file is invented practice data. No real customer, account or transaction of any bank appears anywhere. Names, mobile numbers and e-mail addresses in the complaint texts are fake by construction. Data under Creative Commons Attribution 4.0; scripts under the MIT licence.
