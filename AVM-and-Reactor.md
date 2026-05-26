# AVM and Reactor

The `avm` module provides two complementary capabilities: a micro-benchmark that
demonstrates the throughput advantage of the Agave Virtual Machine over EVM-style
bytecode interpretation, and a Reactor GUI audit log that records a structured execution
trace for every completed swap.

---

## Module Structure

```
src/avm/
  mod.rs        run_benchmark(); audit_log() - public API
  benchmark.rs  AVM JIT vs EVM, 10 000 iterations; logs ns/op and speedup
  reactor.rs    emit_audit_log() - 3-phase structured trace at INFO level
```

---

## AVM vs EVM Benchmark (`src/avm/benchmark.rs`)

### Purpose

Demonstrates the throughput advantage of the Agave (Solana) Virtual Machine's
JIT-compiled execution model over a naive EVM-style bytecode interpreter. The benchmark
is synthetic but uses realistic modelling choices: the AVM path uses stack-local
arithmetic with no heap allocation; the EVM path allocates a `Vec` on every iteration to
model the cost of fetching and decoding bytecode.

### How It Works

```rust
// AVM: JIT-compiled, zero heap allocation per iteration
let t0 = Instant::now();
for _ in 0..10_000 {
    let _ = avm_execute_simulated();  // #[inline(always)], stack arithmetic
}
let avm_ns = t0.elapsed().as_nanos() / 10_000;

// EVM: bytecode interpretation with per-iteration heap allocation
let t1 = Instant::now();
for _ in 0..10_000 {
    let _ = evm_execute_simulated();  // #[inline(never)], Vec per call
}
let evm_ns = t1.elapsed().as_nanos() / 10_000;

let speedup = evm_ns as f64 / avm_ns as f64;
```

### Engine Designs

| Engine | Function | Key attributes | Typical result |
|---|---|---|---|
| AVM (Agave JIT) | `avm_execute_simulated()` | `#[inline(always)]`, 100-iteration accumulator, stack-only, zero allocations | ~1–3 ns/op |
| EVM (bytecode) | `evm_execute_simulated()` | `#[inline(never)]`, `Vec::new()` per call, 5-element bytecode op list | ~10–30 ns/op |

### Expected Output

```
avm_ns_per_op=2 evm_ns_per_op=18 speedup_factor="9.0x"
[AVM] Benchmark complete - AVM is 9.0x faster than EVM
```

Exact numbers depend on hardware, CPU frequency scaling, and OS scheduler state.

> **Important:** Always run with `--release` for meaningful timing. Debug builds disable
> inlining and optimisations, making both paths artificially slow.

### Public API

```rust
/// Run the 10 000-iteration AVM vs EVM benchmark.
/// Currently infallible; returns Ok(()).
pub fn run_benchmark() -> anyhow::Result<()>
```

---

## Reactor GUI Audit Log (`src/avm/reactor.rs`)

### Purpose

Emits a structured, human-readable execution trace in the style of the Reactor GUI
deployed by Polar Bear Systems for smart contract deployments. The log captures three
sequential phases for every completed swap.

### Three-Phase Trace Structure

```
[REACTOR GUI] ╔══════════════════════════════════════╗
[REACTOR GUI] ║  Smart Contract Deployment Audit Log ║
[REACTOR GUI] ╚══════════════════════════════════════╝
[REACTOR GUI] Contract: SOR_Executor_v1
[REACTOR GUI] Network:  Solana Devnet

[REACTOR GUI] ─── STATE BEFORE ──────────────────────
[REACTOR GUI] Balance:     1.000000 SOL
[REACTOR GUI] Pool:        Raydium AMM
[REACTOR GUI] Price:       $143.5200 USDC/SOL
[REACTOR GUI] Fee:         25 bps

[REACTOR GUI] ─── EXECUTION ─────────────────────────
[REACTOR GUI] Method:      swap(SOL, USDC, 1.0000)
[REACTOR GUI] Gas est.:    5,000 compute units
[REACTOR GUI] AVM:         JIT-compiled, 0-overhead execution
[REACTOR GUI] Sig:         SIM_3f8a21c0b94d5e70
[REACTOR GUI] Mode:        DRY RUN (simulation)

[REACTOR GUI] ─── STATE AFTER ───────────────────────
[REACTOR GUI] Balance:     1.000000 SOL  (143.5200 USDC received)
[REACTOR GUI] Fee paid:    0.002500 SOL
[REACTOR GUI] Status:      SUCCESS

[REACTOR GUI] ╔══════════════════════════════════════╗
[REACTOR GUI] ║  Audit log complete. Zero errors.    ║
[REACTOR GUI] ╚══════════════════════════════════════╝
```

### Data Sources

| Field | Source |
|---|---|
| Pool, Price, Fee | `route.venue`, `route.effective_price`, `route.fee_bps` |
| Method amount | `swap.input_amount` |
| Signature | `swap.simulated_sig` |
| Mode | `swap.is_dry_run` → "DRY RUN" / "LIVE" |
| USDC received | `swap.output_amount` |
| Fee paid | `swap.fee_paid` |

### Public API

```rust
/// Emit a full Reactor GUI audit log for one completed swap execution.
/// Currently infallible; returns Ok(()).
pub fn audit_log(route: &Route, swap: &SwapResult) -> anyhow::Result<()>
```

All output is emitted at `INFO` level via `tracing`. In production, `emit_audit_log`
would also write to a persistent audit store (e.g. a Postgres time-series table).

---

## Module Public API (`src/avm/mod.rs`)

```rust
pub fn run_benchmark() -> anyhow::Result<()>
pub fn audit_log(route: &Route, swap: &SwapResult) -> anyhow::Result<()>
```

Both functions are thin wrappers that delegate to the submodules - they exist to provide
a clean public surface without exposing the submodule internals.

---

## Tests

| Test file | Test | Asserts |
|---|---|---|
| `tests/test_avm_benchmark.rs` | `test_benchmark_completes_without_error` | `run_benchmark()` returns `Ok(())` |

The test does not assert on the numeric speedup ratio because results vary by hardware.

---

## Running in Isolation

```bash
# Benchmark only (no API key needed; use --release for real timing)
cargo run --release -- --mode reactor

# Standalone example (SOR + Jupiter swap + Reactor audit log)
cargo run --release --example jupiter_dry_run
```
