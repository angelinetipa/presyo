# Presyo

A small data pipeline that tracks what the Philippine peso is worth, every day, on its own.

**Live:** [presyo.vercel.app](https://presyo.vercel.app)

## Status

<!-- PRESYO:START -->

**Latest rates — 19 Dec 2026**

| Currency | Pesos per unit |
|---|---|
| AED | 17.5011 |
| CAD | 44.7973 |
| GBP | 82.2067 |
| HKD | 8.2047 |
| JPY | 0.3976 |
| SAR | 17.1394 |
| SGD | 49.4121 |
| USD | 64.2728 |

**131 days collected** (06 Aug 2026 → 19 Dec 2026) · 1,000 rows

**Recent runs**

| Started | Status | Read | Loaded | Rejected |
|---|---|---|---|---|
| 23 Dec 2026 07:10 UTC | PASS | 8 | 8 | 0 |
| 22 Dec 2026 07:29 UTC | PASS | 8 | 8 | 0 |
| 21 Dec 2026 07:12 UTC | PASS | 8 | 8 | 0 |
| 20 Dec 2026 06:13 UTC | PASS | 8 | 8 | 0 |
| 19 Dec 2026 06:08 UTC | PASS | 8 | 8 | 0 |

<sub>Updated automatically by the daily workflow · 23 Dec 2026 07:10 UTC</sub>

<!-- PRESYO:END -->

## Why this exists

Most portfolio projects run once and stop. This one runs every morning without anyone touching it, checks its own data before saving it, and keeps a log of every run — including the runs that fail.

### Why the peso

A weaker peso means more money for a freelancer paid in dollars, and a better day to send money home for a family abroad. It also means imported goods creep up in price for everyone else. The number matters to a lot of people, but nobody watches it day to day.

Currencies tracked: **USD** (the largest remittance source, and how most freelancers are paid), **SAR, AED, SGD, HKD** (the biggest work destinations), and **JPY, GBP, CAD** (Japan and the UK are both top remittance sources; Canada is a common destination for families settling permanently).

Together these cover about **68%** of the cash sent home in 2025, by the country it came from. Source: Bangko Sentral ng Pilipinas.

## How it works

```
open.er-api.com  →  fetch  →  validate  →  upsert  →  Supabase (Postgres)
                                  ↓
                          pipeline_runs log
```

Runs daily at 9:15 AM Philippine time on GitHub Actions.

**Fetch** — one request returns every rate against the US dollar. Because the source is USD-based, pesos per riyal is calculated as `PHP per USD ÷ SAR per USD`.

**Validate** — every row is checked before it can reach the table. A row is rejected if the date is in the future, the feed has gone stale, the rate is not a positive number, the rate falls outside a sane band for that currency, or the same currency appears twice in one batch. Each rejection keeps a written reason.

**Upsert** — rows are written with `rate_date + currency` as the key, so re-running the pipeline five times in one day leaves exactly the same table as running it once.

**Log** — every run writes a row to `pipeline_runs` with how many rows were read, loaded, and rejected. Failures are recorded too, with the error message, so a silent breakage is impossible.

## Tables

| Table | What it holds |
|---|---|
| `fx_rates` | One row per day per currency: `rate_date`, `currency`, `php_per_unit`, `source` |
| `pipeline_runs` | One row per run: status, row counts, error message |

Both are readable by the public and writable only by the pipeline, using row-level security.

## Setup

1. Create a Supabase project.
2. Open **SQL Editor**, paste `sql/schema.sql`, and run it.
3. Copy `.env.example` to `.env` and fill in your project URL and service role key.
4. Install and run:

```bash
pip install -r requirements.txt
export PYTHONPATH=src        # Windows: set PYTHONPATH=src
python -m presyo.run
```

5. Push to GitHub, then add `SUPABASE_URL` and `SUPABASE_SERVICE_KEY` under **Settings → Secrets and variables → Actions**.
6. Open the **Actions** tab and run the workflow once by hand to confirm it works.

## The web page

`web/` is a React and Vite page that reads the same two tables over Supabase's REST endpoint and deploys to Vercel. It is one glance view with no tabs. On a phone it stacks into a single column.

What is on it:

- **Rates board.** Every currency with today's rate and the day's move, ranked so the strongest against the peso is on top.
- **Chart.** One currency over the recorded days, with the low and high marked.
- **Budget planner.** Split a monthly income into savings, needs and wants (see below).
- **Savings calculator.** See what your savings add up to over days, months or years, or what to save each month to reach a goal (see below).
- **Folds.** Short sections for the source, who it is for, the run log and the limits.

```bash
cd web
npm install
cp .env.example .env      # fill in the URL and the ANON key
npm run dev
```

It uses the **anon** key, not the service key. That is safe: the policies in `sql/schema.sql` grant `anon` nothing but `SELECT`. The service key bypasses row-level security entirely and stays in GitHub Secrets, used only by the pipeline.

To deploy: point Vercel at this repo, set the root directory to `web`, and add `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` as environment variables.

### Budget planner

Type a monthly income in any tracked currency and divide it into rows such as Savings, Needs and Wants. Each row shows its amount in pesos, in the income currency, and as a share.

- **One value and one unit per row.** The unit is a percent, an amount in the income currency, or an amount in pesos. Each row picks its own.
- **Starts at today's rate.** The rate can be edited for what if checks. The edit is not saved, so each new day starts from the new rate.
- **Leave one row empty and it fills itself** with whatever is left, and shows the number in the field.
- **Two or more empty rows** show a reminder of how many to fill in and how much is left to assign.
- **Auto balance.** When every row has a value and a change pushes the total over or under, the row that last filled itself fills itself again. This runs for edits to a row, the income, the rate or the currency.
- **Lock a row** to keep auto balance from changing it.
- **Presets** for 60 / 30 / 10, 50 / 30 / 20, 70 / 20 / 10 and 80 / 20.
- **Switching the currency or a row unit** keeps the typed numbers and only changes the label. Nothing is converted behind your back.
- **Save as PDF** opens the browser print dialog with a one page A4 summary. It has the income, the rate and its date, each row, totals, what is left, the recorded range and the source.
- **Stays in the browser.** Settings are saved in local storage on your device. Nothing is sent anywhere.

The maths lives in `web/src/lib/split.js` with no React in it, so it can be tested on its own. Amounts and percents are rounded together so the rows always add up to the total shown.

### Savings calculator

A dark panel under the budget planner. It has two modes.

- **I save this much.** Enter a monthly amount and a length of time in days, months or years. It shows the total, plus fixed lines for 1 day, 1 month, 6 months, 1 year and 5 years.
- **I have a goal.** Enter a goal and a length of time. It shows the monthly amount needed, a bar for how much of that your savings cover, and how long the goal takes at your current monthly amount.
- **Linked to the budget.** The monthly amount is the row named Savings in the budget planner. Change it in the calculator and the budget follows, with another row adjusting so the total still adds up. Change the Savings row in the budget and the calculator follows. A goal also writes its monthly amount into the budget.
- **No interest.** Every figure is a plain sum of what is put aside. There is no rate, and nothing is predicted.
- **No Savings row.** If the row is renamed or removed, the calculator says it is not linked and works on its own.

The maths lives in `web/src/lib/savings.js`, and the link lives in `web/src/lib/savingsLink.js`. Neither has React in it. The shared budget settings are held in `web/src/hooks/useBudget.js`.

## Tests

```bash
python -m pytest -q
```

Covers the conversion maths and every validation rule. Tests run in CI before the pipeline is allowed to write anything.

The page has its own tests, using the test runner built into Node:

```bash
cd web
npm test
```

They cover the split maths and auto balance, the savings maths, the link between the budget and the savings calculator, reading saved settings, the presets, and date and money formatting.

The layout is checked in a real browser with Playwright:

```bash
cd web
npx playwright install chromium   # first time only
npm run test:layout
```

It opens the page at 1920, 1440, 1366, 1280, 1024, 820 and 390 pixels wide, with fake rates so no real data is called. At each size it checks that nothing scrolls sideways, no panel sits on top of another, no figure is cut off, the chart stays readable and the popover stays on screen. The sizes meant to fit one screen are checked for no vertical scroll, and the narrow sizes for one column. On a phone it also checks that inputs are 16px or larger.

## Layout

```
src/presyo/
  config.py          settings: currencies, sanity bands
  sources/fx.py      fetching and rate conversion
  validate.py        row checks, accept or reject with a reason
  db.py              Supabase upserts and run logging
  run.py             entry point
  report.py          rewrites the Status block in this README
sql/schema.sql       tables, indexes, security policies
tests/               unit tests
web/src/
  App.jsx            page layout
  components/        Board, RateChart, RunDots, Plan, the Budget parts, SavingsCalc, the fold sections
  hooks/             useBudget.js (the budget settings, shared by the planner and the calculator)
  constants/         budget.js (defaults, presets), theme.js, facts.js
  lib/
    api.js           reads Supabase and shapes the rows
    split.js         budget split maths and auto balance
    savings.js       savings totals, monthly amount for a goal, months to reach it
    savingsLink.js   reads and sets the Savings row in the budget
    budgetStorage.js reads and writes saved settings safely
    format.js        dates, pesos and money
    rank.js          orders currencies by strength
```

## Roadmap

- [x] Phase 1 — daily exchange rates
- [ ] Phase 2 — weekly fuel prices
- [ ] Phase 3 — monthly rice prices and inflation
- [x] Phase 4 — public page (`web/`) and live status written into this README

---

Built by [Ma. Angeline Tipa](https://opal-portfolio.vercel.app)