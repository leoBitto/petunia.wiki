# Operational Guide

How to manage the Petunia environment day-to-day using the unified `manager.sh` script.

## Routine Commands

### Daily Routine (Mon-Fri)
Updates market data, marks portfolio to market, and checks for order execution.
```bash
./manager.sh daily

```

### Weekly Routine (Weekend)

Runs the strategy engine to generate new trade ideas for the coming week.

```bash
./manager.sh weekly

```

### Run Tests

Executes the full Pytest suite inside the container.

```bash
./manager.sh test

```

## 🎛️ Dynamic Configuration

Petunia v1.3+ allows changing the active trading strategy without restarting containers or modifying code.

1. Navigate to **Control Panel** -> **Strategy Config**.
2. Select the **Active Strategy** (e.g., EMA or RSI). This setting is persisted in `config/strategies.json`.
3. Tune the parameters (e.g., RSI Period, EMA Window) using the UI sliders.
4. Click **Save**. The next `weekly_run` will automatically use these new settings.

---

## 🧪 Backtest Lab

The Backtest Lab allows simulating strategies against historical data.

### Modes
* **Single Strategy:** Tests a specific strategy with custom parameters override.
* **Benchmark (Run All):** Executes ALL configured strategies against the same dataset to compare performance.

### How to Run
1. Go to **Backtest Lab**.
2. Select Mode and Timeframe (Years).
3. Click **RUN SIMULATION**.
4. Analyze results in the **Results Analysis** tab (Equity Curve comparison & ROI metrics).
---

## Troubleshooting

### Database Connection Failed

**Error:** `psycopg.OperationalError: connection to server failed...`
**Fix:** The database container might not be healthy yet.

1. Check status: `./manager.sh status`
2. If `petunia_db` is restarting or down: `./manager.sh start`
3. Wait 10 seconds for PostgreSQL to initialize.

### Yahoo Finance Fetch Error

**Error:** `No data found for symbol...`
**Fix:**

1. Check if the Ticker is valid in the Google Sheet Universe.
2. YFinance API might be rate-limiting. Wait 5 minutes and retry.

### Resetting the System

If you need to wipe all data and start over:

1. Open the Dashboard: `http://localhost:8501`
2. Go to **Control Panel**.
3. Click **Reset Database Schema** (Warning: This deletes all historical data and portfolio state).

