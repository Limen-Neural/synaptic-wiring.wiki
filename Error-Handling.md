# Error Handling

![Wiki hero](assets/hero-16x9.jpg)

```rust
pub type Result<T> = std::result::Result<T, MeshError>;
```

`MeshError` covers invalid configuration, dimension mismatches, non-finite
input, graph construction failures, and router-config validation. Prefer
matching on variants in application code rather than string compares.

| Variant | When |
|---------|------|
| `InvalidConfig(String)` | Bad parameters (e.g. inhibitory fraction outside `[0, 1]`), non-finite graded activations |
| `InvalidRouterConfig { field, reason }` | `RouterConfig::validate` / `try_with_config` / serde rejection |
| `NeuronCountMismatch { expected, got, context }` | Wrong-length inputs to `propagate*` / drain |
| `IndexOutOfBounds { index, max }` | Sparse-map index outside range |
| `TopologyError(String)` | Graph construction / invariant failure |
| `DelayError(String)` | Delay-buffer faults (e.g. capacity overflow) |
| `NonFiniteSignal { index, context }` | Non-finite router signal |
| `NonFiniteNeuromodulator { field }` | Non-finite neuromodulation value |
| `OutOfRangeNeuromodulator { field, value }` | Neuromodulation value outside its range |

**Invariants are fail-closed everywhere:** weight and polarity invariants are
enforced on every input path, delay-buffer capacity in debug *and* release,
sparse indices without lossy `u16` casts, and mesh-checkpoint / delay-buffer
invariants on deserialize. Generators and wiring helpers return `Result` — do
not assume silent clamping for out-of-range parameters.

## Related

- [Topology](Topology)
- [SynapticMesh](SynapticMesh)

---

*Last updated: September 18, 2026*
*Updated by: Devin (Cognition)*
*Package tip reference: `f9815a6` (main)*
