# Error Handling

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

```rust
pub type Result<T> = std::result::Result<T, MeshError>;
```

`MeshError` covers invalid configuration (e.g. inhibitory fraction outside `[0,1]`), dimension mismatches on `propagate`, and graph construction failures. Prefer matching on variants in application code rather than string compares.

Generators and wiring helpers return `Result` — do not assume silent clamping for out-of-range parameters.

## Related

- [Topology](Topology)
- [SynapticMesh](SynapticMesh)


---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `1486191` (main)*
*Devin DeepWiki: commit `14861916` · [synaptic-mesh](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/synaptic-mesh?branch=main)*

