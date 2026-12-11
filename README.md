# Spending View

Drop in the CSV exports your card issuers already give you and get charts that
show exactly where your money goes — which categories, which merchants, and how
each one trends over time.

Your transactions never leave your browser. There's no account, no upload, no
server: parsing, math and rendering all happen on your machine, and everything
is stored in your browser's localStorage.

**[Try it →](https://spending-view-seven.vercel.app)** (click **Sample data** to
explore without importing anything)

![Spending View](docs/screenshot.png)

## Run it locally

Open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server 8000
# then visit http://localhost:8000
```

Click **Sample data** for the bundled mock dataset, or **Load CSV files** (or
drag & drop) to import your own.

## Supported CSV formats

Detected automatically from the header row; multiple files merge into one view.

| Format | Columns |
|---|---|
| **Apple Card export** | `Transaction Date, Clearing Date, Description, Merchant, Category, Type, Amount (USD), Purchased By` |
| **Generic card export** | `Transaction Date, Posted Date, Description, Amount, Card Last 4, Name on Card, Raw Merchant Name` |

The generic format has no category column, so transaction types are inferred
(payments, interest, fees, balance transfers, refunds) and purchases are
auto-categorized by keyword rules — your overrides always win.

## What you get

- **Spending over time** — by week, month or year, with a configurable rolling
  average, a stacked category view and a top-merchants chart. Every chart has a
  table view.
- **Averages** — per year, month, week and day across the covered span, plus a
  per-calendar-year table.
- **Filters** that scope every chart, stat and table — date ranges, transaction
  types (payments and transfers excluded by default), categories, cards,
  sources, merchant labels and free-text search.
- **Merchant table** — count, total, average and first/last seen per merchant.
- **Customization**, saved locally: override a merchant's category, create your
  own categories, tag merchants with labels, or exclude merchants entirely.
- **Metadata panel** — posting lag, per-card totals, purchasers, source
  categories, and locations parsed from Apple Card descriptions.

## Repository layout

```
index.html            app shell
css/styles.css        chrome + light/dark theme tokens
js/namespace.js       shared utilities (formatting, dates, DOM helpers)
js/csv.js             CSV parser
js/parsers.js         format detection + normalization to one transaction model
js/analytics.js       filtering, aggregation, rolling averages, merchant stats
js/charts.js          hand-rolled SVG charts (columns, stacks, bars, sparklines)
js/store.js           localStorage persistence
js/app.js             UI controller
js/mock-data.js       generated sample dataset (embedded)
data/*.csv            the same sample dataset as importable files
scripts/generate-mock-data.mjs   deterministic mock-data generator
```

No build step, no server, no dependencies. The repo contains **only mock data**
(fictional merchants, people and card numbers), regenerable with:

```sh
node scripts/generate-mock-data.mjs
```
