# Micro EUR/USD (M6E) Dual-Side Grid Backtest

Pine Script (v6) backtests for a **dual-account grid strategy** on Micro EUR/USD
futures (M6E) — one account runs the long side, one runs the short side, each
seeded with an initial inventory and trading a fixed-step grid around it.

These run as TradingView **indicators** (not `strategy()`), because a single
TradingView strategy cannot hold a simultaneous long *and* short position. P&L is
tracked manually (signed position + cash, marked to market) and shown in a custom
dashboard, split into realized / unrealized.

## Strategy in brief

- Each side starts with an initial inventory of `N` contracts.
- **Long:** buy one more contract every `interval` below, sell (take profit) one
  `profit` above. **Short:** the mirror — add a short every `interval` above,
  cover one `profit` below.
- `profit` (default 0.0011) is the take-profit distance; `interval` (0.0010) is
  the grid spacing. Commission is charged per contract per fill.

## Scripts

| File | Model | Notes |
|------|-------|-------|
| `grid_long_short_m6e.pine` | Fixed daily grid | Orders re-submitted each day, each level fills once/day. |
| `grid_long_short_m6e_continuous.pine` | Continuous refilling | Grid lines refill intraday; daily re-anchor. |
| `grid_long_short_m6e_fixedgrid.pine` | **Persistent fixed grid** | Recommended. Per-level state persists, so inventory is conserved (`|long| + |short|` stays bounded inside the band). Exact realized/unrealized. |
| `grid_sweep_m6e.pine` | Parameter sweep | Runs many `profit` values at once and ranks them by Total P&L and Realized. |

## Usage

1. Open an **M6E** chart in TradingView at your chosen timeframe (e.g. 15m).
2. Pine Editor → paste a script → **Save** → **Add to chart**.
3. Set the **Backtest window → Start** date; the grid anchors to the open of the
   first bar in that window (shown in the dashboard).
4. Read the dashboard: realized / unrealized / total P&L, inventory, round trips,
   max drawdown.

## Key parameters

- `interval` — grid step (price)
- `profit` — take-profit distance (price)
- `initInv` — starting inventory per side
- `ptValue` — contract point value (USD per 1.0 move; 12500 for M6E)
- `commPerC` — commission per contract per fill (USD)

## Disclaimer

For research and backtesting only. Past simulated performance does not indicate
future results. Not financial advice.
