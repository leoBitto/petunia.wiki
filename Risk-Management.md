# Risk Management Bible

Petunia prioritizes **Capital Preservation** over profit maximization. The Risk Manager module (`src/risk_manager.py`) is the gatekeeper for all trades.

---

## The 2% Rule (Fixed Fractional Position Sizing)

We never risk more than **2% of the Total Portfolio Equity** on a single trade. This ensures that even a streak of 10 consecutive losses would only drawdown the account by approximately 18%.

### Formula
$$RiskBudget = TotalEquity \times 0.02$$

*Example:* If Equity is €10,000, the maximum loss allowed for a trade is **€200**.

---

## ATR-Based Stop Loss

To determine *where* to place the stop loss, we use the **Average True Range (ATR)**, which measures market volatility. We do not use fixed percentages (e.g., "5% stop") because they ignore the asset's behavior.

* **Stop Distance:** $ATR(14) \times Multiplier$ (Default Multiplier: 2.0)
* **Stop Price:** $EntryPrice - StopDistance$

This method ensures the stop loss is placed outside the "noise" of normal daily fluctuations.

---

## Calculating Position Size

Once the Risk Budget and Stop Distance are known, Petunia calculates exactly how many shares to buy:

$$Quantity = \frac{RiskBudget}{StopDistance}$$

### Practical Example
1.  **Equity:** €10,000
2.  **Risk Budget:** €200 (2%)
3.  **Entry Price:** €100
4.  **ATR:** €5.00 -> **Stop Distance:** €10.00 (2x ATR)
5.  **Quantity:** $200 / 10 = 20$ Shares.

**Result:** If the trade hits the Stop Loss (€90), we lose exactly €200 (2% of equity). Math protects the capital.