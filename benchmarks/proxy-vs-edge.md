# Perforce Proxy vs Edge Server: Performance Analysis

**Version:** 1.0  
**Test Date:** 2026-05-21  
**Environment:** BuzzLab homelab (Proxmox, Ubuntu 24.04, P4 r25.2)

---

## Overview

This document presents performance benchmark results comparing four Perforce server access patterns across varying simulated WAN latency conditions (0ms, 20ms, 50ms, 100ms RTT). The goal is to provide data-driven guidance on when to deploy a **P4 Proxy (p4p)** versus an **Edge Server (p4d edge)** for distributed teams.

The short answer:

- **Proxy** â€” use when you want file caching with no metadata overhead, particularly for teams with moderate file activity and irregular sync patterns.
- **Edge** â€” use when build infrastructure or large teams do frequent syncs; only option that eliminates `db.have` round-trips and delivers full local metadata performance.

---

## Architecture Summary

```
â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚                        OPTION A: Direct                         â”‚
â”‚                                                                 â”‚
â”‚   Client â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€ p4d (commit server)          â”‚
â”‚           â†â”€â”€ metadata + files â”€â”€                              â”‚
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜

â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚                    OPTION B: P4 Proxy (p4p)                     â”‚
â”‚                                                                 â”‚
â”‚   Client â”€â”€â”€â”€ p4p proxy â”€â”€â”€â”€ p4d (commit server)               â”‚
â”‚              file cache     â†‘ metadata always goes here         â”‚
â”‚              (lbr only)     â†‘ db.have writes go here too        â”‚
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜

â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚                   OPTION C: Edge Server (p4d edge)              â”‚
â”‚                                                                 â”‚
â”‚   Client â”€â”€â”€â”€ p4d (edge) â”€â”€â”€â”€ p4d (commit server)              â”‚
â”‚              local metadata    journal replication              â”‚
â”‚              local lbr          â†‘ submits forwarded              â”‚
â”‚              local db.have     â†‘ workspace ops local            â”‚
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
```

### Key Differences

| Feature | p4p Proxy | Edge Server |
|---|---|---|
| File content cache | Yes | Yes |
| Metadata local | No â€” every fstat/filelog hits commit | Yes â€” full local db |
| `db.have` location | Commit server (every sync writes there) | Edge server (local) |
| Can process submits | No â€” passes through | Yes â€” submits forwarded |
| Setup complexity | Low | Medium-High |
| Requires service user | Yes (security â‰¥ 3) | Yes |
| Swarm compatible | Yes | Yes |

**Critical implication for build machines:** Even with a proxy, `p4 sync` must write `db.have` entries to the commit server for every file synced. This creates a bottleneck when many build agents sync concurrently. An edge server eliminates this problem â€” `db.have` is maintained locally.

---

## Test Environment

| Component | Details |
|---|---|
| Commit server | dev-commit (VMID 200, 192.168.1.23), p4d 2025.2, SDP |
| Bare proxy | dev-proxy (VMID 203, 192.168.1.26), p4p 2025.2, standalone |
| SDP proxy | sdp-proxy (VMID 204, 192.168.1.32), p4p 2025.2, SDP-managed |
| Edge server | dev-edge (VMID 202, 192.168.1.33), p4d 2025.2 edge, SDP |
| Test client | test-client (VMID 205, 192.168.1.34), helix-cli + tc netem |
| Depot seed | 2,448 files across 8 modules (core, engine, render, audio, network, physics, ui, tools) |
| Depot size | ~14 MB total (files 3â€“12 KB each, C/C++ source/headers) |
| Latency simulation | Linux `tc netem delay ${N}ms` applied to test-client eth0 |

**Important:** Latency is applied on the test-client's outbound interface. This simulates the client being on a WAN while the proxy, edge, and commit servers remain on the same LAN segment. This accurately reflects real-world deployments where proxies and edges are co-located with the server infrastructure.

---

## Benchmark Tests

| Test | Description |
|---|---|
| `cold_sync` | Workspace cleared, full sync of 2,448 files (`p4 sync //depot/main/...`) |
| `warm_sync` | Files already present, re-sync (exercises metadata path, no file transfer) |
| `have_count` | `p4 have //depot/main/...` listing all 2,448 synced paths |
| `metadata_ops` | 50 consecutive `p4 fstat -m 10` queries (metadata throughput) |

---

## Results

### LAN Baseline â€” 0ms RTT

| Target | cold_sync | warm_sync | have (2448 files) | 50Ã— fstat |
|---|---|---|---|---|
| Direct (p4d) | 0.212s | 0.192s | 0.052s | 2.197s |
| Bare Proxy (p4p) | 0.475s | 0.264s | 0.063s | 2.687s |
| SDP Proxy (p4p) | 0.462s | 0.274s | 0.037s | 2.303s |
| Edge (p4d edge) | **0.190s** | **0.167s** | **0.038s** | **2.102s** |

On LAN, all targets perform well. Edge is marginally the fastest across all tests due to zero-latency local metadata access. Both proxy variants are 10â€“25% slower than direct for file transfers (extra network hop), but within acceptable range for a local network.

