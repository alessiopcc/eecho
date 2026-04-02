# Feature Landscape

**Domain:** eBPF-based HTTP traffic capture and replay for load testing
**Project:** eecho
**Researched:** 2026-04-02

---

## Table Stakes

Features that every competent tool in this space provides. Absence signals an incomplete product.

| Feature | Why Expected | Complexity | Notes |
|---------|--------------|------------|-------|
| HTTP/1.1 capture (headers + body) | Core use case — no value without it | Low | Must capture method, URL, headers, body, timestamp |
| Capture to file | Required for offline replay | Low | File must be seekable/streamable for replay worker |
| Replay from file to HTTP target | Core use case — no value without it | Medium | Must send requests to a configurable host:port |
| Exact-pace replay (wall-clock timing preserved) | Users expect to mirror production load shape, not fire all at once | Medium | Timestamps in capture file must be high-resolution |
| CLI interface for capture and replay | Tooling is dev/ops-facing; no GUI needed | Low | Two subcommands: `capture` and `replay` |
| Filter by port during capture | Avoid capturing irrelevant traffic (health checks on port 3000 vs app on 8080) | Low | BPF filter in eBPF program at attach time |
| Configurable target host/port for replay | Replay against staging, not production | Low | Parameterized at replay invocation, not baked into capture file |
| Graceful shutdown (signal handling) | SIGTERM/SIGINT must flush buffers and close cleanly | Low | Required for Kubernetes and shell scripting |
| Error reporting on capture/replay failure | Users must know if the tool failed silently | Low | Exit codes + stderr messages |
| Self-contained binary | Production hosts must not need a runtime or package manager | Medium | Static build via musl or equivalent |

---

## Differentiators

Features that separate serious tools from toys. Not universally expected, but high-value for the stated use case (NIC-saturating load tests).

| Feature | Value Proposition | Complexity | Notes |
|---------|-------------------|------------|-------|
| eBPF-based capture (no proxy, no sidecar required) | Zero production-side code change; negligible overhead (~0.2µs per call, <0.3% CPU) | High | Requires kernel 5.10+ for BTF/CO-RE; uprobes for TLS; kprobes/tracepoints for plaintext |
| Custom binary capture format (not pcap/HAR) | Sequential-read optimized; avoids pcap TCP reassembly overhead; enables NIC-saturating read speed during replay | High | Format must encode: timestamp (ns), method, URL, headers[], body_len, body_bytes |
| NIC-saturating replay throughput | The stated hard performance bar — allows testing at production scale or above | High | Requires async I/O (io_uring or epoll), connection pooling, zero-copy where possible |
| TLS plaintext capture via uprobes (OpenSSL/GnuTLS) | Production traffic is almost always TLS; capturing ciphertext is useless for HTTP-level replay | High | Hook SSL_write / SSL_read uretprobes; supports OpenSSL, GnuTLS, NSS |
| Pattern-based replay mode (endpoint + method distribution, not literal bodies) | Enables load testing when exact bodies contain PII or expire (e.g., auth tokens) | High | Extract URL path, method, payload shape from capture; synthesize requests at replay |
| Replay speed multiplier (e.g., 2x, 0.5x) | Allows stress-testing beyond production pace or slower ramp-up | Medium | Divide inter-request delay by multiplier; keep request ordering |
| Kubernetes daemonset deployment | Single-host eBPF agent per node; naturally scales with cluster topology | Medium | Requires privileged container or `CAP_BPF`; hostNetwork or per-pod capture via cgroup |
| Capture duration control (timed or request-count window) | Predictable capture file sizes; scripting-friendly | Low | `--duration 60s` or `--max-requests 100000` flags |
| Request count progress reporting | Users want to know replay is progressing and at what rate | Low | Periodic stderr lines: "replayed 10,000 / 85,432 (11.7%) @ 23,400 req/s" |
| Capture file inspection subcommand | Debug what was captured without replaying; validate format correctness | Low | `eecho inspect capture.bin` → human-readable summary |

---

## Anti-Features

Things to explicitly NOT build in v1. Each has a reason — not just scope trimming.

| Anti-Feature | Why Avoid | What to Do Instead |
|--------------|-----------|-------------------|
| GUI / web dashboard | Requires a server process, auth, state management; adds deployment complexity with zero throughput benefit | Pure CLI; structured output (JSON) for humans who want to parse |
| Live traffic mirroring (simultaneous replay to secondary) | Requires in-memory fan-out, increases capture-path latency, complex connection lifecycle; not needed for load testing | Capture to file first; replay is a separate step |
| JWT / auth token auto-rewriting at replay time | Requires understanding auth schemes, secret management, token refresh flows — a security surface | Document the problem; let operators pre-process captures with a filter script; provide `--header-override` flag as escape hatch |
| Automatic request deduplication | Deduplicating by URL+body destroys load shape; production load IS repetitive by design | Keep all captured requests including duplicates; duplication is not a bug |
| Multi-host coordinated capture | Distributed capture requires consensus, clock sync, merge logic — a separate product problem | Single-host v1; Kubernetes daemonset per node covers most cases without coordination |
| Non-HTTP protocol support (gRPC, WebSocket, raw TCP) | Each protocol requires a separate eBPF dissector and replay engine; gRPC in particular needs HTTP/2 framing | HTTP/1.1 only for v1; HTTP/2 is a v2 candidate if there is demand |
| Capture file encryption | Not a security tool; operators should use filesystem-level encryption if needed | Document that captures may contain sensitive data; add a warning on capture start |
| Built-in mock/stub generation from captured responses | Response mocking is a fundamentally different product category (Speedscale, WireMock) | Out of scope; eecho is a load tool, not a test double framework |
| Cloud storage integration (S3, GCS) for capture files | Adds SDK dependencies, auth surface, network dependency; tooling should stay simple | Operators pipe output to cloud tools themselves (e.g., `eecho capture | aws s3 cp`) |
| Plugin / middleware system | Plugin APIs are permanent API commitments; premature abstraction before the format stabilizes is expensive | Direct configuration flags; plugin system only after format is proven stable |

