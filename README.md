### Introduction

This project implements a **multi-strategy quantitative investment system** that combines Defensive Adaptive Asset Allocation, Gold Overlay and Market-Neutral Pairs Trading. Each sub-strategy operates independently with its own capital allocation and leverage, resulting in a diversified, risk-aware portfolio. The system was backtested on multiple windows using daily data.

### Problem
Traditional portfolios often struggle with regime fragility. Standard momentum strategies are prone to "whipsaws" during market volatility, while static hedges (like gold) can create a drag on performance during bull markets. Additionally, long-only strategies lack a market-neutral component to generate returns when the broader market is sideways or declining.
+4

### Reasoning
The goal was to create a "robust risk-adjusted" system by blending three uncorrelated return drivers:

- Strategic Hedging: Using Gold as a base layer for tail-risk protection.
- Dynamic Momentum: Using an adaptive model that can pivot between "risky" assets and "safe-haven" Treasuries based on market health.
- Statistical Arbitrage: Incorporating a market-neutral system to capture micro-inefficiencies regardless of market direction.

### Description of Strategies

### 1. Defensive Adaptive Asset Allocation (DAA)

The DAA module dynamically allocates capital using **multi-horizon momentum** and a **risk-on / risk-off filter**.

#### Momentum Calculation

For each asset $ i $, a weighted momentum score is computed using four lookback horizons:

$ \text{Momentum}_i = 12 \cdot R_{1m} + 4 \cdot R_{3m} + 2 \cdot R_{6m} + 1 \cdot R_{12m} $

Where each return is defined as:

$
R_{k} = \frac{P_t}{P_{t-k}} - 1
$

with:
- $ P_t $ = current price  
- $ k \in \{22, 63, 126, 252\} $ trading days  

Only assets with **positive momentum** are eligible for selection.


#### Canary Assets (Risk Filter)

Two assets act as early-warning indicators of market stress:

- **VWO** — Emerging Markets Equity
- **BND** — Total Bond Market

Let:

$
C = \frac{\text{Number of Canaries with Negative Momentum}}{\text{Total Canaries}}
$

- If $ C = 1 $: full defensive mode  
- Otherwise: partial risk exposure proportional to $ (1 - C) $


#### Risky Asset Selection

The risky universe consists of:

- SPY, EFA, EEM  
- VEU, VNQ  
- TLT  

From this universe:
- Rank assets by momentum score
- Select the **top 3 assets**
- Allocate capital equally among selected assets

Risky exposure is scaled as:

$
W_{\text{risky}} = (1 - C) \cdot W_{\text{DAA}} \cdot L_{\text{DAA}}
$

Where:
- $ W_{\text{DAA}} $ = base DAA allocation  
- $ L_{\text{DAA}} $ = DAA leverage factor  

Any remaining allocation is assigned to the safe asset.

#### Safe Asset

- **IEF** — Intermediate-Term Treasury Bonds  

If:
- Both canaries fail, or
- No risky assets have positive momentum  

Then:

$
W_{\text{IEF}} = W_{\text{DAA}} \cdot L_{\text{DAA}}
$

---

### 2. Gold Overlay

Gold (**GLD**) is maintained at a constant portfolio weight:

$
W_{\text{Gold}} = 20\%
$

Characteristics:
- Rebalanced **daily**
- Independent of DAA and Pairs Trading
- Acts as a volatility dampener and tail-risk hedge

This ensures gold exposure does not drift due to price fluctuations.

---

### 3. Kalman Filter Pairs Trading

This module implements **dynamic hedge ratio estimation** using a Kalman Filter to trade mean-reverting spreads.

#### Trading Pairs

- **EWA / EWC** — Australia vs Canada equities  
- **CL / BRN** — Crude Oil benchmarks  

#### State-Space Model

The relationship between two assets $ y_t $ and $ x_t $ is modeled as:

$
y_t = \beta_t x_t + \alpha_t + \varepsilon_t
$

Where:
- $ \beta_t $ = time-varying hedge ratio  
- $ \alpha_t $ = intercept  
- $ \varepsilon_t \sim \mathcal{N}(0, \sigma^2) $

The state vector evolves as a random walk:

$$
\begin{bmatrix}
\beta_t \\
\alpha_t
\end{bmatrix}
=
\begin{bmatrix}
\beta_{t-1} \\
\alpha_{t-1}
\end{bmatrix}
+
\eta_t
\quad , \quad
\eta_t \sim \mathcal{N}(0, Q)
$$


#### Spread Definition

The instantaneous spread is computed as:

$
\text{Spread}_t = y_t - (\beta_t x_t + \alpha_t)
$

A rolling window of the most recent $ N $ spreads is maintained.


#### Z-Score Calculation

$
Z_t = \frac{\text{Spread}_t}{\sigma_{\text{Spread}}}
$

Where $ \sigma_{\text{Spread}} $ is the standard deviation of the rolling spread window.

---

#### Trading Rules

- **Enter Trade**
  - Short spread if:  
    $
    Z_t > 1.13
    $
  - Long spread if:  
    $
    Z_t < -1.13
    $

- **Exit Trade**
  - Close position when:  
    $
    |Z_t| < 0.38
    $

#### Position Sizing

Total capital allocated to pairs trading:

$
W_{\text{pairs}} = W_{\text{pairs base}} \cdot L_{\text{pairs}}
$

Weights for each leg are adjusted dynamically using the hedge ratio $ \beta_t $:

$
w_y = \frac{\beta_t}{1 + 2|\beta_t|} \cdot W_{\text{pairs}}
$

$
w_x = \frac{1}{1 + 0.7|\beta_t|} \cdot W_{\text{pairs}}
$

This maintains approximate dollar neutrality while adapting to changing asset relationships.

---

### Summary

This strategy combines:

- **Trend-following (DAA)**
- **Constant real-asset exposure (Gold)**
- **Market-neutral mean reversion (Pairs Trading)**

The result is a diversified, adaptive portfolio designed to perform across multiple market regimes.

### Outcome

By applying specific leverage factors ($1.45\times$ for DAA and $1.95\times$ for Pairs), the strategy achieves a balanced risk contribution across different market environments—combining trend-following, mean reversion, and defensive hedging

## Strategy Performance Metrics

| Metric | Value | Metric | Value |
|------|------|------|------|
| PSR | 88.727% | Sharpe Ratio | 2.219 |
| Compounding Annual Return | 44.330% | Sortino Ratio | 2.596 |
| Net Profit | 20.032% | Drawdown | 6.900% |
| Win Rate | 74% | Loss Rate | 26% |
| Average Win | 0.36% | Average Loss | -0.39% |
| Profit–Loss Ratio | 0.92 | Expectancy | 0.429 |
| Alpha | 0.206 | Beta | 0.358 |
| Annual Standard Deviation | 0.109 | Annual Variance | 0.012 |
| Information Ratio | 0.921 | Treynor Ratio | 0.676 |
| Tracking Error | 0.155 | Portfolio Turnover | 9.09% |
| Total Orders | 115 | Total Fees | $275.09 |
| Start Equity | $100,000 | End Equity | $120,031.77 |
| Estimated Strategy Capacity | $0 | Lowest Capacity Asset | SPY R735QTJ8XC9X |
