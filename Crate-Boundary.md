# Crate Boundary

![Wiki hero](assets/hero-16x9.jpg)

## Ownership

| Crate | Owns |
|-------|------|
| **synaptic-wiring** (this) | Topology, wiring rules, delay infrastructure, CSR sparse maps, `ChannelRouter`, router-internal `NeuromodNeuron` (NIF) |
| **neuromod** | Canonical neuron models — LIF, Izhikevich, Hodgkin-Huxley, GIF, FitzHugh-Nagumo, Lapicque |

The crates are **intentionally independent** (no `neuromod` Cargo dependency). Each can evolve without coupling.

## `NeuromodNeuron` is not a general model

Lives in `src/router.rs` as a **router-internal** integrative fixed-threshold (NIF) primitive for multi-channel classification / sparse masks. Do not treat it as a replacement for neuromod's model library.

## Related

- [Channel Router](Channel-Router)
- [Ecosystem](Ecosystem)

---

*Last updated: September 18, 2026*
*Updated by: Devin (Cognition)*
*Package tip reference: `f9815a6` (main)*
