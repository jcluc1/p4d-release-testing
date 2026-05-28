# p4d Release Testing

Real-world operator testing notes for Perforce Helix Core (p4d) releases. This is not official Perforce documentation — it's what actually happens in practice, including gotchas, tested behaviors, and operational findings from a lab environment.

## What's here

### Releases

Tested findings for each major p4d release — upgrade behavior, schema changes, new features verified against real workloads.

| Release | Doc |
|---------|-----|
| 2026.1 | [releases/2026.1.md](releases/2026.1.md) |

### Benchmarks

Performance testing across different server topologies.

| Test | Doc |
|------|-----|
| Proxy vs Edge — latency benchmark | [benchmarks/proxy-vs-edge.md](benchmarks/proxy-vs-edge.md) |

## Lab environment

- Proxmox homelab, Ubuntu 24.04
- SDP (Server Deployment Package) managed installs
- Tests run against real workloads, not synthetic benchmarks only

## Scope

This repo covers p4d (the server). It may also include Helix Swarm and related components where they interact with server behavior.
