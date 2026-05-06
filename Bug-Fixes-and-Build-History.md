# Bug Fixes and Build History

All 18 bugs encountered and resolved during development of `polar-bear-rig-hft`, with root
causes and exact fixes. Each corresponds to a numbered item in `BUG-FIXES.md`.

---

## Fix 1 — Fictitious `rig-core` feature flags

**Error:**
```
package depends on `rig-core` with feature `anthropic` but `rig-core` does not have that feature
```

**Root cause:** `Cargo.toml` declared `features = ["anthropic", "openai", "cohere"]`.
These flags do not exist — provider support is compiled in unconditionally.

**Fix:** `rig-core = "^0.36"` with no features array. **File:** `Cargo.toml`

---

## Fix 2 — `solana-sdk` / `ed25519-dalek` version conflict

**Error:**
```
all possible versions conflict with previously selected packages.
previously selected package `ed25519-dalek v2.0.0`
```

**Root cause:** `solana-sdk 1.18` hard-pins `ed25519-dalek = "=1.0.1"`. The project required
`ed25519-dalek = "^2"`. Different semver epochs — Cargo cannot unify them.

**Fix:**
```toml
solana-client = "^3"  solana-sdk = "^3"  solana-program = "^3"  spl-token = "^9"
```
**File:** `Cargo.toml`

---

## Fix 3 — Stale `Cargo.lock`

**Root cause:** Lock pinned old `rig-core 0.9.1` and `solana-sdk 1.18`.

**Fix:** Delete `Cargo.lock`; Cargo regenerates it cleanly.

---

## Fix 4 — `crate::` in integration tests

**Error:** `use of undeclared crate or module 'pev'`

**Root cause:** Tests in `tests/` are external crates. `crate::` refers to the test crate.

**Fix:** Replace all `crate::` with `polar_bear_rig_hft::`.
**Files:** `tests/test_pev_loop.rs`, `test_sor.rs`, `test_signer_context.rs`

---

## Fix 5 — `format!` positional mismatch in `execute.rs`

**Error:** `error: argument never used`

**Root cause:** `"Acceptance criteria: {:?}\nExecute this task now."` was the first positional
argument (filling `Task ID: {}`), leaving 5 further args for 4 remaining placeholders.

**Fix:** Reorder the format string so all arguments match. **File:** `src/pev/execute.rs`

---

## Fix 6 — Unused `rig::tool::Tool` import

**Fix:** Remove the unused import. **File:** `src/pev/execute.rs`

---

## Fix 7 — `format!` extra literal in `plan.rs`

**Error:** `error: argument never used`

**Root cause:** `format!("...{pair}...{amount}...", "Return JSON array only.")` — second
string literal has no `{}` placeholder.

**Fix:** Merge into one string. **File:** `src/pev/plan.rs`

---

## Fix 8 — `default_tasks` private

**Error:** `error[E0603]: function 'default_tasks' is private`

**Fix:**
```rust
pub fn default_tasks_pub(pair: &str, amount: f64) -> Vec<TradeTask> {
    default_tasks(pair, amount)
}
```
**File:** `src/pev/plan.rs`

---

## Fix 9 — Empty `src/sor/mod.rs`

**Error:** `error[E0425]: cannot find function 'best_route' in module 'sor'`

**Fix:**
```rust
pub mod orca; pub mod raydium; pub mod router; pub mod serum;
pub use router::best_route;
```
**File:** `src/sor/mod.rs`

---

## Fix 10 — Binary redeclaring modules

**Root cause:** `main.rs` used `mod avm; mod config; ...` — integration tests could not
reach project types.

**Fix:**
1. Add `src/lib.rs` re-exporting all five modules.
2. Change `main.rs` to `use polar_bear_rig_hft::{avm, config, onchain, pev, sor};`

---

## Fix 11 — `rig-core` stale (0.9.1)

**Fix:** `rig-core = "^0.36"` — matches the `CompletionClient` trait and fallible `Client::new()`

---

## Fix 12 — `reqwest` major mismatch

**Error:** Cargo resolver conflict between `reqwest ^0.12` and rig-core's `reqwest ^0.13`.

**Fix:** `reqwest = { version = "^0.13", features = ["json", "rustls"] }`

---

## Fix 13 — `reqwest` `rustls-tls` feature renamed

**Error:** `package depends on 'reqwest' with feature 'rustls-tls' but 'reqwest' does not have that feature`

**Root cause:** In `reqwest 0.13`, `rustls-tls` was renamed to `rustls`.

**Fix:** `features = ["json", "rustls"]`

---

## Fix 14 — Rust doc comment syntax errors

Fixes across all source files:
- Duplicate `//!` blocks (old one-liner above new comprehensive block)
- `///` or `/** */` attached to `tokio::task_local!` macro invocations (triggers
  `unused_doc_comments` lint — rustdoc cannot attach to macro call sites)
