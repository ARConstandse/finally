# Market Simulator Design

Approach and code structure for simulating realistic stock prices when no `MASSIVE_API_KEY` is set.

## Overview

The simulator uses **Geometric Brownian Motion (GBM)** to generate realistic stock price paths. GBM is the model underlying Black-Scholes option pricing: prices evolve continuously with random noise, can never go negative, and exhibit the lognormal distribution seen in real markets.

Updates run at 500ms intervals, producing a continuous stream of price changes. The simulator is the default mode — no API key or external dependencies required.

**Key properties**:
- Prices are always positive (GBM is multiplicative)
- Per-ticker volatility and drift match real-world characteristics
- Tech stocks move together; finance stocks move together (correlated via Cholesky)
- Occasional random "shock" events add visual drama
- New tickers can be added or removed mid-session

---

## GBM Math

At each time step, a stock price evolves as:

```
S(t+dt) = S(t) × exp((mu − sigma²/2) × dt + sigma × sqrt(dt) × Z)
```

Where:
- `S(t)` = current price
- `mu` = annualized drift (expected return), e.g. `0.05` (5% per year)
- `sigma` = annualized volatility, e.g. `0.22` (22% per year)
- `dt` = time step as fraction of a trading year
- `Z` = standard normal random variable drawn from N(0, 1)

**Choosing `dt`** — 500ms expressed as a fraction of a trading year:

```
Trading seconds per year = 252 days × 6.5 hours/day × 3600 s/hour = 5,896,800 s
dt = 0.5 / 5,896,800 ≈ 8.48e-8
```

This tiny `dt` produces sub-cent moves per tick. Over a simulated trading day (~46,800 ticks), the price follows a realistic intraday path.

**Why the `sigma²/2` correction?** GBM on a log scale has a drift of `mu`, so in price-space the expected value grows correctly even with the random term. Without this Itô correction, the average price would drift upward faster than `mu`.

---

## Correlated Moves

Real stocks don't move independently — tech stocks tend to move together. The simulator uses a **Cholesky decomposition** to generate correlated random draws.

Given a correlation matrix `C`, compute its lower Cholesky factor `L` such that `C = L × Lᵀ`. Then, for a vector of independent standard normals `z_independent`:

```
z_correlated = L @ z_independent
```

Each `z_correlated[i]` is now correlated with the others according to `C`, while each marginal is still standard normal. The GBM step for ticker `i` uses `z_correlated[i]`.

**Correlation structure** (sector-based):

| Pair | Correlation |
|------|-------------|
| Tech × Tech (AAPL, GOOGL, MSFT, AMZN, META, NVDA, NFLX) | 0.6 |
| Finance × Finance (JPM, V) | 0.5 |
| TSLA × anything | 0.3 (TSLA does its own thing) |
| Cross-sector (tech × finance, unknown tickers) | 0.3 |

When tickers are added or removed, the correlation matrix is rebuilt and Cholesky re-decomposed. This is O(n²) but n is always small (<50 tickers).

---

## Random Shock Events

Every step, each ticker has a small probability of a sudden price jump:

```python
EVENT_PROBABILITY = 0.001  # 0.1% per tick per ticker

if random.random() < EVENT_PROBABILITY:
    shock_magnitude = random.uniform(0.02, 0.05)  # 2–5% move
    shock_sign = random.choice([-1, 1])
    price *= 1 + shock_magnitude * shock_sign
```

With 10 tickers at 2 ticks/second, expect a shock event somewhere roughly every 50 seconds — enough to keep the dashboard visually interesting without being overwhelming.

---

## Seed Prices and Per-Ticker Parameters

```python
# backend/app/market/seed_prices.py

SEED_PRICES: dict[str, float] = {
    "AAPL":  190.00,
    "GOOGL": 175.00,
    "MSFT":  420.00,
    "AMZN":  185.00,
    "TSLA":  250.00,
    "NVDA":  800.00,
    "META":  500.00,
    "JPM":   195.00,
    "V":     280.00,
    "NFLX":  600.00,
}

TICKER_PARAMS: dict[str, dict[str, float]] = {
    "AAPL":  {"sigma": 0.22, "mu": 0.05},
    "GOOGL": {"sigma": 0.25, "mu": 0.05},
    "MSFT":  {"sigma": 0.20, "mu": 0.05},
    "AMZN":  {"sigma": 0.28, "mu": 0.05},
    "TSLA":  {"sigma": 0.50, "mu": 0.03},  # High volatility
    "NVDA":  {"sigma": 0.40, "mu": 0.08},  # High volatility, strong drift
    "META":  {"sigma": 0.30, "mu": 0.05},
    "JPM":   {"sigma": 0.18, "mu": 0.04},  # Low volatility (bank)
    "V":     {"sigma": 0.17, "mu": 0.04},  # Low volatility (payments)
    "NFLX":  {"sigma": 0.35, "mu": 0.05},
}

DEFAULT_PARAMS: dict[str, float] = {"sigma": 0.25, "mu": 0.05}

CORRELATION_GROUPS: dict[str, set[str]] = {
    "tech":    {"AAPL", "GOOGL", "MSFT", "AMZN", "META", "NVDA", "NFLX"},
    "finance": {"JPM", "V"},
}

INTRA_TECH_CORR    = 0.6
INTRA_FINANCE_CORR = 0.5
CROSS_GROUP_CORR   = 0.3
TSLA_CORR          = 0.3
```