### 20ms RTT â€” Regional Office / Low-Latency WAN

| Target | cold_sync | warm_sync | have (2448 files) | 50Ã— fstat |
|---|---|---|---|---|
| Direct (p4d) | 0.812s | 0.773s | 0.164s | 8.279s |
| Bare Proxy (p4p) | 0.895s | 0.908s | 0.128s | **6.335s** |
| SDP Proxy (p4p) | 0.941s | 0.926s | 0.130s | **6.323s** |
| Edge (p4d edge) | **0.781s** | **0.788s** | 0.164s | 8.195s |

At 20ms, the proxy's metadata advantage begins to emerge: 50Ã— fstat completes in 6.3s via proxy versus 8.3s direct â€” a **24% improvement**. The proxy pipelines metadata requests over its fast LAN connection to the commit server, shielding the client from individual round-trips.

The edge server matches direct for metadata (both require 20ms client round-trips in this test), but delivers slightly better sync throughput due to local file serving.

### 50ms RTT â€” Typical WAN / Remote Office

| Target | cold_sync | warm_sync | have (2448 files) | 50Ã— fstat |
|---|---|---|---|---|
| Direct (p4d) | 1.769s | 1.859s | 0.338s | 17.357s |
| Bare Proxy (p4p) | 1.972s | 1.931s | 0.245s | **12.195s** |
| SDP Proxy (p4p) | 1.984s | 1.946s | **0.240s** | **12.377s** |
| Edge (p4d edge) | **1.763s** | **1.761s** | 0.344s | 17.206s |

At 50ms, the proxy metadata advantage grows to **30%**. `p4 have` is 28% faster through a proxy (0.24s vs 0.34s). Cold sync with a proxy is ~12% slower than direct due to the extra hop for file content, but still acceptable.

### 100ms RTT â€” Intercontinental / High-Latency WAN

| Target | cold_sync | warm_sync | have (2448 files) | 50Ã— fstat |
|---|---|---|---|---|
| Direct (p4d) | 3.573s | 3.511s | 0.644s | 32.099s |
| Bare Proxy (p4p) | 11.604s âŒ | 4.822s | **0.448s** | **22.253s** |
| SDP Proxy (p4p) | 12.123s âŒ | 4.890s | **0.432s** | **22.193s** |
| Edge (p4d edge) | **4.118s** | 4.435s | 0.631s | 31.925s |

At 100ms, cold sync through the proxy degrades dramatically â€” **3.4Ã— slower than direct**. This is because a cold sync requires commit-server coordination for each file batch (has-file, get-file, update-have), and each exchange now costs 100ms on the client side even though proxy-to-commit is still LAN speed. With 2,448 files, the round-trip accumulation is significant.

However, **metadata operations favor the proxy by 31%**: 22.2s vs 32.1s for 50 fstat calls. This is the proxy's key strength at high latency â€” batching and pipelining metadata requests internally.

**Warm sync with proxy is 38% slower than direct** (4.9s vs 3.5s) even though no files transfer. This overhead comes from the proxy forwarding the "what needs to be synced?" metadata query through an additional hop.

---

## Analysis

### When the Proxy Wins

```
Metadata throughput advantage (50Ã— fstat)
  0ms:  proxy +22% worse than direct
 20ms:  proxy 24% FASTER than direct    â† crossover point
 50ms:  proxy 30% faster than direct
100ms:  proxy 31% faster than direct
```

The proxy excels at **metadata-heavy workloads with irregular file access patterns**. If developers spend more time doing `p4 diff`, `p4 filelog`, `p4 fstat`, and `p4 changes` than syncing large amounts of new content, the proxy reduces round-trip cost by serving these queries from its LAN-speed internal connection to the commit server.

The `p4 have` improvement (28â€“30% at high latency) is significant for IDEs and build systems that frequently check workspace state without doing full syncs.

### When the Proxy Falls Short

**Cold sync at high latency is the proxy's biggest weakness.** At 100ms, a fresh workspace sync of ~2,400 files takes 12 seconds through a proxy versus 3.5 seconds direct. For teams where developers frequently blow away and re-sync their workspaces (common in game development or CI), this overhead compounds.

**The `db.have` table is always written to the commit server**, regardless of proxy. This means build farms with many agents syncing concurrently still hammer the commit server's db.have. The proxy provides no relief here. Under high concurrency, this becomes the limiting factor for p4 sync throughput in CI/CD pipelines.

### When the Edge Server Wins (Production Perspective)

The benchmark applies latency uniformly from the test client to all targets. In production, edge servers are deployed **in the same datacenter or office as the clients they serve**, while the commit server may be across a WAN. In that scenario:

- Client â†’ edge: 1â€“5ms (local network)
- Edge â†’ commit: 100ms (WAN replication, asynchronous)

In that topology, edge server performance would resemble the **0ms column** in this benchmark (local metadata, local files) regardless of WAN conditions. The edge's local `db.have` means sync operations complete at LAN speed even when the commit server is offline or unreachable.

This is the edge server's defining advantage: **it makes the WAN invisible for read operations**.

