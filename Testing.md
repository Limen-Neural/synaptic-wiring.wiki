# Testing

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

```bash
cargo test
```

## Layout

| Path | Role |
|------|------|
| `src/**` unit tests | Graph, mesh, delay, router, sparse |
| `src/tests.rs` | Integration-style crate tests |
| Dev-dep `serde_json` | Serialization checks where needed |

Notable semantics covered:

- Layered multi-hop via re-thresholding currents  
- Inhibitory fraction validation  
- Descriptor index edge cases (`neuron_count = 0` saturating math)  

## Related

- [CI and Quality](CI-and-Quality)


---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `1486191` (main)*
*Devin DeepWiki: commit `14861916` · [synaptic-mesh](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/synaptic-mesh?branch=main)*

