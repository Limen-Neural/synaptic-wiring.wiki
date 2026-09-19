# Getting Started

![Wiki hero](assets/hero-16x9.jpg)

## Install

`0.3.0` is the release prepared for the first crates.io publish (renamed from `synaptic-mesh`):

```toml
[dependencies]
synaptic-wiring = "0.3"
```

Or from git:

```toml
synaptic-wiring = { git = "https://github.com/Limen-Neural/synaptic-wiring" }
```

From a clone:

```bash
cargo test
cargo build --release
```

**Edition:** 2024. **MSRV:** Rust **1.98.1**. Runtime dependencies: **serde**
and **sha2**. Note `0.3.0` is pre-1.0 — pin `= "0.3.0"` for stability.

## Minimal mesh

```rust
use synaptic_wiring::topology::generators::generate_small_world;
use synaptic_wiring::mesh::SynapticMesh;

// N=1024, k=6, beta=0.1, max_delay=10, inh_fraction=0.2
let graph = generate_small_world(1024, 6, 0.1, 10, 0.2).unwrap();
let mut mesh = SynapticMesh::new(graph);

let mut spikes = vec![false; 1024];
spikes[0] = true;
let currents = mesh.propagate(&spikes).unwrap();
// currents[i] = total synaptic current at neuron i this tick
```

Allocation-free variant (writes into your buffer; no heap after setup):

```rust
let mut currents = vec![0.0f32; 1024];
mesh.propagate_into(&spikes, &mut currents).unwrap();
```

## Minimal router

```rust
use synaptic_wiring::{ChannelRouter, RouterConfig};

let mut router = ChannelRouter::new(); // default 3 channels
let decision = router.route(&[0.8, 0.2, 0.1]).unwrap();
// decision.active_channels, decision.firing_rates

let config = RouterConfig {
    channel_count: 8,
    ..RouterConfig::default()
};
// Prefer the fallible constructor; with_config panics on invalid configs.
let mut router8 = ChannelRouter::try_with_config(config).unwrap();
let _ = router8.route(&[0.0, 0.0, 0.0, 1.0, 0.0, 0.0, 0.0, 0.0]).unwrap();
```

## Fingerprint a graph

```rust
use synaptic_wiring::topology::generators::generate_small_world;

let graph = generate_small_world(128, 4, 0.1, 8, 0.2).unwrap();
println!("{}", graph.topology_digest()); // printable SHA-256 fingerprint
```

## Generators (import path)

Prefer `synaptic_wiring::topology::generators::{generate_small_world,
generate_scale_free, generate_random, generate_layered}` (also re-exported via
the topology module as used in rustdoc examples).

## Next

- [Topology](Topology)
- [SynapticMesh](SynapticMesh)
- [Channel Router](Channel-Router)

---

*Last updated: September 18, 2026*
*Updated by: Devin (Cognition)*
*Package tip reference: `f9815a6` (main)*
