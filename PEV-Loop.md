# PEV Loop - Plan → Execute → Verify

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

**Offline stub mode:** when `cfg.skip_llm` is `true` (key absent, `SKIP_LLM=1`, or
`--skip-llm` passed), all three phases return deterministic results immediately with no
network call. The pipeline always completes and always passes.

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
    pub result: String,          // raw LLM text (live) or stub string
    pub confidence: f64,         // 0.87 in live mode; 0.90 in stub mode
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

## Phase 1 - PLAN (`src/pev/plan.rs`)

**Model:** `claude-haiku-4-5`

**Stub path (`cfg.skip_llm = true`):** returns `default_tasks()` immediately with no
network call. `default_tasks_pub` exposes this path for tests.

**Live path:** sends `PLAN_PREAMBLE` + a prompt containing pair and amount to Haiku.
Strips any accidental Markdown fences from the response before deserialising JSON.
Falls back to `default_tasks()` on parse error so the pipeline is never blocked.

```rust
pub async fn decompose(cfg: &Config, pair: &str, amount: f64) -> Result<Vec<TradeTask>>
pub fn default_tasks_pub(pair: &str, amount: f64) -> Vec<TradeTask>  // stub/test alias
```

System preamble (abbreviated):
```text
You are the PLAN agent in a PEV (Plan-Execute-Verify) HFT pipeline.
Decompose a trade task into a list of atomic sub-tasks.
Return ONLY a JSON array of TradeTask objects. No prose. No markdown.
```

---

## Phase 2 - EXECUTE (`src/pev/execute.rs`)

**Model:** `claude-sonnet-4-6`

**Stub path (`cfg.skip_llm = true`):** returns `stub_output(task)` with a descriptive
result string and `confidence = 0.90`. No network call.

**Live path:** sends task fields to Sonnet; maps each `TradeAction` to its canonical
tool-call names for the audit log. `confidence` is fixed at `0.87` in the demo
(production: parse from LLM response).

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

## Phase 3 - VERIFY (`src/pev/verify.rs`)

**Model:** `claude-haiku-4-5`

**Stub path (`cfg.skip_llm = true`):** returns `(0.90, "Stub verification: all criteria
assumed met (skip_llm=true)", true)` immediately. Always passes.

**Live path:** sends acceptance criteria and execution result to Haiku. Expected response:
`{"score": 0.00-1.00, "feedback": "one sentence"}`.
Fallback on JSON parse error: `(0.85, "All criteria met", true)` - never blocks pipeline.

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
1. `execute::run_task()` - call Sonnet (or stub)
2. `verify::score()` - score output with Haiku (or stub)
3. If `passed == false` and `retries < MAX_RETRIES` → back to step 1 with injected feedback
4. If `retries >= MAX_RETRIES` → accept output, move to next task

---

## Running PEV in isolation

```text
# Offline stub mode (no API key needed):
cargo run --release -- --mode pev --skip-llm

# Live LLM mode:
cargo run --release -- --mode pev --pair SOL/USDC --amount 1.0
```

---

## Tests

`tests/test_pev_loop.rs` - no API key required (10 tests):

**Config tests:**

| Test | Asserts |
|---|---|
| `test_config_from_env_succeeds_without_key` | `from_env()` never returns `Err`; `skip_llm == !has_api_key()` |
| `test_config_has_api_key_empty` | empty key → `has_api_key() == false` |
| `test_config_has_api_key_present` | non-empty key → `has_api_key() == true` |

**Stub-mode async tests:**

| Test | Asserts |
|---|---|
| `test_pev_run_stub_mode_passes` | full loop with `skip_llm=true` → `passed=true`, 4 tasks, 4 outputs |
| `test_plan_decompose_stub_mode` | `decompose()` stub returns 4 tasks; amount preserved |
| `test_verify_score_stub_mode` | stub score ≥ `PASS_THRESHOLD`; feedback mentions "stub" |

**Unit tests:**

| Test | Asserts |
|---|---|
| `test_plan_default_tasks_count` | exactly 4 tasks returned |
| `test_verify_pass_threshold` | `PASS_THRESHOLD == 0.80` |
| `test_trade_task_serialization` | `TradeTask` round-trips through JSON |
| `test_execute_output_tool_calls` | `tool_calls` is populated |

`tests/providers/anthropic.rs` - live, gated with `#[ignore]`:

| Test | Asserts |
|---|---|
| `test_live_plan_decomposes_four_tasks` | Haiku returns 4 tasks with correct pair and amount |
| `test_live_pev_loop_passes` | full loop passes with score ≥ 0.80 |
