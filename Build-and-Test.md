# Build and Test

---

## Prerequisites

| Requirement | Version | Notes |
|---|---|---|
| Rust stable | >= 1.93.1 (MSRV) | `rustup update stable` |
| `rustfmt` | bundled | `rustup component add rustfmt` |
| `clippy` | bundled | `rustup component add clippy` |
| `ANTHROPIC_API_KEY` | - | Optional. Absent → offline stub mode. Required only for `#[ignore]` live tests. |

---

## Setup

```text
git clone https://github.com/murtazaai/polar-bear-rig-hft
cd polar-bear-rig-hft
cp .env.example .env
# Optional: set ANTHROPIC_API_KEY=sk-ant-... for live LLM execution
```

---

## Building

```text
cargo clean                  # remove target/ directory
cargo build                  # debug build
cargo build --release        # optimised - required for meaningful benchmark timing
cargo check                  # type-check only; no linking
```

**Release profile (`Cargo.toml`):**
```toml
[profile.release]
opt-level     = 3
lto           = true
codegen-units = 1
panic         = "abort"
strip         = "debuginfo"
```

---

## Tests

All tests in `tests/*.rs` are fully deterministic and pass with or without a live API key.
Offline stub mode is activated automatically when `ANTHROPIC_API_KEY` is absent.

```text
cargo test                                          # all deterministic tests
SKIP_LLM=1 cargo test                               # explicit offline mode
cargo test -- --nocapture                           # with log output
cargo test --test test_avm_benchmark                # single file
cargo test --test test_pev_loop                     # single file
cargo test --test test_signer_context               # single file
cargo test --test test_sor                          # single file
cargo test --test test_sor test_best_route_returns_known_venue   # single function
```

### Offline / Stub Mode and `cargo test`

Stub mode is activated by any of the following — whichever is most convenient:

| Method | When to use |
|---|---|
| Leave `ANTHROPIC_API_KEY` blank in `.env` | Default; no key provisioned |
| `SKIP_LLM=1 cargo test` | Force stub for a single test run |
| `SKIP_LLM=1` set in `.env` | Always-on for a whole project checkout |
| `--skip-llm` CLI flag | Binary runs only (see below) |

> **Important:** `--skip-llm` belongs to the compiled binary's `clap` parser.
> Never pass it after `--` in a `cargo test` invocation — the test harness
> will reject it with an *unrecognised option* error:
>
> ```text
> cargo test -- --skip-llm   # ✗ WRONG — test harness rejects it
> SKIP_LLM=1 cargo test      # ✓ correct
> ```
>
> The Zed task definitions in `.zed/tasks.json` and `.zed/debug.json` already
> inject `SKIP_LLM=1` as an environment variable for every test task.

**Live provider tests** (API key required, skipped in CI):
```text
ANTHROPIC_API_KEY=sk-ant-... \
    cargo test --test providers -- --ignored --test-threads=1
```

Use `--test-threads=1` to avoid concurrent API calls hitting rate limits.

---

## Full test inventory

### `tests/test_pev_loop.rs` - unit + async, no API key (10 tests)

**Config tests:**

| Test | Kind | Asserts |
|---|---|---|
| `test_config_from_env_succeeds_without_key` | unit | `from_env()` never returns `Err`; `skip_llm == !has_api_key()` |
| `test_config_has_api_key_empty` | unit | empty key → `has_api_key() == false` |
| `test_config_has_api_key_present` | unit | non-empty key → `has_api_key() == true` |

**Stub-mode async tests:**

| Test | Kind | Asserts |
|---|---|---|
| `test_pev_run_stub_mode_passes` | async | full loop with `skip_llm=true` → `passed=true`, 4 tasks, 4 outputs |
| `test_plan_decompose_stub_mode` | async | stub returns 4 tasks; amount is preserved |
| `test_verify_score_stub_mode` | async | stub score ≥ `PASS_THRESHOLD`; feedback contains "stub" |

