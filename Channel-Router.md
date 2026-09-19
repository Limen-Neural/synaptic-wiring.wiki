# Channel Router

![Wiki hero](assets/hero-16x9.jpg)

**Module:** `src/router.rs`

Generic multi-channel SNN router: integrates channel stimuli through a bank of
**NeuromodNeuron** (NIF) units over a fixed number of internal timesteps, then
emits a sparse **RoutingDecision**.

## Construction

```rust
let mut router = ChannelRouter::new(); // default 3 channels

let config = RouterConfig {
    channel_count: 8,
    ..RouterConfig::default()
};
// Fallible constructor — prefer it; with_config panics on invalid configs.
let mut router = ChannelRouter::try_with_config(config)?;
```

`RouterConfig::validate` (called by `try_with_config` and by deserialization)
rejects:

- non-finite parameters (`self_weight`, `cross_weight`, `threshold`, …),
- out-of-range rates (leak / activation fractions must be in `0.0..=1.0`),
- `routing_timesteps == 0` or above `MAX_ROUTING_TIMESTEPS` (4096),
- `channel_count` outside `1..=MAX_ROUTER_CHANNELS` (1024).

Validation runs **before** the dense weight tables are allocated. Failures
surface as `MeshError::InvalidRouterConfig { field, reason }`, shared by the
constructor and serde paths. Deserialization additionally checks neuron /
fatigue / baseline weight-shape agreement; missing `config` / `channel_fatigue`
/ `baseline_weights` on legacy snapshots are still filled in.

## Route

```rust
let decision = router.route(&[0.8, 0.2, 0.1])?;
// decision.active_channels, decision.firing_rates
// decision.is_active(i), decision.is_empty()

let decision = router.route_modulated(&inputs, &NeuromodState::rewarded())?;
```

Ingress is **atomic**: non-finite signals or invalid neuromodulation values are
rejected before any router state mutates
(`MeshError::NonFiniteSignal` / `MeshError::NonFiniteNeuromodulator` /
`MeshError::OutOfRangeNeuromodulator`).

## Neuromodulation helpers

`NeuromodState` presets: `balanced()`, `stressed()`, `rewarded()`.

Adaptation APIs include `apply_feedback`, `set_global_gain`, `weight_matrix`,
`fatigue`, etc.

## Removed aliases

The former `AhlRouter` / `AHL_NUM_CHANNELS` aliases were removed in the #7
router generalization and are **not** exported. Use `ChannelRouter` and
`RouterConfig.channel_count`.

## Boundary

`NeuromodNeuron` is **router-internal** — see [Crate Boundary](Crate-Boundary).

---

*Last updated: September 18, 2026*
*Updated by: Devin (Cognition)*
*Package tip reference: `f9815a6` (main)*
