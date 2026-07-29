# Topology

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## `SynapticGraph`

CSR-style adjacency with per-synapse **weight**, **delay**, and **polarity** metadata. Built by generators or from descriptors.

## Generators (`topology::generators`)

All deterministic (index-based hashing). `inhibitory_fraction` must be in **`[0, 1]`** or generators return `MeshError::InvalidConfig`.

| Function | Model | Typical use |
|----------|--------|-------------|
| `generate_random(n, p, max_delay, inh_fraction)` | Erdős–Rényi | Baseline random digraph |
| `generate_small_world(n, k, beta, max_delay, inh_fraction)` | Watts–Strogatz | Cortical-like clustering |
| `generate_scale_free(...)` | Barabási–Albert | Hub-heavy degree distribution |
| `generate_layered(...)` | Feed-forward layers | Input → hidden → output |

Parameters: `n` neurons, connectivity knobs (`p`, `k`, `beta`, …), `max_delay` (ticks), inhibitory fraction for Dale-style polarity assignment.

## Wiring rules

`topology::wiring_rules` — e.g. Dale’s law polarity application.  
**Note:** `apply_dale_polarity` returns `Result<Vec<Polarity>, MeshError>` (rejects out-of-range inhibitory fractions; no silent clamp).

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

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `1486191` (main)*
*Devin DeepWiki: commit `14861916` · [synaptic-mesh](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/synaptic-mesh?branch=main)*

