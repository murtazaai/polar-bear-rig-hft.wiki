# Build and Test

---

## Prerequisites

| Requirement | Version | Install |
|---|---|---|
| Rust stable | ≥ 1.93.1 (MSRV) | `rustup update stable` |
| Rust nightly | any recent | `rustup toolchain install nightly --component rustfmt` |
| `clippy` | bundled with stable | `rustup component add clippy` |
| `llvm-tools-preview` | bundled with stable | `rustup component add llvm-tools-preview` |
| `cargo-llvm-cov` | latest | `cargo install cargo-llvm-cov --locked` |
| `ANTHROPIC_API_KEY` | - | Optional. Absent → offline stub mode. Required only for `#[ignore]` live tests. |

> **Note on nightly rustfmt:** `rustfmt.toml` uses nightly-only options
> (`imports_granularity`, `group_imports`, `wrap_comments`, etc.) gated by
> `unstable_features = true`. Run `cargo +nightly fmt` locally; the CI `fmt`
> job handles this automatically.

---

## Quick Start

```bash
git clone https://github.com/murtazaai/polar-bear-rig-hft
cd polar-bear-rig-hft
cp .env.example .env
# Optional: set ANTHROPIC_API_KEY=sk-ant-... for live LLM execution

cargo build --release
cargo run --release -- --mode full --skip-llm   # offline stub, no key needed
```

---

## Building

```bash
cargo build                  # debug build  (CARGO_INCREMENTAL=1)
cargo build --release        # optimised build  (required for benchmarks)
cargo check --all-targets    # type-check only, no linking  (fastest feedback)
cargo clean                  # remove target/
```

**Release profile** (`Cargo.toml`):

```toml
[profile.release]
opt-level     = 3
lto           = true
codegen-units = 1
panic         = "abort"
strip         = "debuginfo"
```

> Set `CARGO_INCREMENTAL=0` for release builds - incremental compilation is
> incompatible with `lto = true`. The Zed release build task already sets this.

---

## Offline Stub Mode and `cargo test`

All tests pass without an API key. Stub mode is activated by any of these:

| Method | When to use |
|---|---|
| Leave `ANTHROPIC_API_KEY` blank in `.env` | Default - no key provisioned |
| `SKIP_LLM=1 cargo test` | Force stub for a single test run |
| `SKIP_LLM=1` in `.env` | Always-on for a whole checkout |

> **Critical:** `--skip-llm` belongs to the compiled binary's `clap` parser.
> **Never** pass it after `--` in a `cargo test` command:
>
> ```bash
> cargo test -- --skip-llm   # ✗ WRONG - test harness rejects it
> SKIP_LLM=1 cargo test      # ✓ correct
> ```

---

## Test Commands

```bash
# All deterministic tests (no API key needed)
cargo test
SKIP_LLM=1 cargo test                          # explicit offline mode
cargo test -- --nocapture                      # with log output to stdout
cargo test -- --test-threads=8                 # parallel (default)
cargo test -- --nocapture --test-threads=1     # verbose, serial

# Single integration test files
cargo test --test test_avm_benchmark
cargo test --test test_pev_loop
cargo test --test test_signer_context
cargo test --test test_sor

# Single test function
cargo test --test test_sor test_best_route_returns_known_venue

# Library unit tests only
cargo test --lib

# Live provider tests (API key required, #[ignore] in CI)
ANTHROPIC_API_KEY=sk-ant-... \
    cargo test --test providers -- --ignored --test-threads=1
```

Use `--test-threads=1` for live provider tests to avoid concurrent API calls hitting
rate limits.

---

## Full Test Inventory

### `tests/test_pev_loop.rs` - 10 tests (unit + stub integration)

| Test | Kind | What it asserts |
|---|---|---|
| `test_config_from_env_succeeds_without_key` | unit | `from_env()` never returns `Err`; `skip_llm == !has_api_key()` |
| `test_config_has_api_key_empty` | unit | empty key → `has_api_key() == false` |
| `test_config_has_api_key_present` | unit | non-empty key → `has_api_key() == true` |
| `test_pev_run_stub_mode_passes` | async | full loop `skip_llm=true` → `passed=true`; 4 tasks, 4 outputs |
| `test_plan_decompose_stub_mode` | async | stub returns 4 tasks; amount preserved |
| `test_verify_score_stub_mode` | async | stub score ≥ 0.80; feedback contains "stub" |
| `test_plan_default_tasks_count` | unit | `default_tasks_pub` returns exactly 4 tasks |
| `test_verify_pass_threshold` | unit | `PASS_THRESHOLD == 0.80` |
| `test_trade_task_serialization` | unit | JSON round-trip preserves pair and action |
| `test_execute_output_tool_calls` | unit | `tool_calls` non-empty; references correct tool |

### `tests/test_sor.rs` - 3 tests (async integration)

| Test | What it asserts |
|---|---|
| `test_best_route_returns_known_venue` | `venue` ∈ {"Raydium", "Orca", "Serum"}; `effective_price > 0`; `fee_bps > 0` |
| `test_sor_latency_recorded` | `latency_ms > 0` |
| `test_cost_ordering_lower_fee_wins` | cost formula: lower fee\_bps at equal price → lower effective cost |

### `tests/test_signer_context.rs` - 2 tests (async integration)

| Test | What it asserts |
|---|---|
| `test_signer_context_isolation` | 2 concurrent tasks; independent signers; no error |
| `test_jupiter_dry_run_returns_simulated_sig` | `is_dry_run = true`; sig starts with `"SIM_"`; `output_amount > 0` |

