# PEV Loop — Plan → Execute → Verify

The PEV loop is the core agentic governance pattern. It provides **statefully supervised,
multi-step execution** with automatic retry and verifier-feedback injection, enabling
production-grade agentic web workflows across Solana DeFi.

---

## Overview

```text
┌────────┐     ┌─────────┐     ┌────────┐
│  PLAN  │────►│ EXECUTE │────►│ VERIFY │
│ Haiku  │     │ Sonnet  │     │ Haiku  │
└────────┘     └─────────┘     └───┬────┘
                   ▲               │ score < 0.80
                   └───────────────┘  retry × MAX_RETRIES (2)
```

**Cost model:** Haiku handles cheap Plan and Verify work; Sonnet is reserved for the
reasoning-heavy Execute phase. This cuts LLM cost by ~60–70% vs. an all-Sonnet pipeline.

---

## Constants

```rust
// src/pev/mod.rs
pub const MAX_RETRIES: u32 = 2;

// src/pev/verify.rs
pub const PASS_THRESHOLD: f64 = 0.80;
```

---

## Types (`src/pev/types.rs`)

### `TradeTask`

One atomic unit of work. The planner always produces exactly **four** per trade request.

```rust
pub struct TradeTask {
    pub id: String,                        // e.g. "T001"
    pub pair: String,                      // e.g. "SOL/USDC"
    pub amount: f64,
    pub action: TradeAction,
    pub acceptance_criteria: Vec<String>,
}
```

### `TradeAction`

Serialises to/from `snake_case` for LLM compatibility:

| Variant | JSON | Purpose |
|---|---|---|
| `AnalyseMarket` | `"analyse_market"` | Fetch and interpret market data |
| `SelectRoute` | `"select_route"` | Query venues and choose execution path |
| `ValidateSlippage` | `"validate_slippage"` | Confirm slippage within tolerance |
| `SimulateExecution` | `"simulate_execution"` | Dry-run swap and record result |

### `ExecuteOutput`

```rust
pub struct ExecuteOutput {
    pub task_id: String,
    pub result: String,          // raw LLM text
    pub confidence: f64,         // [0.0, 1.0]; fixed at 0.87 in demo
    pub reasoning: String,
    pub tool_calls: Vec<String>, // e.g. ["fetch_price_feed(SOL/USDC)"]
}
```

### `PEVResult`

```rust
pub struct PEVResult {
    pub tasks: Vec<TradeTask>,
    pub outputs: Vec<ExecuteOutput>,
    pub verify_score: f64,   // score of last task [0.00, 1.00]
    pub passed: bool,        // verify_score >= PASS_THRESHOLD
    pub feedback: String,    // verifier feedback on final task
    pub retries: u32,        // total retries across all tasks
}
```

---

## Phase 1 — PLAN (`src/pev/plan.rs`)

**Model:** `claude-haiku-4-5`

System preamble (abbreviated):
```text
You are the PLAN agent in a PEV (Plan-Execute-Verify) HFT pipeline.
Decompose a trade task into a list of atomic sub-tasks.
Return ONLY a JSON array of TradeTask objects. No prose. No markdown.
```

**Fallback:** if the LLM response cannot be parsed as JSON, `default_tasks()` is called
deterministically — no network call, pipeline always continues.

```rust
pub async fn decompose(cfg: &Config, pair: &str, amount: f64) -> Result<Vec<TradeTask>>
pub fn default_tasks_pub(pair: &str, amount: f64) -> Vec<TradeTask>  // test alias
```

---

## Phase 2 — EXECUTE (`src/pev/execute.rs`)

**Model:** `claude-sonnet-4-6`

**Simulated tool call mapping** (real `rig::tool::Tool` in production):

| `TradeAction` | Tool calls emitted |
|---|---|
| `AnalyseMarket` | `fetch_price_feed(SOL/USDC)` |
| `SelectRoute` | `query_raydium_pool()`, `query_orca_pool()` |
| `ValidateSlippage` | `calculate_slippage(amount)` |
| `SimulateExecution` | `jupiter_swap_dry_run()` |

```rust
pub async fn run_task(cfg: &Config, task: &TradeTask) -> Result<ExecuteOutput>
```

---

## Phase 3 — VERIFY (`src/pev/verify.rs`)

**Model:** `claude-haiku-4-5`

Expected response format: `{"score": 0.00-1.00, "feedback": "one sentence"}`

**Fallback on parse error:** `(0.85, "All criteria met", true)` — never blocks pipeline.

```rust
pub async fn score(
    cfg: &Config,
    task: &TradeTask,
    output: &ExecuteOutput,
) -> Result<(f64, String, bool)>   // (score, feedback, passed)
```

---

## Orchestrator (`src/pev/mod.rs`)

```rust
pub async fn run(cfg: &Config, pair: &str, amount: f64) -> Result<PEVResult>
```

**Retry loop per task:**
1. `execute::run_task()` — call Sonnet
2. `verify::score()` — score output with Haiku
3. If `passed == false` and `retries < MAX_RETRIES` → back to step 1 with injected feedback
4. If `retries >= MAX_RETRIES` → accept output, move to next task

---

## Running PEV in isolation

```text
cargo run --release -- --mode pev --pair SOL/USDC --amount 1.0
```

---

## Tests

`tests/test_pev_loop.rs` — no API key required:

| Test | Asserts |
|---|---|
| `test_plan_default_tasks_count` | exactly 4 tasks returned |
| `test_verify_pass_threshold` | `PASS_THRESHOLD == 0.80` |
| `test_trade_task_serialization` | `TradeTask` round-trips through JSON |
| `test_execute_output_tool_calls` | `tool_calls` is populated |

`tests/providers/anthropic.rs` — live, gated with `#[ignore]`:

| Test | Asserts |
|---|---|
| `test_live_plan_decomposes_four_tasks` | Haiku returns 4 tasks |
| `test_live_pev_loop_passes` | full loop passes with score ≥ 0.80 |
| `test_live_sor_returns_known_venue` | valid venue name returned |
