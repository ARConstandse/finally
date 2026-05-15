# Market Data Interface Design

Unified Python interface for market data in FinAlly. Two implementations (simulator and Massive API) share one abstract interface. All downstream code — SSE streaming, portfolio valuation, trade execution — is source-agnostic.

## Architecture

```
MarketDataSource (ABC)                         backend/app/market/interface.py
├── SimulatorDataSource  →  GBMSimulator       backend/app/market/simulator.py
└── MassiveDataSource    →  Polygon REST poll   backend/app/market/massive_client.py
        │
        ▼
   PriceCache (thread-safe, in-memory)          backend/app/market/cache.py
        │
        ├──→ SSE stream  GET /api/stream/prices
        ├──→ Portfolio valuation (P&L calc)
        └──→ Trade execution (price lookup)
```

**Key principle**: data sources never return prices to callers. They push into the `PriceCache` on their own schedule. Consumers read from the cache at their own pace.

---

## Module Layout

```
backend/app/market/
  __init__.py          Re-exports the public API
  models.py            PriceUpdate dataclass
  interface.py         MarketDataSource ABC
  cache.py             PriceCache
  factory.py           create_market_data_source()
  massive_client.py    MassiveDataSource
  simulator.py         SimulatorDataSource + GBMSimulator
  seed_prices.py       SEED_PRICES, TICKER_PARAMS, correlation constants
  stream.py            FastAPI SSE router factory
```

---

## Core Data Model

`PriceUpdate` is a frozen (immutable) dataclass — the only data structure that flows out of the market data layer.

```python
# backend/app/market/models.py
from dataclasses import dataclass, field
import time

@dataclass(frozen=True, slots=True)
class PriceUpdate:
    ticker: str
    price: float           # Current price (rounded to 2 dp)
    previous_price: float  # Price from the previous update
    timestamp: float       # Unix seconds

    @property
    def change(self) -> float:
        """Absolute price change from the previous update."""
        return round(self.price - self.previous_price, 4)

    @property
    def change_percent(self) -> float:
        """Percentage change from the previous update."""
        if self.previous_price == 0:
            return 0.0
        return round((self.price - self.previous_price) / self.previous_price * 100, 4)

    @property
    def direction(self) -> str:
        """'up', 'down', or 'flat'."""
        if self.price > self.previous_price:
            return "up"
        elif self.price < self.previous_price:
            return "down"
        return "flat"

    def to_dict(self) -> dict:
        """Serialize for JSON / SSE transmission."""
        return {
            "ticker": self.ticker,
            "price": self.price,
            "previous_price": self.previous_price,
            "timestamp": self.timestamp,
            "change": self.change,
            "change_percent": self.change_percent,
            "direction": self.direction,
        }
```

`change`, `change_percent`, and `direction` are computed properties, not stored fields. This keeps the dataclass immutable and avoids storing derived data.

---

## Abstract Interface

```python
# backend/app/market/interface.py
from abc import ABC, abstractmethod

class MarketDataSource(ABC):
    """Contract for market data providers.

    Lifecycle:
        source = create_market_data_source(cache)
        await source.start(["AAPL", "GOOGL", ...])
        await source.add_ticker("TSLA")
        await source.remove_ticker("GOOGL")
        await source.stop()
    """

    @abstractmethod
    async def start(self, tickers: list[str]) -> None:
        """Begin producing price updates. Starts a background task.
        Must be called once. Calling twice is undefined behavior."""

    @abstractmethod
    async def stop(self) -> None:
        """Stop the background task. Safe to call multiple times."""

    @abstractmethod
    async def add_ticker(self, ticker: str) -> None:
        """Add a ticker to the active set. No-op if already present."""

    @abstractmethod
    async def remove_ticker(self, ticker: str) -> None:
        """Remove a ticker from the active set and from the PriceCache."""

    @abstractmethod
    def get_tickers(self) -> list[str]:
        """Return the current list of actively tracked tickers."""
```

Both implementations adhere to this contract. Downstream code only ever calls `add_ticker()` and `remove_ticker()` after startup — it never calls `start()` or `stop()` directly.

---

## Price Cache

`PriceCache` is the single point of truth for current prices. It is thread-safe: the simulator writes from an asyncio task while the SSE streamer reads from another.

