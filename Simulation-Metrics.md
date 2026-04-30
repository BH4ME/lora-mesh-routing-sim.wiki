# Simulation Metrics

The simulator writes one CSV row per protocol and random seed.

## Core Metrics

| Metric | Meaning |
| --- | --- |
| `unicast_pdr` | Packet delivery ratio for unicast flows. |
| `broadcast_coverage` | Fraction of possible broadcast receivers that received the packet. |
| `avg_delay_s` | Mean end-to-end delay for delivered unicast flows. |
| `tx_count` | Total number of packet transmissions. |
| `data_tx` | Number of data-packet transmissions. |
| `control_tx` | Number of control-packet transmissions. |
| `total_airtime_s` | Sum of all packet time-on-air values. |
| `airtime_per_delivery_s` | Airtime cost per successful delivery. |
| `collision_fail` | Receive failures caused by collision without capture. |
| `duplicate_rx` | Duplicate receptions or duplicate flooded packets. |
| `suppressed_forwards` | Pending forwards canceled after hearing another copy. |
| `route_cache_hits` | Times a cached route is reused. |
| `route_cache_misses` | Times route discovery is needed. |

## Formulas

Unicast packet delivery ratio:

```text
unicast_pdr = delivered_unicast_flows / total_unicast_flows
```

Broadcast coverage:

```text
broadcast_coverage =
    total_broadcast_receivers / (broadcast_flows * (node_count - 1))
```

Total airtime:

```text
total_airtime_s = sum(ToA for every transmitted packet)
```

Airtime per delivered packet:

```text
airtime_per_delivery_s =
    total_airtime_s / (delivered_unicast_flows + total_broadcast_receivers)
```

For paper-style experiments, run many random seeds and report mean and standard
deviation.

