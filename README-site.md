# GoldPortfolioEA — product site

A single, dependency-free page (happy-gold style) that shows the Strategy Tester
results, the live forward-demo strip, the feature table (including the features that
were tested and turned off), the validation pack, and the rental pricing.

## Files
- `index.html` — the page.
- `assets/equity.svg` — equity curve, generated from the real `pc_base.htm` report.
- `assets/drawdown.svg` — drawdown curve, same source.
- `assets/monthly.csv` — monthly net (source for the monthly table).
- `make_equity.py` — regenerates the two SVGs + CSV from any tester report.

## Regenerate the charts from a new tester report
```bash
python3 make_equity.py "<path>/pc_base.htm" assets 100000
```
(It prints the monthly numbers; paste them into the monthly table in `index.html`.)

## Preview locally
```bash
cd site && python3 -m http.server 8000
# open http://localhost:8000
```

## Publish (GitHub Pages — free)
1. Create a repo, e.g. `gold-portfolio-ea`.
2. Put the **contents of `site/`** at the repo root (so `index.html` is at the root).
3. Push to `main`.
4. Repo → Settings → Pages → Source: `main` / root. It goes live at
   `https://<user>.github.io/gold-portfolio-ea/`.
5. When the demo has a long enough record, add the MQL5 Signal link to the hero CTA
   and replace the live-demo numbers.

## Honesty rules baked into the page
- Every figure is labelled **backtest** (or clearly-labelled forward demo).
- Max drawdown is shown **equity-based (6.45%)**, the stricter number; the
  balance-based 3.87% is noted underneath.
- The validation box states the edge is **not statistically proven** (deflated
  Sharpe ≈ 0.012 at N≈148) and that ~75% of net is ~5 trend trades.
- The failed features (break-even, session, vol brake, slippage buffer, partial
  close) are shown as **off**, with the reason.
- No win-rate or return promises anywhere.

## To fill in before publishing
- Seller name / contact in the footer.
- Real MQL5 Signal link once published (replace the `[ … ]` placeholder).
- Replace the live-demo numbers with a live feed if you automate them later.