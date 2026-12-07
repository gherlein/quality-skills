# Rust security specifics

Memory safety removes a class of bugs, not the rest of the checklist: logic,
injection, path, secret and DoS issues are as common in Rust as anywhere.

## Tools (see `rust-dev-tooling`)

| Tool | Finds | Command |
| --- | --- | --- |
| cargo-audit | Known vulnerabilities and yanked crates in `Cargo.lock` (RustSec) | `cargo audit` |
| cargo-deny | Advisories, licenses, banned or duplicate crates, untrusted sources | `cargo deny check` |
| clippy | Suspicious code; add `-W clippy::unwrap_used -W clippy::indexing_slicing` for panic audits | `cargo clippy --all-targets --all-features -- -D warnings` |
| miri | Undefined behaviour in `unsafe` code | `cargo +nightly miri test` |
| cargo-geiger | How much `unsafe` the dependency tree uses | `cargo geiger` |
| cargo-fuzz | Parser and decoder crashes | `cargo +nightly fuzz run <target>` |

## Patterns

- **`unsafe`:** every block has a `// SAFETY:` comment stating the invariant;
  run miri on its tests. Enable `#![deny(unsafe_op_in_unsafe_fn)]`; use
  `#![forbid(unsafe_code)]` in crates that need none.
- **Panics are DoS:** on untrusted input, no `unwrap`, `expect`, unchecked
  indexing, or slicing in paths a request reaches; return `Result`. A panic in
  a server thread can poison locks.
- **Integer overflow:** wraps silently in release builds. Use `checked_*`,
  `saturating_*` or `try_from` on values derived from input; consider
  `overflow-checks = true` in the release profile for safety-critical code.
- **Exec:** `std::process::Command::new(path).args(...)`, never `sh -c` with
  input; `--` before user-supplied args.
- **Paths:** `Path::join` with an absolute component replaces the base; reject
  absolute and `..` components, then canonicalize and check `starts_with`.
  Prefer `cap-std` for capability-confined filesystem access.
- **Temp files:** the `tempfile` crate (`NamedTempFile`, `persist` for atomic
  rename); never predictable names in `/tmp`.
- **Secrets:** wrap in `secrecy::SecretString` (no `Debug` leak) and `zeroize`
  on drop; never derive `Debug` on structs holding them.
- **Crypto:** `rand::rngs::OsRng` / `getrandom` for secrets; RustCrypto or
  `ring` / `rustls`; `subtle::ConstantTimeEq` for comparisons; `argon2` crate
  for passwords. `rustls` over OpenSSL bindings where possible.
- **Deserialization:** `serde` with `deny_unknown_fields` for config; bound
  input size before parsing; beware recursion depth in self-describing formats.
- **SQL:** `sqlx` / `diesel` bind parameters; never `format!` into SQL.
- **Build scripts and proc macros** run arbitrary code at build time: review
  new ones as code, not as data.
