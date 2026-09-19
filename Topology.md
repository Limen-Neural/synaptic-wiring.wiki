# Topology

![Wiki hero](assets/hero-16x9.jpg)

## `SynapticGraph`

CSR-style adjacency with per-synapse **weight**, **delay**, and **polarity**
metadata. Built by generators or from descriptors
(`SynapticGraph::from_descriptors`).

## Generators (`topology::generators`)

All deterministic (index-based hashing). `inhibitory_fraction` must be in
**`[0, 1]`** or generators return `MeshError::InvalidConfig`.

| Function | Model | Typical use |
|----------|--------|-------------|
| `generate_random(n, p, max_delay, inh_fraction)` | Erdős–Rényi | Baseline random digraph |
| `generate_small_world(n, k, beta, max_delay, inh_fraction)` | Watts–Strogatz | Cortical-like clustering |
| `generate_scale_free(...)` | Barabási–Albert | Hub-heavy degree distribution |
| `generate_layered(...)` | Feed-forward layers | Input → hidden → output |

Parameters: `n` neurons, connectivity knobs (`p`, `k`, `beta`, …), `max_delay`
(ticks), inhibitory fraction for Dale-style polarity assignment. Generators
honor degree and attachment contracts (a requested degree budget is not
silently shrunk or inflated).

## Wiring rules

`topology::wiring_rules` — e.g. Dale's law polarity application.
**Note:** `apply_dale_polarity` returns `Result<Vec<Polarity>, MeshError>`
(rejects out-of-range inhibitory fractions; no silent clamp).
`assign_delays` rewrites descriptors in place so you can plan
distance-based delays before building the graph.

## Topology digest

`SynapticGraph::topology_digest` / `SynapticMesh::topology_digest` return a
printable, schema-versioned SHA-256 (`TopologyDigest`) of the canonical logical
graph — neuron count, sorted edges, IEEE weight bit patterns, delay, polarity.
Use it for manifests, replay, and cross-runtime comparison. Insertion order,
host endianness, and serde formatting do not affect the value; IEEE `+0.0` /
`-0.0` hash as distinct bit patterns. NaN/Inf can never appear because graph
construction rejects non-finite weights.

```rust
let digest = graph.topology_digest();
println!("{digest}"); // e.g. "synaptic-wiring.topology.digest.v1:sha256:<64 hex chars>"
```

## Types (`types`)

| Type | Role |
|------|------|
| `NeuronId` (`u32`) | Neuron index |
| `DelayTicks` (`u16`) | Axonal delay |
| `Polarity` | Excitatory / inhibitory (+ `sign()`) |
| `SynapseDescriptor` | Edge metadata + `effective_weight()` |
| `TopologyConfig` | Config bundle |
| `ConnectionModel` / `DelayModel` | Enum policy knobs |

## Related

- [SynapticMesh](SynapticMesh)
- [Delays](Delays)

---

*Last updated: September 18, 2026*
*Updated by: Devin (Cognition)*
*Package tip reference: `f9815a6` (main)*
