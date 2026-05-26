# API Reference

Complete public API surface of the `polar-bear-rig-hft` library crate
(`polar_bear_rig_hft::`). All items below are importable from the library
root or their respective submodules.

---

## `config`

### `Config`

```rust
#[derive(Debug, Clone)]
pub struct Config {
    pub anthropic_api_key: String,
    pub skip_llm:          bool,
    pub solana_rpc_url:    String,
    pub solana_private_key: String,
    pub dry_run:           bool,
}
```

```rust
/// Construct from process environment. Infallible - every variable has a safe default.
/// Sets skip_llm=true when ANTHROPIC_API_KEY is absent or SKIP_LLM=1.
pub fn from_env() -> Result<Self>

/// Returns true when a non-empty ANTHROPIC_API_KEY is available.
pub fn has_api_key(&self) -> bool
```

---

## `pev`

### Constants

```rust
/// Minimum verify score for a task to be considered passing.
pub const PASS_THRESHOLD: f64 = 0.80;

/// Maximum number of Execute → Verify retries per task.
pub const MAX_RETRIES: u32 = 2;
```

### `pev::run()`

```rust
/// Run the full PEV loop for a single trade request.
///
/// Returns a PEVResult containing all tasks, outputs, final verify score,
/// pass/fail status, feedback, and retry count.
pub async fn run(cfg: &Config, pair: &str, amount: f64) -> Result<PEVResult>
```

### `pev::plan`

```rust
/// Decompose a trade request into a Vec of TradeTask items.
/// Returns default_tasks_pub() when skip_llm=true (no network call).
pub async fn decompose(cfg: &Config, pair: &str, amount: f64) -> Result<Vec<TradeTask>>

/// Public alias for default_tasks(). Returns the canonical 4-task breakdown
/// without any LLM call. Used by integration tests and the stub path.
pub fn default_tasks_pub(pair: &str, amount: f64) -> Vec<TradeTask>
```

### `pev::execute`

```rust
/// Execute a single TradeTask using the Sonnet agent.
/// Returns a stub ExecuteOutput immediately when skip_llm=true.
pub async fn run_task(cfg: &Config, task: &TradeTask) -> Result<ExecuteOutput>
```

### `pev::verify`

```rust
/// Score an ExecuteOutput against a TradeTask's acceptance criteria.
/// Returns (0.90, "Stub verification…", true) when skip_llm=true.
/// Falls back to (0.85, "All criteria met", true) on JSON parse error.
///
/// Returns: (score: f64, feedback: String, passed: bool)
pub async fn score(
    cfg:    &Config,
    task:   &TradeTask,
    output: &ExecuteOutput,
) -> Result<(f64, String, bool)>
```

### `pev::types`

```rust
/// A single atomic trade operation produced by the Plan phase.
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct TradeTask {
    pub id:                  String,
    pub pair:                String,
    pub amount:              f64,
    pub action:              TradeAction,
    pub acceptance_criteria: Vec<String>,
}

/// The four atomic steps in a trade lifecycle.
/// Serialises to/from snake_case JSON strings.
#[derive(Debug, Clone, Serialize, Deserialize)]
#[serde(rename_all = "snake_case")]
pub enum TradeAction {
    AnalyseMarket,      // "analyse_market"
    SelectRoute,        // "select_route"
    ValidateSlippage,   // "validate_slippage"
    SimulateExecution,  // "simulate_execution"
}

/// Output produced by the Execute phase for one TradeTask.
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct ExecuteOutput {
    pub task_id:    String,
    pub result:     String,
    pub confidence: f64,         // 0.87 in live mode; 0.90 in stub
    pub reasoning:  String,
    pub tool_calls: Vec<String>,
}

/// Aggregated result returned by pev::run() after a full PEV loop.
#[derive(Debug, Clone)]
pub struct PEVResult {
    pub tasks:        Vec<TradeTask>,
    pub outputs:      Vec<ExecuteOutput>,
    pub verify_score: f64,   // score of the last task processed
    pub passed:       bool,  // true when verify_score >= PASS_THRESHOLD
    pub feedback:     String,
    pub retries:      u32,   // total retries across all tasks
}
```

