# On-Chain Execution

The `onchain` module handles secure Solana transaction signing and Jupiter swap execution.
It implements the `rig-onchain-kit` security pattern using `tokio::task_local!` for
keypair isolation, and provides a fully-functional Jupiter swap simulator for dry-run
mode.

---

## Module Structure

```
src/onchain/
  mod.rs       execute_swap(); demo_signer() - public API
  signer.rs    LocalSolanaSigner; with_signer(); CURRENT_SIGNER (task_local!)
  jupiter.rs   simulate_swap(); SwapResult
  balance.rs   Stub - future sol_balance / token_balance helpers
  types.rs     Stub - future Lamports, TokenAmount, TxStatus newtypes
```

---

## SignerContext (`src/onchain/signer.rs`)

### Why task-local storage?

In a high-throughput async system, multiple trades can be in-flight simultaneously.
Using a global or thread-local signer would risk one task's keypair leaking into another
task's signing operation. `tokio::task_local!` gives each spawned task its own isolated
slot with **no locking overhead**.

### Implementation

```rust
tokio::task_local! {
    static CURRENT_SIGNER: Arc<dyn Signer + Send + Sync>;
}
```

`CURRENT_SIGNER` is a task-local slot - it holds a different `Arc<dyn Signer>` value for
each Tokio task. Values never cross task boundaries.

> **Caution:** The macro site uses `//` (line comment) not `///` (doc comment).
> `rustdoc` cannot attach outer doc attributes to macro invocation sites, so `///`
> triggers the `unused_doc_comments` lint. This is a known Rust gotcha at
> `task_local!` call sites.

### `LocalSolanaSigner`

```rust
pub struct LocalSolanaSigner {
    keypair: Keypair,
}

impl LocalSolanaSigner {
    /// Construct from process environment.
    pub fn from_env() -> Self { ... }
    pub fn pubkey(&self) -> Pubkey { ... }
}
```

In the current demo, `from_env()` generates a fresh random `Keypair::new()` regardless
of whether `SOLANA_PRIVATE_KEY` is set. The variable is acknowledged but not yet decoded.

**Production upgrade:** Replace `Keypair::new()` with:
```rust
Keypair::from_base58_string(&std::env::var("SOLANA_PRIVATE_KEY")?)
```

### `with_signer()`

```rust
pub async fn with_signer<F, Fut, T>(signer: LocalSolanaSigner, f: F) -> Result<T>
where
    F: FnOnce() -> Fut,
    Fut: Future<Output = Result<T>>,
```

Installs `signer` into `CURRENT_SIGNER` for the duration of the async closure `f`. The
signer is automatically removed when the scope exits and cannot outlive the operation.

```rust
let signer = LocalSolanaSigner::from_env();
let result = with_signer(signer, || async {
    // CURRENT_SIGNER is only visible inside this block
    Ok::<_, anyhow::Error>("swap executed")
}).await?;
```

### Isolation Demo

`demo_signer(cfg)` spawns three concurrent Tokio tasks. Each task:
1. Calls `LocalSolanaSigner::from_env()` - a fresh random keypair per task.
2. Wraps execution in `with_signer(...)`.
3. Logs its own public key.

Because `CURRENT_SIGNER` is task-local, no pubkey leaks between tasks even though
all three overlap in time on the same thread pool.

```
[SIGNER] Task 0 pubkey: 7xKqR...
[SIGNER] Task 1 pubkey: 4mHjT...
[SIGNER] Task 2 pubkey: 9pLsW...
[SIGNER] All tasks complete. SignerContext isolation verified.
```

---

## Jupiter Swap Simulation (`src/onchain/jupiter.rs`)

### `simulate_swap()`

```rust
pub async fn simulate_swap(route: &Route, amount: f64, dry_run: bool) -> Result<SwapResult>
```

In dry-run mode (the platform default) this function is **purely computational** - no
RPC call is made, no transaction is constructed, and no key is used.

**Computation:**

```
output_amount = amount × route.effective_price
fee_paid      = amount × (route.fee_bps / 10_000)
simulated_sig = "SIM_" + format!("{:016x}", rand::random::<u64>())
```

**Example** for 1 SOL at Raydium (143.52 USDC/SOL, 25 bps):

```
output_amount = 1.0 × 143.52     = 143.520000 USDC
fee_paid      = 1.0 × (25/10000) = 0.002500 SOL
simulated_sig = "SIM_3f8a21c0b94d5e70"
```

**Live mode:** Passing `dry_run = false` currently returns `Err`. Production wiring
via `rig-onchain-kit::tools::JupiterSwap` is in progress.

### `SwapResult`

```rust
pub struct SwapResult {
    pub simulated_sig: String,   // "SIM_<16-hex>" in dry-run
    pub input_amount:  f64,      // base token sent in
    pub output_amount: f64,      // quote token received
    pub fee_paid:      f64,      // absolute fee in input token
    pub is_dry_run:    bool,     // always true in demo
}
```

---

## Public Module API (`src/onchain/mod.rs`)

```rust
/// Full on-chain swap execution (dry-run by default).
pub async fn execute_swap(cfg: &Config, route: &Route, live: bool) -> Result<SwapResult>

/// Three-task SignerContext isolation demonstration.
pub async fn demo_signer(cfg: &Config) -> Result<()>
```

`execute_swap` wraps `simulate_swap` inside a `with_signer` scope:

```rust
let signer = LocalSolanaSigner::from_env();
with_signer(signer, || async {
    jupiter::simulate_swap(route, amount, !live).await
}).await
```

---

## Tests (`tests/test_signer_context.rs`)

| Test | What it asserts |
|---|---|
| `test_signer_context_isolation` | Two concurrent tasks complete independently; no error; no shared state |
| `test_jupiter_dry_run_returns_simulated_sig` | `is_dry_run = true`; `simulated_sig` starts with `"SIM_"`; `output_amount > 0` |

Both tests are deterministic and pass without an API key or Solana RPC connection.

---

## Production Upgrade Path

The `onchain` module is designed as a **production-ready interface** with a demo
implementation. To upgrade to live on-chain execution:

1. Replace `LocalSolanaSigner::from_env()` with `rig-onchain-kit`'s
   `SignerContext` once `rig-onchain-kit` is published to crates.io.
2. In `jupiter.rs`, replace the dry-run computation with
   `rig_onchain_kit::tools::JupiterSwap` - a real Jupiter Aggregator V6 call.
3. Set `DRY_RUN=false` in `.env` and pass `--live` to the binary.
4. Move `SOLANA_PRIVATE_KEY` to a secrets manager and decode it with
   `Keypair::from_base58_string(&key)`.
