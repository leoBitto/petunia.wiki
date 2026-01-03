# Strategy Playbook

This document details the technical strategies implemented in Petunia's **Strategy Factory**. Each strategy adheres to a strict input/output contract to ensure compatibility with the Risk Manager.

---

## 1. EMA Crossover (Trend Following)

**Objective:** Capture significant directional price movements (Trends) while filtering out market noise.

### Logic
The strategy utilizes two Exponential Moving Averages (EMA):
* **Fast EMA:** Represents short-term price momentum (Default: 50 periods).
* **Slow EMA:** Represents the long-term trend baseline (Default: 200 periods).

**Signal Generation:**
* **BUY (Golden Cross):** When the *Fast EMA* crosses **above** the *Slow EMA*. This indicates a shifting momentum towards the upside.
* **SELL (Death Cross):** When the *Fast EMA* crosses **below** the *Slow EMA*.
* **HOLD:** No crossover occurred in the current timeframe.

### Market Suitability
* ✅ **Best for:** Trending markets (Bull or Bear runs).
* ⚠️ **Weakness:** Lateral (Choppy) markets. In a sideways market, the EMAs will cross repeatedly, generating false signals (Whipsaws).

---

## 2. RSI Mean Reversion

**Objective:** Exploit temporary overextensions in price by betting on a return to the average price.

### Logic
Uses the **Relative Strength Index (RSI)**, a momentum oscillator that measures the speed and change of price movements.
* **Period:** 14 (Standard).

**Signal Generation:**
* **BUY (Oversold):** When RSI drops **below 30**. This suggests the asset has been sold too aggressively and a bounce is statistically likely.
* **SELL (Overbought):** When RSI rises **above 70**. This suggests the asset is overextended and a correction is likely.
* **HOLD:** RSI is between 30 and 70 (Neutral Zone).

### Market Suitability
* ✅ **Best for:** Lateral, Ranging, or Oscillating markets.
* ⚠️ **Weakness:** Strong trending markets. In a strong bull run, RSI can stay "Overbought" (>70) for weeks while price continues to rise, triggering premature Sell signals.