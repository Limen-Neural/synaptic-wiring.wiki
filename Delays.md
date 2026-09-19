# Delays

![Wiki hero](assets/hero-16x9.jpg)

## Why

Biological spikes arrive with axonal latency. Each synapse stores a
`DelayTicks` value; delivery is deferred until `current_tick + delay`.

## `SpikeDelayBuffer`

Ring-buffer delay queue (`src/delay/ring_buffer.rs`):

1. **inject** outbound events when a neuron fires
2. **advance** the tick cursor
3. **drain** currents due at the current slot

Owned and driven by `SynapticMesh::propagate` (callers usually do not manage
the buffer directly).

Capacity is enforced in **both debug and release**: injecting beyond the
buffer's capacity is an error, never silent truncation or overflow.

Allocation-free drain:

```rust
let mut currents = vec![0.0f32; n];
buffer.drain_current_tick_into(&mut currents)?;
```

The allocating drain is a thin wrapper around it.

## Semantics

- Enables polychronization / coincidence-style temporal structure when composed with outer neuron dynamics
- Buffer sized to graph max delay (or override via `SynapticMesh::with_max_delay`)

## Related

- [SynapticMesh](SynapticMesh)
- [Architecture](Architecture)

---

*Last updated: September 18, 2026*
*Updated by: Devin (Cognition)*
*Package tip reference: `f9815a6` (main)*
