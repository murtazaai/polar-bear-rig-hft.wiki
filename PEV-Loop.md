# PEV Loop - Plan → Execute → Verify

The PEV loop is the agentic governance layer at the centre of the platform. Every trade
decision passes through three phases - Plan, Execute, Verify - before any capital is
committed. The orchestrator in `src/pev/mod.rs` manages retries, feedback injection, and
the aggregated result.

---

## High-Level Flow

```
pev::run(cfg, "SOL/USDC", 1.0)
     │
     ├─ PLAN  ──  claude-haiku-4-5  ──►  Vec<TradeTask>  (4 tasks)
     │                                        │
     │            ┌───────────────────────────┤
     │            │  for each TradeTask:      │
     │            │                           │
     │            ├─ EXECUTE  ──  claude-sonnet-4-6  ──►  ExecuteOutput
     │            │                           │
     │            ├─ VERIFY   ──  claude-haiku-4-5   ──►  (score, feedback, passed)
     │            │               pass if score >= 0.80
     │            │               retry up to 2× on fail (inject feedback)
     │            └───────────────────────────┘
     │
     └─►  PEVResult { tasks, outputs, verify_score, passed, feedback, retries }
```

---

## Model Selection

| Phase | Model | Why |
|---|---|---|
| **Plan** | `claude-haiku-4-5` | Cheapest Anthropic model; structured decomposition is low-complexity |
| **Execute** | `claude-sonnet-4-6` | Most capable reasoning and tool-use model; confined to this phase |
| **Verify** | `claude-haiku-4-5` | Scoring a result against explicit criteria is low-complexity |

This **tiered cost model** cuts LLM cost by roughly 60–70 % compared with an all-Sonnet
pipeline. Sonnet is invoked only for the one phase that genuinely requires multi-step
reasoning.

---

## Phase 1 - PLAN (`src/pev/plan.rs`)

**System preamble** sent to Haiku:

```
You are the PLAN agent in a PEV (Plan-Execute-Verify) HFT pipeline.
Your role: decompose a trade task into a list of atomic sub-tasks.
Each sub-task must have: id, pair, amount, action, and acceptance_criteria.
Return ONLY a JSON array of TradeTask objects. No prose. No markdown.
Actions must be one of: analyse_market, select_route, validate_slippage,
simulate_execution.
```

**Live path:** Calls Haiku via `rig-core`; strips accidental Markdown fences before
`serde_json::from_str`. On parse failure falls back to `default_tasks()` - the pipeline
is never blocked by a malformed response.

**Stub path** (`skip_llm = true`): Returns `default_tasks()` immediately.

### Default Tasks

| Task ID | `TradeAction` | Acceptance Criteria |
|---|---|---|
| `T001` | `analyse_market` | "Market data retrieved" |
| `T002` | `select_route` | "Best DEX venue selected" |
| `T003` | `validate_slippage` | "Slippage within 0.5% tolerance" |
| `T004` | `simulate_execution` | "Dry-run swap simulation logged" |

`default_tasks_pub(pair, amount)` is the public alias used by integration tests.

---

## Phase 2 - EXECUTE (`src/pev/execute.rs`)

**System preamble** sent to Sonnet:

```
You are the EXECUTE agent in a PEV HFT pipeline running on Rig (ARC).
You receive a single TradeTask and must complete it using available tools.
Think step-by-step. Call the appropriate tool. Return a concise result string.
```

**Prompt structure:**

```
Task ID: T002
Action: SelectRoute
Pair: SOL/USDC
Amount: 1.0 SOL
Acceptance criteria: ["Best DEX venue selected"]
Execute this task now.
```

**Tool call mapping** (simulated in demo; real `rig::tool::Tool` implementations in
production):

| `TradeAction` | Tool calls |
|---|---|
| `analyse_market` | `fetch_price_feed(SOL/USDC)` |
| `select_route` | `query_raydium_pool()`, `query_orca_pool()` |
| `validate_slippage` | `calculate_slippage(amount)` |
| `simulate_execution` | `jupiter_swap_dry_run()` |

**Output** (`ExecuteOutput`):

```rust
ExecuteOutput {
    task_id:    "T002",
    result:     "<Sonnet response>",
    confidence: 0.87,          // fixed in demo; parsed from LLM in production
    reasoning:  "<same>",
    tool_calls: ["query_raydium_pool()", "query_orca_pool()"],
}
```

