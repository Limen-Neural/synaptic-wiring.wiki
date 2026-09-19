# SynapticMesh

![Wiki hero](assets/hero-16x9.jpg)

**Module:** `src/mesh.rs` — primary orchestrator.

## Construction

```rust
let mesh = SynapticMesh::new(graph);
let mesh = SynapticMesh::with_max_delay(graph, max_delay); // headroom override
```

Owns: `SynapticGraph` + `SpikeDelayBuffer` + tick counter.

## Propagation

```rust
// Binary spikes this tick
let currents: Vec<f32> = mesh.propagate(&spikes)?; // length N

// Graded activations
let currents = mesh.propagate_graded(&activations)?;
```

| Method | Input | Output |
|--------|--------|--------|
| `propagate` | `&[bool]` length N | `Vec<f32>` currents |
| `propagate_graded` | `&[f32]` length N | `Vec<f32>` currents |
| `propagate_into` | `&[bool]` + `&mut [f32]` length N | `()` — writes in place |
| `propagate_graded_into` | `&[f32]` + `&mut [f32]` length N | `()` — writes in place |

The `*_into` variants are the allocation-reusing path: wrong-sized or
non-finite input is rejected **before** any tick, delay-buffer, or output
mutation, and after `new()` a successful reuse-path tick performs no heap
allocations.

**One-hop per call:** schedules deliveries from this tick's sources; the
returned vector is what arrives **now** (including delayed events from earlier
ticks). Multi-hop feed-forward tests re-threshold currents into spikes across
ticks.

The propagate contract is pinned by `tests/propagate_contract.rs` — a
deterministic consumer contract over a fixed four-neuron graph asserting
destination, sign, magnitude, and delivery tick of every spike, plus co-arrival
summing, one-hop semantics, and replay after `reset()`.

## Topology digest

```rust
let digest = mesh.topology_digest(); // TopologyDigest, printable
```

Schema-versioned SHA-256 of the canonical logical graph — same inputs used in
manifests and cross-runtime comparisons as
[`SynapticGraph::topology_digest`](Topology#topology-digest).

## Checkpoints

Mesh, graph, and delay buffer serialize via serde. Deserialization validates
mesh-checkpoint and delay-buffer invariants — invalid checkpoints are rejected
by the load path, never silently repaired. Resume equivalence with spikes in
flight is covered by seeded property/fuzz tests (`tests/checkpoint_resume/`),
asserting a restored mesh continues tick-for-tick identically to the live one
(currents, tick, queued deliveries) over JSON and postcard encodings.

## Introspection

| Method | Role |
|--------|------|
| `tick()` | Current tick |
| `neuron_count()` / `synapse_count()` | Sizes |
| `sparsity()` / `mean_degree()` / `max_delay()` | Stats |
| `graph()` | Borrow topology |
| `reset()` | Clear delay state / tick |
| `topology_digest()` | Graph fingerprint |
| `to_gpu_arrays()` | Export CSR-ish arrays for device consumers |

## Related

- [Topology](Topology)
- [Delays](Delays)
- [Error Handling](Error-Handling)

---

*Last updated: September 18, 2026*
*Updated by: Devin (Cognition)*
*Package tip reference: `f9815a6` (main)*
