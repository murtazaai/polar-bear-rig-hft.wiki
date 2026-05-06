# Configuration

All runtime configuration is loaded from environment variables by `Config::from_env()`.
The binary calls `dotenvy::dotenv()` before `Config::from_env()` to load `.env` from disk.

---

## Environment variables

| Variable | Required | Default | Description |
|---|---|---|---|
| `ANTHROPIC_API_KEY` | Yes | — | API key for all rig-core Anthropic client calls |
| `SOLANA_RPC_URL` | No | `https://api.devnet.solana.com` | Solana JSON-RPC endpoint |
| `SOLANA_PRIVATE_KEY` | No | `DEMO_KEY_PLACEHOLDER` | Base-58 encoded keypair for signing |
| `DRY_RUN` | No | `true` | When `true`, all on-chain operations are simulated |

---

## Setup

```text
cp .env.example .env
# Edit .env: set ANTHROPIC_API_KEY=sk-ant-...
```

`.env.example`:
```text
ANTHROPIC_API_KEY=your_key_here
SOLANA_RPC_URL=https://api.devnet.solana.com
SOLANA_PRIVATE_KEY=DEMO_KEY_PLACEHOLDER
DRY_RUN=true
```

---

## `Config` struct (`src/config.rs`)

```rust
#[derive(Debug, Clone)]
pub struct Config {
    pub anthropic_api_key: String,
    pub solana_rpc_url: String,
    pub solana_private_key: String,
    pub dry_run: bool,
}

impl Config {
    /// Returns Err only when ANTHROPIC_API_KEY is absent.
    pub fn from_env() -> Result<Self>
}
```

---

## CLI flags

| Flag | Type | Default | Description |
|---|---|---|---|
| `--mode` / `-m` | `Mode` | `full` | Which subsystem(s) to run |
| `--live` | flag | off | Enable live on-chain transactions |
| `--pair` / `-p` | `String` | `SOL/USDC` | Trading pair |
| `--amount` / `-a` | `f64` | `1.0` | Base-token amount |

### Modes

| Mode | What runs |
|---|---|
| `full` | PEV loop -> SOR -> on-chain swap -> AVM audit log |
| `pev` | PEV loop only |
| `sor` | Smart Order Routing only |
| `signer` | SignerContext isolation demo |
| `reactor` | AVM benchmark only |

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
| `.clippy.toml` | MSRV 1.85.0, cognitive-complexity 30, API-breakage protection |
| `.github/workflows/ci.yml` | fmt -> clippy -> build -> test -> docs -> MSRV 1.85.0 |

---

## Security notes

- **Never commit `.env`** — it is listed in `.gitignore`.
- `SOLANA_PRIVATE_KEY` is a high-value secret. Load from a secrets manager in production.
- `ANTHROPIC_API_KEY` grants full API access. Treat it as a top-tier secret.