Tickers added dynamically (not in `SEED_PRICES`) start at a random price between $50–$300 with `DEFAULT_PARAMS`.

---

## GBMSimulator Implementation

```python
# backend/app/market/simulator.py
import math, random, logging
import numpy as np
from .seed_prices import (
    CORRELATION_GROUPS, CROSS_GROUP_CORR, DEFAULT_PARAMS,
    INTRA_FINANCE_CORR, INTRA_TECH_CORR, SEED_PRICES, TICKER_PARAMS, TSLA_CORR,
)

class GBMSimulator:
    """Geometric Brownian Motion simulator for correlated stock prices.

    The hot path is step() — called every 500ms. All other methods
    are maintenance (add/remove ticker, rebuild correlation matrix).
    """

    # 500ms as a fraction of a trading year
    TRADING_SECONDS_PER_YEAR = 252 * 6.5 * 3600  # 5,896,800
    DEFAULT_DT = 0.5 / TRADING_SECONDS_PER_YEAR   # ~8.48e-8

    def __init__(
        self,
        tickers: list[str],
        dt: float = DEFAULT_DT,
        event_probability: float = 0.001,
    ) -> None:
        self._dt = dt
        self._event_prob = event_probability
        self._tickers: list[str] = []
        self._prices: dict[str, float] = {}
        self._params: dict[str, dict[str, float]] = {}
        self._cholesky: np.ndarray | None = None

        for ticker in tickers:
            self._add_ticker_internal(ticker)  # Batch init without rebuilding Cholesky each time
        self._rebuild_cholesky()

    # --- Public API ---

    def step(self) -> dict[str, float]:
        """Advance all tickers one time step. Returns {ticker: new_price}.

        Called every 500ms — keep this fast.
        """
        n = len(self._tickers)
        if n == 0:
            return {}

        z_independent = np.random.standard_normal(n)
        z_correlated = self._cholesky @ z_independent if self._cholesky is not None else z_independent

        result: dict[str, float] = {}
        for i, ticker in enumerate(self._tickers):
            mu    = self._params[ticker]["mu"]
            sigma = self._params[ticker]["sigma"]

            drift     = (mu - 0.5 * sigma**2) * self._dt
            diffusion = sigma * math.sqrt(self._dt) * z_correlated[i]
            self._prices[ticker] *= math.exp(drift + diffusion)

            if random.random() < self._event_prob:
                shock = random.uniform(0.02, 0.05) * random.choice([-1, 1])
                self._prices[ticker] *= (1 + shock)

            result[ticker] = round(self._prices[ticker], 2)

        return result

    def add_ticker(self, ticker: str) -> None:
        """Add a ticker. Rebuilds the Cholesky decomposition."""
        if ticker in self._prices:
            return
        self._add_ticker_internal(ticker)
        self._rebuild_cholesky()

    def remove_ticker(self, ticker: str) -> None:
        """Remove a ticker. Rebuilds the Cholesky decomposition."""
        if ticker not in self._prices:
            return
        self._tickers.remove(ticker)
        del self._prices[ticker]
        del self._params[ticker]
        self._rebuild_cholesky()

    def get_price(self, ticker: str) -> float | None:
        return self._prices.get(ticker)

    def get_tickers(self) -> list[str]:
        return list(self._tickers)

    # --- Internals ---

    def _add_ticker_internal(self, ticker: str) -> None:
        """Add without rebuilding Cholesky (for batch initialization)."""
        if ticker in self._prices:
            return
        self._tickers.append(ticker)
        self._prices[ticker] = SEED_PRICES.get(ticker, random.uniform(50.0, 300.0))
        self._params[ticker] = TICKER_PARAMS.get(ticker, dict(DEFAULT_PARAMS))

    def _rebuild_cholesky(self) -> None:
        """Rebuild the lower Cholesky factor of the ticker correlation matrix."""
        n = len(self._tickers)
        if n <= 1:
            self._cholesky = None
            return

        corr = np.eye(n)
        for i in range(n):
            for j in range(i + 1, n):
                rho = self._pairwise_correlation(self._tickers[i], self._tickers[j])
                corr[i, j] = rho
                corr[j, i] = rho

        self._cholesky = np.linalg.cholesky(corr)

    @staticmethod
    def _pairwise_correlation(t1: str, t2: str) -> float:
        tech    = CORRELATION_GROUPS["tech"]
        finance = CORRELATION_GROUPS["finance"]

        if t1 == "TSLA" or t2 == "TSLA":
            return TSLA_CORR
        if t1 in tech and t2 in tech:
            return INTRA_TECH_CORR
        if t1 in finance and t2 in finance:
            return INTRA_FINANCE_CORR
        return CROSS_GROUP_CORR
```

