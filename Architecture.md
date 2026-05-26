# Architecture

---

## Overview

`polar-bear-rig-hft` is structured as a **dual-target Rust crate**: one `[[bin]]` entry
and one implicit `[lib]` target, both compiled from the same `src/` tree. This design
lets integration tests in `tests/` import the library as `polar_bear_rig_hft::` without
needing a separate workspace.

The five top-level modules map directly to the pipeline stages:

```
src/lib.rs
  ├── pev      Plan → Execute → Verify loop (LLM-driven)
  ├── sor      Smart Order Routing (concurrent DEX comparison)
  ├── onchain  On-chain execution (Jupiter swap, SignerContext)
  ├── avm      AVM benchmark + Reactor audit log
  └── config   Runtime configuration from environment variables
```

---

## Full Pipeline Data Flow

```
  CLI (main.rs)
  clap Args { mode, pair, amount, skip_llm, live }
       │
       ▼
  config::Config::from_env()
  { anthropic_api_key, skip_llm, solana_rpc_url, solana_private_key, dry_run }
       │
       │  Mode::Full
       ├──────────────────────────────────────────────────────────────────────┐
       │                                                                      │
       ▼                                                                      │
  ┌─────────────────────────────────────────────────────┐                    │
  │  PEV Loop  pev::run(cfg, pair, amount)               │                    │
  │                                                      │                    │
  │  1. plan::decompose()                                │                    │
  │     skip_llm=true  → default_tasks() [4 tasks]      │                    │
  │     skip_llm=false → claude-haiku-4-5 via HTTP      │                    │
  │     output: Vec<TradeTask>                           │                    │
  │                                                      │                    │
  │  2. for each task:                                   │                    │
  │     execute::run_task()                              │                    │
  │       skip_llm=true  → stub_output()                │                    │
  │       skip_llm=false → claude-sonnet-4-6 via HTTP   │                    │
  │       output: ExecuteOutput { result, confidence,   │                    │
  │               reasoning, tool_calls }               │                    │
  │                                                      │                    │
  │     verify::score()                                  │                    │
  │       skip_llm=true  → (0.90, "stub...", true)      │                    │
  │       skip_llm=false → claude-haiku-4-5 via HTTP    │                    │
  │       pass if score >= 0.80                          │                    │
  │       on fail: retry up to 2× with feedback         │                    │
  │                                                      │                    │
  │  output: PEVResult { tasks, outputs,                 │                    │
  │           verify_score, passed, feedback, retries } │                    │
  └──────────────────┬──────────────────────────────────┘                    │
                     │                                                        │
                     ▼                                                        │
  ┌─────────────────────────────────────────────────────┐                    │
  │  SOR  sor::best_route(pair, amount)                  │                    │
  │                                                      │                    │
  │  tokio::join!(                                       │                    │
  │    query_raydium → Route { Raydium, 143.52, 25 bps} │                    │
  │    query_orca    → Route { Orca,    143.48, 30 bps} │                    │
  │    query_serum   → Route { Serum,   143.61, 20 bps} │                    │
  │  )                                                   │                    │
  │  sort by: price × (1 + fee_bps/10_000)              │                    │
  │  output: Route (cheapest effective cost)             │                    │
  └──────────────────┬──────────────────────────────────┘                    │
                     │                                                        │
                     ▼                                                        │
  ┌─────────────────────────────────────────────────────┐                    │
  │  On-chain  onchain::execute_swap(cfg, route, live)   │                    │
  │                                                      │                    │
  │  LocalSolanaSigner::from_env()                       │                    │
  │  with_signer(signer, || async {                      │                    │
  │    jupiter::simulate_swap(route, amount, dry_run)    │                    │
  │    → SwapResult {                                    │                    │
  │        simulated_sig: "SIM_<16-hex>",               │                    │
  │        input_amount, output_amount, fee_paid,        │                    │
  │        is_dry_run: true                              │                    │
  │      }                                               │                    │
  │  })                                                  │                    │
  └──────────────────┬──────────────────────────────────┘                    │
                     │                                                        │
                     ▼                                                        │
  ┌─────────────────────────────────────────────────────┐                    │
  │  AVM  avm::audit_log(route, swap_result)             │                    │
  │                                                      │                    │
  │  reactor::emit_audit_log()                           │                    │
  │  → INFO logs: STATE BEFORE / EXECUTION / STATE AFTER│                    │
  └─────────────────────────────────────────────────────┘                    │
                                                                              │
  Mode::Pev    → pev::run() only ◄──────────────────────────────────────────┘
  Mode::Sor    → sor::best_route() only
  Mode::Signer → onchain::demo_signer() only
  Mode::Reactor → avm::run_benchmark() only
```

---

