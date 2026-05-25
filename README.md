# Tech Sector Portfolio Optimization

A Jupyter-based workflow for optimizing a **technology equity sleeve**: load a ticker universe from Excel, pull market data with `yfinance`, run several portfolio construction methods, backtest against a baseline allocation, and export comparison charts and spreadsheets locally.

Part of a broader multi-sector portfolio research effort; this repo focuses on **tech-sector** risk-based and diversification-aware optimizers.

## Features

### Optimization methods

| Method | Description |
|--------|-------------|
| **Risk Parity (RP)** | Equalizes risk contribution across holdings via constrained minimization |
| **Hierarchical Risk Parity (HRP)** | Cluster-based weights using correlation distance and recursive bisection |
| **Maximum Diversification (MD)** | Maximizes the diversification ratio (weighted average vol / portfolio vol) |
| **Robust Minimum Variance (RMV)** | Minimum-variance weights with Ledoit–Wolf covariance shrinkage |

### Analysis & reporting

- IPO-aware shared history window (aligned start date across tickers)
- Correlation heatmaps and constraint-aware long-only optimization
- Multi-strategy backtests (return, volatility, Sharpe, drawdown)
- Side-by-side allocation tables and cumulative-return plots
- Excel export for strategy comparison (written locally, not committed)

## Project structure

```
.
├── notebooks/
│   └── tech_portfolio_optimization.ipynb   # Main analysis notebook
├── stocks.example.xlsx                     # Template: Tickers + baseline weights
├── requirements.txt
└── README.md
```

## Quick start

### 1. Install dependencies

```bash
pip install -r requirements.txt
```

### 2. Configure your universe (local only)

Copy the example holdings file and add your tickers and baseline weights. **Do not commit** `stocks.xlsx` or any file with live club/fund positions.

```bash
cp stocks.example.xlsx stocks.xlsx
```

Expected columns:

| Column | Description |
|--------|-------------|
| `Tickers` | Stock symbols (e.g. `AAPL`, `MSFT`) |
| `Before` | Baseline portfolio weights (must sum to 1) |

The notebook reads `stocks.xlsx` from the project root by default. Optimization columns (`RP`, `HRP`, `MD`, `RMV`) are appended locally when you run the notebook.

### 3. Run the notebook

```bash
jupyter notebook notebooks/tech_portfolio_optimization.ipynb
```

Run all cells to fetch prices, optimize, backtest, and generate plots. Exported Excel files (`portfolio_backtest_data.xlsx`, `portfolio_cumulative_returns.xlsx`, etc.) are gitignored.

## Constraints

The optimizers use standard long-only, fully-invested constraints:

- Weights sum to 1
- No short selling (bounds 0–1 per name)

## Tech stack

- Python 3.9+
- `numpy`, `pandas`, `scipy` — optimization and linear algebra
- `yfinance` — historical price data
- `scikit-learn` — Ledoit–Wolf shrinkage
- `matplotlib`, `seaborn` — visualization
- `openpyxl` — Excel I/O

## Privacy & local data

This repository is intended for public sharing. The following stay **local** (see `.gitignore`):

- `stocks.xlsx` and any holdings/position spreadsheets
- CSV and Excel exports (`*.csv`, `*.xlsx`) except `stocks.example.xlsx`
- `outputs/` and notebook checkpoints with executed results

Do not commit files that contain live share counts, dollar allocations, or exact club portfolio weights.

## Related work

See [Multi-Sector-Portfolio-Optimization](https://github.com/anuragpokala/Multi-Sector-Portfolio-Optimization) for consumer, industrial, healthcare, energy, and financials sleeves with additional methods (Black–Litterman, CVaR, sentiment, macro views).
