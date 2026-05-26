# Examples

Four standalone example binaries live in `examples/`. Each is self-contained, requires
no API key, and is runnable with a single `cargo run --example` command.

---

## `sor_demo` - Smart Order Routing

**File:** `examples/sor_demo.rs`  
**API key:** Not required

Queries Raydium, Orca, and Serum concurrently and prints the winning route.

```bash
cargo run --release --example sor_demo
```

**Expected output:**

```
[SOR] Starting route comparison pair="SOL/USDC" amount=1.0
[SOR] Best route selected venue="Raydium" price=143.52 fee_bps=25 latency_ms=12
─────────────────────────────────────
 SOR Result
─────────────────────────────────────
 Venue:         Raydium
 Price:         143.52 USDC/SOL
 Fee:           25 bps
 Price impact:  0.03%
 Latency:       12 ms
─────────────────────────────────────
```

---

## `signer_demo` - SignerContext Isolation

**File:** `examples/signer_demo.rs`  
**API key:** Not required

Spawns three concurrent Tokio tasks. Each task acquires its own `LocalSolanaSigner`
via `with_signer()` and logs its public key. Demonstrates that `CURRENT_SIGNER` is
truly task-local - no pubkey leaks between tasks.

```bash
cargo run --release --example signer_demo
```

**Expected output:**

```
[SIGNER] Demonstrating SignerContext thread-local isolation
[SIGNER] Task running in isolated context task=0 pubkey=7xKqR...
[SIGNER] Task running in isolated context task=1 pubkey=4mHjT...
[SIGNER] Task running in isolated context task=2 pubkey=9pLsW...
[SIGNER] Task 0 complete - signer isolated
[SIGNER] Task 1 complete - signer isolated
[SIGNER] Task 2 complete - signer isolated
[SIGNER] All tasks complete. SignerContext isolation verified.
```

All three pubkeys are different - each task generated an independent random keypair.

---

## `avm_demo` - AVM vs EVM Benchmark

**File:** `examples/avm_demo.rs`  
**API key:** Not required  
**Important:** Run with `--release` for meaningful timing

Runs 10 000 iterations of both execution engines and reports nanoseconds per operation
and the speedup factor.

```bash
cargo run --release --example avm_demo
```

**Expected output (hardware-dependent):**

```
[AVM] Starting AVM vs EVM execution benchmark
avm_ns_per_op=2 evm_ns_per_op=18 speedup_factor="9.0x"
[AVM] Benchmark complete - AVM is 9.0x faster than EVM
```

Debug builds omit inlining and heap-allocation optimisations, producing artificially
similar timings for both engines. The `--release` flag is essential for the results to
be meaningful.

---

## `jupiter_dry_run` - Jupiter Swap Simulation + Reactor Audit Log

**File:** `examples/jupiter_dry_run.rs`  
**API key:** Not required

Runs the full SOR → Jupiter swap simulation → Reactor GUI audit log pipeline without
any PEV phases. Useful for validating the on-chain execution path in isolation.

```bash
cargo run --release --example jupiter_dry_run
```

**Expected output:**

```
[SOR] Best route selected venue="Raydium" price=143.52 fee_bps=25 latency_ms=12
[JUPITER] Simulating swap venue="Raydium" price=143.52 amount=1.0 dry_run=true
[JUPITER] Swap simulation complete (DRY RUN) sig="SIM_3f8a21c0b94d5e70"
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

The `SIM_` signature hex changes on every run (random `u64`).

---

## Summary

| Example | API key | Release recommended | What it exercises |
|---|---|---|---|
| `sor_demo` | No | No | SOR fan-out, cost ranking, Route struct |
| `signer_demo` | No | No | `task_local!` isolation, `with_signer()` |
| `avm_demo` | No | **Yes** | AVM benchmark timing, speedup ratio |
| `jupiter_dry_run` | No | No | SOR → Jupiter → Reactor audit log |
