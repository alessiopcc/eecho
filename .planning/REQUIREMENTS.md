# Requirements: eecho

**Defined:** 2026-04-02
**Core Value:** Capture real production HTTP traffic and replay it at NIC-saturating speeds

## v1 Requirements

### Capture

- [ ] **CAPT-01**: User can capture HTTP/1.1 requests (method, URL, headers, body) on a host using eBPF
- [ ] **CAPT-02**: User can filter capture by port to avoid irrelevant traffic
- [ ] **CAPT-03**: User can limit capture by duration (e.g., `--duration 60s`) or request count (e.g., `--max-requests 10000`)
- [ ] **CAPT-04**: Capture handles SIGTERM/SIGINT gracefully — flushes buffers and closes cleanly
- [ ] **CAPT-05**: Capture reports errors clearly via stderr with meaningful exit codes
- [ ] **CAPT-06**: Capture overhead is low enough to run on production hosts without impacting service performance
- [ ] **CAPT-07**: Capture correctly reassembles HTTP bodies fragmented across multiple write() syscalls

### Format

- [ ] **FMT-01**: Captured traffic is saved to a custom binary format optimized for sequential reads
- [ ] **FMT-02**: Capture format preserves nanosecond timestamps for timing-accurate replay
- [ ] **FMT-03**: Capture format includes a version header for forward compatibility
- [ ] **FMT-04**: User can inspect a capture file to see human-readable summary (`eecho inspect capture.bin`)

### Replay

- [ ] **REPL-01**: User can replay captured traffic against a configurable target host:port
- [ ] **REPL-02**: Exact-pace replay mode reproduces requests at real production timing
- [ ] **REPL-03**: Pattern-based replay mode fires requests based on endpoint/method distributions
- [ ] **REPL-04**: Replay engine can saturate the network interface card
- [ ] **REPL-05**: Replay reports progress periodically (requests replayed, rate, percentage)

### Build & CLI

- [ ] **CLI-01**: Single binary with subcommands: `eecho capture`, `eecho replay`, `eecho inspect`
- [ ] **CLI-02**: Self-contained static binary with no runtime dependencies
- [ ] **CLI-03**: Ring buffer drop counter exposed to operator during capture

## v2 Requirements

### Performance

- **PERF-01**: Replay speed multiplier (e.g., 2x, 0.5x production pace)

### TLS

- **TLS-01**: Capture HTTPS plaintext traffic via uprobes on SSL_write/SSL_read
- **TLS-02**: Support OpenSSL, BoringSSL, and GnuTLS TLS libraries

### Deployment

- **DEPL-01**: Kubernetes daemonset manifest and container image
- **DEPL-02**: Kubernetes sidecar deployment option
- **DEPL-03**: Minimal Linux capabilities (CAP_BPF, CAP_PERFMON) instead of full privileged mode

### Streaming

- **STRM-01**: Live streaming/mirroring of captured traffic to another destination
- **STRM-02**: Multi-host coordinated capture

## Out of Scope

| Feature | Reason |
|---------|--------|
| GUI / web dashboard | CLI-first tool; adds deployment complexity with zero throughput benefit |
| JWT/auth token auto-rewriting | Security surface; let operators pre-process with filter scripts |
| Non-HTTP protocols (gRPC, WebSocket, raw TCP) | Each requires a separate dissector and replay engine |
| Automatic request deduplication | Production load IS repetitive; deduplication destroys load shape |
| Cloud storage integration (S3, GCS) | Adds SDK dependencies; operators pipe to cloud tools themselves |
| Plugin / middleware system | Premature abstraction before format stabilizes |
| Capture file encryption | Not a security tool; use filesystem-level encryption |
| Mock/stub generation from responses | Different product category (WireMock, Speedscale) |

## Traceability

| Requirement | Phase | Status |
|-------------|-------|--------|
| FMT-01 | Phase 1 | Pending |
| FMT-02 | Phase 1 | Pending |
| FMT-03 | Phase 1 | Pending |
| FMT-04 | Phase 1 | Pending |
| CAPT-01 | Phase 2 | Pending |
| CAPT-06 | Phase 2 | Pending |
| CAPT-07 | Phase 2 | Pending |
| CAPT-02 | Phase 3 | Pending |
| CAPT-03 | Phase 3 | Pending |
| CAPT-04 | Phase 3 | Pending |
| CAPT-05 | Phase 3 | Pending |
| REPL-01 | Phase 4 | Pending |
| REPL-02 | Phase 4 | Pending |
| REPL-03 | Phase 4 | Pending |
| REPL-04 | Phase 4 | Pending |
| REPL-05 | Phase 4 | Pending |
| CLI-01 | Phase 5 | Pending |
| CLI-02 | Phase 5 | Pending |
| CLI-03 | Phase 5 | Pending |

**Coverage:**
- v1 requirements: 19 total
- Mapped to phases: 19
- Unmapped: 0 ✓

---
*Requirements defined: 2026-04-02*
*Last updated: 2026-04-02 after roadmap creation*
