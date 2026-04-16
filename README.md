# Three-Lens Equity Analysis of Fortinet (FTNT)

A three-lens equity research framework applied to Fortinet (FTNT), combining fundamental valuation, stochastic risk modeling, and machine-learning sentiment analysis to produce a triangulated price target.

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
| `FTNT Lens 2.ipynb` | Quantitative price simulation engine — six stochastic models, cross-validated calibration, Monte Carlo backtesting, and production VaR/risk forecasting |
| `FTNT Lens 3.ipynb` | ML sentiment overlay — feature engineering (80+ technical/macro/sector features), ensemble classifier, walk-forward out-of-sample testing, and tactical signal generation |
| `Final Capstone.pdf` | Full 160-page capstone thesis covering all three lenses, methodology, results, and appendix |

## Quick Start

```bash
pip install numpy pandas matplotlib scipy statsmodels arch hmmlearn xgboost scikit-learn yfinance ta
jupyter notebook
```

Open either notebook and run cells sequentially. Both pull price data via `yfinance`.

## Full Thesis

For the complete writeup (all three lenses + appendix), see [`Final Capstone.pdf`](./Final%20Capstone.pdf).
