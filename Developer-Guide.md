# Developer Guide

Welcome to the engineering side of Petunia. This guide covers setup, testing standards, and contribution workflows.

## 🛠️ Development Environment

We use Docker to ensure consistent environments.

1. **Clone & Config:**
   ```bash
   git clone [https://github.com/leoBitto/petunia.git](https://github.com/leoBitto/petunia.git)
   cp .env.example .env
   # Add your Google Credentials in config/credentials/service_account.json

```

2. **Build Containers:**
```bash
./manager.sh setup

```



## 🧪 Testing Policy

We maintain a strict **Test-Driven Development (TDD)** approach where possible.

* **Unit Tests:** Mock external services (Yahoo, Google Drive). Located in `tests/test_core`.
* **Strategy Tests:** Must cover UP, DOWN, and SIDEWAYS market conditions. Located in `tests/strategies`.
* **Integration Tests:** Use a live (dockerized) Postgres DB.

**Run Suite:**

```bash
./manager.sh test

```

## 🧠 Adding a New Strategy

To add a new strategy (e.g., Bollinger Bands), follow the **Strategy Factory** pattern:

1. **Create the Class:**
Create `src/strategies/bollinger.py`. Inherit from `StrategyBase`.
Implement the `compute(data_map)` method.
2. **Respect the Contract:**
Your output DataFrame **MUST** contain: `['ticker', 'date', 'signal', 'atr', 'price', 'meta']`.
3. **Register:**
Add the class to `src/strategies/__init__.py` mapping.
4. **Test:**
Create `tests/strategies/test_bollinger.py`.
Use `validate_strategy_output(df)` to ensure contract compliance.

## 📝 Git Workflow

* **Main:** Stable production code. Tags (v1.x) are cut here.
* **Dev:** Integration branch.
* **Feat/[name]:** Feature branches.

**Commit Messages:** We follow Conventional Commits (e.g., `feat: add rsi`, `fix: database lock`, `docs: update wiki`).

```

---

ì