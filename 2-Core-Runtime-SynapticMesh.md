<!-- DeepWiki source=Limen-Neural/synaptic-wiring branch=main locale=en commit=f9815a65 generated_at=2026-09-19T05:13:28.082303 -->

# Core Runtime: SynapticMesh

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/mesh.rs](src/mesh.rs)

</details>



## Purpose and Scope

The `SynapticMesh` is the primary top-level orchestrator of the `synaptic-wiring` codebase, defined in `[src/mesh.rs:37-63]()`. It bridges structural network topology with temporal delay mechanics, converting instantaneous source spikes into time-delayed synaptic currents over discrete simulation ticks. 

This page serves as a high-level parent guide to the core runtime subsystem. Detailed technical breakdowns, API contracts, ring buffer mechanics, error handling, and serialization are documented in the respective child sections below.

---

## Architecture Overview

The runtime coordinates three principal components: the `SynapticMesh` orchestrator itself, the `SynapticGraph` topology container, and the `SpikeDelayBuffer` ring buffer. 

```mermaid
graph TD
    SM["SynapticMesh"] --> SG["SynapticGraph"]
    SM --> SDB["SpikeDelayBuffer"]
    SM --> T["TickCounter"]
    
    subgraph Code_Entities
        SM["SynapticMesh (src/mesh.rs)"]
        SG["SynapticGraph (src/topology/graph.rs)"]
        SDB["SpikeDelayBuffer (src/delay/ring_buffer.rs)"]
    end
```
*Sources: [src/mesh.rs:37-63](), [src/topology/graph.rs:1-50](), [src/delay/ring_buffer.rs:1-50]()*

---

## 2.1 Propagation APIs and Tick Semantics

The core execution path is driven by `propagate`, `propagate_into`, and graded variant methods that advance the network simulation by a single tick [[src/mesh.rs:174-200]()]. These APIs support zero-allocation execution paths for fixed-rate simulation loops by allowing callers to reuse pre-allocated output buffers.

For full details on return contracts, zero-allocation requirements, and error atomicity, see [Propagation APIs and Tick Semantics](#2.1).

*Sources: [src/mesh.rs:174-200]()*

---

## 2.2 Spike Delay Buffer (Ring Buffer)

Temporal axonal delays are managed via a dedicated ring buffer implementation located in `[src/delay/ring_buffer.rs]()`. This component handles the injection of incoming spikes, advancement of the ring pointer per tick, and the draining of delayed spikes ready for synaptic integration. It enforces strict capacity and `max_delay` validation rules.

For full details on the buffer design, inject/drain algorithms, and capacity bounds, see [Spike Delay Buffer (Ring Buffer)](#2.2).

*Sources: [src/delay/ring_buffer.rs:1-100]()*

---

## 2.3 Core Types and Error Model

Underpinning the runtime are fundamental descriptors and type definitions located in `[src/types.rs]()` and `[src/error.rs]()`. These include identifiers like `NeuronId`, `Polarity`, `DelayTicks`, structural `SynapseDescriptor` configurations, and the unified `MeshError` enumeration governing fallible operations.

For full details on descriptor fields, type constraints, and error variants, see [Core Types and Error Model](#2.3).

*Sources: [src/types.rs:1-50](), [src/error.rs:1-50]()*

---

## 2.4 Checkpointing and Serde State Restoration

`SynapticMesh` implements `serde::Serialize` and `serde::Deserialize` via proxy structures to support deterministic checkpointing and state restoration [[src/mesh.rs:30-116]()]. Deserialization routines perform strict invariant validation, ensuring that neuron counts match, buffer capacities satisfy maximum delays, and simulation timestamps are synchronized.

For full details on proxy layouts, deserialization validation, and JSON/postcard formats, see [Checkpointing and Serde State Restoration](#2.4).

*Sources: [src/mesh.rs:30-116]()*

---

## Subsystem Collaboration Flow

One call to `propagate_into` (the allocating `propagate` wraps it) is one tick. Spikes are injected into the delay ring at their synapse's delay offset, then the current-tick slot is drained into the caller's buffer and the ring advances, so a `delay = 0` synapse delivers on the same call and a `delay = d` synapse delivers `d` ticks later. Length mismatches are rejected before any mutation; on `Err` the tick, delay buffer, and output are unchanged.

```mermaid
sequenceDiagram
    participant Caller
    participant Mesh as SynapticMesh
    participant Graph as SynapticGraph (CSR)
    participant Buffer as SpikeDelayBuffer

    Caller->>Mesh: propagate_into(source_spikes, output)
    Mesh->>Mesh: require_len(source_spikes, n), require_len(output, n)
    loop each src where source_spikes[src] is true
        Mesh->>Graph: outgoing(src)
        Graph-->>Mesh: (target, weight, delay, polarity)
        Mesh->>Buffer: inject(target, weight, delay)
    end
    Mesh->>Buffer: drain_current_tick_into(output)
    Buffer-->>Mesh: this tick's summed currents
    Mesh->>Buffer: advance()
    Mesh->>Mesh: tick += 1
    Mesh-->>Caller: Ok(())
```
*Sources: [src/mesh.rs:298-317](), [src/delay/ring_buffer.rs]()*
