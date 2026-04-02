# eecho

## What This Is

eecho is an eBPF-based HTTP traffic capture and replay tool for load testing. It captures real production traffic on a host, saves it to a high-performance binary format, and replays it against target environments at speeds that can saturate the network card. Built for engineers who want load tests that reflect actual production behavior, not synthetic scripts.

## Core Value

Capture real production HTTP traffic and replay it with enough performance to saturate the NIC — making load tests that perfectly mirror reality trivially easy to create.

## Requirements

### Validated

(None yet — ship to validate)

### Active

- [ ] eBPF-based HTTP request capture on a single host (headers, body, timing)
- [ ] Custom binary format optimized for sequential read speed and minimal parsing overhead
- [ ] High-performance replay tool that reads captured traffic and fires requests at a target
- [ ] Exact reproduction mode — replay requests as captured at real production pace
- [ ] Pattern-based mode — replay request patterns (endpoints, methods, payload shapes)
- [ ] Replay performance capable of saturating the NIC
- [ ] CLI interface for capture and replay operations
- [ ] Kubernetes-friendly deployment (daemonset or sidecar)

### Out of Scope

- Live streaming/mirroring to another destination — future version
- Traffic multiplier (replay at Nx speed) — future version
- Multi-host coordinated capture — future version
- Non-HTTP protocols (TCP, gRPC, WebSocket) — HTTP-only for v1
- GUI or web dashboard — CLI-first tool

## Context

- eBPF programs must be written in C regardless of userspace language choice
- Userspace tooling: C preferred, Rust acceptable — research will inform final choice
- k6 was considered for replay but rejected: no native capture format ingestion, and JS runtime would bottleneck before NIC saturation
- Custom replay tool lives in the same repo as the capture tool for tight format integration
- Target deployment is Kubernetes (daemonset or sidecar) but single-host operation is the v1 baseline
- The capture format must preserve request timing to enable real-pace replay

## Constraints

- **Language**: C preferred for userspace, Rust acceptable. eBPF programs in C.
- **Performance**: Replay must be capable of saturating the network interface — this is the hard performance bar.
- **Platform**: Linux only (eBPF requirement).
- **Capture overhead**: Must be low enough to run on production hosts without impacting service performance.

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Custom binary format over HAR/pcap | k6 can't natively replay from interoperable formats; custom format enables NIC-saturating read speed | — Pending |
| Custom replay tool over k6 | k6 JS runtime would bottleneck before NIC saturation; tight integration with capture format needed | — Pending |
| HTTP-only for v1 | Keeps capture complexity manageable; HTTP covers the primary use case | — Pending |
| Single-host capture for v1 | Simpler architecture; Kubernetes daemonset naturally scales per-node anyway | — Pending |

## Evolution

This document evolves at phase transitions and milestone boundaries.

**After each phase transition** (via `/gsd:transition`):
1. Requirements invalidated? → Move to Out of Scope with reason
2. Requirements validated? → Move to Validated with phase reference
3. New requirements emerged? → Add to Active
4. Decisions to log? → Add to Key Decisions
5. "What This Is" still accurate? → Update if drifted

**After each milestone** (via `/gsd:complete-milestone`):
1. Full review of all sections
2. Core Value check — still the right priority?
3. Audit Out of Scope — reasons still valid?
4. Update Context with current state

---
*Last updated: 2026-04-02 after initialization*
