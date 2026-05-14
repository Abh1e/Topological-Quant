# TopoQuant — NEPSE Algebraic Topology Trading System

A quantitative trading system for the **Nepal Stock Exchange (NEPSE)** combining Topological Data Analysis, multi-horizon ensemble signals, and adaptive regime detection to generate risk-adjusted portfolio allocations across 15 NEPSE-listed equities.

---

## Table of Contents

1. [Overview](#overview)
2. [System Architecture](#system-architecture)
3. [Technical Stack](#technical-stack)
4. [Prerequisites](#prerequisites)
5. [Installation](#installation)
6. [Configuration](#configuration)
7. [Usage](#usage)
8. [Coverage Universe](#coverage-universe)
9. [Model Parameters](#model-parameters)
10. [Disclaimer](#disclaimer)
11. [License](#license)

---

## Overview

TopoQuant applies **Topological Data Analysis (TDA)** — specifically persistent homology computed on exponentially weighted moving average (EWMA) correlation matrices — to identify latent structural features in equity return distributions. This topological signal is combined with momentum, mean-reversion, and quality-filter signals via a blended ensemble that dynamically adapts its allocation weights in response to the prevailing market regime.

Historical price data is retrieved from [Merolagani](https://merolagani.com) via an automated Python scraper. A React-based command interface provides real-time visualisation of signals, portfolio weights, regime classifications, and walk-forward backtest results.

---

## System Architecture

```
Trading_bot/
├── src/
│   └── App.jsx              # React frontend: dashboard, charting, signal display
├── scrape_nepse.py          # Python data acquisition module (Merolagani)
├── nepse_prices.csv         # Scraped price history (auto-generated; not versioned)
├── .env                     # Environment variables and secrets (not versioned)
├── package.json
└── README.md
```

### Signal Pipeline

1. **Data Acquisition** — Daily closing prices scraped from Merolagani for all covered tickers
2. **Return Computation** — Log returns calculated with forward-fill for non-trading days
3. **Regime Detection** — Rolling topological regime classification: `calm`, `stress`, `crisis`, `fragmented`
4. **Signal Generation** — Blended ensemble of topology, momentum, mean-reversion, and quality signals
5. **Risk Scaling** — Volatility-scaled position sizing with sector concentration limits and beta adjustment
6. **Walk-Forward Validation** — Out-of-sample equity curve with configurable transaction costs

---

## Technical Stack

| Layer | Technology |
|---|---|
| Frontend | React 18, Vite, Recharts |
| Backend / API | Node.js, Express |
| Data Acquisition | Python 3, Requests, BeautifulSoup4, Pandas |
| Quantitative Engine | Custom TDA implementation (JavaScript), EWMA covariance estimation |

---

## Prerequisites

- Node.js v18 or later
- Python 3.9 or later
- Python packages: `requests`, `beautifulsoup4`, `pandas`

---

## Installation

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/Trading_bot.git
cd Trading_bot

# Install JavaScript dependencies
npm install

# Install Python dependencies
pip install requests beautifulsoup4 pandas
```

---

## Configuration

Create a `.env` file in the project root with the following variables:

```env
# Backend API base URL (default: http://localhost:3001)
VITE_API_BASE=http://localhost:3001

# Broker or data API credentials (if applicable)
# BROKER_API_KEY=your_key_here
```

> **Security notice:** The `.env` file is listed in `.gitignore` and must never be committed to version control. Credentials should be managed via environment variables or a secrets manager in production deployments.

---

## Usage

### Step 1 — Acquire market data

```bash
python scrape_nepse.py
```

Retrieves up to 15 pages of daily price history per ticker from Merolagani and writes the output to `nepse_prices.csv`. The file may be served directly by the backend API or uploaded manually through the dashboard interface.

### Step 2 — Start the development server

```bash
npm run dev
```

The application will be available at [http://localhost:5173](http://localhost:5173).

### Step 3 — Dashboard interface

| Tab | Description |
|---|---|
| Overview | Aggregate portfolio metrics and out-of-sample equity curve |
| Signals | Per-ticker blended signal scores and recommended allocation weights |
| Regime | Rolling market regime classification and historical regime distribution |
| Bridge Trades | Difference between current holdings and target portfolio weights |
| AI Analysis | Model-generated market commentary and signal interpretation |

To enable the Bridge Trades module, upload a broker-exported CSV containing `Scrip` and `Current Balance` columns via the Portfolio Upload panel on the dashboard.

---

## Coverage Universe

| Sector | Tickers |
|---|---|
| Commercial Bank | NICA, NMB, ADBL, GBIME, PRVU, JBBL |
| Finance | NIMB, CZBIL, NICLBSL |
| Hydropower | UPPER, SHPC, KPCL |
| Non-Life Insurance | SRLI, RNLI |
| Other | NIFRA |

---

## Model Parameters

The following parameters govern signal generation and risk scaling. All values are adjustable at runtime via the Parameters panel without requiring a server restart.

| Parameter | Default | Description |
|---|---|---|
| `win` | 180 days | Lookback window for correlation estimation and regime classification |
| `txCost` | 0.0015 | Round-trip transaction cost (15 basis points; calibrated to NEPSE conditions) |
| `momBlend` | 0.20 | Weight of the momentum signal within the ensemble blend |
| `diffAlpha` | 0.15 | Diffusion map alpha parameter (topological signal) |
| `diffSteps` | 8 | Number of diffusion steps applied in the topological computation |

---

## Disclaimer

This software is provided for **research and educational purposes only**. It does not constitute financial advice, a solicitation, or a recommendation to buy or sell any security. Quantitative signals generated by this system are based on historical data and do not guarantee future results. Users are solely responsible for any investment decisions made with reference to this tool. The authors accept no liability for financial losses arising from its use.

---

## License

MIT
