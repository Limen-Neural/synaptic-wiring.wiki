# Architecture

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## Pipeline

```text
Source spikes [bool; N]
        │
        ▼
  SynapticGraph (CSR + weight + delay + polarity)
        │  per-synapse (target, weight, delay)
        ▼
  SpikeDelayBuffer (ring queue: inject → advance → drain)
        │  tick-aligned delivery
        ▼
  Synaptic currents [f32; N]
```

## Module map

| Module | Path | Role |
|--------|------|------|
| `topology` | `src/topology/` | `SynapticGraph`, generators, wiring rules |
| `delay` | `src/delay/` | `SpikeDelayBuffer` |
| `mesh` | `src/mesh.rs` | `SynapticMesh` |
| `types` | `src/types.rs` | IDs, polarity, descriptors, config enums |
| `error` | `src/error.rs` | `MeshError` |
| `router` | `src/router.rs` | `ChannelRouter`, NIF neuron |
| `sparse` | `src/sparse.rs` | CSR maps, routing policy |

## Design notes

- **Deterministic generators** — golden-ratio style hashing; no external RNG crate  
- **One-hop `propagate`** — each call schedules outbound spikes and returns currents due **this** tick (multi-hop needs outer thresholding loop; see tests)  
- **No neuromod dependency** — boundary documented in [Crate Boundary](Crate-Boundary)  
- **serde** on public graph/mesh types for checkpoints  

## Related

- [SynapticMesh](SynapticMesh)
- [Delays](Delays)
- [Topology](Topology)


---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `1486191` (main)*
*Devin DeepWiki: commit `14861916` · [synaptic-mesh](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/synaptic-mesh?branch=main)*