- Shell usage in ` ```bash ` fences (should be ` ```text `)
- Orphaned `///` lines inside enum doc blocks

---

## Fix 15 — `Arc<Client::new(...)>` wraps a `Result`

**Error:**
```
error[E0599]: no method named `agent` found for
Arc<Result<Client<AnthropicExt>, Error>>
```

**Root cause:** `anthropic::Client::new()` returns `Result` in rig-core 0.36+. Wrapping with
`Arc::new()` produced `Arc<Result<...>>`, which has no `.agent()` method.

**Fix:**
```rust
// Before (wrong)
let client = Arc::new(anthropic::Client::new(&cfg.anthropic_api_key));

// After (correct)
let client = anthropic::Client::new(&cfg.anthropic_api_key)?;
```
**Files:** `src/pev/plan.rs`, `src/pev/execute.rs`, `src/pev/verify.rs`

---

## Fix 16 — `CompletionClient` trait not imported

**Error:**
```
error[E0599]: no method named `agent` found for Client<AnthropicExt>
```

**Root cause:** In rig-core 0.36+, `.agent()` is a method on the `CompletionClient` trait.
Without importing that trait, Rust cannot resolve the method call.

**Fix:** `use rig::client::CompletionClient;` added.
**Files:** `src/pev/plan.rs`, `src/pev/execute.rs`, `src/pev/verify.rs`

---

## Fix 17 — `CompletionClient` inline import form

**Root cause:** Fix 16 added `CompletionClient` as an inline single-entry import. The
multi-line canonical form was needed and the module docs required cleanup.

**Fix:** Expanded to:
```rust
use rig::{
    client::CompletionClient,
    completion::Prompt,
    providers::anthropic,
};
```
**Files:** `src/pev/plan.rs`, `src/pev/execute.rs`, `src/pev/verify.rs`

---

## Fix 18 — `ProviderClient` missing from both docs and import

**Error:** `E0599: no method named 'agent'` still appears at runtime.

**Root cause:** Fix 17 completed the `CompletionClient` import correctly but `ProviderClient`
was absent from both the module-level `//!` doc bullet list and the actual `use` statement.
The module docs stated "both traits" in prose but only listed `CompletionClient` in the
bullet items, creating a misleading impression that one trait was sufficient.

In rig-core 0.36+, the provider-client construction pattern requires **both**
`CompletionClient` (provides `.agent()`) **and** `ProviderClient` (required by the provider
construction pattern) in scope via `use` items. Documentation mentions have no effect on
method resolution — both must be explicitly imported.

**Before Fix 18:**
```rust
// Module doc (misleading — only listed one trait):
//! - [`rig::client::CompletionClient`] — provides the `.agent()` builder method.
//!   omitting it causes `E0599`...

// Import (incomplete):
use rig::{client::CompletionClient, completion::Prompt, providers::anthropic};
```

**After Fix 18:**
```rust
// Module doc (accurate — both traits listed):
//! - [`rig::client::CompletionClient`] — provides the `.agent()` builder method.
//! - [`rig::client::ProviderClient`] — required by the rig provider-client pattern;
//!   omitting either causes `E0599: no method named 'agent'` even though the type
//!   implements both traits.

// Import (complete):
use rig::{
    client::{CompletionClient, ProviderClient},
    completion::Prompt,
    providers::anthropic,
};
```
**Files:** `src/pev/plan.rs`, `src/pev/execute.rs`, `src/pev/verify.rs`

---

## Summary table

| Fix | Category | Files affected |
|---|---|---|
| 1 | Cargo — fictitious features | Cargo.toml |
| 2 | Cargo — Solana/ed25519 conflict | Cargo.toml |
| 3 | Cargo.lock stale | Cargo.lock |
| 4 | `crate::` in integration tests | tests/*.rs |
| 5 | `format!` positional mismatch | pev/execute.rs |
| 6 | Unused import | pev/execute.rs |
| 7 | `format!` extra literal | pev/plan.rs |
| 8 | Private `default_tasks` | pev/plan.rs |
| 9 | Empty `sor/mod.rs` | sor/mod.rs |
| 10 | Binary vs library target | lib.rs, main.rs |
| 11 | Stale rig-core 0.9.1 | Cargo.toml |
| 12 | reqwest major mismatch | Cargo.toml |
| 13 | reqwest feature renamed | Cargo.toml |
| 14 | Rustdoc syntax errors | all src files |
| 15 | `Arc<Result<Client>>` | pev/*.rs |
| 16 | `CompletionClient` not imported | pev/*.rs |
| 17 | Import form expansion | pev/*.rs |
| 18 | `ProviderClient` missing from docs and import | pev/*.rs |
