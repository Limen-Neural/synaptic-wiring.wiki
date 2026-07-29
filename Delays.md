# Delays

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## Why

Biological spikes arrive with axonal latency. Each synapse stores a `DelayTicks` value; delivery is deferred until `current_tick + delay`.

## `SpikeDelayBuffer`

Ring-buffer delay queue (`src/delay/ring_buffer.rs`):

1. **inject** outbound events when a neuron fires  
2. **advance** the tick cursor  
3. **drain** currents due at the current slot  

Owned and driven by `SynapticMesh::propagate` (callers usually do not manage the buffer directly).

## Semantics

- Enables polychronization / coincidence-style temporal structure when composed with outer neuron dynamics  
- Buffer sized to graph max delay (or override via `SynapticMesh::with_max_delay`)  

## Related

- [SynapticMesh](SynapticMesh)
- [Architecture](Architecture)


---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `1486191` (main)*
*Devin DeepWiki: commit `14861916` · [synaptic-mesh](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/synaptic-mesh?branch=main)*