---

## Feature Dependencies

```
TLS capture via uprobes
  └── requires: HTTP/1.1 capture (headers + body) [core]
  └── requires: identification of target process (pid or port-based attach)

Pattern-based replay mode
  └── requires: capture-to-file
  └── requires: exact-pace replay (same engine, different request construction)
  └── optionally benefits from: speed multiplier

NIC-saturating replay throughput
  └── requires: custom binary format (pcap parsing overhead would bottleneck)
  └── requires: connection pooling + async I/O in replay engine
  └── requires: capture file designed for sequential read (no random seeks)

Kubernetes daemonset deployment
  └── requires: self-contained binary
  └── requires: graceful shutdown (signal handling)
  └── optionally benefits from: capture duration control (for finite test windows)

Replay speed multiplier
  └── requires: exact-pace replay (multiplier scales the timing intervals)

Capture file inspection subcommand
  └── requires: capture-to-file
  └── requires: custom binary format (must be self-describing or have a schema)

Request count progress reporting
  └── requires: exact-pace replay or pattern-based replay (both need a counter)
```

---

## MVP Recommendation

The minimum set that delivers the core value ("load tests that mirror production") and is complete enough to be useful:

**Must ship in v1:**
1. eBPF-based HTTP/1.1 capture (plaintext ports via kprobes/tracepoints, plus TLS via uprobes for OpenSSL)
2. Custom binary capture format with nanosecond timestamps
3. Capture-to-file CLI (`eecho capture --port 8080 --out traffic.bin`)
4. Exact-pace replay from file (`eecho replay --target http://staging:8080 traffic.bin`)
5. NIC-saturating replay throughput (async I/O, connection pooling)
6. Self-contained static binary
7. Graceful shutdown

**Ship early in v1 (high-value, low-cost):**
8. Capture duration control (`--duration`, `--max-requests`)
9. Request count progress reporting
10. Capture file inspection subcommand (`eecho inspect`)

**Defer explicitly (v2+):**
- Pattern-based replay mode (depends on v1 format proving stable)
- Replay speed multiplier (after exact-pace is validated)
- Kubernetes daemonset packaging (after single-host baseline works)
- HTTP/2 support

---

## Competitive Positioning

| Tool | Capture Method | Format | Replay Throughput | TLS | K8s-native |
|------|---------------|--------|-------------------|-----|------------|
| **eecho** | eBPF (no proxy) | Custom binary | Target: NIC saturation | uprobes (planned) | daemonset (v2) |
| GoReplay | Raw socket / libpcap | Custom text | High (Go HTTP client pool) | Proxy-based (PRO only) | Sidecar |
| tcpreplay | pcap files | pcap | Line rate possible (DPDK mode) | No (replays ciphertext) | No |
| mitmproxy | MITM proxy | HAR / flows | Low (not a load tool) | MITM cert install required | Sidecar |
| Speedscale | eBPF + sidecar | Proprietary | High | Yes | Yes (SaaS) |
| Kubeshark | eBPF | pcap | None (observability only) | uprobes | daemonset |

eecho's differentiated position: eBPF capture with no proxy overhead + custom format optimized for replay throughput. The only open-source tool combining these two properties.

---

## Sources

- [GoReplay — Open-Source Traffic Replay & Testing Tool](https://goreplay.org/)
- [GoReplay — Capturing and Replaying Traffic](https://docs.goreplay.org/untitled/capturing-and-replaying-traffic)
- [GoReplay GitHub (probelabs fork)](https://github.com/probelabs/goreplay)
- [API Traffic Replay Testing: The Definitive Guide (2026) — Speedscale](https://speedscale.com/blog/definitive-guide-to-traffic-replay/)
- [mitmproxy — Proxy Modes](https://docs.mitmproxy.org/stable/concepts/modes/)
- [mitmproxy — How It Works](https://docs.mitmproxy.org/stable/concepts/how-mitmproxy-works/)
- [Tcpreplay — Overview](https://tcpreplay.appneta.com/wiki/overview.html)
- [eBPF Practical Tutorial: Capturing SSL/TLS Plain Text Using uprobe](https://eunomia.dev/tutorials/30-sslsniff/)
- [How to Inspect SSL/TLS Traffic with eBPF — OneUptime](https://oneuptime.com/blog/post/2026-01-07-ebpf-ssl-tls-inspection/view)
- [Kubeshark — GitHub](https://github.com/kubeshark/kubeshark)
- [GoReplay — Accurate Sessions in Performance Testing](https://goreplay.org/blog/accurate-sessions-performance-testing/)
- [How to Capture Network Traffic in Kubernetes — Speedscale](https://speedscale.com/blog/how-to-capture-network-traffic-in-kubernetes/)
