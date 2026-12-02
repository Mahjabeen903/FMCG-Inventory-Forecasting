# stockwise
Stockwise: demand forecasting, stockout risk and replenishment tool for FMCG distributors. Runs in the browser, works offline.
# Stockwise

**Demand forecasting, stockout risk and replenishment for FMCG distributors.**

Stockwise helps a warehouse or procurement manager answer one question every day: *what should I order today, and how much?*

**Live demo:** https://YOUR-USERNAME.github.io/stockwise/

## The problem

A distributor stocks 100+ products. Popular items run out before the next delivery and sales are lost. Slow items sit on shelves and tie up cash. Reorders are usually decided by habit, and nobody can check every product every day.

## What it does

- **Dashboard:** a stockout-risk rating (High, Medium, Low) for every product over the next 7 days, with the suggested order quantity and a plain-English reason. Set your service level and review period, then export the order list as CSV or create a purchase order.
- **Import:** load your own sales history from a CSV, or import supplier invoices, delivery notes and stock sheets (PDF, CSV or text). Each line is matched to your product list and previewed. Nothing changes until you confirm.
- **Products:** add products with price, lead time and case pack.
- **Policy simulation:** 90 days, same random demand, two ordering rules. The usual rule is compared with the Stockwise policy (forecast, safety stock, order-up-to target).
- **Machine learning:** a random forest that predicts whether a product will run out in the next 7 days and how many units it will sell. It is tested on later days it has never seen, with a 7-day gap so it cannot peek at the answer.
- **What-if lab:** play out shocks such as a Ramadan demand surge, a supplier strike or a flood, and watch which product groups run out and when.
- **Evidence and rating:** the problem statement, public research with sources, the step-by-step maths, a 20-run simulation with baseline and target, a measurement plan and stated limits.
- **Sales data:** a searchable table of every sales row.

## How the model works

1. Daily demand is forecast from recent sales, with a weekday pattern. Days when the shelf was empty are skipped, because sales on those days understate demand.
2. Safety stock is set from forecast error and your chosen service level, assuming daily errors are roughly normal.
3. A product is flagged when its stock plus incoming deliveries is unlikely to cover forecast demand until the next delivery arrives.
4. The order quantity brings stock up to a target covering lead time plus the review period, rounded to case packs and minimum order.

The Evidence tab shows these steps for any product you pick.

## Run it

Open `index.html` in a browser. There is nothing to install or build.

It works offline. The PDF reader is embedded in the file. The only online extra is the two Google Fonts. Without a connection the page falls back to system fonts.

## Using your own data

Upload a CSV on the **Import** tab with one row per product per day.

- Required columns: `Date`, `Product`, `Qty`
- Optional columns: `Category`, `Stock`, `Received`, `Price`, `Cost`, `Lead`, `Pack`

Around 60 to 100 days of history works best. Your data stays in your browser and is not uploaded anywhere.

## Limits, stated plainly

- The demo data is simulated: 120 products, 10 categories, 100 days. Every result on demo data is **projected, not measured**.
- With an uploaded sales file, only the forecast-error figure is measured on real data. Stockout, fill rate and stock value are still simulated.
- Sales understate demand on empty-shelf days. The model skips those days but does not recover the lost demand.
- The "usual rule" baseline is an assumption, not observed behaviour.
- Currency conversion uses fixed indicative rates.
- Roles and sign-in on the page are a demonstration of access levels, not real security.
- A manager should approve every order.

## Plan to measure it for real

1. Collect 60+ days of daily sales and stock counts from one distributor.
2. Backtest the forecast against a simple moving average on a held-out period.
3. Run an 8-week pilot: Stockwise orders for half the categories, usual ordering for the rest.
4. Compare stockout days, fill rate and stock value between the two halves.

## Built with

Plain HTML, CSS and JavaScript in a single file. PDF import uses [PDF.js](https://mozilla.github.io/pdf.js/) (Apache License 2.0), embedded in the page.