```python
# backend/app/market/cache.py
import time
from threading import Lock
from .models import PriceUpdate

class PriceCache:
    """Thread-safe in-memory cache of the latest price per ticker."""

    def __init__(self) -> None:
        self._prices: dict[str, PriceUpdate] = {}
        self._lock = Lock()
        self._version: int = 0  # Increments on every update; used by SSE for change detection

    def update(self, ticker: str, price: float, timestamp: float | None = None) -> PriceUpdate:
        """Record a new price. Computes direction from the previous price.
        First update for a ticker: previous_price == price, direction == 'flat'."""
        with self._lock:
            ts = timestamp or time.time()
            prev = self._prices.get(ticker)
            previous_price = prev.price if prev else price
            update = PriceUpdate(
                ticker=ticker,
                price=round(price, 2),
                previous_price=round(previous_price, 2),
                timestamp=ts,
            )
            self._prices[ticker] = update
            self._version += 1
            return update

    def get(self, ticker: str) -> PriceUpdate | None:
        with self._lock:
            return self._prices.get(ticker)

    def get_price(self, ticker: str) -> float | None:
        update = self.get(ticker)
        return update.price if update else None

    def get_all(self) -> dict[str, PriceUpdate]:
        """Shallow copy — safe for iteration outside the lock."""
        with self._lock:
            return dict(self._prices)

    def remove(self, ticker: str) -> None:
        with self._lock:
            self._prices.pop(ticker, None)

    @property
    def version(self) -> int:
        """Monotonic counter; bumped on every update. Used by SSE for change detection."""
        return self._version
```

The `version` counter is the key to efficient SSE: the streamer records the last version it sent and only emits a new event when the version has advanced. This avoids sending duplicate data during the 500ms polling window.

---

## Factory Function

```python
# backend/app/market/factory.py
import os
from .cache import PriceCache
from .interface import MarketDataSource

def create_market_data_source(price_cache: PriceCache) -> MarketDataSource:
    """Select the data source based on MASSIVE_API_KEY environment variable.

    - MASSIVE_API_KEY set and non-empty → MassiveDataSource (real market data)
    - Otherwise                         → SimulatorDataSource (GBM simulation)

    Returns an unstarted source. Call `await source.start(tickers)` after creation.
    """
    api_key = os.environ.get("MASSIVE_API_KEY", "").strip()

    if api_key:
        from .massive_client import MassiveDataSource
        return MassiveDataSource(api_key=api_key, price_cache=price_cache)
    else:
        from .simulator import SimulatorDataSource
        return SimulatorDataSource(price_cache=price_cache)
```

---

## MassiveDataSource Implementation

```python
# backend/app/market/massive_client.py
import asyncio, logging, time
from massive import RESTClient
from massive.rest.models import SnapshotMarketType
from .cache import PriceCache
from .interface import MarketDataSource

class MassiveDataSource(MarketDataSource):
    """Polls the Massive REST API for live prices.

    One API call fetches all watched tickers (get_snapshot_all).
    Rate limits: free tier = 5 req/min → poll_interval=15.0s (default).
    """

    def __init__(self, api_key: str, price_cache: PriceCache, poll_interval: float = 15.0):
        self._api_key = api_key
        self._cache = price_cache
        self._interval = poll_interval
        self._tickers: list[str] = []
        self._client: RESTClient | None = None
        self._task: asyncio.Task | None = None

    async def start(self, tickers: list[str]) -> None:
        self._client = RESTClient(api_key=self._api_key)
        self._tickers = list(tickers)
        await self._poll_once()  # Immediate first poll — cache is populated before SSE starts
        self._task = asyncio.create_task(self._poll_loop(), name="massive-poller")

    async def stop(self) -> None:
        if self._task and not self._task.done():
            self._task.cancel()
            try:
                await self._task
            except asyncio.CancelledError:
                pass
        self._client = None

    async def add_ticker(self, ticker: str) -> None:
        ticker = ticker.upper().strip()
        if ticker not in self._tickers:
            self._tickers.append(ticker)  # Picked up on next poll

    async def remove_ticker(self, ticker: str) -> None:
        ticker = ticker.upper().strip()
        self._tickers = [t for t in self._tickers if t != ticker]
        self._cache.remove(ticker)

    def get_tickers(self) -> list[str]:
        return list(self._tickers)

    async def _poll_loop(self) -> None:
        while True:
            await asyncio.sleep(self._interval)
            await self._poll_once()

    async def _poll_once(self) -> None:
        if not self._tickers or not self._client:
            return
        try:
            # RESTClient is synchronous — run in thread pool
            snapshots = await asyncio.to_thread(self._fetch_snapshots)
            for snap in snapshots:
                try:
                    price = snap.last_trade.price
                    # sip_timestamp is Unix nanoseconds → convert to seconds
                    ts = (snap.last_trade.sip_timestamp / 1e9
                          if snap.last_trade.sip_timestamp else time.time())
                    self._cache.update(ticker=snap.ticker, price=price, timestamp=ts)
                except (AttributeError, TypeError) as e:
                    logging.warning("Skipping snapshot for %s: %s",
                                    getattr(snap, "ticker", "?"), e)
        except Exception as e:
            logging.error("Massive poll failed: %s", e)
            # Don't re-raise — loop retries on next interval

    def _fetch_snapshots(self) -> list:
        return self._client.get_snapshot_all(
            market_type=SnapshotMarketType.STOCKS,
            tickers=self._tickers,
        )
```

