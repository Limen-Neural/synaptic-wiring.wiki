![banner](images/banner.jpg)

# synaptic-wiring

[![DeepWiki](https://deepwiki.com/badge.svg)](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/synaptic-wiring?branch=main)

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

**SNN wiring, topology generation, and temporal delay infrastructure.**

Crate `synaptic-wiring` **0.3.0** on crates.io · edition 2024 · **MSRV Rust 1.99.0** (`Cargo.toml` `rust-version`, `rust-toolchain.toml`, CI and coverage pins, README all agree) · runtime deps `serde` and `sha2` · license MIT OR Apache-2.0.




| Area | Capability |
|------|------------|
| Topology | Erdős–Rényi, Watts–Strogatz, Barabási–Albert, layered; deterministic digest |
| Delays | Per-synapse `DelayTicks` + `SpikeDelayBuffer` |
| Mesh | `SynapticMesh::propagate` / `propagate_graded` + allocation-free `*_into` variants |
| Sparse maps | CSR `SparseSynapticMap` + builder |
| Router | `ChannelRouter` / `RouterConfig::validate` / `try_with_config`; on `main` (unreleased) typed `SynapticDrive` / `ModulationGain` / `ChannelIndex` args (#89) |
| Wiring | Dale's law polarity, distance-based rules |

> Mirrored from **Devin DeepWiki** (generated 2026-09-19, commit `f9815a65`, branch `main`) by **Devin (Cognition)** against `main` @ `f9815a6`.
> Source: [Devin wiki](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/synaptic-wiring?branch=main)

## Start here

| Section | What's inside |
|---------|---------------|
| [1. Overview](1-Overview) | The crate explicitly excludes neuron integration models (such as LIF or Izhikevich) and learning rules, leavin… |
| [2. Core Runtime: SynapticMesh](2-Core-Runtime-SynapticMesh) | The SynapticMesh is the primary top-level orchestrator of the synaptic-wiring codebase, defined in [src/mesh.r… |
| [3. Topology Subsystem](3-Topology-Subsystem) | The Topology Subsystem is responsible for constructing, validating, and representing the structural graph of s… |
| [4. Sparse Maps and Channel Routing](4-Sparse-Maps-and-Channel-Routing) | The sparse maps and channel routing subsystem provides an optional, self-contained routing fabric and memory-e… |
| [5. Testing, Benchmarks and Quality Gates](5-Testing-Benchmarks-and-Quality-Gates) | The synaptic-wiring codebase relies on a multi-tiered validation architecture encompassing contract tests, pro… |
| [6. Build, CI and Project Tooling](6-Build-CI-and-Project-Tooling) | For deep technical details, see the child pages: - Cargo Manifest, Profiles and Dependencies — Cargo.toml prof… |
| [7. Glossary](7-Glossary) | This page provides formal technical definitions and implementation pointers for domain-specific concepts, arch… |

<details>
<summary><b>Full index</b> — 26 pages</summary>

- [1. Overview](1-Overview)
- [1.1. Getting Started & Public API](1.1-Getting-Started-Public-API)
- [1.2. Release History and Versioning](1.2-Release-History-and-Versioning)
- [2. Core Runtime: SynapticMesh](2-Core-Runtime-SynapticMesh)
- [2.1. Propagation APIs and Tick Semantics](2.1-Propagation-APIs-and-Tick-Semantics)
- [2.2. Spike Delay Buffer (Ring Buffer)](2.2-Spike-Delay-Buffer-Ring-Buffer)
- [2.3. Core Types and Error Model](2.3-Core-Types-and-Error-Model)
- [2.4. Checkpointing and Serde State Restoration](2.4-Checkpointing-and-Serde-State-Restoration)
- [3. Topology Subsystem](3-Topology-Subsystem)
- [3.1. SynapticGraph and CSR Representation](3.1-SynapticGraph-and-CSR-Representation)
- [3.2. Topology Generators](3.2-Topology-Generators)
- [3.3. Wiring Rules, Dale's Law and Delay Assignment](3.3-Wiring-Rules-Dales-Law-and-Delay-Assignment)
- [3.4. Topology Digest](3.4-Topology-Digest)
- [4. Sparse Maps and Channel Routing](4-Sparse-Maps-and-Channel-Routing)
- [4.1. ChannelRouter and RouterConfig](4.1-ChannelRouter-and-RouterConfig)
- [4.2. Neuromodulation and Plasticity](4.2-Neuromodulation-and-Plasticity)
- [4.3. SparseSynapticMap (CSR)](4.3-SparseSynapticMap-CSR)
- [5. Testing, Benchmarks and Quality Gates](5-Testing-Benchmarks-and-Quality-Gates)
- [5.1. Propagation Contract Tests](5.1-Propagation-Contract-Tests)
- [5.2. Checkpoint Resume Property Suite](5.2-Checkpoint-Resume-Property-Suite)
- [5.3. Benchmarks and Unit Test Module](5.3-Benchmarks-and-Unit-Test-Module)
- [6. Build, CI and Project Tooling](6-Build-CI-and-Project-Tooling)
- [6.1. Cargo Manifest, Profiles and Dependencies](6.1-Cargo-Manifest-Profiles-and-Dependencies)
- [6.2. CI Workflows and Packaging Validation](6.2-CI-Workflows-and-Packaging-Validation)
- [6.3. Code Quality, Licensing and Review Gates](6.3-Code-Quality-Licensing-and-Review-Gates)
- [7. Glossary](7-Glossary)

</details>

---

*Last updated: 2026-10-26*
*Updated by: Wiki Keeper (Grok Bot) — `@claude` model pinned to `claude-sonnet-5-5` (#104); Claude `@claude` workflow and `CLAUDE.md` exclude (#93); MSRV 1.99.0, exclude list, router refactor (#89), README badges (#91), citation line remap, Mermaid fixes; earlier mirror by Devin (Cognition)*
*Package tip reference: `189dbc5`; workflow tip `f5a262a` (main)*
