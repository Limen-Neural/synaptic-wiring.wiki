<!-- DeepWiki source=Limen-Neural/synaptic-wiring branch=main locale=en commit=f9815a65 generated_at=2026-09-19T05:13:28.082303 -->

# Overview

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [CHANGELOG.md](CHANGELOG.md)
- [README.md](README.md)
- [src/lib.rs](src/lib.rs)

</details>



`synaptic-wiring` is the connectivity and temporal delay infrastructure layer for Spiking Neural Networks (SNNs). It answers the questions of *which neuron connects to which*, *how strongly*, and *how long the spike takes to arrive*. The crate provides deterministic topology generators, axonal delay management via high-performance ring buffers, biological constraints such as Dale's law, and compressed sparse row (CSR) weight matrices suitable for CPU or GPU evaluation. 

The crate explicitly excludes neuron integration models (such as LIF or Izhikevich) and learning rules, leaving those concerns to the consuming application or dedicated neuron-model crates [README.md:20-51](), [src/lib.rs:3-64]().

### Crate Module Map and Architecture

The codebase is organized into several focused modules handling topology, temporal queuing, orchestration, sparse storage, routing, and error definitions.

```mermaid
graph TD
    subgraph NaturalLanguageSpace ["Natural Language Space"]
        TopologyGen["Topology Generators"]
        DelayBuf["Axonal Delay Queue"]
        Orchestrator["Mesh Orchestrator"]
        SparseMap["Sparse Weight Storage"]
        Classifier["Channel Classifier"]
    end

    subgraph CodeEntitySpace ["Code Entity Space"]
        topology["topology module"] --> SynapticGraph["SynapticGraph"]
        delay["delay module"] --> SpikeDelayBuffer["SpikeDelayBuffer"]
        mesh["mesh module"] --> SynapticMesh["SynapticMesh"]
        sparse["sparse module"] --> SparseSynapticMap["SparseSynapticMap"]
        router["router module"] --> ChannelRouter["ChannelRouter"]
        error["error module"] --> MeshError["MeshError"]
        types["types module"] --> SynapseDescriptor["SynapseDescriptor"]
    end

    TopologyGen -.-> topology
    DelayBuf -.-> delay
    Orchestrator -.-> mesh
    SparseMap -.-> sparse
    Classifier -.-> router
```

Sources: [src/lib.rs:43-151](), [README.md:53-61]()

---

## Child Pages

This parent page provides a high-level overview of the library. For implementation specifics, tutorials, and historical versioning data, refer to the following child pages:

### 1.1. Getting Started & Public API
This child page covers installation procedures, the Minimum Supported Rust Version (MSRV), a minimal propagate loop example, and the full set of re-exported types provided at the crate root in `src/lib.rs`. It provides the foundational guide for integrating `synaptic-wiring` into an external SNN simulation loop.

For details, see [Getting Started & Public API](#1.1).

Sources: [README.md:74-120](), [src/lib.rs:146-180]()

### 1.2. Release History and Versioning
This child page details the evolution of the crate through its `CHANGELOG.md`, documenting the crate rename from `synaptic-mesh` to `synaptic-wiring`, breaking API changes across versions, and the CI release automation workflows that govern registry publication and Linear issue synchronization.

For details, see [Release History and Versioning](#1.2).

Sources: [CHANGELOG.md:1-112](), [README.md:26-30]()
