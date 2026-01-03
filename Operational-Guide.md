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

