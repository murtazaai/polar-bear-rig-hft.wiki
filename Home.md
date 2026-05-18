# polar-bear-rig-hft - Project Wiki

> **Polar Bear Systems** · Technology Lead · [Murtaza Ali Imtiaz](https://github.com/murtazaai) · July 2019 – present
> Proprietary software - see [LICENSE](https://github.com/murtazaai/polar-bear-rig-hft/blob/main/LICENSE)

[![Rust](https://img.shields.io/badge/rust-1.85.0+-orange)](https://www.rust-lang.org/)
[![Edition](https://img.shields.io/badge/Edition-2024-blue)](https://doc.rust-lang.org/edition-guide/)
[![rig-core](https://img.shields.io/badge/rig--core-0.36+-purple)](https://rig.rs)
[![Solana](https://img.shields.io/badge/Solana-Devnet-9945FF)](https://solana.com)
[![License: PBS](https://img.shields.io/badge/license-PBS-blue)](https://github.com/murtazaai/polar-bear-rig-onchain/blob/main/LICENSE-PBS)

---

## What is this project?

`polar-bear-rig-hft` is a production-grade **Rust HFT agent framework** built on
[Rig (ARC)](https://rig.rs) - the high-performance Rust-native alternative to Python LLM
frameworks. It combines LLM-driven agentic pipelines with on-chain DeFi execution on Solana,
enabling **statefully supervised, multi-step agent workflows** with full **PEV loop governance**
across the Agentic Web.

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
| [Architecture](./Architecture.md) | Layer diagram, module map, full data-flow, lib vs bin design |
| [PEV Loop](./PEV-Loop.md) | Plan → Execute → Verify phases, types, retry logic, tests |
| [Smart Order Routing](./Smart-Order-Routing.md) | Cost metric, concurrent venue comparison, production upgrade |
| [On-Chain Execution](./On-Chain-Execution.md) | SignerContext isolation, Jupiter dry-run, security boundary |
| [AVM and Reactor](./AVM-and-Reactor.md) | JIT benchmark, Reactor GUI audit log |
| [Configuration](./Configuration.md) | Environment variables, CLI flags, tooling files |
| [API Reference](./API-Reference.md) | All public types, functions, and constants |
| [Build and Test](./Build-and-Test.md) | Prerequisites, build profiles, full test inventory |
| [Examples](./Examples.md) | Four standalone runnable examples |
| [Bug Fixes and Build History](./Bug-Fixes-and-Build-History.md) | All 18 fixes with root causes and diffs |
| [Development Guide](./Development-Guide.md) | Extending stubs, production checklist, code style |

---

## Quick start

```text
git clone https://github.com/murtazaai/polar-bear-rig-hft
cd polar-bear-rig-hft
cp .env.example .env        # set ANTHROPIC_API_KEY=sk-ant-...
cargo build --release
cargo run --release -- --mode full --pair SOL/USDC --amount 1.0
cargo test                  # all deterministic tests - no API key needed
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
