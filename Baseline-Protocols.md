# Baseline Protocols

The included protocols are behavior-equivalent research baselines. They are not
line-by-line firmware clones.

## Meshtastic-like Managed Flooding

Model:

```text
1. A source transmits a DATA packet.
2. A relay-capable node that hears a new DATA packet schedules a delayed rebroadcast.
3. If the node hears another copy before its scheduled rebroadcast, it cancels forwarding.
4. A packet stops when TTL reaches zero or the destination receives it.
```

Forwarding delay:

```text
SNR_penalty = clamp((8 - SNR_margin) / 8, 0, 1) * 0.6
Delay = base_delay + SNR_penalty + random_jitter - role_discount
```

Expected behavior:

```text
Higher reliability
Higher duplicate forwarding
Higher total airtime
```

## MeshCore-like Path Cache / Source Route

Model:

```text
1. If the source has no cached route, it floods an RREQ.
2. The destination returns an RREP along the reverse discovered path.
3. The source caches the discovered path.
4. Later unicast DATA packets carry the complete source route.
5. Only the next node on the source route forwards the packet.
```

Expected behavior:

```text
Lower airtime when route-cache hits are high
Lower duplicate forwarding
More sensitivity to weak hops in a fixed path
```

This contrast motivates future hybrid or opportunistic routing mechanisms.

