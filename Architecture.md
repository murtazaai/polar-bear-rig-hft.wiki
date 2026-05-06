# Architecture

## Crate structure

`polar-bear-rig-hft` compiles as **both a library and a binary** from the same source tree.
The library (`src/lib.rs`) re-exports all five top-level modules so integration tests and
downstream consumers can import with the `polar_bear_rig_hft::` prefix. The binary
(`src/main.rs`) re-uses those library modules rather than redeclaring them.

```text
polar-bear-rig-hft/
├── Cargo.toml              Rust 2024; MSRV 1.85.0; all deps; [lints] table
├── rustfmt.toml            100-col, 2024 edition, crate-level import grouping
├── .clippy.toml            MSRV 1.85.0, cognitive-complexity 30
├── .github/workflows/ci.yml  fmt → clippy → build → test → docs → MSRV
├── .env.example            ANTHROPIC_API_KEY, SOLANA_RPC_URL, DRY_RUN
│
├── src/
│   ├── lib.rs              library root: re-exports avm, config, onchain, pev, sor
│   ├── main.rs             binary CLI (clap)
│   ├── config.rs           Config::from_env()
│   │
│   ├── pev/
│   │   ├── mod.rs          orchestrator: pev::run(), MAX_RETRIES = 2
│   │   ├── types.rs        TradeTask, TradeAction, ExecuteOutput, PEVResult
│   │   ├── plan.rs         Haiku decomposition → Vec<TradeTask>
│   │   ├── execute.rs      Sonnet execution → ExecuteOutput
│   │   └── verify.rs       Haiku scoring → (score, feedback, passed)
│   │
│   ├── sor/
│   │   ├── mod.rs          pub use router::best_route
│   │   ├── router.rs       concurrent queries; cost-adjusted ranking; Route struct
│   │   ├── raydium.rs      stub — Raydium CLMM SDK adapter
│   │   ├── orca.rs         stub — Orca Whirlpool adapter
│   │   └── serum.rs        stub — OpenBook CLOB adapter
│   │
│   ├── onchain/
│   │   ├── mod.rs          execute_swap(), demo_signer()
│   │   ├── signer.rs       LocalSolanaSigner; with_signer(); tokio::task_local!
│   │   ├── jupiter.rs      simulate_swap(); SwapResult
│   │   ├── balance.rs      stub — sol_balance, token_balance
│   │   └── types.rs        stub — Lamports, TokenAmount, TxStatus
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
    ├── test_pev_loop.rs        PEV types, default tasks, PASS_THRESHOLD
    ├── test_sor.rs             best_route, cost ordering, latency
    ├── test_signer_context.rs  SignerContext isolation, Jupiter dry-run
    ├── test_avm_benchmark.rs   benchmark smoke test
    └── providers/
        └── anthropic.rs        live tests — gated with #[ignore]
```

---

## Module dependency graph

```text
main.rs  ──uses──►  pev, sor, onchain, avm, config

pev::mod      ──►  plan, execute, verify
plan          ──►  config, rig-core/anthropic (CompletionClient + ProviderClient)
execute       ──►  config, rig-core/anthropic (CompletionClient + ProviderClient)
verify        ──►  config, rig-core/anthropic (CompletionClient + ProviderClient)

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
        reads ANTHROPIC_API_KEY, SOLANA_RPC_URL, DRY_RUN

Step 2: pev::run(&cfg, "SOL/USDC", 1.0)
        ├── plan::decompose()   →  Vec<TradeTask>  [Haiku; 4 tasks]
        └── for each task:
            ├── execute::run_task()  →  ExecuteOutput   [Sonnet]
            └── verify::score()     →  (f64, String, bool)   [Haiku]
                 └── if score < 0.80 → retry (max 2×)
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
`[[bin]]` target — `crate::` inside a test file refers to the test crate itself. By having
`src/lib.rs` re-export all five modules, tests use `polar_bear_rig_hft::pev::plan::default_tasks_pub(...)`.
This split was introduced as **Fix 10**.

---

## Canonical rig-core 0.36 client pattern (Fixes 15 – 18)

All three PEV files follow this exact pattern after the series of fixes:

```rust
// Fix 18: both traits required in every PEV file
use rig::{
    client::{CompletionClient, ProviderClient},
    completion::Prompt,
    providers::anthropic,
};

// Fix 15: Client::new() is fallible in 0.36+ — must unwrap with ?
// Fix 15: Arc::new() was incorrectly wrapping the Result
let client = anthropic::Client::new(&cfg.anthropic_api_key)?;

// Fix 16/17: CompletionClient provides .agent()
// Fix 18:   ProviderClient required by the provider construction pattern
let agent = client
    .agent("claude-haiku-4-5")
    .preamble(PREAMBLE)
    .build();

let response = agent.prompt(&prompt).await?;
```