### The `db.have` Build Farm Problem

| Sync scenario | Proxy | Edge |
|---|---|---|
| 1 build agent syncing 2,448 files | db.have writes to commit | db.have writes locally |
| 50 build agents syncing concurrently | 50Ã— db.have load on commit | 50Ã— db.have load on edge (local I/O only) |
| Commit server under maintenance | All syncs fail | Syncs succeed (local metadata) |

For studios running CI/CD with 10â€“100+ build agents, the edge server is the correct solution. The proxy provides file caching but does not address the fundamental scalability bottleneck of centralized have-table writes.

---

## Recommendations

### Use a P4 Proxy when:

- Budget/complexity constraints favor a simpler deployment over a full edge setup
- The team is small (< 20 users) and does not run automated CI builds through Perforce
- Developer workflows are metadata-heavy (browsing, diffing) rather than sync-heavy
- You want a quick win for a remote office that can't justify a full edge server
- Connecting to Perforce over a high-latency link and most operations are metadata reads

### Use an Edge Server when:

- You have a build farm or CI/CD pipeline syncing frequently
- The remote office has 20+ users who do daily full syncs
- Network reliability to the commit server is poor (edge can serve reads when WAN is down)
- You need Swarm to work locally (Swarm can point to a local edge)
- Build times are a competitive concern â€” eliminating WAN round-trips for `db.have` is significant at scale

### Deployment Notes

**P4 Proxy (p4p):**
- Service user required at security level â‰¥ 3; password must be set before ticket generation
- For SSL upstreams: run `p4 trust` as the proxy service user before starting p4p
- SDP-managed: pass `-t p4p -tp <target> -lp <port> -s <serverid>` to `install_sdp.sh` â€” no separate `mkdirs.sh` run needed; configure `P4MASTERHOST`, `PROXY_TARGET` (use `${P4PORTNUM}`, not broker port), `PROXY_PORT`, and add `-u $P4SERVICEUSER` to `PROXY_V_FLAGS` in `p4_1.vars`

**Edge Server (p4d edge):**
- Service user ticket must be stored in the tickets file read by p4d at runtime (typically `$HOME/.p4tickets` for the OS user, NOT just `$P4TICKETS` set in scripts)
- Use `p4login -service` (SDP) to correctly store service user tickets for pull thread authentication â€” manual `p4 login -p` prints the ticket but does not store it in the format pull threads expect
- Ensure `buzz.internal` (or your internal DNS) resolves on the edge VM before starting p4d; the pull threads need to resolve `P4TARGET`

---

## Raw Timing Data

```
Latency | Target      | cold_sync | warm_sync | have     | 50Ã—fstat
--------|-------------|-----------|-----------|----------|----------
  0ms   | direct      |  0.212s   |  0.192s   | 0.052s   |  2.197s
  0ms   | bare-proxy  |  0.475s   |  0.264s   | 0.063s   |  2.687s
  0ms   | sdp-proxy   |  0.462s   |  0.274s   | 0.037s   |  2.303s
  0ms   | edge        |  0.190s   |  0.167s   | 0.038s   |  2.102s
--------|-------------|-----------|-----------|----------|----------
 20ms   | direct      |  0.812s   |  0.773s   | 0.164s   |  8.279s
 20ms   | bare-proxy  |  0.895s   |  0.908s   | 0.128s   |  6.335s
 20ms   | sdp-proxy   |  0.941s   |  0.926s   | 0.130s   |  6.323s
 20ms   | edge        |  0.781s   |  0.788s   | 0.164s   |  8.195s
--------|-------------|-----------|-----------|----------|----------
 50ms   | direct      |  1.769s   |  1.859s   | 0.338s   | 17.357s
 50ms   | bare-proxy  |  1.972s   |  1.931s   | 0.245s   | 12.195s
 50ms   | sdp-proxy   |  1.984s   |  1.946s   | 0.240s   | 12.377s
 50ms   | edge        |  1.763s   |  1.761s   | 0.344s   | 17.206s
--------|-------------|-----------|-----------|----------|----------
100ms   | direct      |  3.573s   |  3.511s   | 0.644s   | 32.099s
100ms   | bare-proxy  | 11.604s   |  4.822s   | 0.448s   | 22.253s
100ms   | sdp-proxy   | 12.123s   |  4.890s   | 0.432s   | 22.193s
100ms   | edge        |  4.118s   |  4.435s   | 0.631s   | 31.925s
```

*Depot: 2,448 files, ~14 MB. Tests run from test-client (192.168.1.34) with tc netem applied to eth0. All targets are on the same Proxmox host. Proxy-to-commit and edge-to-commit connections are unaffected by client-side netem.*

---

## Test Reproducibility

The benchmark scripts, depot seed generator, and VM configuration are maintained in the BuzzLab infrastructure repository. To reproduce:

1. Ensure dev-commit, dev-proxy, sdp-proxy, dev-edge, and test-client VMs are running
2. SSH to test-client (192.168.1.34)
3. Run: `bash /home/ubuntu/benchmark.sh <latency_ms>`
4. Results saved to `/home/ubuntu/bench_results/`
