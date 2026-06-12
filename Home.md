# polar-bear-rig-hft Wiki

**Optimal High-Frequency Trading Platform - Rig (Rust Inference Gateway / ARC)**

> **Polar Bear (🍨)** · Technology Lead: [Murtaza Ali Imtiaz](https://github.com/murtazaai) · July 2019 – Present

---

## What is polar-bear-rig-hft?

A production-grade Rust platform that combines LLM-driven agentic decision-making
with on-chain Solana DeFi execution. The platform compiles as both a **library** and a
**binary** from a single crate, powered by
[rig-core](https://crates.io/crates/rig-core) (Rig / ARC - the Rust Inference Gateway).

The full pipeline in one line:

```
PEV Loop (Haiku plan → Sonnet execute → Haiku verify)
  → SOR (Raydium | Orca | Serum, concurrent)
  → Jupiter dry-run swap (SignerContext isolated)
  → AVM audit log (Reactor GUI)
```

All subsystems run offline without an `ANTHROPIC_API_KEY`. The PEV phases
substitute deterministic stubs; every other subsystem is always live.

---

## Wiki Pages

| Page | Contents |
|---|---|
| [Architecture](Architecture) | System design, data-flow diagram, module map, key decisions |
| [PEV Loop](PEV-Loop) | Plan → Execute → Verify; task types; model selection; retry logic; stubs |
| [Smart Order Routing](Smart-Order-Routing) | Fan-out strategy; cost formula; venue table; Route struct; fallback |
| [On-Chain Execution](On-Chain-Execution) | SignerContext; task-local keypair isolation; Jupiter simulation; SwapResult |
| [AVM and Reactor](AVM-and-Reactor) | AVM vs EVM benchmark; Reactor GUI audit log; 3-phase trace |
| [Configuration](Configuration) | Env vars; Config struct; CLI flags; offline stub mode; log level |
| [Build and Test](Build-and-Test) | Prerequisites; build commands; full test inventory; lint; docs; examples |
| [API Reference](API-Reference) | Public types, functions, and constants across all modules |
| [Development Guide](Development-Guide) | Code style; adding venue adapters; CI pipeline; Zed IDE setup |
| [Examples](Examples) | Four standalone example binaries with expected output |
| [Bug Fixes and Build History](Bug-Fixes-and-Build-History) | All 18 bug fixes with root-cause analysis |

---

## Quick Navigation

**I want to…**

- **Run immediately** → [Build and Test § Quick Start](Build-and-Test#quick-start)
- **Understand the architecture** → [Architecture](Architecture)
- **Know which models are used and why** → [PEV Loop § Model Selection](PEV-Loop#model-selection)
- **See the SOR cost formula** → [Smart Order Routing § Cost Formula](Smart-Order-Routing#cost-formula)
- **Understand SignerContext** → [On-Chain Execution § SignerContext](On-Chain-Execution#signercontext)
- **Set environment variables** → [Configuration § Environment Variables](Configuration#environment-variables)
- **Run tests without an API key** → [Build and Test § Offline Stub Mode](Build-and-Test#offline-stub-mode)
- **Configure Zed IDE** → [Development Guide § Zed IDE](Development-Guide#zed-ide-configuration)
- **Run coverage locally** → [Build and Test § Coverage](Build-and-Test#coverage-cargo-llvm-cov)
- **See all public API** → [API Reference](API-Reference)
- **Understand a build error** → [Bug Fixes and Build History](Bug-Fixes-and-Build-History)

---

## Repository

```
https://github.com/murtazaai/polar-bear-rig-hft
```

**MSRV:** Rust 1.93.1 · **Edition:** 2024 · **rig-core:** ^0.36 · **License:** PBS (Proprietary) · **CI:** [![CI](https://github.com/murtazaai/polar-bear-rig-hft/actions/workflows/ci.yml/badge.svg)](https://github.com/murtazaai/polar-bear-rig-hft/actions/workflows/ci.yml)
