# Quick Start

## Requirements

Python 3.9+ is enough. The simulator currently uses only the Python standard
library.

## Run Baselines

```bash
python3 lora_mesh_sim.py --protocol both --nodes 40 --duration-s 1800 --traffic unicast --seeds 3
```

## Repeated Unicast Scenario

This scenario highlights route-cache behavior:

```bash
python3 lora_mesh_sim.py \
  --protocol both \
  --nodes 50 \
  --area-m 3000 \
  --duration-s 1200 \
  --traffic unicast \
  --rate-per-min 6 \
  --pair-count 8 \
  --seeds 20 \
  --csv results/exp_50n_unicast_pairs.csv
```

## Mixed Traffic Scenario

```bash
python3 lora_mesh_sim.py \
  --protocol both \
  --nodes 50 \
  --area-m 3000 \
  --duration-s 1200 \
  --traffic mixed \
  --rate-per-min 6 \
  --pair-count 8 \
  --seeds 20 \
  --csv results/exp_50n_mixed.csv
```

## Aggregate Results

```bash
python3 analyze_results.py results/exp_50n_unicast_pairs.csv
```

## Common Parameters

| Parameter | Meaning |
| --- | --- |
| `--nodes` | Number of simulated nodes. |
| `--area-m` | Side length of the square area in meters. |
| `--duration-s` | Simulation duration in seconds. |
| `--traffic` | `unicast`, `broadcast`, or `mixed`. |
| `--pair-count` | Number of repeated unicast pairs. |
| `--seeds` | Number of random seeds. |
| `--sf` | LoRa spreading factor. |
| `--bw-hz` | LoRa bandwidth in Hz. |
| `--payload-bytes` | Payload size used for airtime calculation. |

