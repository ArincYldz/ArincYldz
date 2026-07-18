# Arınç Yıldız

Data scientist working on **energy markets and applied machine learning** —
forecasting, uncertainty quantification, and turning model output into
decisions that survive a cost-aware backtest.

## ⚡ Featured — [european-grid-terminal](https://github.com/ArincYldz/european-grid-terminal)

An open intraday electricity price & risk terminal covering **28 European
markets**, built end-to-end on keyless public data (Energy-Charts / Fraunhofer
ISE, PVGIS, Open-Meteo, OpenStreetMap):

- **Forecasting** — per-country LightGBM models for wind, solar and demand;
  conformalized quantile regression (CQR/ACI) for calibrated price bands;
  an isotonic-calibrated negative-price classifier
- **Explainability** — exact TreeSHAP on the very model that made each
  forecast, with additivity (`base + Σcontributions == prediction`) pinned in CI
- **Honest evaluation** — every market ships its own out-of-sample scorecard:
  generation MAE, band coverage against an 80% target, and strategy-vs-naive
  edge with Sharpe, measured on days the model never saw
- **Decisions** — an expected-value policy (SELL / STORE / CURTAIL / DISCHARGE)
  with economics calibrated from training history only
- **A zero-build dashboard** — an interactive Europe map with live cross-border
  flows, plus solar / wind / battery / EV calculators that use the same models

Leakage defence runs through every layer: bitemporal joins, past-only feature
windows, out-of-fold cascades, walk-forward splits, and cost-aware settlement.

## Interests

`electricity markets` · `probabilistic forecasting` · `conformal prediction` ·
`model explainability` · `time-series ML`

---

📫 arncyldz@gmail.com
