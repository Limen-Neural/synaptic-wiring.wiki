# CI and Quality

![Wiki hero](assets/hero-16x9.jpg)

**Toolchain:** Rust **1.98.1** — pinned in lockstep across `rust-toolchain.toml`,
`Cargo.toml` `rust-version`, and every workflow that names a toolchain.

## Workflows

| File | Role |
|------|------|
| `.github/workflows/ci.yml` | fmt check, clippy `-D warnings`, build + test on **Linux, macOS, and Windows** for push/PR to `main`; MSRV pin-agreement check; packaged-crate validation before publish |
| `.github/workflows/coverage.yml` | Codecov: uploads LCOV from `cargo llvm-cov nextest` on PRs and `main`; JUnit from `target/nextest/ci/junit.xml` |
| `.github/workflows/docker.yml` | Docker build + push: **GHCR always, Docker Hub when credentials exist**. PRs verify without pushing; `main` publishes `:SHA` tags; `v*` tags also publish `:version` + `:latest` when the tag matches `Cargo.toml` and the commit is on `main` |
| `.github/workflows/linear-release.yml` | Linear Release Action — GitHub ↔ Linear release sync |

Static analysis: **DeepSource** Rust + secrets analyzers (`.deepsource.toml`).
**Qodana was removed** after the Cloud license expired. Supply chain:
`cargo-audit` / `cargo-deny` CI check (`deny.toml`).

## Cargo profiles

Four profiles, all exercised by CI — see `REVIEW.md` "Build profiles" for when
to use each:

| Profile | Purpose |
|---------|---------|
| `dev` | Fast iteration: no optimization, full debug info, incremental |
| `test` | Test runs |
| `release` | Optimized builds |
| `bench` | Benchmarking |

## Local parity

```bash
cargo fmt --check
cargo clippy --all-targets -- -D warnings
cargo build
cargo test
cargo audit        # supply-chain audit
cargo deny check   # license/advisory policy
```

Also: `REVIEW.md` for agent/local quality gates.

## Related

- [Testing](Testing)

---

*Last updated: September 18, 2026*
*Updated by: Devin (Cognition)*
*Package tip reference: `f9815a6` (main)*
