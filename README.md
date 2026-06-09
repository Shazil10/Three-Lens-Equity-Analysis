# Three-Lens Equity Analysis of Fortinet (FTNT)

A three-lens equity research framework applied to Fortinet (FTNT), combining fundamental valuation, stochastic risk modeling, and machine-learning sentiment analysis to produce a triangulated price target.

## Start Here

**I encourage you to read the [10-pager summary](./10-pager%20summary.pdf) first.** It captures the core thesis, methodology, and conclusions in a digestible format.

The documents below are deep dives into each lens and the full capstone thesis. They go into significantly more detail — read them if you want the full picture, but they are not required to understand the work.

## Lenses

| Lens | Method | Key Output |
|------|--------|------------|
| **1 — Fundamental** | DCF + comparable company analysis | Base-case intrinsic value of **$91.00/share** |
| **2 — Risk** | Six stochastic simulation models (GBM, Momentum GBM, Macro GBM, Merton Jump Diffusion, GARCH(1,1), HMM Regime-Switching) calibrated & validated on unseen data | 20,000-scenario distribution · 95% VaR floor **$51.21** · upside tail **$219** |
| **3 — Sentiment** | ML ensemble (Logistic Regression + XGBoost) with walk-forward validation across 26 quarterly windows | Directional alpha signal → conviction-weighted adjustment |

**Final triangulated target: $84.87 — HOLD**

## Repository Contents

| File | Description |
|------|-------------|
| [`10-pager summary.pdf`](./10-pager%20summary.pdf) | **Recommended starting point** — concise overview of all three lenses, key findings, and verdict |
| [`Lens 1.pdf`](./Lens%201.pdf) | Deep dive: fundamental valuation (DCF, comps, sensitivity analysis) |
| [`Lens 2.pdf`](./Lens%202.pdf) | Deep dive: stochastic risk simulation — six models, Monte Carlo backtesting, VaR/risk forecasting |
| [`Lens 3.pdf`](./Lens%203.pdf) | Deep dive: ML sentiment overlay — feature engineering, ensemble classifier, walk-forward validation |
| [`Full Thesis Capstone.pdf`](./Full%20Thesis%20Capstone.pdf) | Full thesis capstone (~150 pages) — complete writeup covering all three lenses, methodology, results, and appendix |
