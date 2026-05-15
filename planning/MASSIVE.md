# Massive API Reference (formerly Polygon.io)

Reference documentation for the Massive (formerly Polygon.io) REST API as used in FinAlly.

## Overview

Polygon.io rebranded to **Massive.com** on October 30, 2025. Existing API keys and all endpoint paths remain unchanged. The only functional difference is the default base URL.

- **Base URL**: `https://api.massive.com` (legacy `https://api.polygon.io` remains supported)
- **Python package**: `massive` — `uv add massive` or `pip install -U massive`
- **Migration from old package**: replace `from polygon import RESTClient` with `from massive import RESTClient`
- **Min Python**: 3.9+
- **Auth**: `MASSIVE_API_KEY` environment variable, or pass `api_key=` to `RESTClient`

## Rate Limits

| Tier | Limit | Recommended poll interval |
|------|-------|--------------------------|
| Free | 5 requests/minute | 15 seconds |
| Paid (Starter+) | Unlimited (stay under ~100 req/s) | 2–5 seconds |

FinAlly polls with a single batched call for all watched tickers, so the free tier limit is rarely an issue even with 10+ tickers.

## Client Initialization

```python
from massive import RESTClient

# Reads MASSIVE_API_KEY from environment automatically
client = RESTClient()

# Or pass the key explicitly
client = RESTClient(api_key="your_key_here")

# Enable request/response logging for debugging
client = RESTClient(trace=True, verbose=True)
```

The `RESTClient` is **synchronous**. When using it inside an async FastAPI application, wrap calls with `asyncio.to_thread()` to avoid blocking the event loop.

## Method Conventions

| Pattern | Meaning |
|---------|---------|
| `get_*()` | Returns a single object |
| `list_*()` | Returns a paginated iterator (auto-fetches all pages by default) |

Pass `pagination=False` to stop after the first page. Use `limit=50000` (the max) to minimize the number of API calls when paginating.

---

## Endpoints Used in FinAlly

### 1. Snapshot — All Tickers (Primary Polling Endpoint)

Gets current market data for multiple tickers in **one API call**. This is the main endpoint for the Massive data source.

**REST**: `GET /v2/snapshot/locale/us/markets/stocks/tickers?tickers=AAPL,GOOGL`

```python
from massive import RESTClient
from massive.rest.models import SnapshotMarketType

client = RESTClient()

snapshots = client.get_snapshot_all(
    market_type=SnapshotMarketType.STOCKS,
    tickers=["AAPL", "GOOGL", "MSFT", "AMZN", "TSLA"],
)

for snap in snapshots:
    print(f"{snap.ticker}: ${snap.last_trade.price:.2f}")
    print(f"  Today's change: {snap.todays_change_percent:.2f}%")
    print(f"  Day OHLC: O={snap.day.open} H={snap.day.high} L={snap.day.low} C={snap.day.close}")
    print(f"  Volume: {snap.day.volume:,.0f}")
    print(f"  Bid/Ask: {snap.last_quote.bid_price} / {snap.last_quote.ask_price}")
```

**`TickerSnapshot` model** — fields returned per ticker:

| Field | Type | Description |
|-------|------|-------------|
| `ticker` | `str` | Ticker symbol |
| `day` | `Agg` | Today's OHLCV aggregate |
| `prev_day` | `Agg` | Previous day's OHLCV aggregate |
| `last_trade` | `LastTrade` | Most recent trade |
| `last_quote` | `LastQuote` | Most recent NBBO quote |
| `min` | `MinuteSnapshot` | Most recent minute bar |
| `todays_change` | `float` | Absolute price change today |
| `todays_change_percent` | `float` | Percentage change today |
| `updated` | `int` | Snapshot timestamp (Unix nanoseconds) |

**`Agg` model** (used for `day` and `prev_day`):

