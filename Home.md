# polar-bear-rig-hft - Project Wiki

> **Polar Bear Systems** · Technology Lead · [Murtaza Ali Imtiaz](https://github.com/murtazaai) · July 2019 – present
> Proprietary software - see [LICENSE](https://github.com/murtazaai/polar-bear-rig-hft/blob/main/LICENSE)

[![Rust](https://img.shields.io/badge/rust-1.93.1+-orange)](https://www.rust-lang.org/)
[![Edition](https://img.shields.io/badge/Edition-2024-blue)](https://doc.rust-lang.org/edition-guide/)
[![rig-core](https://img.shields.io/badge/rig--core-0.37-purple)](https://rig.rs)
[![Solana](https://img.shields.io/badge/Solana-Devnet%2FMainnet-9945FF)](https://solana.com)
[![License: PBS](https://img.shields.io/badge/license-PBS-blue)](LICENSE-PBS)

---

## What is this project?

`polar-bear-rig-hft` is a production-grade **Rust HFT agent framework** built on
[Rig (ARC)](https://rig.rs) - the high-performance Rust-native alternative to Python LLM
frameworks. It combines LLM-driven agentic pipelines with on-chain DeFi execution on Solana,
enabling **statefully supervised, multi-step agent workflows** with full **PEV loop governance**
across the Agentic Web.

**`ANTHROPIC_API_KEY` is optional.** When the key is absent (or `--skip-llm` is passed), every
PEV phase runs an offline deterministic stub so all four subsystems can be exercised without
any API account. SOR, SignerContext, and AVM always run without a key regardless.

The repository is published under a restricted proprietary licence as an engineering portfolio
evidence artifact for Polar Bear Systems.

---

## Full pipeline

```text
CLI (--mode full)
      │
      ▼
┌─────────────────────────────────────────────────────────────┐
│  1. PEV LOOP                                                │
│     Plan (Haiku) → Execute (Sonnet) → Verify (Haiku)       │
│     Stub path active when skip_llm=true (no key needed)    │
│     Retry up to 2× on verify score < 0.80                  │
├─────────────────────────────────────────────────────────────┤
│  2. SMART ORDER ROUTING                                     │
│     Raydium ─┐                                              │
│     Orca    ─┼─ tokio::join! → cost-adjusted ranking       │
│     Serum   ─┘                                              │
├─────────────────────────────────────────────────────────────┤
│  3. ON-CHAIN EXECUTION                                      │
│     SignerContext (task_local!) → Jupiter swap (dry-run)    │
├─────────────────────────────────────────────────────────────┤
│  4. AVM AUDIT LOG                                           │
│     Reactor GUI  ·  AVM vs EVM benchmark                   │
└─────────────────────────────────────────────────────────────┘
```

---

## Wiki pages

| Page | Contents |
|---|---|
| [Architecture](Architecture) | Layer diagram, module map, full data-flow, lib vs bin design |
| [PEV Loop](PEV-Loop) | Plan → Execute → Verify phases, offline stub mode, types, retry logic, tests |
| [Smart Order Routing](Smart-Order-Routing) | Cost metric, concurrent venue comparison, production upgrade |
| [On-Chain Execution](On-Chain-Execution) | SignerContext isolation, Jupiter dry-run, security boundary |
| [AVM and Reactor](AVM-and-Reactor) | JIT benchmark, Reactor GUI audit log |
| [Configuration](Configuration) | Environment variables, CLI flags, tooling files |
| [API Reference](API-Reference) | All public types, functions, and constants |
| [Build and Test](Build-and-Test) | Prerequisites, build profiles, full test inventory |
| [Examples](Examples) | Four standalone runnable examples |
| [Bug Fixes and Build History](Bug-Fixes-and-Build-History) | All 18 fixes with root causes and diffs |
| [Development Guide](Development-Guide) | Extending stubs, production checklist, code style |

---

## Quick start

```bash
# Prerequisites: Rust stable (rustup.rs)
git clone https://github.com/murtazaai/polar-bear-rig-hft
cd polar-bear-rig-hft
cp .env.example .env

# Optional: add a real key for live LLM execution
# ANTHROPIC_API_KEY=sk-ant-...

# Build
cargo build --release

# Run full pipeline - offline stub mode (no API key needed)
cargo run --release -- --mode full --skip-llm

# Run full pipeline - live LLM mode (requires ANTHROPIC_API_KEY)
cargo run --release -- --mode full --pair SOL/USDC --amount 1.0

# Run individual subsystems (never need an API key)
cargo run --release -- --mode sor
cargo run --release -- --mode signer
cargo run --release -- --mode reactor

# Tests (no API key needed)
cargo test
cargo clippy -- -D warnings
```

---

## Tech stack

| Layer | Technology |
|---|---|
| AI agent framework | `rig-core ^0.36` |
| Plan / Verify model | `claude-haiku-4-5` (low cost) |
| Execute model | `claude-sonnet-4-6` (high capability) |
| Async runtime | `tokio ^1` |
| Blockchain | Solana devnet · `solana-sdk ^3` |
| Cryptography | `ed25519-dalek ^2` · `k256 ^0.13` |
| HTTP / TLS | `reqwest ^0.13` with `rustls` |
| CLI | `clap ^4` |
| Logging | `tracing` + `tracing-subscriber` |
| Serialisation | `serde` + `serde_json` |
| Error handling | `anyhow ^1` · `thiserror ^2` |
| Rust edition | **2024** · MSRV **1.93.1** |