## Module Map

### `src/config.rs`

Single `Config` struct populated by `Config::from_env()`. Infallible - every
variable has a safe default. `skip_llm` is set automatically when
`ANTHROPIC_API_KEY` is absent.

```
Config
  anthropic_api_key : String    (empty → skip_llm = true)
  skip_llm          : bool      (true → all PEV stubs active)
  solana_rpc_url    : String    (default: devnet)
  solana_private_key: String    (default: DEMO_KEY_PLACEHOLDER)
  dry_run           : bool      (default: true)
```

### `src/pev/`

| File | Responsibility |
|---|---|
| `mod.rs` | Orchestrator loop; `MAX_RETRIES = 2`; retry with feedback injection |
| `types.rs` | `TradeTask`, `TradeAction` (4 variants), `ExecuteOutput`, `PEVResult` |
| `plan.rs` | Haiku decomposition; JSON-only preamble; `default_tasks_pub()` fallback |
| `execute.rs` | Sonnet execution; `action_tool_calls()` mapping; stub output |
| `verify.rs` | Haiku scoring; `PASS_THRESHOLD = 0.80`; JSON `{score, feedback}` response |

### `src/sor/`

| File | Responsibility |
|---|---|
| `mod.rs` | `pub use router::best_route` re-export |
| `router.rs` | `tokio::join!` fan-out; cost sort; `Route` struct; wall-clock latency |
| `raydium.rs` | Stub adapter (future Raydium CLMM SDK) |
| `orca.rs` | Stub adapter (future Orca Whirlpool SDK) |
| `serum.rs` | Stub adapter (future OpenBook CLOB SDK) |

### `src/onchain/`

| File | Responsibility |
|---|---|
| `mod.rs` | `execute_swap()`; `demo_signer()` |
| `signer.rs` | `LocalSolanaSigner`; `with_signer()`; `tokio::task_local! CURRENT_SIGNER` |
| `jupiter.rs` | `simulate_swap()`; `SwapResult`; `SIM_` prefix dry-run signature |
| `balance.rs` | Stub - future `sol_balance` / `token_balance` helpers |
| `types.rs` | Stub - future `Lamports`, `TokenAmount`, `TxStatus` newtypes |

### `src/avm/`

| File | Responsibility |
|---|---|
| `mod.rs` | `run_benchmark()`; `audit_log()` public API |
| `benchmark.rs` | 10 000-iteration AVM JIT vs EVM benchmark; logs ns/op and speedup |
| `reactor.rs` | `emit_audit_log()` - 3-phase structured trace at `INFO` level |

---

## Crate Dependency Graph (key edges)

```
polar-bear-rig-hft
  ├── rig-core ^0.36
  │     └── providers::anthropic  (claude-haiku-4-5, claude-sonnet-4-6)
  ├── tokio ^1 (full)
  ├── solana-sdk ^3 ── solana-client ^3 ── spl-token ^9
  │     └── ed25519-dalek ^2 (Solana 3.x; resolves the v1/v2 semver conflict)
  ├── reqwest ^0.13 (rustls - no OpenSSL)
  ├── clap ^4 (derive)
  ├── tracing ^0.1 + tracing-subscriber ^0.3
  ├── serde ^1 + serde_json ^1
  ├── anyhow ^1 + thiserror ^2
  ├── dotenvy ^0.15
  ├── ed25519-dalek ^2 + k256 ^0.13 (direct crypto deps)
  └── rand ^0.8 (simulated-sig hex generation)
```

---

## Key Architectural Decisions

| Decision | Rationale |
|---|---|
| Single crate, dual target (lib + bin) | Integration tests in `tests/` need `polar_bear_rig_hft::` prefix; a lib target is mandatory |
| Rust 2024 edition + MSRV 1.93.1 | Matches rig upstream; edition 2024 unlocks `r"..."` raw literals |
| `CompletionClient` in every PEV `use` block | rig-core ≥ 0.36: `.agent()` is a trait method, not inherent; must be in scope |
| `Client::new(&key)?` - no `Arc` wrapper | `Client::new` is fallible in 0.36+; `Arc<Result<…>>` hides the error and breaks method resolution |
| `tokio::task_local!` for SignerContext | Zero-locking keypair isolation per async task; mirrors `rig-onchain-kit` design |
| `//` not `///` on `task_local!` macro site | `rustdoc` cannot attach doc attributes to macro invocations - triggers `unused_doc_comments` lint |
| `CARGO_INCREMENTAL=0` for release | Required when `lto = true`; incremental and LTO are incompatible |
| Fallback route in SOR | Pipeline never blocked by transient venue failures |
| `#[ignore]` on live tests | Keeps CI green when `ANTHROPIC_API_KEY` is absent |