| Field | Type | Description |
|-------|------|-------------|
| `open` | `float` | Opening price |
| `high` | `float` | Intraday high |
| `low` | `float` | Intraday low |
| `close` | `float` | Closing/current price |
| `volume` | `float` | Total volume |
| `vwap` | `float` | Volume-weighted average price |
| `timestamp` | `int` | Bar timestamp (Unix milliseconds) |
| `transactions` | `int` | Number of trades |

**`LastTrade` model**:

| Field | Type | Description |
|-------|------|-------------|
| `price` | `float` | Trade price — **use this as the current price** |
| `size` | `float` | Trade size (shares) |
| `exchange` | `int` | Exchange ID |
| `sip_timestamp` | `int` | Trade timestamp (Unix nanoseconds) |
| `conditions` | `list[int]` | Trade condition codes |

**`LastQuote` model**:

| Field | Type | Description |
|-------|------|-------------|
| `bid_price` | `float` | Best bid |
| `ask_price` | `float` | Best ask |
| `bid_size` | `int` | Bid size (round lots) |
| `ask_size` | `int` | Ask size (round lots) |
| `sip_timestamp` | `int` | Quote timestamp (Unix nanoseconds) |

> **Timestamp units**: `sip_timestamp` and `snap.updated` are Unix **nanoseconds** — divide by `1e9` to convert to Unix seconds. The `day.timestamp` (in `Agg`) is Unix **milliseconds** — divide by `1000`.

---

### 2. Snapshot — Single Ticker

For fetching detailed data on one ticker (e.g., when a user clicks a ticker for the detail view).

```python
snap = client.get_snapshot_ticker(
    market_type=SnapshotMarketType.STOCKS,
    ticker="AAPL",
)

print(f"Price: ${snap.last_trade.price:.2f}")
print(f"Bid: ${snap.last_quote.bid_price} / Ask: ${snap.last_quote.ask_price}")
print(f"Day range: ${snap.day.low:.2f} – ${snap.day.high:.2f}")
print(f"VWAP: ${snap.day.vwap:.2f}")
```

Returns the same `TickerSnapshot` model as `get_snapshot_all`.

---

### 3. Previous Day Bar

The previous trading day's OHLCV data for a single ticker. Useful for seeding prices or computing reference prices when the market is closed.

**REST**: `GET /v2/aggs/ticker/{ticker}/prev`

```python
prev = client.get_previous_close_agg(ticker="AAPL")

# Returns a PreviousCloseAgg (not an iterator)
print(f"Previous close: ${prev.close:.2f}")
print(f"OHLC: O={prev.open} H={prev.high} L={prev.low} C={prev.close}")
print(f"Volume: {prev.volume:,.0f}")
print(f"VWAP: ${prev.vwap:.2f}")
```

**`PreviousCloseAgg` model**:

| Field | Type | Description |
|-------|------|-------------|
| `ticker` | `str` | Ticker symbol |
| `open` | `float` | Previous day open |
| `high` | `float` | Previous day high |
| `low` | `float` | Previous day low |
| `close` | `float` | Previous day close |
| `volume` | `float` | Previous day volume |
| `vwap` | `float` | Previous day VWAP |
| `timestamp` | `float` | Start of trading day (Unix milliseconds) |

---

### 4. Historical Aggregate Bars

OHLCV bars over a custom date range. Used for charting price history.

**REST**: `GET /v2/aggs/ticker/{ticker}/range/{multiplier}/{timespan}/{from}/{to}`

```python
# Daily bars for the past month
bars = list(client.list_aggs(
    ticker="AAPL",
    multiplier=1,
    timespan="day",
    from_="2026-04-01",
    to="2026-04-30",
    limit=50000,
))

for bar in bars:
    print(f"  O={bar.open} H={bar.high} L={bar.low} C={bar.close} V={bar.volume}")
    # bar.timestamp is Unix milliseconds
    import datetime
    dt = datetime.datetime.fromtimestamp(bar.timestamp / 1000)
    print(f"  Date: {dt.date()}")
```

