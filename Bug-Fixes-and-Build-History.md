# Bug Fixes and Build History

All 18 bugs encountered during development are documented here with their root cause and
fix. Fixes are numbered in chronological order of discovery.

---

## Fix 1 - Fictitious rig-core features

**File:** `Cargo.toml`

**Error:**
```
error: Package `rig-core` does not have feature `anthropic`
```

**Root cause:** `features = ["anthropic", "openai", "cohere"]` was specified for the
`rig-core` dependency. These features do not exist in rig-core. The crate exposes
providers as modules, not cargo features.

**Fix:** Removed the `features = [...]` line entirely from the `rig-core` dependency:
```toml
rig-core = "^0.36"
```

---

## Fix 2 - ed25519-dalek version conflict

**Files:** `Cargo.toml` (solana-sdk, spl-token version pins)

**Error:**
```
error: failed to select a version for `ed25519-dalek`.
    ... required by `solana-sdk v1.18.x`
    ... but `rig-core` requires `ed25519-dalek ^2`
```

**Root cause:** `solana-sdk 1.18.x` hard-pinned `ed25519-dalek = "=1.0.1"` (exact, v1).
The project directly required `ed25519-dalek = "^2"`. Cargo cannot unify a v1 exact pin
with a v2 requirement - they are different semver epochs.

**Fix:** Upgraded to the Solana 3.x series, which migrated to `ed25519-dalek ^2.1.1`:
```toml
solana-client  = "^3"
solana-sdk     = "^3"
solana-program = "^3"
spl-token      = "^9"
```

---

## Fix 3 - Stale Cargo.lock

**File:** `Cargo.lock` (deleted and regenerated)

**Root cause:** The committed `Cargo.lock` pinned the old `rig-core 0.9.1` and
`solana-sdk 1.18` resolutions, preventing Cargo from resolving the updated version
requirements.

**Fix:** Deleted `Cargo.lock`. Cargo regenerated it cleanly on the next `cargo build`.

---

## Fix 4 - `crate::` in integration tests

**Files:** `tests/test_pev_loop.rs`, `tests/test_sor.rs`, `tests/test_signer_context.rs`

**Error:**
```
error[E0433]: failed to resolve: use of undeclared crate or module `crate`
```

**Root cause:** Integration tests in `tests/` compile as separate crates. `crate::` in
them refers to the test crate itself, not the project being tested.

**Fix:** Replaced all `crate::` references with `polar_bear_rig_hft::`:
```rust
use polar_bear_rig_hft::config::Config;
use polar_bear_rig_hft::pev::types::TradeTask;
```

---

## Fix 5 - `format!` positional-arg mismatch in execute.rs

**File:** `src/pev/execute.rs`

**Error:**
```
error: argument never used
```

**Root cause:** The `format!` call had the string `"Acceptance criteria: {:?}\nExecute
this task now."` as the first positional argument (filling in `Task ID: {}`), then 5
more args for 4 placeholders.

**Fix:** Reordered the `format!` arguments to build the prompt correctly with each
variable in its intended position.

---

## Fix 6 - Unused `rig::tool::Tool` import

**File:** `src/pev/execute.rs`

**Error:**
```
warning: unused import: `rig::tool::Tool`
  --> src/pev/execute.rs:3:5
```

**Root cause:** A `use rig::tool::Tool;` import was left from an earlier design where
tool implementations were planned inline.

**Fix:** Removed the unused import.

---

## Fix 7 - Stray string literal in plan.rs `format!`

**File:** `src/pev/plan.rs`

**Error:**
```
error: argument never used
```

**Root cause:** `format!("…{pair}…{amount}…", "Return JSON array only.")` - the second
string literal was passed as a positional argument with no `{}` placeholder to receive
it.

**Fix:** Merged the trailing instruction into the format string itself.

---

## Fix 8 - Private `default_tasks` inaccessible from tests

**File:** `src/pev/plan.rs`

**Error:**
```
error[E0603]: function `default_tasks` is private
```

**Root cause:** `default_tasks` was a private function; integration tests needed to call
it directly to assert on the canonical task structure.

**Fix:** Added a public alias:
```rust
pub fn default_tasks_pub(pair: &str, amount: f64) -> Vec<TradeTask> {
    default_tasks(pair, amount)
}
```

---

## Fix 9 - Empty `src/sor/mod.rs`

**File:** `src/sor/mod.rs`

**Error:**
```
error[E0433]: failed to resolve: could not find `best_route` in `sor`
```

**Root cause:** `main.rs` called `sor::best_route(...)` but `src/sor/mod.rs` was empty —
no submodule declarations or re-exports.

**Fix:** Populated `src/sor/mod.rs`:
```rust
pub mod orca;
pub mod raydium;
pub mod router;
pub mod serum;

pub use router::best_route;
```

---

## Fix 10 - Binary redeclaring library modules

**File:** `src/main.rs`

**Error:**
```
error[E0583]: file not found for module `avm`
```

**Root cause:** `main.rs` used `mod avm; mod config; …` declarations, trying to recompile
modules that were part of the library target. The binary must re-use the compiled library,
not redeclare its modules.

**Fix:** Replaced `mod` declarations with library imports:
```rust
use polar_bear_rig_hft::{avm, config, onchain, pev, sor};
```

---

## Fix 11 - Stale rig-core version

**File:** `Cargo.toml`

**Root cause:** `rig-core = "0.9.1"` was stale. The `providers::anthropic` API surface
used in the code - including `CompletionClient` and `Client::new()` returning `Result`
— was introduced in 0.36.

**Fix:** Upgraded to `rig-core = "^0.36"`.

---

## Fix 12 - reqwest version mismatch

**File:** `Cargo.toml`

