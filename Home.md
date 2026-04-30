# LoRa Mesh Routing Simulator Wiki

Welcome to the wiki for `lora-mesh-routing-sim`.

This project is a packet-level Python simulator for LoRa mesh routing research.
It compares behavior-equivalent baselines under the same topology, traffic,
propagation, collision, and LoRa airtime assumptions.

## Pages

- [Quick Start](Quick-Start)
- [Terminology and Formulas](Terminology-and-Formulas)
- [Simulation Metrics](Simulation-Metrics)
- [Baseline Protocols](Baseline-Protocols)

## Repository

Main repository:

<https://github.com/BH4ME/lora-mesh-routing-sim>

Clone:

```bash
git clone https://github.com/BH4ME/lora-mesh-routing-sim.git
cd lora-mesh-routing-sim
```

## Current Baselines

- `meshtastic-like`: managed flooding with delayed rebroadcast and suppression.
- `meshcore-like`: route discovery, route reply, path cache, and source route.

The simulator is not a firmware clone. It is a research harness for fair
comparison and future protocol development.