Valid `timespan` values: `"minute"`, `"hour"`, `"day"`, `"week"`, `"month"`, `"quarter"`, `"year"`.

Returns an iterator of `Agg` objects (see fields above). Pagination is automatic.

---

### 5. Last Trade

The most recent trade for a single ticker, as a standalone call (not via snapshot).

```python
trade = client.get_last_trade(ticker="AAPL")
print(f"Last trade: ${trade.price:.2f} × {trade.size}")
# trade.sip_timestamp is Unix nanoseconds
```

---

### 6. Last Quote (NBBO)

The current National Best Bid and Offer for a single ticker.

```python
quote = client.get_last_quote(ticker="AAPL")
print(f"Bid: ${quote.bid_price} × {quote.bid_size}")
print(f"Ask: ${quote.ask_price} × {quote.ask_size}")
print(f"Spread: ${quote.ask_price - quote.bid_price:.4f}")
```

---

### 7. Market Status

Check whether exchanges are currently open. Useful for deciding whether to show real-time prices or stale data warnings.

```python
status = client.get_market_status()
print(f"Market: {status.market}")  # "open", "closed", "extended-hours"
```

---

## How FinAlly Uses the API

The `MassiveDataSource` runs as a background `asyncio` task:

1. Collects all tickers from the active set
2. Calls `get_snapshot_all()` with all tickers in **one API call**
3. Extracts `last_trade.price` from each snapshot
4. Writes results to the shared `PriceCache`
5. Sleeps for the poll interval, then repeats

```python
import asyncio
import time
from massive import RESTClient
from massive.rest.models import SnapshotMarketType

async def poll_massive(api_key: str, tickers: list[str], price_cache, interval: float = 15.0):
    client = RESTClient(api_key=api_key)

    while True:
        if tickers:
            # Run sync client in thread pool to avoid blocking the event loop
            snapshots = await asyncio.to_thread(
                client.get_snapshot_all,
                market_type=SnapshotMarketType.STOCKS,
                tickers=tickers,
            )
            for snap in snapshots:
                try:
                    price = snap.last_trade.price
                    # sip_timestamp is Unix nanoseconds → convert to seconds
                    ts = snap.last_trade.sip_timestamp / 1e9 if snap.last_trade.sip_timestamp else time.time()
                    price_cache.update(ticker=snap.ticker, price=price, timestamp=ts)
                except (AttributeError, TypeError):
                    pass  # Skip snapshots with missing trade data

        await asyncio.sleep(interval)
```

---

## Error Handling

The `RESTClient` raises exceptions for HTTP errors. Common ones to handle:

| HTTP Status | Cause | Action |
|-------------|-------|--------|
| 401 | Invalid API key | Log error, abort |
| 403 | Plan doesn't include endpoint | Log error, fall back to simulator |
| 429 | Rate limit exceeded (free tier) | Back off, increase poll interval |
| 5xx | Server error | Log and retry on next interval |

The `MassiveDataSource` catches all exceptions from `_poll_once()` and logs them without re-raising — the loop continues and retries on the next interval. This means a transient error (network blip, 429) won't crash the app; prices just won't update until the next successful poll.

```python
try:
    snapshots = await asyncio.to_thread(self._fetch_snapshots)
    # ... process snapshots
except Exception as e:
    logger.error("Massive poll failed: %s", e)
    # Don't re-raise — retry on next interval
```

---

## Notes

- `get_snapshot_all()` is the efficient path: one call for all tickers, regardless of how many
- Snapshot data clears at midnight EST and refills as exchanges open (typically 4am EST for pre-market)
- During market-closed hours, `last_trade.price` reflects the last trade (may be previous day's close or after-hours)
- `last_trade` may be `None` for thinly traded or newly listed tickers — always guard with `try/except AttributeError`
- The `day` `Agg` object resets at market open; during pre-market, values may be from the previous session
