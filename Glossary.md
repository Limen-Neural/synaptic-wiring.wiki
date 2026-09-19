# Glossary

![Wiki hero](assets/hero-16x9.jpg)

| Term | Meaning here |
|------|----------------|
| **SynapticMesh** | Orchestrator: graph + delay buffer + `propagate` |
| **SynapticGraph** | CSR adjacency with weight, delay, polarity |
| **SpikeDelayBuffer** | Ring-buffer axonal delay queue |
| **DelayTicks** | Discrete delay in simulation ticks (`u16`) |
| **Polarity** | Excitatory / inhibitory (Dale's law) |
| **ChannelRouter** | Multi-channel sparse routing via NIF neurons |
| **NeuromodNeuron** | Router-internal NIF primitive (not neuromod crate models) |
| **SparseSynapticMap** | Fixed-N CSR weight map |
| **RoutingPolicy** | Adaptation/error-aware activation scoring |
| **Small-world / scale-free** | Watts–Strogatz / Barabási–Albert generators |
| **CSR** | Compressed sparse row storage |
| **TopologyDigest** | Schema-versioned SHA-256 fingerprint of the canonical logical graph |
| **`propagate_into`** | Allocation-reusing tick into a caller-owned buffer |
| **`RouterConfig::validate`** | Fail-closed router config checks shared by constructor and serde |

---

*Last updated: September 18, 2026*
*Updated by: Devin (Cognition)*
*Package tip reference: `f9815a6` (main)*
