# Architecture

![Wiki hero](assets/hero-16x9.jpg)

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
| `topology` | `src/topology/` | `SynapticGraph`, generators, wiring rules, digest |
| `delay` | `src/delay/` | `SpikeDelayBuffer` |
| `mesh` | `src/mesh.rs` | `SynapticMesh` |
| `types` | `src/types.rs` | IDs, polarity, descriptors, config enums |
| `error` | `src/error.rs` | `MeshError` |
| `router` | `src/router.rs` | `ChannelRouter`, NIF neuron |
| `sparse` | `src/sparse.rs` | CSR maps, routing policy |

## Design notes

- **Deterministic generators** — golden-ratio style hashing; no external RNG crate
- **One-hop `propagate`** — each call schedules outbound spikes and returns currents due **this** tick (multi-hop needs outer thresholding loop; see tests)
- **Allocation-free paths** — `propagate_into`, `propagate_graded_into`, and `SpikeDelayBuffer::drain_current_tick_into` write into caller-owned buffers; the allocating methods are thin wrappers. After `new()`, a successful reuse-path tick performs no heap allocations
- **Error atomicity** — a failed tick leaves mesh tick, delay buffers, and the caller's output buffer unchanged
- **Deterministic digest** — `SynapticGraph::topology_digest` / `SynapticMesh::topology_digest` fingerprint the canonical logical graph (neuron count, sorted edges, IEEE weight bit patterns, delay, polarity); insertion order, endianness, and serde formatting don't affect it
- **No neuromod dependency** — boundary documented in [Crate Boundary](Crate-Boundary)
- **serde** on public graph/mesh types for checkpoints; invalid checkpoints are rejected on load, never silently normalized

## Related

- [SynapticMesh](SynapticMesh)
- [Delays](Delays)
- [Topology](Topology)

---

*Last updated: September 18, 2026*
*Updated by: Devin (Cognition)*
*Package tip reference: `f9815a6` (main)*
