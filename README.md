# nifty-atm-straddle-volatility-analysis
Statistical backtest and convexity regime study of Nifty ATM straddles vs. India VIX (2024–2026)
# Nifty ATM Straddle Mean-Reversion & Convexity Study (2024–2026)

Point-in-time statistical backtest evaluating Nifty ATM straddle pricing relative to India VIX 1-SD expected moves across 655 non-expiry trading days (Jan 2024 – Nov 2026).

![Nifty Straddle Analysis](Nifty_Straddle_Analysis.png)

## 1. Descriptive Statistics (N = 655)
* **Mean / Median Ratio:** `0.734` / `0.737` (Straddle Close ÷ VIX Expected Move)
* **Sample Std Dev:** `0.077` (1-SD Band: `0.658 – 0.811`)
* **Interquartile Range (Q1–Q3):** `0.698 – 0.764` (Middle 50% of observations)

## 2. Strategy Rules & Backtest Performance (16 Trades)
* **Design:** Expanding-window Z-score and empirical percentile (60-day burn-in, zero look-ahead bias) with mandatory square-off at `DTE = 1`.
* **Combined Strategy:** **+2,782.25 pts** (`62.5%` win rate, `4.33` profit factor, `t = 1.84, p = 0.0860`)
* **Short Straddle (`SELL`):** **+3,616.55 pts** across 10 trades (`100.0%` win rate, `t = 3.32, p = 0.0089`)
* **Long Straddle (`BUY`):** **-834.30 pts** across 6 trades (`0.0%` win rate, `t = -2.01, p = 0.1007`)

## 3. Risk Caveats
* Floating-ATM EOD pricing omits intraday path risk, fixed-strike intrinsic drift, and 4-leg slippage; live execution requires OTM wings (Iron Fly) and a 35% intraday stop-loss.
				
![Nifty Straddle Analysis](Nifty_Straddle_Analysis.png)							
