# Testing

![Wiki hero](assets/hero-16x9.jpg)

```bash
cargo test
```

## Layout

| Path | Role |
|------|------|
| `src/**` unit tests | Graph, mesh, delay, router, sparse |
| `src/tests.rs` | Integration-style crate tests |
| `tests/propagate_contract.rs` | Deterministic consumer contract for `SynapticMesh::propagate` |
| `tests/checkpoint_resume/` | Seeded property/fuzz: restored mesh continues tick-for-tick identically with spikes in flight |
| Dev-deps `serde_json`, `postcard` | Checkpoint round-trips over JSON + postcard |

Notable semantics covered:

- Layered multi-hop via re-thresholding currents
- Inhibitory fraction validation
- Descriptor index edge cases (`neuron_count = 0` saturating math)
- Checkpoint resume equivalence: generated graphs, signed weights, empty ticks, max-delay capacity, checkpoint-before-delivery, JSON + postcard restore, persisted regression seeds (a documented ignored nightly profile via `CHECKPOINT_RESUME_CASES`)
- Invalid checkpoints stay rejected by the load-path tests rather than being normalized

## Benches

Criterion cases (`benches/propagate.rs`) for 16 / 256 / 4096 neurons with short
and long delays, comparing allocating vs caller-buffer propagation.

## Related

- [CI and Quality](CI-and-Quality)

---

*Last updated: September 18, 2026*
*Updated by: Devin (Cognition)*
*Package tip reference: `f9815a6` (main)*