---

## `sor`

### `sor::best_route()`

```rust
/// Query all three venues concurrently and return the lowest-cost Route.
/// Failed venue queries are silently skipped; fallback_route() is returned
/// if all queries fail.
///
/// Cost metric: price × (1 + fee_bps / 10_000)
pub async fn best_route(pair: &str, amount: f64) -> Result<Route>
```

Also available as `sor::router::best_route`.

### `sor::router::Route`

```rust
#[derive(Debug, Clone)]
pub struct Route {
    pub venue:            String,   // "Raydium", "Orca", "Serum", or "Raydium-fallback"
    pub effective_price:  f64,
    pub fee_bps:          u16,
    pub price_impact_pct: f64,
    pub latency_ms:       u128,     // 0 in stubs; set by best_route()
}
```

---

## `onchain`

### `onchain::execute_swap()`

```rust
/// Execute or simulate a Jupiter swap for the given route.
/// Wraps simulate_swap() inside a with_signer() scope.
pub async fn execute_swap(cfg: &Config, route: &Route, live: bool) -> Result<SwapResult>
```

### `onchain::demo_signer()`

```rust
/// Demonstrate SignerContext task-local isolation across 3 concurrent tasks.
pub async fn demo_signer(cfg: &Config) -> Result<()>
```

### `onchain::signer`

```rust
/// Keypair wrapper constructed from process environment.
pub struct LocalSolanaSigner { /* private */ }

impl LocalSolanaSigner {
    /// Construct from env. Generates a random keypair in the demo.
    pub fn from_env() -> Self

    /// Return the on-chain address of the wrapped keypair.
    pub fn pubkey(&self) -> Pubkey
}

/// Execute async closure f with signer installed as the task-local signer.
/// CURRENT_SIGNER is scoped to exactly the current Tokio task.
pub async fn with_signer<F, Fut, T>(signer: LocalSolanaSigner, f: F) -> Result<T>
where
    F:   FnOnce() -> Fut,
    Fut: Future<Output = Result<T>>,
```

### `onchain::jupiter`

```rust
/// Simulate (or attempt live) a Jupiter swap for the given route and amount.
/// In dry_run=true mode: no RPC call; returns SwapResult with SIM_ signature.
/// In dry_run=false mode: returns Err (live wiring not yet implemented).
pub async fn simulate_swap(route: &Route, amount: f64, dry_run: bool) -> Result<SwapResult>

#[derive(Debug, Clone)]
pub struct SwapResult {
    pub simulated_sig: String,   // "SIM_<16-hex>" in dry-run
    pub input_amount:  f64,
    pub output_amount: f64,
    pub fee_paid:      f64,
    pub is_dry_run:    bool,
}
```

---

## `avm`

### `avm::run_benchmark()`

```rust
/// Run the 10 000-iteration AVM vs EVM micro-benchmark.
/// Logs ns/op for each engine and the speedup factor.
/// Currently infallible; returns Ok(()).
pub fn run_benchmark() -> anyhow::Result<()>
```

### `avm::audit_log()`

```rust
/// Emit a full Reactor GUI audit log for one completed swap execution.
/// Logs STATE BEFORE / EXECUTION / STATE AFTER at INFO level.
/// Currently infallible; returns Ok(()).
pub fn audit_log(route: &Route, swap: &SwapResult) -> anyhow::Result<()>
```

---

## Model Identifiers

| Constant (informal) | Identifier used in code | Phase |
|---|---|---|
| Haiku | `"claude-haiku-4-5"` | Plan, Verify |
| Sonnet | `"claude-sonnet-4-6"` | Execute |

These strings are passed directly to `client.agent("…")` via rig-core. Update them in
`src/pev/plan.rs`, `src/pev/execute.rs`, and `src/pev/verify.rs` to switch models.

---

## Error Handling Convention

All public async functions return `anyhow::Result<T>`. Errors are propagated with `?`.
No `unwrap()` appears in library code. Functions that are currently infallible still
return `Result` for forward-compatibility (e.g. `run_benchmark`, `audit_log`).