**Key design choices**:
- First poll happens inside `start()` before the background task begins, so the SSE stream has data immediately on connect
- `asyncio.to_thread()` prevents the synchronous Massive client from blocking the event loop
- Exceptions from individual snapshots are caught per-ticker to avoid one bad ticker stopping the rest
- Poll failures are logged but swallowed — stale prices are better than a crashed app

---

## SimulatorDataSource Implementation

```python
# backend/app/market/simulator.py (SimulatorDataSource class)
import asyncio, logging
from .cache import PriceCache
from .interface import MarketDataSource

class SimulatorDataSource(MarketDataSource):
    """MarketDataSource backed by the GBM simulator.

    Calls GBMSimulator.step() every 500ms and writes results to PriceCache.
    No external dependencies — works with no API key.
    """

    def __init__(self, price_cache: PriceCache, update_interval: float = 0.5,
                 event_probability: float = 0.001):
        self._cache = price_cache
        self._interval = update_interval
        self._event_prob = event_probability
        self._sim: GBMSimulator | None = None
        self._task: asyncio.Task | None = None

    async def start(self, tickers: list[str]) -> None:
        self._sim = GBMSimulator(tickers=tickers, event_probability=self._event_prob)
        # Seed cache with initial prices so SSE has data immediately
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
                self._cache.update(ticker=ticker, price=price)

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
                    prices = self._sim.step()  # Returns dict[str, float]
                    for ticker, price in prices.items():
                        self._cache.update(ticker=ticker, price=price)
            except Exception:
                logging.exception("Simulator step failed")
            await asyncio.sleep(self._interval)
```

See `MARKET_SIMULATOR.md` for the `GBMSimulator` internals.

---

## SSE Streaming

The SSE endpoint reads from `PriceCache` and pushes to connected clients using version-based change detection to avoid emitting duplicate events.

```python
# backend/app/market/stream.py
import asyncio, json, logging
from collections.abc import AsyncGenerator
from fastapi import APIRouter, Request
from fastapi.responses import StreamingResponse
from .cache import PriceCache

def create_stream_router(price_cache: PriceCache) -> APIRouter:
    router = APIRouter(prefix="/api/stream", tags=["streaming"])

    @router.get("/prices")
    async def stream_prices(request: Request) -> StreamingResponse:
        return StreamingResponse(
            _generate_events(price_cache, request),
            media_type="text/event-stream",
            headers={
                "Cache-Control": "no-cache",
                "Connection": "keep-alive",
                "X-Accel-Buffering": "no",
            },
        )
    return router

async def _generate_events(
    price_cache: PriceCache,
    request: Request,
    interval: float = 0.5,
) -> AsyncGenerator[str, None]:
    yield "retry: 1000\n\n"  # Tell browser to retry after 1s on disconnect

    last_version = -1
    while True:
        if await request.is_disconnected():
            break

        current_version = price_cache.version
        if current_version != last_version:
            last_version = current_version
            prices = price_cache.get_all()
            if prices:
                data = {ticker: update.to_dict() for ticker, update in prices.items()}
                yield f"data: {json.dumps(data)}\n\n"

        await asyncio.sleep(interval)
```

**SSE event format** — one event per 500ms cycle (only when prices have changed):
```
data: {"AAPL": {"ticker": "AAPL", "price": 190.50, "previous_price": 190.32,
       "timestamp": 1715432100.0, "change": 0.18, "change_percent": 0.0945,
       "direction": "up"}, "GOOGL": {...}, ...}
```

The entire watchlist is sent in each event (not per-ticker events). The frontend updates only the tickers that changed.

---

## App Startup Integration

```python
# In the FastAPI app startup handler
from app.market import PriceCache, create_market_data_source, create_stream_router

cache = PriceCache()
source = create_market_data_source(cache)  # Reads MASSIVE_API_KEY

initial_tickers = await db.get_watchlist_tickers(user_id="default")
await source.start(initial_tickers)

app.include_router(create_stream_router(cache))
```

**Watchlist changes** (called from watchlist API endpoints):
```python
await source.add_ticker("TSLA")     # Simulator: starts simulating immediately
await source.remove_ticker("GOOGL") # Both: removes from tracking + cache
```

**Price reads** (called from trade execution and portfolio valuation):
```python
price = cache.get_price("AAPL")         # float or None
update = cache.get("AAPL")              # PriceUpdate or None (includes direction, change)
all_prices = cache.get_all()            # dict[str, PriceUpdate]
```

**App shutdown**:
```python
await source.stop()
```

---

## Public `__init__.py` Exports

```python
# backend/app/market/__init__.py
from .cache import PriceCache
from .factory import create_market_data_source
from .interface import MarketDataSource
from .models import PriceUpdate
from .stream import create_stream_router

__all__ = [
    "PriceCache",
    "PriceUpdate",
    "MarketDataSource",
    "create_market_data_source",
    "create_stream_router",
]
```

Downstream modules import only from `app.market`, not from submodules directly.
