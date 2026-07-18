# Ledger — Personal Finance Terminal

A single-file, self-contained personal finance dashboard. No backend, no build step, no dependencies — open `ledger.html` in a browser and it runs entirely client-side.

Built on top of a Python `AdvancedFinanceEngine` prototype, reimplemented in vanilla JS so every formula stays identical to the original logic.

## Features

- **Balance Sheet** — total income, total expenses, net balance, savings rate, expense ratio
- **Budget Utilization** — per-category spend vs. limit, with alerts past 85% and 100%
- **Savings Goal Planner** — goals sorted by priority, with monthly / weekly / daily savings pace needed to hit each deadline
- **Emergency Fund Calculator** — recommended fund size (months of expenses) and time to reach it at your current savings rate
- **Wealth Forecast** — compound-interest projection of your monthly savings over time, plotted as a growth curve
- **Financial Health Score** — a 100-point score combining savings rate, budget discipline, emergency buffer, goal progress, and income stability
- **Rule-Based AI Coach** — deterministic alerts (not a model call) flagging overspending, low savings rate, and an underfunded emergency goal

All data (income sources, budgets, expenses, goals) is editable directly in the UI and recalculates live.

## Usage

Just open `ledger.html` in any modern browser. Nothing is sent to a server — all state lives in memory in the page and resets on reload.

### Optional: run it as a live page with GitHub Pages
1. Go to **Settings → Pages**
2. Under "Build and deployment," set Source to **Deploy from a branch**, branch `main`, folder `/ (root)`
3. Save — the dashboard will be live at:
   `https://<your-username>.github.io/<repo-name>/ledger.html`

## Formulas reference

| Metric | Formula |
|---|---|
| Net Balance | Income − Expenses |
| Savings Rate | (Balance / Income) × 100 |
| Expense Ratio | (Expenses / Income) × 100 |
| Budget Utilization | (Category Spend / Budget Limit) × 100 |
| Goal Pacing | Remaining ÷ months, weeks (×4.33), or days (×30) |
| Emergency Fund Target | Total Expenses × months of cover |
| Wealth Forecast (FV) | P × (((1 + r)ⁿ − 1) / r), monthly compounding |
| Inflation-Adjusted Cost | Present Cost × (1 + rate)^years |
| Health Score | Savings (30) + Budget discipline (25) + Emergency buffer (20) + Goal progress (15) + Income stability (10) |

## Notes

- Currency is formatted in INR (₹) — change `fmt()` in the script if you need a different currency.
- The Emergency Fund calculation treats total recorded expenses as a stand-in for "monthly expenses" — keep this in mind if your expense list spans more than one month.

## License

Personal project — use and adapt freely.
