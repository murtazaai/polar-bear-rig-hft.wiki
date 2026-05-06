# Smart Order Routing

SOR selects the best DEX execution venue by querying Raydium, Orca, and Serum **concurrently**
via `tokio::join!` and ranking by true all-in execution cost.

---

## Cost metric

```text
effective_cost = effective_price × (1 + fee_bps / 10_000)
```

**Example with demo stub prices:**

| Venue | Price (USDC) | Fee (bps) | Effective cost | Result |
|---|---|---|---|---|
| Raydium | 143.52 | 25 | 143.52 × 1.0025 = **143.879** | **Winner** |
| Orca | 143.48 | 30 | 143.48 × 1.0030 = **143.911** | |
| Serum | 143.61 | 20 | 143.61 × 1.0020 = **143.897** | |

Raydium wins — lowest all-in cost despite not having the lowest nominal fee or price.

---

## `Route` struct (`src/sor/router.rs`)

```rust
pub struct Route {
    pub venue: String,            // "Raydium", "Orca", or "Serum"
    pub effective_price: f64,     // quoted price in quote currency
    pub fee_bps: u16,             // trading fee in basis points
    pub price_impact_pct: f64,    // estimated price impact (%)
    pub latency_ms: u128,         // end-to-end SOR wall-clock latency (ms)
}
```

`latency_ms` is set to `0` by individual adapters and overwritten by `best_route` once all
concurrent queries complete.

---

## `best_route` function

```rust
pub async fn best_route(pair: &str, amount: f64) -> Result<Route>
```

```rust
let (raydium, orca, serum) = tokio::join!(
    query_raydium(pair, amount),
    query_orca(pair, amount),
    query_serum(pair, amount),
);
// Collect Ok results; sort ascending by effective_cost; return cheapest.
// If all three fail -> fallback_route() returns conservative Raydium quote.
```

Re-exported at `sor::best_route` via `pub use router::best_route` in `src/sor/mod.rs`.

---

## Venue adapters — current state (demo stubs)

| Venue | Simulated latency | Hard-coded price | Fee |
|---|---|---|---|
| Raydium | 12 ms | 143.52 USDC/SOL | 25 bps |
| Orca | 9 ms | 143.48 USDC/SOL | 30 bps |
| Serum | 15 ms | 143.61 USDC/SOL | 20 bps |

---

## Production migration — per venue

1. Add the SDK dependency to `Cargo.toml`
2. Implement `query_*(pair, amount) -> Result<Route>` in the adapter file
3. Make it `pub` and re-export from `src/sor/mod.rs`
4. Remove the stub from `router.rs` and import the real function

```text
src/sor/raydium.rs  <-  Raydium CLMM SDK
src/sor/orca.rs     <-  Orca Whirlpool SDK
src/sor/serum.rs    <-  OpenBook SDK
```

---

## Running in isolation

```text
cargo run --example sor_demo
```

Sample log:
```text
[SOR] Starting route comparison  pair=SOL/USDC amount=1.0
[SOR] Best route selected  venue=Raydium price=143.52 fee_bps=25 latency_ms=14
```

---

## Tests (`tests/test_sor.rs`)

| Test | Kind | Asserts |
|---|---|---|
| `test_best_route_returns_known_venue` | async | venue in {Raydium, Orca, Serum}; price > 0 |
| `test_sor_latency_recorded` | async | `latency_ms > 0` |
| `test_cost_ordering_lower_fee_wins` | unit | lower `fee_bps` at same price -> lower cost |
