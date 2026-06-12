# Configuration

All runtime configuration is loaded from environment variables by `Config::from_env()`.
The binary calls `dotenvy::dotenv()` before `Config::from_env()` to load `.env` from
disk, so variables can be set in either `.env` or the shell.

---

## Environment Variables

All variables are **optional**. `Config::from_env()` is infallible - it never returns
`Err` because every variable has a safe default. Absence of `ANTHROPIC_API_KEY`
activates stub mode rather than causing an error.

| Variable | Default | Description |
|---|---|---|
| `ANTHROPIC_API_KEY` | `""` (empty) | Anthropic API key for rig-core. When absent, `skip_llm` is set to `true` and every PEV phase runs its offline stub. |
| `SKIP_LLM` | `false` | Set to `1` or `true` to force stub mode even when a key is present. |
| `SOLANA_RPC_URL` | `https://api.devnet.solana.com` | Solana JSON-RPC endpoint. Use `https://api.mainnet-beta.solana.com` for mainnet. |
| `SOLANA_PRIVATE_KEY` | `DEMO_KEY_PLACEHOLDER` | Base-58 encoded Solana keypair for signing. In production, load from a secrets manager. |
| `DRY_RUN` | `true` | When `true`, all on-chain operations are simulated. No real transactions are signed or broadcast. |

---

## Setup

```bash
cp .env.example .env
# Edit .env:
# ANTHROPIC_API_KEY=sk-ant-...      (optional - leave blank for stub mode)
# SOLANA_RPC_URL=https://...        (optional - devnet by default)
# SOLANA_PRIVATE_KEY=<base58-key>   (optional - random key in demo)
# DRY_RUN=true                      (optional - true by default)
```

`.env.example` contains all variables with minimal annotation:

```text
ANTHROPIC_API_KEY
SOLANA_RPC_URL
SOLANA_PRIVATE_KEY
DRY_RUN
```

---

## `Config` Struct (`src/config.rs`)

```rust
#[derive(Debug, Clone)]
pub struct Config {
    /// Anthropic API key. Empty string when ANTHROPIC_API_KEY is not set.
    pub anthropic_api_key: String,

    /// When true, every PEV phase uses its offline stub instead of calling the
    /// Anthropic API. Set automatically when anthropic_api_key is empty or
    /// SKIP_LLM=1. Also set programmatically by main.rs when --skip-llm is passed.
    pub skip_llm: bool,

    /// Solana JSON-RPC endpoint. Defaults to devnet.
    pub solana_rpc_url: String,

    /// Base-58 encoded keypair for signing. Demo generates a random key when absent.
    pub solana_private_key: String,

    /// When true, all on-chain operations are simulated.
    pub dry_run: bool,
}
```

### `skip_llm` activation logic

```rust
let env_skip = std::env::var("SKIP_LLM").is_ok_and(|v| v == "1" || v == "true");
let skip_llm = anthropic_api_key.is_empty() || env_skip;
```

`skip_llm` is `true` when:
- `ANTHROPIC_API_KEY` is absent or empty, **or**
- `SKIP_LLM=1` or `SKIP_LLM=true` is set, **or**
- `--skip-llm` is passed on the CLI (set in `main.rs` after `from_env()`)

### Key methods

```rust
/// Always returns Ok - every variable has a safe default.
pub fn from_env() -> Result<Self>

/// Returns true when a non-empty ANTHROPIC_API_KEY is available.
pub fn has_api_key(&self) -> bool
```

---

## CLI Flags

Parsed by `clap` derive in `src/main.rs`.

| Flag | Short | Type | Default | Description |
|---|---|---|---|---|
| `--mode` | `-m` | `Mode` enum | `full` | Which subsystem(s) to exercise |
| `--pair` | `-p` | `String` | `"SOL/USDC"` | Trading pair forwarded to SOR and PEV |
| `--amount` | `-a` | `f64` | `1.0` | Base-token amount to trade |
| `--skip-llm` | - | flag | `false` | Force offline stub mode for PEV phases |
| `--live` | - | flag | `false` | Enable live on-chain transactions |

### Mode values

| `--mode` | Subsystems run | API key required? |
|---|---|---|
| `full` | PEV → SOR → Jupiter swap → AVM audit log | No (stub) / Yes (live LLM) |
| `pev` | PEV loop only | No (stub) / Yes (live LLM) |
| `sor` | Smart Order Routing only | No |
| `signer` | SignerContext isolation demo | No |
| `reactor` | AVM benchmark + Reactor audit log | No |

---

## Offline Stub Mode

When `skip_llm = true`:

| Phase | Stub behaviour |
|---|---|
| **Plan** | Returns `default_tasks()` immediately - 4 canonical tasks |
| **Execute** | Returns fixed `ExecuteOutput`; `confidence = 0.90`; `[STUB]` prefix |
| **Verify** | Returns `(0.90, "Stub verification: all criteria assumed met", true)` |

SOR, SignerContext, Jupiter dry-run, and AVM are **never** affected by stub mode.

### Activating stub mode

| Method | When to use |
|---|---|
| Leave `ANTHROPIC_API_KEY` blank in `.env` | Default - no key provisioned |
| `--skip-llm` CLI flag | Force stub for one `cargo run` |
| `SKIP_LLM=1 cargo run` | Force stub via environment for one run |
| `SKIP_LLM=1` set in `.env` | Always-on stub for an entire checkout |

> **Critical for `cargo test`:** `--skip-llm` is a clap flag on the compiled binary.
> **Never** pass it after `--` in a `cargo test` command - the test harness uses getopts
> and will reject it:
>
> ```text
> cargo test -- --skip-llm   # ✗ WRONG - "Unrecognized option: 'skip-llm'"
> SKIP_LLM=1 cargo test      # ✓ correct
> ```
>
> The `.zed/tasks.json` and `.zed/debug.json` files already inject `SKIP_LLM=1` into
> every test task.

---

## Log Level

Default directive: `polar_bear_rig_hft=debug` (set in `main.rs`).

Override at runtime with `RUST_LOG`:

```bash
# All crates at debug
RUST_LOG=debug cargo run --release -- --mode full

# Trace-level for the PEV loop
RUST_LOG=polar_bear_rig_hft=trace cargo run --release -- --mode pev

# Info only (quieter output)
RUST_LOG=info cargo run --release -- --mode full --skip-llm
```

---

## Security Notes

- **Never commit `.env`** - it is listed in `.gitignore`.
- `ANTHROPIC_API_KEY` grants full Anthropic API access. Treat it as a top-tier secret.
- `SOLANA_PRIVATE_KEY` is a high-value secret. In production, load it from a dedicated
  secrets manager (AWS Secrets Manager, HashiCorp Vault, etc.) rather than a `.env` file.

---

## Tooling Configuration Files

| File | Purpose |
|---|---|
| `rustfmt.toml` | 100-col width, Rust 2024 edition, crate-level import grouping; `unstable_features = true` (nightly-only options; run `cargo +nightly fmt`) |
| `.clippy.toml` | MSRV 1.93.1, `cognitive-complexity-threshold = 30`, `too-many-arguments-threshold = 10`, `avoid-breaking-exported-api = true` |
| `.zed/settings.json` | rust-analyzer configured to match `rustfmt.toml` and `.clippy.toml`; format-on-save; import grouping; inlay hints |
| `.zed/tasks.json` | 36 Zed tasks: build, test, lint, fmt (`+nightly`), coverage (7 tasks), doc, run (all modes + examples), CI simulation |
| `.zed/debug.json` | 19 CodeLLDB debug configurations: all binary modes (dev + release), all 4 test files, 4 coverage entries, tooling checks |
