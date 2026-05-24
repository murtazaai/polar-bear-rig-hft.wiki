# API Reference

All public types, functions, and constants exported by the `polar_bear_rig_hft` library.

---

## `config`

```rust
#[derive(Debug, Clone)]
pub struct Config {
    pub anthropic_api_key: String,
    /// true when ANTHROPIC_API_KEY is absent, SKIP_LLM=1, or --skip-llm is passed.
    /// Gates all three PEV phases onto their offline stub path.
    pub skip_llm: bool,
    pub solana_rpc_url: String,
    pub solana_private_key: String,
    pub dry_run: bool,
}

impl Config {
    /// Infallible - every variable has a safe default.
    /// Sets skip_llm=true when ANTHROPIC_API_KEY is absent or SKIP_LLM=1.
    pub fn from_env() -> Result<Self>

    /// Returns true when anthropic_api_key is non-empty.
    pub fn has_api_key(&self) -> bool
}
```

---

## `pev`

```rust
pub const MAX_RETRIES: u32 = 2;
pub async fn run(cfg: &Config, pair: &str, amount: f64) -> Result<PEVResult>
```

### `pev::types`

```rust
// Derives: Debug, Clone, Serialize, Deserialize
pub struct TradeTask {
    pub id: String,
    pub pair: String,
    pub amount: f64,
    pub action: TradeAction,
    pub acceptance_criteria: Vec<String>,
}

// Derives: Debug, Clone, Serialize, Deserialize
// serde rename_all = "snake_case"
pub enum TradeAction {
    AnalyseMarket,      // "analyse_market"
    SelectRoute,        // "select_route"
    ValidateSlippage,   // "validate_slippage"
    SimulateExecution,  // "simulate_execution"
}

// Derives: Debug, Clone, Serialize, Deserialize
pub struct ExecuteOutput {
    pub task_id: String,
    pub result: String,
    pub confidence: f64,  // 0.87 (live) or 0.90 (stub)
    pub reasoning: String,
    pub tool_calls: Vec<String>,
}

// Derives: Debug, Clone
pub struct PEVResult {
    pub tasks: Vec<TradeTask>,
    pub outputs: Vec<ExecuteOutput>,
    pub verify_score: f64,
    pub passed: bool,
    pub feedback: String,
    pub retries: u32,
}
```

### `pev::plan`

```rust
pub async fn decompose(cfg: &Config, pair: &str, amount: f64) -> Result<Vec<TradeTask>>
pub fn default_tasks_pub(pair: &str, amount: f64) -> Vec<TradeTask>
```

### `pev::execute`

```rust
pub async fn run_task(cfg: &Config, task: &TradeTask) -> Result<ExecuteOutput>
```

### `pev::verify`

```rust
pub const PASS_THRESHOLD: f64 = 0.80;

pub async fn score(
    cfg: &Config,
    task: &TradeTask,
    output: &ExecuteOutput,
) -> Result<(f64, String, bool)>  // (score, feedback, passed)
```

---

## `sor`

```rust
pub use router::best_route;
pub async fn best_route(pair: &str, amount: f64) -> Result<Route>
```

### `sor::router`

```rust
// Derives: Debug, Clone
pub struct Route {
    pub venue: String,
    pub effective_price: f64,
    pub fee_bps: u16,
    pub price_impact_pct: f64,
    pub latency_ms: u128,
}

pub async fn best_route(pair: &str, amount: f64) -> Result<Route>
```

---

## `onchain`

```rust
pub async fn execute_swap(cfg: &Config, route: &Route, live: bool) -> Result<SwapResult>
pub async fn demo_signer(cfg: &Config) -> Result<()>
```

### `onchain::signer`

```rust
pub struct LocalSolanaSigner { /* keypair: Keypair */ }

impl LocalSolanaSigner {
    pub fn from_env() -> Self
    pub fn pubkey(&self) -> Pubkey
}

pub async fn with_signer<F, Fut, T>(signer: LocalSolanaSigner, f: F) -> Result<T>
where
    F: FnOnce() -> Fut,
    Fut: std::future::Future<Output = Result<T>>,

pub async fn demo_signer(_cfg: &Config) -> Result<()>
```

### `onchain::jupiter`

```rust
// Derives: Debug, Clone
pub struct SwapResult {
    pub simulated_sig: String,
    pub input_amount: f64,
    pub output_amount: f64,
    pub fee_paid: f64,
    pub is_dry_run: bool,
}

pub async fn simulate_swap(route: &Route, amount: f64, dry_run: bool) -> Result<SwapResult>
```

---

## `avm`

```rust
pub fn run_benchmark() -> Result<()>
pub fn audit_log(route: &Route, swap: &SwapResult) -> Result<()>
```

### `avm::benchmark`

```rust
pub fn run() -> anyhow::Result<()>
```

### `avm::reactor`

```rust
pub fn emit_audit_log(route: &Route, swap: &SwapResult) -> anyhow::Result<()>
```

---

## rig-core 0.36+ client pattern (Fixes 15–18)

All three PEV files use this import form:

```rust
use rig::{
    client::CompletionClient,
    // client::ProviderClient,   // documented as required; commented out - CompletionClient
    //                           // alone is sufficient in the currently resolved rig-core version
    completion::Prompt,
    providers::anthropic,
};

// Fix 15: Client::new() is fallible in 0.36+ - use ? not Arc::new()
let client = anthropic::Client::new(&cfg.anthropic_api_key)?;

// CompletionClient provides .agent()
let agent = client.agent("claude-haiku-4-5").preamble(PREAMBLE).build();
```

> **Note on `ProviderClient`:** Fix 18 established that both `CompletionClient` and
> `ProviderClient` must be imported. In the current codebase `ProviderClient` is left as a
> commented-out reminder because `CompletionClient` alone resolves `.agent()` in the
> currently resolved rig-core version. If a future rig-core upgrade reintroduces the
> `E0599` error, uncomment `client::ProviderClient` in all three PEV files.