### `tests/test_avm_benchmark.rs` - 1 test (unit)

| Test | What it asserts |
|---|---|
| `test_benchmark_completes_without_error` | `run_benchmark()` returns `Ok(())` |

### `tests/providers/anthropic.rs` - 2 tests (live, `#[ignore]`)

| Test | What it asserts |
|---|---|
| `test_live_plan_decomposes_four_tasks` | Haiku returns 4 tasks with correct pair and amount |
| `test_live_pev_loop_passes` | full loop passes with score ≥ 0.80 |

---

## Lint and Format

```bash
# Apply formatting (nightly required for rustfmt.toml unstable options)
cargo +nightly fmt --all

# CI-style format check
cargo +nightly fmt --all -- --check

# Lint in CI mode - zero warnings allowed
cargo clippy --all-targets -- -D warnings

# Auto-fix machine-applicable suggestions
cargo clippy --all-targets --fix --allow-dirty -- -D warnings
```

---

## Coverage (cargo-llvm-cov)

```bash
# Full workspace: lcov.info + coverage-html/
SKIP_LLM=1 cargo llvm-cov --workspace \
  --lcov --output-path lcov.info \
  --ignore-filename-regex 'tests/'
SKIP_LLM=1 cargo llvm-cov report --html --output-dir coverage-html
open coverage-html/index.html

# Quick terminal summary (no files written)
SKIP_LLM=1 cargo llvm-cov --workspace --summary-only

# Clean stale instrumentation artefacts after a cancelled run
cargo llvm-cov clean --workspace
```

> All Zed coverage tasks (`§ COVERAGE` in `.zed/tasks.json`) are
> self-bootstrapping — they install `cargo-llvm-cov` and `llvm-tools-preview`
> automatically on first run.

---

## Documentation

```bash
# Open rustdoc in browser (includes private items)
cargo doc --open --document-private-items

# CI docs check - RUSTDOCFLAGS must be set as an env var
RUSTDOCFLAGS="--cfg docsrs -D warnings" cargo doc --no-deps
```

---

## Running the Binary

```bash
# Full pipeline - offline stub (no API key needed)
cargo run --release -- --mode full --skip-llm --pair SOL/USDC --amount 1.0

# Full pipeline - live LLM (requires ANTHROPIC_API_KEY)
cargo run --release -- --mode full --pair SOL/USDC --amount 1.0

# Individual subsystems (never need an API key)
cargo run --release -- --mode pev --skip-llm
cargo run --release -- --mode sor
cargo run --release -- --mode signer
cargo run --release -- --mode reactor

# Help
cargo run --release -- --help
```

---

## Standalone Examples

```bash
# All examples work without an API key
cargo run --release --example sor_demo         # SOR across 3 venues; prints winning route
cargo run --release --example signer_demo      # SignerContext isolation across 3 tasks
cargo run --release --example avm_demo         # AVM vs EVM benchmark (use --release)
cargo run --release --example jupiter_dry_run  # Jupiter swap + Reactor audit log
```

---

## CI Pipeline (`.github/workflows/ci.yml`)

Runs on every push and pull request to `main`:

The pipeline has two parallel jobs:

**`fmt` job** — nightly rustfmt (runs independently):

| Step | Command |
|---|---|
| Format check | `cargo fmt --all -- --check` (nightly rustfmt) |

**`ci` job** — stable + MSRV matrix (`stable`, `1.93.1`):

| Step | Command | Enforces |
|---|---|---|
| 1 | `cargo clippy --all-targets -- -D warnings` | Zero lint warnings (stable only) |
| 2 | `cargo build --release` | Release binary compiles |
| 3 | `SKIP_LLM=1 cargo test --workspace` | All deterministic tests pass |
| 4 | `cargo llvm-cov --workspace --lcov …` | Coverage report + `lcov.info` (stable only) |
| 5 | Upload `coverage-html/` artifact | HTML report retained 30 days |
| 6 | `RUSTDOCFLAGS="--cfg docsrs -D warnings" cargo doc` | Docs compile without warnings (stable only) |
| MSRV | full build + test | Compiles on Rust 1.93.1 |

> `target/` is **not** cached — at ~3 GB it caused step-timeout cancellations.
> The registry cache (~100 MB) is sufficient.

---

## Common Build Errors

| Error | Fix |
|---|---|
| `rig-core does not have feature "anthropic"` | Remove `features = [...]` from the `rig-core` dependency in `Cargo.toml` (Fix 1) |
| `ed25519-dalek` version conflict with `solana-sdk` | Upgrade `solana-*` to `^3`, `spl-token` to `^9` (Fix 2) |
| `reqwest does not have feature "rustls-tls"` | Change to `features = ["json", "rustls"]` - renamed in reqwest 0.13 (Fix 13) |
| `no method named 'agent' found for Arc<Result<Client>>` | Drop `Arc::new()`; use `Client::new(&key)?` (Fix 15) |
| `no method named 'agent' found for Client<AnthropicExt>` | Add `use rig::client::CompletionClient;` (Fix 16); also add `ProviderClient` if needed (Fix 18) |
| `error: Unrecognized option: 'skip-llm'` in `cargo test` | Use `SKIP_LLM=1 cargo test`, not `cargo test -- --skip-llm` |
| Stale `Cargo.lock` resolution errors | `cargo clean && rm Cargo.lock && cargo build` (Fix 3) |

See [Bug Fixes and Build History](Bug-Fixes-and-Build-History) for full root-cause analysis.
