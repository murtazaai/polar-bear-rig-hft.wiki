# Smart Order Routing (SOR)

Smart Order Routing selects the optimal DEX execution venue for each trade by querying
Raydium, Orca, and Serum simultaneously and ranking them by **effective cost** - a metric
that accounts for both the quoted price and the venue's trading fee.

---

## Public API

```rust
// Available at the crate root and as sor::best_route
pub async fn best_route(pair: &str, amount: f64) -> Result<Route>
```

Imported either as:

```rust
use polar_bear_rig_hft::sor;
let route = sor::best_route("SOL/USDC", 1.0).await?;

// or directly:
use polar_bear_rig_hft::sor::best_route;
let route = best_route("SOL/USDC", 1.0).await?;
```

---

## Fan-Out Strategy

All three venue queries are launched **simultaneously** using `tokio::join!`:

```rust
let (raydium, orca, serum) = tokio::join!(
    query_raydium(pair, amount),
    query_orca(pair, amount),
    query_serum(pair, amount),
);
```

Individual query failures are silently absorbed - a failing `Err` value is simply not
added to the candidates list. If all three queries fail, `fallback_route()` is returned
so the pipeline is never blocked.

Wall-clock latency (from the start of `best_route` to venue selection) is measured using
`std::time::Instant` and stored in `Route::latency_ms`.

---

## Cost Formula

```
effective_cost = price × (1 + fee_bps / 10_000)
```

This gives the all-in execution cost in quote-token units per unit of base token, 
accounting for both the market price and the fee. Candidates are sorted ascending by
`effective_cost`; the first element (lowest cost) is the winning route.

---

## Venue Data (Demo Stubs)

| Venue | Price (USDC/SOL) | Fee | Price impact | Simulated latency |
|---|---|---|---|---|
| Raydium | 143.52 | 25 bps (0.25 %) | 0.03 % | 12 ms |
| Orca | 143.48 | 30 bps (0.30 %) | 0.02 % | 9 ms |
| Serum (OpenBook) | 143.61 | 20 bps (0.20 %) | 0.05 % | 15 ms |

**Effective cost calculation for 1 SOL:**

| Venue | Calculation | Effective cost |
|---|---|---|
| Raydium | 143.52 × (1 + 25/10 000) | 143.878 USDC |
| Orca | 143.48 × (1 + 30/10 000) | 143.910 USDC |
| Serum | 143.61 × (1 + 20/10 000) | 143.897 USDC |

Winner: **Raydium** (143.878 USDC effective cost - lowest).

> **Note:** These are hard-coded demo values. In production, replace the stub
> `query_*` functions in `src/sor/router.rs` with real SDK calls
> (Raydium CLMM SDK, Orca Whirlpool API, OpenBook SDK).

---

## Route Struct

```rust
pub struct Route {
    pub venue:             String,   // "Raydium", "Orca", "Serum", or "Raydium-fallback"
    pub effective_price:   f64,      // mid-market or quoted price
    pub fee_bps:           u16,      // trading fee in basis points
    pub price_impact_pct:  f64,      // estimated price impact as a percentage
    pub latency_ms:        u128,     // wall-clock latency; 0 in stub, set by best_route()
}
```

---

## Fallback Route

If all three venue queries fail (e.g. during network partition testing), `best_route`
returns a conservative fallback rather than propagating an error:

```rust
Route {
    venue:            "Raydium-fallback",
    effective_price:  143.50,
    fee_bps:          25,
    price_impact_pct: 0.03,
    latency_ms:       0,   // overwritten by best_route()
}
```

---

## Module Structure

```
src/sor/
  mod.rs        pub use router::best_route - re-export for ergonomic imports
  router.rs     best_route(); tokio::join!; cost sort; Route struct; fallback_route()
  raydium.rs    Stub - future Raydium CLMM SDK adapter
  orca.rs       Stub - future Orca Whirlpool adapter
  serum.rs      Stub - future OpenBook CLOB adapter
```

---

## Extending to Production

To replace a stub with a real venue adapter:

1. Add the SDK crate to `Cargo.toml` (e.g. `raydium-clmm-sdk`).
2. Implement the query function in the corresponding stub file
   (`src/sor/raydium.rs`, `src/sor/orca.rs`, or `src/sor/serum.rs`).
3. Make the function `pub` and re-export it from `src/sor/mod.rs`.
4. Replace the inline stub call in `src/sor/router.rs` with an import from the
   adapter module.
5. Add a test in `tests/test_sor.rs` and optionally a live integration test in
   `tests/providers/anthropic.rs`.

---

## Tests (`tests/test_sor.rs`)

| Test | What it asserts |
|---|---|
| `test_best_route_returns_known_venue` | `venue` ∈ {"Raydium", "Orca", "Serum"}; `effective_price > 0`; `fee_bps > 0` |
| `test_sor_latency_recorded` | `latency_ms > 0` - wall-clock time was measured |
| `test_cost_ordering_lower_fee_wins` | A route with lower `fee_bps` at the same price produces a lower effective cost |

All SOR tests are deterministic and pass without an API key.
