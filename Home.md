# synaptic-wiring

[![DeepWiki](https://deepwiki.com/badge.svg)](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/synaptic-wiring?branch=main)

![Wiki hero](assets/hero-16x9.jpg)

**SNN wiring, topology generation, and temporal delay infrastructure.**

**Version:** 0.3.0 (release prepared for first crates.io publish) | **Edition:** 2024 | **License:** MIT OR Apache-2.0 | **Runtime deps:** `serde`, `sha2` | **MSRV:** 1.98.1

The Cargo package is **`synaptic-wiring`** (renamed from `synaptic-mesh` in
0.3.0; GitHub redirects the former `Limen-Neural/synaptic-mesh` URL). It
manages connectivity graphs (CSR), axonal delays (ring-buffer delivery), sparse
weight maps, and a generic multi-channel `ChannelRouter`. It does **not**
depend on the separate `neuromod` crate — canonical neuron models live there;
wiring owns topology + delays + a router-internal NIF primitive.

This crate is written for **average SNN users**: you bring the neuron model and
the simulation loop; the crate wires the network and delivers each spike to the
right target on the right tick.

## Core capabilities

| Area | Capability |
|------|------------|
| Topology | Erdős–Rényi, Watts–Strogatz, Barabási–Albert, layered; deterministic digest |
| Delays | Per-synapse `DelayTicks` + `SpikeDelayBuffer` |
| Mesh | `SynapticMesh::propagate` / `propagate_graded` + allocation-free `*_into` variants |
| Sparse maps | CSR `SparseSynapticMap` + builder |
| Router | `ChannelRouter` / `RouterConfig::validate` / `try_with_config` |
| Wiring | Dale's law polarity, distance-based rules |

## Public surface (crate root)

| Symbol | Role |
|--------|------|
| `SynapticMesh` | Topology + delay orchestrator |
| `SynapticGraph` | CSR adjacency with weight/delay/polarity |
| `SpikeDelayBuffer` | Ring-buffer delay queue |
| `MeshError` / `Result` | Error types |
| `ChannelRouter`, `RouterConfig`, `RoutingDecision` | Multi-channel routing |
| `TopologyDigest` | Schema-versioned SHA-256 graph fingerprint |
| `NeuromodNeuron`, `NeuromodState` | Router-internal NIF (not general models) |
| `SparseSynapticMap`, `SparseSynapticMapBuilder` | Sparse weights |
| `RoutingPolicy`, `NeuronStateSnapshot` | Adaptation-aware scoring |
| Types | `NeuronId`, `DelayTicks`, `Polarity`, `SynapseDescriptor`, … |

Former aliases `AhlRouter`, `AHL_NUM_CHANNELS`, and `TelemetrySnapshot` were
removed and are **not** exported — use `ChannelRouter`,
`RouterConfig.channel_count`, and `NeuronStateSnapshot`.

## Start Here

| Page | Description |
|------|-------------|
| [Overview](Overview) | Wiki map |
| [Getting Started](Getting-Started) | Install and first mesh |
| [Architecture](Architecture) | Data flow |
| [Crate Boundary](Crate-Boundary) | vs neuromod |
| [Topology](Topology) | Generators + graph + digest |
| [Delays](Delays) | SpikeDelayBuffer |
| [SynapticMesh](SynapticMesh) | propagate API |
| [Channel Router](Channel-Router) | Multi-channel routing |
| [Sparse Maps](Sparse-Maps) | CSR maps + policy |
| [Error Handling](Error-Handling) | MeshError |
| [Testing](Testing) | Suite |
| [CI and Quality](CI-and-Quality) | Workflows |
| [Ecosystem](Ecosystem) | Siblings |
| [Glossary](Glossary) | Terms |

## Quick start

```toml
[dependencies]
synaptic-wiring = "0.3"
```

```rust
use synaptic_wiring::topology::generators::generate_small_world;
use synaptic_wiring::mesh::SynapticMesh;

let graph = generate_small_world(1024, 6, 0.1, 10, 0.2).unwrap();
let mut mesh = SynapticMesh::new(graph);

let mut spikes = vec![false; 1024];
spikes[0] = true;
let currents = mesh.propagate(&spikes).unwrap();
```

**Note:** `0.3.0` is experimental, pre-1.0 — minor releases may still contain
breaking changes until 1.0. Pin `= "0.3.0"` if you need stability.

## License

Dual-licensed under MIT or Apache-2.0 at your option.

---

*Last updated: September 18, 2026*
*Updated by: Devin (Cognition)*
*Package tip reference: `f9815a6` (main)*

*Devin DeepWiki: [synaptic-wiring](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/synaptic-wiring?branch=main) @ `f9815a6`*

## Devin DeepWiki mirror

Mirrored from **Devin DeepWiki** (generated 2026-09-19, commit `f9815a6`, branch `main`) by **Devin (Cognition)**.

- [1. Overview](deepwiki/1-Overview)
- [1.1. Getting Started & Public API](deepwiki/1.1-Getting-Started-Public-API)
- [1.2. Release History and Versioning](deepwiki/1.2-Release-History-and-Versioning)
- [2. Core Runtime: SynapticMesh](deepwiki/2-Core-Runtime-SynapticMesh)
- [2.1. Propagation APIs and Tick Semantics](deepwiki/2.1-Propagation-APIs-and-Tick-Semantics)
- [2.2. Spike Delay Buffer (Ring Buffer)](deepwiki/2.2-Spike-Delay-Buffer-Ring-Buffer)
- [2.3. Core Types and Error Model](deepwiki/2.3-Core-Types-and-Error-Model)
- [2.4. Checkpointing and Serde State Restoration](deepwiki/2.4-Checkpointing-and-Serde-State-Restoration)
- [3. Topology Subsystem](deepwiki/3-Topology-Subsystem)
- [3.1. SynapticGraph and CSR Representation](deepwiki/3.1-SynapticGraph-and-CSR-Representation)
- [3.2. Topology Generators](deepwiki/3.2-Topology-Generators)
- [3.3. Wiring Rules, Dale's Law and Delay Assignment](deepwiki/3.3-Wiring-Rules-Dales-Law-and-Delay-Assignment)
- [3.4. Topology Digest](deepwiki/3.4-Topology-Digest)
- [4. Sparse Maps and Channel Routing](deepwiki/4-Sparse-Maps-and-Channel-Routing)
- [4.1. ChannelRouter and RouterConfig](deepwiki/4.1-ChannelRouter-and-RouterConfig)
- [4.2. Neuromodulation and Plasticity](deepwiki/4.2-Neuromodulation-and-Plasticity)
- [4.3. SparseSynapticMap (CSR)](deepwiki/4.3-SparseSynapticMap-CSR)
- [5. Testing, Benchmarks and Quality Gates](deepwiki/5-Testing-Benchmarks-and-Quality-Gates)
- [5.1. Propagation Contract Tests](deepwiki/5.1-Propagation-Contract-Tests)
- [5.2. Checkpoint Resume Property Suite](deepwiki/5.2-Checkpoint-Resume-Property-Suite)
- [5.3. Benchmarks and Unit Test Module](deepwiki/5.3-Benchmarks-and-Unit-Test-Module)
- [6. Build, CI and Project Tooling](deepwiki/6-Build-CI-and-Project-Tooling)
- [6.1. Cargo Manifest, Profiles and Dependencies](deepwiki/6.1-Cargo-Manifest-Profiles-and-Dependencies)
- [6.2. CI Workflows and Packaging Validation](deepwiki/6.2-CI-Workflows-and-Packaging-Validation)
- [6.3. Code Quality, Licensing and Review Gates](deepwiki/6.3-Code-Quality-Licensing-and-Review-Gates)
- [7. Glossary](deepwiki/7-Glossary)
