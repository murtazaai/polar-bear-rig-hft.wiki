# Configuration

All runtime configuration is loaded from environment variables by `Config::from_env()`.
The binary calls `dotenvy::dotenv()` before `Config::from_env()` to load `.env` from disk.

---

## Environment variables

| Variable | Required | Default | Description |
|---|---|---|---|
| `ANTHROPIC_API_KEY` | No | `""` | API key for rig-core Anthropic calls. When absent, `skip_llm` is set to `true` and every PEV phase runs its offline stub. |
| `SKIP_LLM` | No | `false` | Set to `1` or `true` to force stub mode even when a key is present. |
| `SOLANA_RPC_URL` | No | `https://api.devnet.solana.com` | Solana JSON-RPC endpoint. |
| `SOLANA_PRIVATE_KEY` | No | `DEMO_KEY_PLACEHOLDER` | Base-58 encoded keypair for signing. |
| `DRY_RUN` | No | `true` | When `true`, all on-chain operations are simulated. |

---

## Setup

```text
cp .env.example .env
# Optional: set ANTHROPIC_API_KEY=sk-ant-... for live LLM execution
# Omit it entirely to use offline stub mode with no API calls
```

`.env.example` (all variables are optional):
```text
ANTHROPIC_API_KEY
SOLANA_RPC_URL
SOLANA_PRIVATE_KEY
DRY_RUN
```

---

## `Config` struct (`src/config.rs`)

```rust
#[derive(Debug, Clone)]
pub struct Config {
    /// Anthropic API key. Empty string when ANTHROPIC_API_KEY is not set.
    pub anthropic_api_key: String,

    /// When true, every PEV phase (Plan / Execute / Verify) uses its offline
    /// stub instead of calling the Anthropic API.
    /// Set automatically when anthropic_api_key is empty or SKIP_LLM=1.
    /// Also set programmatically by main.rs when --skip-llm is passed.
    pub skip_llm: bool,

    pub solana_rpc_url: String,
    pub solana_private_key: String,
    pub dry_run: bool,
}

impl Config {
    /// Always returns Ok - every variable has a safe default.
    /// Sets skip_llm=true when ANTHROPIC_API_KEY is absent or SKIP_LLM=1.
    pub fn from_env() -> Result<Self>

    /// Returns true when a non-empty ANTHROPIC_API_KEY is available.
    pub fn has_api_key(&self) -> bool
}
```

**`from_env()` is infallible.** Unlike the previous version it never returns `Err` - all
variables have safe defaults and the absence of `ANTHROPIC_API_KEY` activates stub mode
rather than causing an error.

---

## CLI flags

| Flag | Type | Default | Description |
|---|---|---|---|
| `--mode` / `-m` | `Mode` | `full` | Which subsystem(s) to run. |
| `--skip-llm` | flag | off | Force offline stub mode for PEV phases, even when a key is set. Implied automatically when `ANTHROPIC_API_KEY` is absent. |
| `--live` | flag | off | Enable live on-chain transactions. |
| `--pair` / `-p` | `String` | `SOL/USDC` | Trading pair. |
| `--amount` / `-a` | `f64` | `1.0` | Base-token amount. |

### Modes

| Mode | What runs | API key needed? |
|---|---|---|
| `full` | PEV loop → SOR → on-chain swap → AVM audit log | No (stub mode) / Yes (live LLM) |
| `pev` | PEV loop only | No (stub) / Yes (live) |
| `sor` | Smart Order Routing only | No |
| `signer` | SignerContext isolation demo | No |
| `reactor` | AVM benchmark only | No |

---

## Offline stub mode

When `skip_llm` is `true` (either because `ANTHROPIC_API_KEY` is absent, `SKIP_LLM=1` is
set, or `--skip-llm` is passed on the CLI):

- **Plan** - returns `default_tasks()` immediately; no network call.
- **Execute** - returns a deterministic `ExecuteOutput` stub; `confidence = 0.90`.
- **Verify** - returns `(0.90, "Stub verification: all criteria assumed met", true)`; always passes.

All other subsystems (SOR, SignerContext, AVM, Jupiter dry-run) are unaffected.

---

## Log level

Default directive: `polar_bear_rig_hft=debug`. Override at runtime:

```text
RUST_LOG=debug cargo run --release -- --mode full
RUST_LOG=polar_bear_rig_hft=trace cargo run --release -- --mode pev
```

---

## Tooling configuration files

| File | Purpose |
|---|---|
| `rustfmt.toml` | 100-col width, Rust 2024 edition, crate-level import grouping |
| `.clippy.toml` | MSRV 1.93.1, cognitive-complexity 30, API-breakage protection |
| `.github/workflows/ci.yml` | fmt → clippy → build → test → docs → MSRV 1.93.1 |

---

## Security notes

- **Never commit `.env`** - it is listed in `.gitignore`.
- `SOLANA_PRIVATE_KEY` is a high-value secret. Load from a secrets manager in production.
- `ANTHROPIC_API_KEY` grants full API access. Treat it as a top-tier secret.
