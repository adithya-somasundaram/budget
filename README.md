# budget

Welcome to your personal budgeting tool!
Core features:

1. Create accounts that hold money. Think of your debit, investing, retirement, credit accounts
2. Create budgets for categories like food, bills, clothes, etc
3. Record and view transactions that increment or decrement your accounts (credit accounts work in reverse — a decrement increases what you owe) and optionally adjust your budget

Secondary features:

1. Transfer money between accounts
2. Log credit payments
3. Adjust values in your accounts and budgets

Getting started:

To install all dependencies:

```
pip install -r requirements.txt
```

To start the application in a terminal shell run:

```
python -i shell.py
```

This will create the DB if its your first time running, and import all the interactive input functions for use. (For the natural-language agent instead, run `python -i chat.py` — see below.) Some of the most useful:

- `bulk_create_accounts`: Will prompt you to input account name, type (debit, credit, venmo, cash, check, investing), and value
- `adjust_account_value`: Allows you to adjust the value of a given account. Records a transaction to track adjustment.
- `transfer_input`: Transfers value from one account to another. Recorded in the transfer ledger, not as a transaction.
- `bulk_create_transactions`: Creates transactions from an inputted account name. Also takes in transaction type (debit, credit, cash, check, venmo, adjustment). Can optionally deduct from a budget. Default transaction date is current date unless otherwise specified.
- `print_summary`: Displays values of all accounts, budgets and sums net worth!
- `bulk_create_budget_categories`, `adjust_budget_category` or `deactivate_budget_category`: Allows for the creation or adjustment of a budget category
- `create_credit_payment`: Handles paying off a credit account at the deduction of another account. Recorded in the transfer ledger, not as a transaction.

## Agent (natural-language entry)

Run `python -i chat.py` to boot straight into the agent — a conversational assistant where you can describe your transactions, budget changes, and account work in plain language (e.g. "spent $42 on groceries from keypoint, got my $2000 paycheck"). It maps them onto the same operations above, shows you a summary table of exactly what it's about to write, and only commits after you confirm — nothing touches the DB without an explicit yes.

It can currently:

- **Record transactions** — one or many at once, with direction (spending vs. income), type, and an optional budget category.
- **Create accounts** — new debit/credit/cash/check/venmo/investing accounts with a starting balance.
- **Adjust accounts** — set an account to a new value (handy for investment accounts), logged as an adjustment.
- **Update accounts** — rename an account or change its type / exclusive transaction type.
- **Deactivate accounts** — soft-delete an account so it drops out of summaries and totals (history preserved).
- **Transfer between accounts** — move money from one of your accounts to another (e.g. checking to investing); net worth unchanged, recorded in the transfer ledger.
- **Pay credit cards** — a two-sided payment that lowers both the paying account and what's owed on the card (recorded in the transfer ledger, not as a transaction).
- **Create and adjust budgets** — add a budget category or set an existing one to a new amount.

This is the only feature that requires an [Anthropic API key](https://console.anthropic.com) stored in your local `.env` (view `.env.example` for setup) `.env` is gitignored, so your key is never committed. On startup `bootstrap.py` loads it automatically — no need to export anything. A real exported `ANTHROPIC_API_KEY` still takes precedence if you set one. Then just run:

```
python -i chat.py
```

The agent starts immediately; type `quit` or `exit` to drop to the Python prompt. You can also call `agent()` again from there.
