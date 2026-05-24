# AVM and Reactor

The `avm` module demonstrates the performance and auditability story of the Agave Virtual
Machine inside the HFT platform through two focused sub-modules.

---

## AVM benchmark (`src/avm/benchmark.rs`)

Runs 10 000 iterations of two simulated execution engines and reports the speedup ratio.

| Engine | Simulation method | Typical result |
|---|---|---|
| AVM (Agave JIT) | `#[inline(always)]`, stack-only arithmetic, zero heap | ~1–3 ns/op |
| EVM (bytecode) | `#[inline(never)]`, heap `Vec` allocated per call | ~10–30 ns/op |

Typical speedup: **8–12x** in favour of AVM.

### How it works

**`avm_execute_simulated()`** - AVM simulation
- `#[inline(always)]`: compiler inlines and aggressively optimises.
- 100 iterations of `wrapping_add` + `wrapping_mul` on stack-local `u64`.
- Zero heap allocations.

**`evm_execute_simulated()`** - EVM simulation
- `#[inline(never)]`: prevents inlining; models interpreter dispatch overhead.
- `vec![1u64, 2, 3, 4, 5]` allocates on the heap every call, modelling bytecode fetch cost.

> This is a synthetic benchmark. Real-world numbers depend on instruction mix and hardware.
> Run with `--release` - debug builds disable most optimisations and will not reflect real speedups.

### API

```rust
pub fn run_benchmark() -> Result<()>   // src/avm/mod.rs
pub fn run() -> anyhow::Result<()>     // src/avm/benchmark.rs
```

### Running

```text
cargo run --example avm_demo --release
```

Sample output:
```text
[AVM] Starting AVM vs EVM execution benchmark
[AVM] Benchmark complete - AVM is 9.3x faster than EVM
      avm_ns_per_op=2  evm_ns_per_op=19  speedup_factor="9.3x"
```

---

## Reactor GUI audit log (`src/avm/reactor.rs`)

Emits a structured, three-phase execution trace for every completed swap in the style of
the Reactor GUI deployed by Polar Bear Systems for smart contract deployments.

### Three-phase log structure

```text
[REACTOR GUI] ╔══════════════════════════════════════╗
[REACTOR GUI] ║  Smart Contract Deployment Audit Log ║
[REACTOR GUI] ╚══════════════════════════════════════╝
[REACTOR GUI] Contract: SOR_Executor_v1
[REACTOR GUI] Network:  Solana Devnet
[REACTOR GUI] ─── STATE BEFORE ──────────────────────
[REACTOR GUI] Balance:     1.000000 SOL
[REACTOR GUI] Pool:        Orca AMM
[REACTOR GUI] Price:       $143.4800 USDC/SOL
[REACTOR GUI] Fee:         30 bps
[REACTOR GUI] ─── EXECUTION ─────────────────────────
[REACTOR GUI] Method:      swap(SOL, USDC, 1.0000)
[REACTOR GUI] Gas est.:    5,000 compute units
[REACTOR GUI] AVM:         JIT-compiled, 0-overhead execution
[REACTOR GUI] Sig:         SIM_3fa8c1d2e5b07496
[REACTOR GUI] Mode:        DRY RUN (simulation)
[REACTOR GUI] ─── STATE AFTER ───────────────────────
[REACTOR GUI] Balance:     1.000000 SOL  (143.4800 USDC received)
[REACTOR GUI] Fee paid:    0.003000 SOL
[REACTOR GUI] Status:      SUCCESS
[REACTOR GUI] ╔══════════════════════════════════════╗
[REACTOR GUI] ║  Audit log complete. Zero errors.    ║
[REACTOR GUI] ╚══════════════════════════════════════╝
```

### API

```rust
pub fn audit_log(route: &Route, swap: &SwapResult) -> Result<()>      // avm/mod.rs
pub fn emit_audit_log(route: &Route, swap: &SwapResult) -> Result<()>  // avm/reactor.rs
```

In production, `emit_audit_log` would write to a persistent audit store (e.g. a Postgres
time-series table) instead of the `tracing` subscriber.

---

## Integration in the full pipeline

```text
// main.rs Mode::Full
avm::audit_log(&route, &swap_result)?;

// Mode::Reactor runs benchmark only
avm::run_benchmark()?;
```

---

## Tests (`tests/test_avm_benchmark.rs`)

| Test | Asserts |
|---|---|
| `test_benchmark_completes_without_error` | `run_benchmark()` returns `Ok(())` on all platforms |

The test does not assert the numeric speedup ratio - that depends on hardware and scheduler.