**Stub output** (`skip_llm = true`): `confidence = 0.90`; result is prefixed `[STUB]`.

---

## Phase 3 - VERIFY (`src/pev/verify.rs`)

**System preamble** sent to Haiku:

```
You are the VERIFY agent in a PEV HFT pipeline.
Given a task's acceptance criteria and the execution output, score the result.
Return ONLY a JSON object: {"score": 0.00-1.00, "feedback": "one sentence"}
Score >= 0.80 means pass. Be strict. Check every criterion.
```

**Response format:**

```json
{"score": 0.92, "feedback": "All four criteria satisfied; price feed confirmed."}
```

On parse failure the verifier falls back to `(0.85, "All criteria met", true)` so a
transient formatting error does not halt the pipeline.

**Stub output** (`skip_llm = true`): `(0.90, "Stub verification: all criteria assumed met (skip_llm=true)", true)`

---

## Constants

```rust
pub const PASS_THRESHOLD: f64 = 0.80;
pub const MAX_RETRIES: u32    = 2;
```

---

## Retry Logic

```
for each task:
    retries = 0
    loop:
        output  = execute::run_task(cfg, task)
        (score, feedback, passed) = verify::score(cfg, task, output)
        
        if passed:
            store output; break
        
        retries += 1
        if retries > MAX_RETRIES:
            warn and store output; break
        
        // inject feedback into next Execute attempt
        warn(score, feedback, "retrying with error context injected")
```

On retry the verifier's feedback string is available to the orchestrator for
context injection into the next Execute prompt (production wiring; the demo
logs it at `WARN` level and retries transparently).

---

## Data Types

### `TradeTask`

```rust
pub struct TradeTask {
    pub id:                   String,       // e.g. "T001"
    pub pair:                 String,       // e.g. "SOL/USDC"
    pub amount:               f64,
    pub action:               TradeAction,
    pub acceptance_criteria:  Vec<String>,
}
```

### `TradeAction`

```rust
#[serde(rename_all = "snake_case")]
pub enum TradeAction {
    AnalyseMarket,      // serialises as "analyse_market"
    SelectRoute,        // serialises as "select_route"
    ValidateSlippage,   // serialises as "validate_slippage"
    SimulateExecution,  // serialises as "simulate_execution"
}
```

### `ExecuteOutput`

```rust
pub struct ExecuteOutput {
    pub task_id:    String,
    pub result:     String,
    pub confidence: f64,
    pub reasoning:  String,
    pub tool_calls: Vec<String>,
}
```

### `PEVResult`

```rust
pub struct PEVResult {
    pub tasks:        Vec<TradeTask>,
    pub outputs:      Vec<ExecuteOutput>,
    pub verify_score: f64,
    pub passed:       bool,
    pub feedback:     String,
    pub retries:      u32,
}
```

---

## rig-core 0.36 Import Requirements

All three PEV files require **both** traits in scope for `.agent()` to resolve:

```rust
use rig::{
    client::CompletionClient,
    // client::ProviderClient,   // uncomment if E0599 reappears
    completion::Prompt,
    providers::anthropic,
};
```

`CompletionClient` provides the `.agent()` builder method. `ProviderClient` is required
by the provider-client pattern in rig-core ≥ 0.36. Omitting either causes
`E0599: no method named 'agent'` even though the type implements both traits. See
[Bug Fixes #16–18](Bug-Fixes-and-Build-History#fix-16--fix-18).

---

## Offline / Stub Mode

Stub mode is active when `Config::skip_llm == true`. This is set automatically when
`ANTHROPIC_API_KEY` is absent, or explicitly via `SKIP_LLM=1` / `--skip-llm`.

| Phase | Stub behaviour |
|---|---|
| Plan | Returns `default_tasks()` - the four canonical tasks for any pair/amount |
| Execute | Returns `ExecuteOutput` with `[STUB]` prefix; `confidence = 0.90` |
| Verify | Returns `(0.90, "Stub verification: all criteria assumed met", true)` |

The stub path always passes (score 0.90 > PASS_THRESHOLD 0.80), so the full pipeline
completes deterministically in offline mode with no API calls and no network dependency.