**Unit tests:**

| Test | Kind | Asserts |
|---|---|---|
| `test_plan_default_tasks_count` | unit | 4 tasks returned |
| `test_verify_pass_threshold` | unit | `PASS_THRESHOLD == 0.80` |
| `test_trade_task_serialization` | unit | JSON round-trip preserves pair and action |
| `test_execute_output_tool_calls` | unit | `tool_calls` populated |

### `tests/test_sor.rs` - async integration, no API key

| Test | Asserts |
|---|---|
| `test_best_route_returns_known_venue` | venue in {Raydium, Orca, Serum}; price > 0; fee_bps > 0 |
| `test_sor_latency_recorded` | `latency_ms > 0` |
| `test_cost_ordering_lower_fee_wins` | cost formula correct |

### `tests/test_signer_context.rs` - async integration, no API key

| Test | Asserts |
|---|---|
| `test_signer_context_isolation` | 2 concurrent tasks; independent signers; no error |
| `test_jupiter_dry_run_returns_simulated_sig` | `is_dry_run`, sig starts with `SIM_`, output > 0 |

### `tests/test_avm_benchmark.rs` - unit, no API key

| Test | Asserts |
|---|---|
| `test_benchmark_completes_without_error` | `run_benchmark()` returns `Ok(())` |

### `tests/providers/anthropic.rs` - live, `#[ignore]`

| Test | Asserts |
|---|---|
| `test_live_plan_decomposes_four_tasks` | Haiku returns 4 tasks with correct pair and amount |
| `test_live_pev_loop_passes` | full loop passes with score ≥ 0.80 |

> `test_live_sor_returns_known_venue` was previously in this file. It was moved to
> `tests/test_sor.rs` as `test_best_route_returns_known_venue` because it does not require
> an API key.

---

## Lint, format, docs

```text
cargo fmt --all                                     # format
cargo fmt --all -- --check                          # CI format check
cargo clippy --all-targets -- -D warnings           # lint (CI mode)
cargo doc --open                                    # browse rustdoc locally
RUSTDOCFLAGS="--cfg docsrs -D warnings" cargo doc   # CI docs check
```

---

## Running the binary

```text
# Full pipeline - offline stub (no API key needed)
cargo run --release -- --mode full --skip-llm --pair SOL/USDC --amount 1.0

# Full pipeline - live LLM
cargo run --release -- --mode full --pair SOL/USDC --amount 1.0

# Individual subsystems (none require an API key)
cargo run --release -- --mode pev --skip-llm
cargo run --release -- --mode sor
cargo run --release -- --mode signer
cargo run --release -- --mode reactor

# Help
cargo run --release -- --help
```

---

## CI pipeline (`.github/workflows/ci.yml`)

Runs on every push and PR to `main`:

1. `rustfmt --check` - enforces code style
2. `clippy -D warnings` - zero lint warnings allowed
3. `cargo build --release` - release binary compiles
4. `cargo test --workspace` - all deterministic tests pass
5. `cargo doc --no-deps` - documentation compiles without warnings
6. MSRV check against Rust 1.93.1

---

## Common errors and resolutions

| Error | Fix |
|---|---|
| `rig-core does not have feature "anthropic"` | Remove `features = [...]` (Fix 1) |
| `ed25519-dalek` version conflict with solana-sdk | Upgrade solana-* to `^3`, spl-token to `^9` (Fix 2) |
| `reqwest does not have feature "rustls-tls"` | Change to `features = ["json", "rustls"]` (Fixes 12, 13) |
| `no method named 'agent' found for Arc<Result<Client>>` | Drop `Arc::new()`; use `Client::new(&key)?` (Fix 15) |
| `no method named 'agent' found for Client<AnthropicExt>` | Add `CompletionClient` import; if still failing, uncomment `ProviderClient` (Fixes 16–18) |
