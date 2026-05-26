# Development Guide

---

## Prerequisites

| Tool | Version | Install |
|---|---|---|
| Rust stable | ≥ 1.93.1 (MSRV) | `rustup update stable` |
| `rustfmt` | bundled | `rustup component add rustfmt` |
| `clippy` | bundled | `rustup component add clippy` |

---

## Setup

```bash
git clone https://github.com/murtazaai/polar-bear-rig-hft
cd polar-bear-rig-hft
cp .env.example .env
# Edit .env: optionally set ANTHROPIC_API_KEY=sk-ant-...
```

---

## Code Style

| Rule | Value | Enforced by |
|---|---|---|
| Edition | Rust 2024 | `Cargo.toml` |
| Max line width | 100 columns | `rustfmt.toml: max_width = 100` |
| Indentation | 4 spaces, no hard tabs | `rustfmt.toml` |
| Import grouping | Crate-level (`use rig::{…}`) | `rustfmt.toml: imports_granularity = "Crate"` |
| Import order | std → external → crate | `rustfmt.toml: group_imports = "StdExternalCrate"` |
| Trailing commas | Vertical (on multi-line) | `rustfmt.toml: trailing_comma = "Vertical"` |
| Newlines | Unix (`\n`) | `rustfmt.toml: newline_style = "Unix"` |
| Error propagation | `anyhow::Result<T>` + `?` | Convention; no `unwrap()` in library code |
| Doc comments | `//!` for module root; `///` for items | rustdoc convention |
| Macro sites | `//` not `///` | `rustdoc` cannot attach to macro invocation sites |

---

## Required rig-core Imports

All three PEV phase files (`plan.rs`, `execute.rs`, `verify.rs`) require:

```rust
use rig::{
    client::CompletionClient,
    // client::ProviderClient,   // uncomment if E0599 reappears
    completion::Prompt,
    providers::anthropic,
};
```

`CompletionClient` must be **imported** (not just mentioned) for `.agent()` to resolve.
`ProviderClient` is required by the rig provider-client pattern. Omitting either causes
`E0599: no method named 'agent'`. See [Bug Fixes #16–18](Bug-Fixes-and-Build-History).

---

## Adding a Venue Adapter (SOR)

1. Add the SDK crate to `Cargo.toml`:
   ```toml
   raydium-clmm-sdk = "..."
   ```
2. Implement the query function in the stub file (`src/sor/raydium.rs`):
   ```rust
   pub async fn query(pair: &str, amount: f64) -> anyhow::Result<Route> {
       // real SDK call here
   }
   ```
3. Re-export from `src/sor/mod.rs`:
   ```rust
   pub use raydium::query as query_raydium;
   ```
4. Replace the inline stub in `src/sor/router.rs` with an import and call.
5. Add a test in `tests/test_sor.rs`; optionally a live test in
   `tests/providers/anthropic.rs`.

---

## Adding a New CLI Mode

1. Add a variant to the `Mode` enum in `src/main.rs`:
   ```rust
   #[derive(Debug, Clone, ValueEnum)]
   enum Mode {
       // existing variants…
       MyNewMode,
   }
   ```
2. Add a match arm in `main()`:
   ```rust
   Mode::MyNewMode => {
       my_module::run(&cfg).await?;
   }
   ```
3. Implement `my_module::run()` in the appropriate `src/` submodule.

---

## CI Pipeline

`.github/workflows/ci.yml` runs on every push and pull request to `main`:

| Step | Command | What it enforces |
|---|---|---|
| 1 | `cargo fmt --all -- --check` | Code style (rustfmt.toml) |
| 2 | `cargo clippy --all-targets -- -D warnings` | Zero lint warnings (.clippy.toml) |
| 3 | `cargo build --release` | Release binary compiles |
| 4 | `SKIP_LLM=1 cargo test --workspace` | All deterministic tests pass |
| 5 | `RUSTDOCFLAGS="--cfg docsrs -D warnings" cargo doc` | Docs compile without warnings |
| 6 | MSRV check against Rust 1.93.1 | Minimum toolchain support |

Live provider tests (`#[ignore]`) are not run in CI because they require
`ANTHROPIC_API_KEY`.

---

## Zed IDE Configuration

Three project-local config files are provided in `.zed/`:

### `.zed/settings.json`

Wires rust-analyzer precisely to the project's tooling:

- `formatter: "language_server"` + `format_on_save: "on"` - uses the rustfmt bridge;
  `rustfmt.toml` is honoured on every save
- `check.command: "clippy"` with the exact extra args from `Cargo.toml`'s
  `[lints.clippy]` table - `all` + `pedantic`, with the three `allow` exemptions
  (`module_name_repetitions`, `must_use_candidate`, `missing_errors_doc`)
- `imports.granularity: "crate"` + `imports.group: true` - mirrors
  `imports_granularity = "Crate"` and `group_imports = "StdExternalCrate"`
- `procMacro.enable: true` - required for `tokio::main`, `clap` derive, `thiserror`, `mockall`
- Full inlay hints, semantic highlighting, hover actions, and code lenses

### `.zed/tasks.json` - 29 tasks

| Tag | Tasks |
|---|---|
| `build` | dev, release (RUSTFLAGS=native), check (all targets), clean |
| `test` | all (8-thread + nocapture variants), lib-only, 4 per-file tests, live providers |
| `lint` | clippy -D warnings, clippy --fix |
| `fmt` | apply, CI check-only |
| `doc` | open with private items, CI gate |
| `run` | all 5 binary modes (offline + live variants), all 4 examples |
| `ci` | one-shot local simulation of the full CI pipeline |

### `.zed/debug.json` - 15 CodeLLDB configurations

- **Main binary** (dev): all 5 modes with correct `args`, `env`, and `cwd`
- **Main binary** (release): `--skip-llm` + `DRY_RUN=true`
- **Integration tests**: `--no-run` build + glob program path for all 4 test files
- **Tooling**: type-check, clippy, doc CI gate, cargo clean

#### Schema notes for debug.json

- `build` accepts `command`, `args`, `cwd` only - **not** `env`
- `env` (environment for the launched process) goes at the **top level** of the config
  object, not inside `build`
- `SKIP_LLM=1` in `env` (top level) is the correct way to configure test debug sessions
- `RUSTDOCFLAGS` is set in top-level `env` for the doc CI gate entry

---

## Dependency Upgrade Notes

When upgrading dependencies, keep these constraints in mind:

| Constraint | Reason |
|---|---|
| `solana-sdk ^3` + `spl-token ^9` | Solana 3.x migrated to `ed25519-dalek ^2`; earlier versions pin `=1.0.1` which conflicts with rig-core |
| `rig-core ^0.36` | The `providers::anthropic` API and `CompletionClient` trait surface matches 0.36+ |
| `reqwest ^0.13` features `["json", "rustls"]` | In 0.13 the TLS feature was renamed from `rustls-tls` to `rustls` |
| `thiserror ^2` | Aligned with rig-core's own `thiserror` version |
| `MSRV = "1.93.1"` in `Cargo.toml` | Keep in sync with `.clippy.toml: msrv` and the CI MSRV check |

---

## Security Checklist

- `.env` is in `.gitignore` - never commit it
- `ANTHROPIC_API_KEY` grants full API access - rotate regularly
- `SOLANA_PRIVATE_KEY` is a high-value secret - use a secrets manager in production
- `DRY_RUN=true` by default - explicitly pass `--live` and set `DRY_RUN=false` for
  live transactions
- The `with_signer` pattern ensures keypairs never cross task boundaries