---

## SimulatorDataSource

`SimulatorDataSource` wraps `GBMSimulator` in the `MarketDataSource` interface, running the simulation loop as an asyncio background task.

```python
# backend/app/market/simulator.py (continued)
import asyncio, logging
from .cache import PriceCache
from .interface import MarketDataSource

class SimulatorDataSource(MarketDataSource):

    def __init__(self, price_cache: PriceCache, update_interval: float = 0.5,
                 event_probability: float = 0.001) -> None:
        self._cache = price_cache
        self._interval = update_interval
        self._event_prob = event_probability
        self._sim: GBMSimulator | None = None
        self._task: asyncio.Task | None = None

    async def start(self, tickers: list[str]) -> None:
        self._sim = GBMSimulator(tickers=tickers, event_probability=self._event_prob)
        # Seed the cache immediately — SSE has data before any step() runs
        for ticker in tickers:
            price = self._sim.get_price(ticker)
            if price is not None:
                self._cache.update(ticker=ticker, price=price)
        self._task = asyncio.create_task(self._run_loop(), name="simulator-loop")

    async def stop(self) -> None:
        if self._task and not self._task.done():
            self._task.cancel()
            try:
                await self._task
            except asyncio.CancelledError:
                pass

    async def add_ticker(self, ticker: str) -> None:
        if self._sim:
            self._sim.add_ticker(ticker)
            price = self._sim.get_price(ticker)
            if price is not None:
                self._cache.update(ticker=ticker, price=price)  # Seed immediately

    async def remove_ticker(self, ticker: str) -> None:
        if self._sim:
            self._sim.remove_ticker(ticker)
        self._cache.remove(ticker)

    def get_tickers(self) -> list[str]:
        return self._sim.get_tickers() if self._sim else []

    async def _run_loop(self) -> None:
        while True:
            try:
                if self._sim:
                    prices = self._sim.step()
                    for ticker, price in prices.items():
                        self._cache.update(ticker=ticker, price=price)
            except Exception:
                logging.exception("Simulator step failed")
            await asyncio.sleep(self._interval)
```

The loop uses `try/except` around `step()` so a single bad tick (e.g., a numpy error on edge-case input) doesn't crash the app.

---

## Behavioral Notes

### Prices never go negative
GBM uses `exp()` internally. Since `exp(x) > 0` for all real `x`, prices can never reach zero no matter how many consecutive negative shocks occur.

### Intraday range realism
With `sigma=0.50` (TSLA), the expected intraday range over one full simulated trading day (~46,800 ticks) works out to roughly ±3–5%. With `sigma=0.22` (AAPL), the range is roughly ±1–2%. These match typical observed intraday volatility.

### Shock event frequency
At `event_probability=0.001`, each ticker gets a shock event roughly once every 500 seconds. With 10 tickers at 2 ticks/sec, expect a shock somewhere in the watchlist roughly every 50 seconds. This keeps the dashboard visually interesting without making prices unrealistic.

### Dynamic ticker additions
When `add_ticker()` is called for a ticker not in `SEED_PRICES`, the initial price is `random.uniform(50, 300)`. This is enough for demo purposes. A production implementation might fetch the real previous close from the Massive API even in simulator mode.

### Cholesky rebuild cost
Rebuilding the Cholesky decomposition is O(n²) for an n×n matrix. With n < 50 tickers, this takes microseconds and is not a performance concern. The rebuild only happens when tickers are added or removed, not on every `step()`.

### Correlation matrix validity
The sector-based correlation values (0.3–0.6) produce a valid positive semi-definite correlation matrix for any combination of tickers. `np.linalg.cholesky()` will raise `LinAlgError` only if the matrix is not positive definite — this cannot happen with the values used, since all off-diagonal elements are strictly less than 1.

### SSE cadence vs. Massive cadence
The simulator produces new prices every 500ms. The SSE stream also sends every 500ms. When using `MassiveDataSource` (free tier: 15s poll), the SSE stream sends the same prices repeatedly for 30 events between polls. The version counter in `PriceCache` prevents the SSE generator from sending duplicate events — it only emits when the version has changed. This means on the free Massive tier, the SSE stream is effectively quiet between polls.

---

## Demo

A Rich terminal dashboard is available for testing the simulator:

```bash
cd backend
uv run market_data_demo.py
```

Displays all 10 tickers with live-updating prices, sparklines, colored direction arrows, and an event log for shock events. Runs for 60 seconds or until Ctrl+C.
