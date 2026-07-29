# Crate Boundary

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## Ownership

| Crate | Owns |
|-------|------|
| **synaptic-mesh** (this) | Topology, wiring rules, delay infrastructure, CSR sparse maps, `ChannelRouter`, router-internal `NeuromodNeuron` (NIF) |
| **neuromod** | Canonical neuron models — LIF, Izhikevich, Hodgkin-Huxley, GIF, FitzHugh-Nagumo, Lapicque |

The crates are **intentionally independent** (no `neuromod` Cargo dependency). Each can evolve without coupling.

## `NeuromodNeuron` is not a general model

Lives in `src/router.rs` as a **router-internal** integrative fixed-threshold (NIF) primitive for multi-channel classification / sparse masks. Do not treat it as a replacement for neuromod’s model library.

## Related

- [Channel Router](Channel-Router)
- [Ecosystem](Ecosystem)


---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `1486191` (main)*
*Devin DeepWiki: commit `14861916` · [synaptic-mesh](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/synaptic-mesh?branch=main)*

