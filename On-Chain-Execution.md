# On-Chain Execution

The on-chain layer handles keypair management and swap execution behind a strong security
boundary: every on-chain operation is scoped to exactly one Tokio task via
`tokio::task_local!`, preventing keypair leakage between concurrent trades.

---

## SignerContext — security boundary

### The problem

In an async runtime multiple trades can be in-flight simultaneously. A global or thread-local
keypair allows one task's signing credential to bleed into another task's signing operation —
a critical security flaw in HFT.

### The solution: `tokio::task_local!`

```rust
// src/onchain/signer.rs
//
// Regular '//' comment — NOT '///' or '/** */'.
// rustdoc cannot attach outer doc attributes to macro invocation sites.
// Using '///' here triggers the `unused_doc_comments` lint.
tokio::task_local! {
    static CURRENT_SIGNER: Arc<dyn Signer + Send + Sync>;
}
```

Each Tokio task gets its own isolated `CURRENT_SIGNER` slot at zero locking overhead.
The slot is populated by `with_signer()` and cleared automatically on scope exit.

### `with_signer`

```rust
pub async fn with_signer<F, Fut, T>(signer: LocalSolanaSigner, f: F) -> Result<T>
where F: FnOnce() -> Fut, Fut: Future<Output = Result<T>>
```

All on-chain operations must be wrapped here:

```rust
signer::with_signer(signer, || async {
    jupiter::simulate_swap(&route, 1.0, dry_run).await
})
.await
```

This mirrors the `rig-onchain-kit` `SignerContext` pattern.

---

## `LocalSolanaSigner`

```rust
pub struct LocalSolanaSigner { keypair: Keypair }

impl LocalSolanaSigner {
    pub fn from_env() -> Self      // generates random keypair in demo
    pub fn pubkey(&self) -> Pubkey
}
```

**Production TODO:** replace `Keypair::new()` with `Keypair::from_base58_string(&key)`.
Load the key from a secrets manager, not an env var.

---

## Jupiter swap simulation (`src/onchain/jupiter.rs`)

### `SwapResult`

```rust
pub struct SwapResult {
    pub simulated_sig: String,   // "SIM_<16-hex>" in dry-run mode
    pub input_amount: f64,
    pub output_amount: f64,
    pub fee_paid: f64,
    pub is_dry_run: bool,
}
```

### `simulate_swap`

```rust
pub async fn simulate_swap(route: &Route, amount: f64, dry_run: bool) -> Result<SwapResult>
```

Dry-run arithmetic (no RPC call):
```text
output_amount = amount x route.effective_price
fee_paid      = amount x route.fee_bps / 10_000
simulated_sig = "SIM_" + random 16-char hex string
```

Live mode returns `Err` in this demo — the production path delegates to
`rig_onchain_kit::tools::JupiterSwap`.

---

## `execute_swap` entry point

```rust
// src/onchain/mod.rs
pub async fn execute_swap(cfg: &Config, route: &Route, live: bool) -> Result<SwapResult>
```

1. `LocalSolanaSigner::from_env()` — creates keypair
2. Logs the signer's public key
3. Inverts `live` -> `dry_run` (logical complements)
4. Wraps Jupiter call in `with_signer()` for task-local isolation

---

## Demo: isolation across 3 concurrent tasks

```text
cargo run --example signer_demo
```

```text
[SIGNER] Demonstrating SignerContext thread-local isolation
[SIGNER] Task running in isolated context  task=0  pubkey=7xKX...
[SIGNER] Task running in isolated context  task=1  pubkey=3mQP...
[SIGNER] Task running in isolated context  task=2  pubkey=9nFR...
[SIGNER] All tasks complete. SignerContext isolation verified.
```

---

## Production upgrade path

| Demo component | Production replacement |
|---|---|
| `LocalSolanaSigner` + `task_local!` | `rig_onchain_kit::signer::SignerContext` |
| `jupiter::simulate_swap` | `rig_onchain_kit::tools::JupiterSwap` |

Enable in `Cargo.toml` when published:
```toml
rig-onchain-kit = { version = "0.1", features = ["full"] }
```

---

## Tests (`tests/test_signer_context.rs`)

| Test | Asserts |
|---|---|
| `test_signer_context_isolation` | 2 concurrent tasks; independent signers; no error |
| `test_jupiter_dry_run_returns_simulated_sig` | `is_dry_run == true`, sig starts with `SIM_`, `output_amount > 0` |