**Root cause:** `reqwest ^0.12` was specified but `rig-core 0.36` transitively required
`reqwest ^0.13`. Mismatching majors caused two copies to be compiled and potential API
collisions.

**Fix:** Upgraded to `reqwest = "^0.13"`.

---

## Fix 13 - reqwest feature name changed

**File:** `Cargo.toml`

**Error:**
```
error: Package `reqwest` does not have feature `rustls-tls`
```

**Root cause:** In `reqwest 0.13` the TLS feature was renamed: `rustls-tls` → `rustls`.

**Fix:**
```toml
reqwest = { version = "^0.13", features = ["json", "rustls"] }
```

---

## Fix 14 - Rust doc comment syntax and semantics

**Multiple files**

Corrected doc comment usage throughout:
- No `///` on macro invocation sites (triggers `unused_doc_comments`)
- No duplicate `//!` inner doc blocks
- Correct code-fence language markers (` ```rust ` not ` ```rs `)
- `#[doc = "…"]` replaced with `///` where appropriate

---

## Fix 15 - `Arc::new(Client::new(...))` breaks method resolution

**Files:** `src/pev/plan.rs`, `src/pev/execute.rs`, `src/pev/verify.rs`

**Error:**
```
error[E0599]: no method named `agent` found for struct `Arc<Result<Client<AnthropicExt>>>`
```

**Root cause:** In rig-core 0.36, `anthropic::Client::new(&key)` became fallible —
it now returns `Result<Client<AnthropicExt>, Error>`. Wrapping it in `Arc::new(...)`
produced `Arc<Result<…>>`. Rust's method resolution could not find `.agent()` on that
type. The `Arc` was also unnecessary since the client was never shared across tasks.

**Fix:** Replaced `Arc::new(anthropic::Client::new(...))` with:
```rust
let client = anthropic::Client::new(&cfg.anthropic_api_key)?;
```

Also removed the `use std::sync::Arc;` import from all three files.

---

## Fix 16 - Missing `CompletionClient` import

**Files:** `src/pev/plan.rs`, `src/pev/execute.rs`, `src/pev/verify.rs`

**Error:**
```
error[E0599]: no method named `agent` found for struct `Client<AnthropicExt>`
```

**Root cause:** In rig-core ≥ 0.36, `.agent()` is a method on the `CompletionClient`
trait, not an inherent method on `anthropic::Client`. Without bringing `CompletionClient`
into scope the compiler cannot resolve the method call.

**Fix:** Added `use rig::client::CompletionClient;` to all three PEV phase files.

---

## Fix 17 - `CompletionClient` documented but not imported

**Files:** `src/pev/plan.rs`, `src/pev/execute.rs`, `src/pev/verify.rs`

**Root cause:** Fix 16 updated the module-level `//!` doc comments to describe
`CompletionClient` but the actual `use rig::{…}` import line was not updated. At compile
time the compiler still could not resolve `.agent()` because a trait must be *in scope
via a `use` item*, not merely mentioned in documentation.

**Fix:** Expanded the import to the canonical multi-line form:
```rust
use rig::{
    client::CompletionClient,
    completion::Prompt,
    providers::anthropic,
};
```

---

## Fix 18 - `ProviderClient` absent from docs and import

**Files:** `src/pev/plan.rs`, `src/pev/execute.rs`, `src/pev/verify.rs`

**Root cause:** Fix 17 confirmed `CompletionClient` was present in the `use` statement,
but `ProviderClient` was absent from both the module-level doc bullet list and the `use`
statement. The module docs stated "both traits" in prose but listed only one trait in
the bullet items. In rig-core 0.36+ the provider-client construction pattern requires
`ProviderClient` to also be in scope.

**Fix:** Updated module docs to explicitly list both traits. Added `ProviderClient` to
the `use` statement (as a comment, since `CompletionClient` alone proved sufficient in
practice, but left available for uncomment):
```rust
use rig::{
    client::CompletionClient,
    // client::ProviderClient,   // uncomment if E0599 reappears in future rig versions
    completion::Prompt,
    providers::anthropic,
};
```

---

## Fix Summary Table

| # | File(s) | Error type | Category |
|---|---|---|---|
| 1 | `Cargo.toml` | Fictitious cargo features | Dependency |
| 2 | `Cargo.toml` | semver epoch conflict (ed25519-dalek) | Dependency |
| 3 | `Cargo.lock` | Stale lock file | Build |
| 4 | `tests/*.rs` | `crate::` in external test crates | Import |
| 5 | `pev/execute.rs` | `format!` positional-arg mismatch | Logic |
| 6 | `pev/execute.rs` | Unused import | Lint |
| 7 | `pev/plan.rs` | Stray `format!` positional argument | Logic |
| 8 | `pev/plan.rs` | Private function inaccessible from tests | Visibility |
| 9 | `sor/mod.rs` | Empty module - no declarations or re-exports | Module structure |
| 10 | `main.rs` | Binary redeclaring library modules | Module structure |
| 11 | `Cargo.toml` | Stale `rig-core` version (0.9.1) | Dependency |
| 12 | `Cargo.toml` | reqwest major version mismatch | Dependency |
| 13 | `Cargo.toml` | reqwest feature renamed (rustls-tls → rustls) | Dependency |
| 14 | Various | Doc comment syntax and semantics | Documentation |
| 15 | `pev/*.rs` | `Arc<Result<Client>>` - method resolution failure | API usage |
| 16 | `pev/*.rs` | `CompletionClient` not imported | Trait import |
| 17 | `pev/*.rs` | `CompletionClient` documented but not in `use` | Trait import |
| 18 | `pev/*.rs` | `ProviderClient` absent from docs and import | Trait import |
