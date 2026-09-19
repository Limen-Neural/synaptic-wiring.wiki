# Sparse Maps

![Wiki hero](assets/hero-16x9.jpg)

**Module:** `src/sparse.rs`

## `SparseSynapticMap<const N: usize>`

CSR-style sparse weight matrix for fixed neuron count `N`. Column indices are
`u16`: constructors and insertion APIs reject out-of-range or non-`u16`
indices rather than performing lossy casts (`N` may not exceed
`MAX_SPARSE_NEURONS` = `u16::MAX + 1`).

| API | Role |
|-----|------|
| `new` / `from_dense` / `from_adjacency` | Build (fallible) |
| `get_row` / `get_weight` / `set_weight` | Access |
| `nnz` / `sparsity` | Density stats |
| `to_dense` / `to_gpu_arrays` | Export |

## Builder

`SparseSynapticMapBuilder<N>`:

- `connect(from, to, weight)`
- `with_self_weight` / `with_self_connections`
- `with_lateral_inhibition`
- `with_sparsity_threshold`
- `build()`

## Adaptation-aware routing

| Type | Role |
|------|------|
| `NeuronStateSnapshot` | Per-neuron adaptation / error tracking |
| `RoutingPolicy` | Score = base weight − adaptation penalty + error bonus; `should_activate` |

(The former `TelemetrySnapshot` alias was removed; use `NeuronStateSnapshot`.)

```rust
let score = policy.score(neuron, &snapshot, base_weight);
if policy.should_activate(score) { /* … */ }
```

## Related

- [Channel Router](Channel-Router)
- [Topology](Topology)

---

*Last updated: September 18, 2026*
*Updated by: Devin (Cognition)*
*Package tip reference: `f9815a6` (main)*
