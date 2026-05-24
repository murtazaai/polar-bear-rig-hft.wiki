# Examples

Four standalone runnable examples live in `examples/`. All four run without an
`ANTHROPIC_API_KEY` - no API account is needed for any of them.

---

## `sor_demo.rs` - Smart Order Routing

```text
cargo run --example sor_demo
```

Queries all three venues concurrently and prints the winning route:

```text
┌─────────────────────────────────────┐
│  SOR Result                         │
├─────────────────────────────────────┤
│  Venue:                    Raydium  │
│  Price:              143.5200 USDC  │
│  Fee:                      25 bps   │
│  Eff. cost:          143.8788 USDC  │
│  Latency:                   14 ms   │
└─────────────────────────────────────┘
```

---

## `signer_demo.rs` - SignerContext isolation

```text
cargo run --example signer_demo
```

Spawns three concurrent Tokio tasks; each holds an independent `LocalSolanaSigner` in
its task-local slot. `Config::from_env()` succeeds unconditionally - no API key or
special setup is required.

```text
[SIGNER] Demonstrating SignerContext thread-local isolation
[SIGNER] Task running in isolated context  task=0  pubkey=7xKX...
[SIGNER] Task running in isolated context  task=1  pubkey=3mQP...
[SIGNER] Task running in isolated context  task=2  pubkey=9nFR...
[SIGNER] All tasks complete. SignerContext isolation verified.
SignerContext isolation demo complete.
```

---

## `avm_demo.rs` - AVM vs EVM benchmark

```text
cargo run --example avm_demo --release
```

Run with `--release` - debug builds disable optimisations and do not reflect real speedups.

```text
[AVM] Starting AVM vs EVM execution benchmark
[AVM] Benchmark complete - AVM is 9.3x faster than EVM
      avm_ns_per_op=2  evm_ns_per_op=19  speedup_factor="9.3x"
AVM benchmark demo complete.
```

---

## `jupiter_dry_run.rs` - Jupiter swap + Reactor audit log

```text
cargo run --example jupiter_dry_run
```

Simulates a SOL → USDC swap through Orca, prints the `SwapResult` table, then emits the
full Reactor GUI audit log:

```text
┌──────────────────────────────────────────┐
│  Jupiter Dry-Run Result                  │
├──────────────────────────────────────────┤
│  Signature:  SIM_3fa8c1d2e5b07496        │
│  Input:      1.000000 SOL                │
│  Output:     143.4800 USDC               │
│  Fee:        0.003000 SOL                │
│  Dry run:    true                        │
└──────────────────────────────────────────┘

── Reactor GUI Audit Log ───────────────────
[REACTOR GUI] ╔══════════════════════════════════════╗
[REACTOR GUI] ║  Smart Contract Deployment Audit Log ║
[REACTOR GUI] ╚══════════════════════════════════════╝
...
[REACTOR GUI] ║  Audit log complete. Zero errors.    ║
[REACTOR GUI] ╚══════════════════════════════════════╝
```

---

## Adding a `pev_demo` example (requires API key)

```rust
// examples/pev_demo.rs
use anyhow::Result;
use polar_bear_rig_hft::{config::Config, pev};

#[tokio::main]
async fn main() -> Result<()> {
    dotenvy::dotenv().ok();
    let cfg = Config::from_env()?;
    let result = pev::run(&cfg, "SOL/USDC", 1.0).await?;
    println!(
        "passed={} score={:.2} retries={}",
        result.passed, result.verify_score, result.retries
    );
    Ok(())
}
```

```text
cargo run --example pev_demo
```

Or run in offline stub mode without a key:

```text
# Force stub mode via environment variable
SKIP_LLM=1 cargo run --example pev_demo
```
