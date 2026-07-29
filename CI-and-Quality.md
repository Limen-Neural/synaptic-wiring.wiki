# CI and Quality

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## Workflows

| File | Role |
|------|------|
| `.github/workflows/ci.yml` | fmt check, clippy `-D warnings`, build, test on push/PR to `main` |
| `.github/workflows/qodana_code_quality.yml` | Qodana static analysis |

Local parity:

```bash
cargo fmt --check
cargo clippy --all-targets -- -D warnings
cargo build
cargo test
```

Also: `.codacy.yml`, `qodana.yaml`, `REVIEW.md` for agent/local quality gates.


---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `1486191` (main)*
*Devin DeepWiki: commit `14861916` · [synaptic-mesh](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/synaptic-mesh?branch=main)*

