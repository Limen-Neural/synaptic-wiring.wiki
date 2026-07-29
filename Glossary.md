# Glossary

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

| Term | Meaning here |
|------|----------------|
| **SynapticMesh** | Orchestrator: graph + delay buffer + `propagate` |
| **SynapticGraph** | CSR adjacency with weight, delay, polarity |
| **SpikeDelayBuffer** | Ring-buffer axonal delay queue |
| **DelayTicks** | Discrete delay in simulation ticks (`u16`) |
| **Polarity** | Excitatory / inhibitory (Dale’s law) |
| **ChannelRouter** | Multi-channel sparse routing via NIF neurons |
| **NeuromodNeuron** | Router-internal NIF primitive (not neuromod crate models) |
| **SparseSynapticMap** | Fixed-N CSR weight map |
| **RoutingPolicy** | Adaptation/error-aware activation scoring |
| **Small-world / scale-free** | Watts–Strogatz / Barabási–Albert generators |
| **CSR** | Compressed sparse row storage |


---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `1486191` (main)*
*Devin DeepWiki: commit `14861916` · [synaptic-mesh](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/synaptic-mesh?branch=main)*

