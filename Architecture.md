# Architecture

## Crate structure

`polar-bear-rig-hft` compiles as **both a library and a binary** from the same source tree.
The library (`src/lib.rs`) re-exports all five top-level modules so integration tests and
downstream consumers can import with the `polar_bear_rig_hft::` prefix. The binary
(`src/main.rs`) re-uses those library modules rather than redeclaring them.

```text
polar-bear-rig-hft/
├── Cargo.toml              Rust 2024; MSRV 1.93.1; all deps; [lints] table
├── rustfmt.toml            100-col, 2024 edition, crate-level import grouping
├── .clippy.toml            MSRV 1.93.1, cognitive-complexity 30
├── .env.example            ANTHROPIC_API_KEY, SOLANA_RPC_URL, DRY_RUN (all optional)
│
├── src/
│   ├── lib.rs              library root: re-exports avm, config, onchain, pev, sor
│   ├── main.rs             binary CLI (clap); --skip-llm flag
│   ├── config.rs           Config::from_env(); skip_llm field; has_api_key()
│   │
│   ├── pev/
│   │   ├── mod.rs          orchestrator: pev::run(), MAX_RETRIES = 2
│   │   ├── types.rs        TradeTask, TradeAction, ExecuteOutput, PEVResult
│   │   ├── plan.rs         Haiku decomposition → Vec<TradeTask>; stub path
│   │   ├── execute.rs      Sonnet execution → ExecuteOutput; stub path
│   │   └── verify.rs       Haiku scoring → (score, feedback, passed); stub path
│   │
│   ├── sor/
│   │   ├── mod.rs          pub use router::best_route
│   │   ├── router.rs       concurrent queries; cost-adjusted ranking; Route struct
│   │   ├── raydium.rs      stub - Raydium CLMM SDK adapter
│   │   ├── orca.rs         stub - Orca Whirlpool adapter
│   │   └── serum.rs        stub - OpenBook CLOB adapter
│   │
│   ├── onchain/
│   │   ├── mod.rs          execute_swap(), demo_signer()
│   │   ├── signer.rs       LocalSolanaSigner; with_signer(); tokio::task_local!
│   │   ├── jupiter.rs      simulate_swap(); SwapResult
│   │   ├── balance.rs      stub - sol_balance, token_balance
│   │   └── types.rs        stub - Lamports, TokenAmount, TxStatus
│   │
│   └── avm/
│       ├── mod.rs          run_benchmark(), audit_log()
│       ├── benchmark.rs    AVM JIT vs EVM (10 000 iterations)
│       └── reactor.rs      Reactor GUI audit log
│
├── examples/
│   ├── sor_demo.rs         SOR result table (no API key needed)
│   ├── signer_demo.rs      SignerContext isolation demo (no API key needed)
│   ├── avm_demo.rs         AVM benchmark (run with --release)
│   └── jupiter_dry_run.rs  Jupiter swap + Reactor audit log (no API key needed)
│
└── tests/
    ├── test_pev_loop.rs        Config tests, PEV stub-mode tests, unit tests
    ├── test_sor.rs             best_route, cost ordering, latency
    ├── test_signer_context.rs  SignerContext isolation, Jupiter dry-run
    ├── test_avm_benchmark.rs   benchmark smoke test
    └── providers/
        └── anthropic.rs        live tests - gated with #[ignore]
```

---

## Module dependency graph

```text
main.rs  ──uses──►  pev, sor, onchain, avm, config

pev::mod      ──►  plan, execute, verify
plan          ──►  config (skip_llm gate), rig-core/anthropic (live path only)
execute       ──►  config (skip_llm gate), rig-core/anthropic (live path only)
verify        ──►  config (skip_llm gate), rig-core/anthropic (live path only)

sor::mod      ──►  router  ──►  tokio::join!, tracing

onchain::mod  ──►  signer  ──►  solana-sdk, tokio::task_local!
              ──►  jupiter ──►  sor::router::Route, rand

avm::mod      ──►  benchmark  ──►  std::time, tracing
              ──►  reactor    ──►  onchain::jupiter::SwapResult, sor::router::Route
```

---

## Full data-flow

```text
cargo run -- --mode full --pair SOL/USDC --amount 1.0

Step 1: Config::from_env()
        reads ANTHROPIC_API_KEY (optional), SKIP_LLM, SOLANA_RPC_URL, DRY_RUN
        sets skip_llm=true when key is absent or SKIP_LLM=1
        main.rs sets skip_llm=true when --skip-llm flag is passed

Step 2: pev::run(&cfg, "SOL/USDC", 1.0)
        if cfg.skip_llm:
            plan  → default_tasks() (no network call)
            exec  → stub_output()   (confidence=0.90)
            verify→ (0.90, "Stub verification…", true)
        else:
            plan::decompose()   →  Vec<TradeTask>  [Haiku; 4 tasks]
            for each task:
                execute::run_task()  →  ExecuteOutput   [Sonnet; confidence=0.87]
                verify::score()      →  (f64, String, bool)   [Haiku]
                if score < 0.80 → retry (max 2×)
        returns PEVResult { verify_score, passed, retries, ... }

Step 3: sor::best_route("SOL/USDC", 1.0)
        ├── query_raydium() ─┐
        ├── query_orca()    ─┼── tokio::join! (concurrent)
        └── query_serum()   ─┘
        sort by: price × (1 + fee_bps / 10_000)
        returns Route { venue, effective_price, fee_bps, latency_ms }

Step 4: onchain::execute_swap(&cfg, &route, live=false)
        LocalSolanaSigner::from_env()
        with_signer(signer, || async {
            jupiter::simulate_swap(&route, 1.0, dry_run=true)
            → SwapResult { simulated_sig, output_amount, fee_paid, ... }
        })

Step 5: avm::audit_log(&route, &swap_result)
        reactor::emit_audit_log() → framed INFO tracing block
```

---

## Why lib + bin targets?

Tests in `tests/` compile as independent crates. They cannot use `crate::` to reach into a
`[[bin]]` target - `crate::` inside a test file refers to the test crate itself. By having
`src/lib.rs` re-export all five modules, tests use `polar_bear_rig_hft::pev::plan::default_tasks_pub(...)`.
This split was introduced as **Fix 10**.

---

## Canonical rig-core 0.36 client pattern (Fixes 15–18)

All three PEV files follow this pattern in the live LLM path:

```rust
use rig::{
    client::CompletionClient,
    // client::ProviderClient,   // kept as a commented reminder; not currently needed
    completion::Prompt,
    providers::anthropic,
};

// Fix 15: Client::new() is fallible in 0.36+ - must propagate with ?
let client = anthropic::Client::new(&cfg.anthropic_api_key)?;

// CompletionClient provides .agent()
let agent = client
    .agent("claude-haiku-4-5")
    .preamble(PREAMBLE)
    .build();

let response = agent.prompt(&prompt).await?;
```

`ProviderClient` is documented as required (Fix 18) but is currently commented out in all
three files. `CompletionClient` alone resolves `.agent()` in the currently resolved
rig-core version. If a rig-core upgrade reinstates the `E0599` error, uncomment
`client::ProviderClient` in `plan.rs`, `execute.rs`, and `verify.rs`.
