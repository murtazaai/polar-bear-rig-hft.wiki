# Development Guide

---

## Adding a real venue adapter (SOR)

### 1. Add the SDK dependency

```toml
# Cargo.toml
raydium-sdk = { git = "https://github.com/raydium-io/raydium-sdk" }
```

### 2. Implement in the adapter file

```rust
// src/sor/raydium.rs
use anyhow::Result;
use crate::sor::router::Route;

pub async fn query_raydium(pair: &str, amount: f64) -> Result<Route> {
    let pool = raydium_sdk::get_pool(pair).await?;
    Ok(Route {
        venue: "Raydium".into(),
        effective_price: pool.price(),
        fee_bps: pool.fee_bps(),
        price_impact_pct: pool.price_impact(amount),
        latency_ms: 0,
    })
}
```

### 3. Update `router.rs` and `sor/mod.rs`

Remove the stub `query_raydium` from `router.rs`, import the real one, and re-export:

```rust
// src/sor/router.rs
use crate::sor::raydium::query_raydium;

// src/sor/mod.rs
pub use raydium::query_raydium;
```

---

## Switching to live on-chain execution

### Load the real keypair

```rust
// src/onchain/signer.rs - from_env()
let key = std::env::var("SOLANA_PRIVATE_KEY")
    .expect("SOLANA_PRIVATE_KEY must be set for live mode");
let keypair = Keypair::from_base58_string(&key);
```

### Wire up `rig-onchain-kit`

```toml
# Cargo.toml (uncomment when published)
rig-onchain-kit = { version = "0.1", features = ["full"] }
```

```rust
// src/onchain/jupiter.rs - live execution
pub async fn execute_live_swap(route: &Route, amount: f64) -> Result<SwapResult> {
    let agent = rig_onchain_kit::create_solana_agent()?;
    let response = agent
        .prompt(&format!("Swap {} SOL to USDC on {}", amount, route.venue))
        .await?;
    // parse response into SwapResult
}
```

---

## Adding real tool calls to Execute phase

```rust
// src/pev/execute.rs
use rig::tool::Tool;
use schemars::JsonSchema;
use serde::Deserialize;

#[derive(Deserialize, JsonSchema)]
struct FetchPriceFeedArgs { pair: String }

struct FetchPriceFeedTool;

impl Tool for FetchPriceFeedTool {
    const NAME: &'static str = "fetch_price_feed";
    type Args = FetchPriceFeedArgs;
    type Output = String;

    async fn call(&self, args: FetchPriceFeedArgs) -> Result<String, rig::tool::ToolError> {
        // real price feed call here
        Ok(format!("Price for {}: $143.52", args.pair))
    }
}

// Register with the agent builder:
let executor = client
    .agent("claude-sonnet-4-6")
    .preamble(EXECUTE_PREAMBLE)
    .tool(FetchPriceFeedTool)
    .build();
```

---

## Writing offline unit tests (no API key)

Use `offline_config()` to force stub mode regardless of the environment:

```rust
fn offline_config() -> Config {
    let mut cfg = Config::from_env().expect("Config::from_env must not fail");
    cfg.skip_llm = true;
    cfg
}

#[tokio::test]
async fn test_something_offline() {
    let cfg = offline_config();
    let result = pev::run(&cfg, "SOL/USDC", 1.0).await.unwrap();
    assert!(result.passed);
}
```

---

## Writing live integration tests

Mark tests that require an API key with `#[ignore]`:

```rust
#[tokio::test]
#[ignore = "requires ANTHROPIC_API_KEY"]
async fn test_live_something() {
    dotenvy::dotenv().ok();
    let cfg = Config::from_env().unwrap();
    assert!(cfg.has_api_key(), "ANTHROPIC_API_KEY must be set");
    // ...
}
```

Run them explicitly:
```text
cargo test -- --ignored
```

Or with the environment variable:
```text
ANTHROPIC_API_KEY=sk-ant-... cargo test --test providers -- --ignored --test-threads=1
```

---

## Code style

- **Edition:** Rust 2024
- **Max line width:** 100 chars (`rustfmt.toml`)
- **Imports:** group as `std` → external → crate; crate-granularity grouping
- **rig-core 0.36+:** `CompletionClient` is required; `ProviderClient` is documented as
  required (Fix 18) but currently commented out. If a rig-core upgrade causes
  `E0599: no method named 'agent'`, uncomment `client::ProviderClient` in all three PEV files.
- **Doc comments:**
  - `//!` for module-level inner docs
  - `///` for item-level outer docs
  - Never `///` or `/** */` on macro invocation sites (triggers `unused_doc_comments`)
  - Shell examples in ` ```text ` fences, not ` ```bash `
  - Rust examples that cannot compile standalone use ` ```rust,no_run ` or ` ```rust,ignore `
- **Error handling:** `anyhow::Result` throughout; propagate with `?`; no `unwrap` in library code

---

## Production deployment checklist

- [ ] Replace `Keypair::new()` placeholder with `Keypair::from_base58_string(&key)`
- [ ] Load `SOLANA_PRIVATE_KEY` from a secrets manager (AWS Secrets Manager, Vault)
- [ ] Switch `SOLANA_RPC_URL` to mainnet-beta
- [ ] Set `DRY_RUN=false`
- [ ] Replace stub venue adapters with real SDK calls
- [ ] Implement `onchain/balance.rs` for pre/post swap balance verification
- [ ] Wire up `rig-onchain-kit` when published to crates.io
- [ ] Replace `reactor::emit_audit_log` tracing calls with a persistent audit store
- [ ] Set `max_tokens` in all rig-core agent builders (required by Anthropic API)
- [ ] Add rate-limiting and circuit-breakers around LLM calls
- [ ] Enable live CI jobs with rotated API key secrets
- [ ] Remove `--skip-llm` / `SKIP_LLM` guards; require `ANTHROPIC_API_KEY` in production

---

## Roadmap - known stubs

| Component | Status | Next step |
|---|---|---|
| `src/sor/raydium.rs` | Stub | Add Raydium CLMM SDK |
| `src/sor/orca.rs` | Stub | Add Orca Whirlpool SDK |
| `src/sor/serum.rs` | Stub | Add OpenBook SDK |
| `src/onchain/balance.rs` | Stub | Implement `sol_balance`, `token_balance` |
| `src/onchain/types.rs` | Stub | Define `Lamports`, `TokenAmount`, `TxStatus` |
| Jupiter live mode | Returns `Err` | Wire up `rig-onchain-kit` |
| `LocalSolanaSigner` key loading | Random keypair | `Keypair::from_base58_string` |
| Reactor audit store | `tracing` only | Write to Postgres time-series |
| PEV tool calls | Simulated strings | Real `rig::tool::Tool` implementations |
