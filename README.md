# Iron Ore Futures → Rana Gruber: A Weekly Alpha Signal

An investigation into whether SGX 62% Fe iron ore futures can predict one-week-ahead returns for Rana Gruber (RANA.OL) — a mid-cap Norwegian iron ore miner listed on Oslo Bors.

## Thesis

SGX iron ore futures, converted to NOK via USD/NOK FX, contain forward information about Rana Gruber's equity price that the market does not immediately impound. The futures market is more liquid, globally traded, and faster to incorporate commodity fundamentals than a single mid-cap Oslo-listed equity.

## Analytical Methods

- **Lead-Lag Validation** — Cross-correlation and directional OLS confirming SGX leads Rana by +1 week (r≈0.17, p<0.01)
- **Walk-Forward OLS** — Expanding-window out-of-sample backtest with 52-week warm-up, no look-ahead bias
- **3-Feature Model** — SGX×NOK return, curve slope change, DCE/SGX basis change
- **Risk Management** — Volatility targeting (20% ann.), threshold filter, leverage cap
- **Robustness Testing** — 1-day back-shift bias check, correlation decomposition, Diebold-Mariano test

## Key Results (183-week OOS)

The lead-lag relationship is **statistically significant** (r≈0.17, p<0.01), but with correct PnL timing alignment the simple OLS model does **not** generate profitable trading alpha:

| Metric | L/S Strategy | Rana Buy & Hold |
|--------|-------------|-----------------|
| Sharpe | ~0.1 | 0.40 |
| Forecast IC | ~0.02 | — |
| Hit Rate | ~50% | — |
| Beta to Rana | ~0.0 | 1.0 |

This illustrates the gap between statistical significance and economic significance — a common result in quantitative finance.

## Setup

```bash
pip install -r requirements.txt
jupyter notebook SGX_to_Rana_Alpha.ipynb
```

## Project Structure

```
FinalIronOreModel/
├── SGX_to_Rana_Alpha.ipynb   # Main analysis notebook
├── requirements.txt           # Python dependencies
├── .gitignore
├── README.md
└── data/
    ├── IronFutures.xlsx       # SGX & DCE futures (2013–present)
    └── Rana.xlsx              # Rana Gruber closing prices (2021–present)
```

USD/NOK FX data is fetched live via `yfinance` at runtime.
