# Research Summary — eecho

**Project:** eecho — eBPF HTTP traffic capture and replay for load testing
**Synthesized:** 2026-04-02
**Confidence:** HIGH (all four research files rated HIGH confidence against authoritative sources)

---

## Executive Summary

eecho is a C-based developer tool for capturing live HTTP/1.1 traffic via eBPF and replaying it at NIC-saturating throughput against a target server. The system splits cleanly into two independent binaries — a capture daemon and a replay engine — connected by a versioned custom binary capture file format. This producer-consumer topology is the proven pattern used by GoReplay, tcpreplay, and Pixie, and maps naturally onto the eBPF kernel/userspace boundary.

The recommended implementation path is: eBPF kernel programs written in C using libbpf 1.7.0 with CO-RE/BTF for kernel portability (minimum Linux 5.8), syscall tracepoints (not kprobes) for plaintext HTTP capture, BPF ring buffer for kernel-to-userspace event delivery, and a userspace session assembler for HTTP stream reassembly. The replay engine follows the wrk/wrk2 architecture: thread-per-core worker pool, each thread with a dedicated epoll instance (or io_uring for zero-copy send on kernel 6.0+), sending requests from a sequentially mmap'd capture file.

The most critical risk in this project is not architectural complexity but operational correctness: silent data loss from ring buffer overflow, HTTP body fragmentation across syscalls, and binary format instability across versions are all failure modes that look like success until they are specifically measured. Every phase must instrument these failure modes explicitly rather than discovering them in production.

---

## Key Findings

### From STACK.md

| Technology | Version | Rationale |
|------------|---------|-----------|
| libbpf | 1.7.0 | Production standard; 9x lower memory than BCC; CO-RE support; single-binary skeleton embedding |
| Clang/LLVM | 16+ | Only production-grade eBPF compiler; required for CO-RE BTF relocations |
| BPF Ring Buffer | kernel 5.8+ | Shared across CPUs, zero-copy mmap, in-order delivery; strictly better than perf buffer |
| GNU Make + libbpf-bootstrap | HEAD | Official scaffolding; encodes the clang→bpftool→gcc pipeline correctly |
| epoll + pthreads (replay) | system | Proven by wrk at 750K+ req/s; streaming workload favors epoll over io_uring |
| Custom binary format | hand-rolled | Zero-parse sequential read; FlatBuffers/Cap'n Proto add no value for single-writer sequential format |
| musl static linking | — | Self-contained binary for any container image; no runtime dependency |

**Hard minimum:** Linux kernel 5.8 (ring buffer + CO-RE baseline).

**Do not use:** BCC (requires LLVM on target, 80MB memory), CMake (does not map to BPF multi-step pipeline), pcap/HAR (parse overhead bottlenecks replay, wrong abstraction layer).

Note: ARCHITECTURE.md recommends io_uring for the worker pool (completion-based, batched, zero-copy send_zc), while STACK.md recommends epoll citing wrk benchmarks. Both are viable. io_uring is the architecturally cleaner choice for a new codebase targeting kernel 6.0+; epoll is the safer fallback. This is the one unresolved tension in the research.

---

### From FEATURES.md

**Must ship in v1 (core value):**
1. eBPF-based HTTP/1.1 capture — plaintext via syscall tracepoints; TLS via uprobes deferred to v2 or treated as explicit v1 limitation
2. Custom binary capture format with nanosecond timestamps
3. Capture CLI: `eecho capture --port 8080 --out traffic.bin`
4. Exact-pace replay CLI: `eecho replay --target http://staging:8080 traffic.bin`
5. NIC-saturating replay throughput (async I/O, connection pooling)
6. Self-contained static binary
7. Graceful shutdown (SIGTERM/SIGINT flush and exit)

**Ship early in v1 (high-value, low complexity):**
8. Capture duration control (`--duration`, `--max-requests`)
9. Request count progress reporting (periodic stderr lines with rate)
10. Capture file inspection subcommand (`eecho inspect`)

**Defer to v2+:**
- TLS capture via OpenSSL/GnuTLS uprobes
- Pattern-based replay mode (endpoint + method distribution without literal bodies)
- Replay speed multiplier
- Kubernetes daemonset packaging
- HTTP/2 support

**Anti-features to avoid explicitly:**
- GUI or web dashboard
- Live traffic mirroring (simultaneous replay)
- JWT/auth token auto-rewriting
- Automatic request deduplication (destroys load shape)
- Non-HTTP protocol support in v1

**Competitive position:** eecho is the only open-source tool combining eBPF capture (no proxy overhead) with a format optimized for replay throughput. GoReplay is the closest competitor but uses raw socket capture and a text-based format.

---

### From ARCHITECTURE.md

**Nine components with clear boundaries:**

| Component | Binary | Role |
|-----------|--------|------|
| eBPF kernel programs | kernel | Tracepoints + uprobes; writes to ring buffer; maintains LRU hash of connection state |
| BPF Loader | capture daemon | Opens/attaches BPF programs via libbpf skeleton; single-binary distribution |
| Ring Buffer Consumer | capture daemon | Polls ring buffer via `ring_buffer__poll()`; dispatches events to Session Assembler |
| Session Assembler | capture daemon | Correlates fragmented syscall events into complete HTTP records by (pid, fd) |
| File Writer | capture daemon | Buffered sequential writes to capture file; dedicated thread to decouple from I/O latency |
| Capture File | shared format | Versioned binary: fixed header + length-prefixed variable records |
| File Reader + Timing Controller | replay engine | Sequential mmap with MADV_SEQUENTIAL; emits records at exact-pace or pattern timing |
| Request Queue | replay engine | Lock-free MPSC ring; back-pressure boundary between reader and worker pool |
| Worker Thread Pool | replay engine | Thread-per-core; each thread owns a dedicated io_uring ring; no cross-thread sharing |

**Key patterns:**
- BPF Skeleton for single-binary distribution (embed bytecode at build time)
- `bpf_ringbuf_reserve()` + `bpf_ringbuf_submit()` (not `output()`) for zero-copy event writing
- LRU hash for connection state (auto-evicts under connection churn, avoids -ENOSPC)
- Thread-per-core with dedicated io_uring rings (validated by ScyllaDB, Redpanda, Apache Iggy)
- `madvise(MADV_SEQUENTIAL)` on mmap'd capture file for aggressive read-ahead

**Architecture-mandated build order:**
Capture File Format → eBPF Programs → BPF Loader + Ring Buffer Consumer → Session Assembler → File Writer → File Reader + Timing Controller → Request Queue → Worker Thread Pool → CLI

---

### From PITFALLS.md

**Top 5 pitfalls (prevent rewrites or silent data loss):**

| Pitfall | Category | Prevention |
|---------|----------|------------|
| Wrong attachment point for TLS (Pitfall 1) | Silent capture failure | Decide TLS scope in Phase 1; v1 documents plaintext-only with detection warning |
| eBPF stack overflow (512-byte limit) for body capture (Pitfall 2) | Build-time failure | Use PERCPU_ARRAY as scratch buffer; never declare large arrays on BPF stack |
| Multi-syscall HTTP body fragmentation (Pitfall 3) | Silent data corruption | Build userspace HTTP reassembly (Session Assembler) from day 1 |
| Ring buffer undersizing causes silent data loss (Pitfall 4) | Silent data loss | Start with 64MB ring buffer; expose drop counter as first-class CLI metric |
| eBPF verifier rejections (Pitfall 5) | Build-time failure | Null-check all map lookups; use bpf_probe_read_*; mask array indices; test on oldest target kernel |

**Additional pitfalls with significant impact:**
- Kernel version fragility without CO-RE (Pitfall 6): use `BPF_CORE_READ()` everywhere; check for BTF at startup
- Capture probe overhead on hot paths (Pitfall 7): prefer tracepoints over uprobes; benchmark overhead vs. baseline before shipping
- Replay connection pool exhaustion (Pitfall 8): tune `ip_local_port_range` and `tcp_tw_reuse`; implement HTTP keep-alive
- Binary format without version header (Pitfall 10): fixed magic + version in first 16 bytes; forward-compatible record framing
- HTTP/1.1 session ordering broken at replay (Pitfall 12): capture must store session IDs; replay must preserve intra-session ordering

---

## Implications for Roadmap

The architecture's build-order dependency graph drives a natural phase structure. Each phase delivers a testable artifact that validates the next phase's foundation.

### Suggested Phase Structure

**Phase 1 — Capture File Format**
- Design and finalize the binary format spec before writing any code
- Required decisions: magic bytes, version field, record layout (timestamp_ns, method, url, headers, body), session ID field, endianness (explicit little-endian), forward-compatible record framing
- Deliver: format spec document + C header with struct definitions + basic read/write roundtrip test
- Pitfalls to prevent: no version header (Pitfall 10), endianness (Pitfall 16), timestamp precision insufficient (Pitfall 9)
- Research flag: STANDARD PATTERN — binary format design is well-understood; no phase research needed

**Phase 2 — eBPF Capture Foundation**
- Implement BPF programs (tracepoints for plaintext HTTP), BPF Loader, Ring Buffer Consumer
- Validate: raw events printed to stdout, connection metadata correctly associated
- Key decisions locked here: TLS scope (v1 = plaintext only with warning), CO-RE/BTF requirement enforced at startup, ring buffer size (start 64MB)
- Deliver: standalone capture daemon that prints raw HTTP event structs to stdout
- Pitfalls to prevent: stack overflow (Pitfall 2), wrong TLS approach (Pitfall 1), kernel version fragility (Pitfall 6), verifier failures (Pitfall 5)
- Research flag: NEEDS PHASE RESEARCH — eBPF verifier behavior and uprobe attachment patterns are complex enough to warrant task-level research before implementation

**Phase 3 — Session Assembler + File Writer**
- Implement HTTP stream reassembly (Content-Length / chunked encoding parsing per connection)
- Implement buffered sequential file writer with dedicated writer thread
- Deliver: end-to-end capture pipeline writing valid `.eecho` binary files; `eecho capture` CLI working
- Pitfalls to prevent: HTTP body fragmentation (Pitfall 3), ring buffer data loss (Pitfall 4), session ordering gaps (Pitfall 12)
- Research flag: STANDARD PATTERN — HTTP reassembly state machine is well-documented

**Phase 4 — Replay Engine Core**
- Implement File Reader (sequential mmap + MADV_SEQUENTIAL + Timing Controller), Request Queue (lock-free MPSC), Worker Thread Pool (thread-per-core with dedicated io_uring or epoll rings)
- Deliver: `eecho replay` CLI achieving measurable throughput against a local HTTP server; exact-pace mode working
- Pitfalls to prevent: connection pool exhaustion (Pitfall 8), timing accuracy (Pitfall 9), shared io_uring ring anti-pattern (Architecture Anti-Pattern 3)
- Research flag: NEEDS PHASE RESEARCH — io_uring vs epoll decision for replay worker pool should be validated against actual kernel version targets and benchmarks

**Phase 5 — Observability and CLI Polish**
- Implement drop counter exposure in capture CLI
- Implement request count progress reporting (`replayed N / M (P%) @ R req/s`)
- Implement `eecho inspect` subcommand
- Implement capture duration control (`--duration`, `--max-requests`)
- Deliver: complete v1 feature set with all table-stakes features and early differentiators
- Pitfalls to prevent: silent data loss from ring buffer (Pitfall 4) — drop counter must be visible
- Research flag: STANDARD PATTERN

**Phase 6 — Performance Validation and Hardening**
- Benchmark capture overhead vs. baseline (measure p99 latency delta on captured service)
- Benchmark replay throughput (target: NIC saturation or documented bottleneck identification)
- Add static build pipeline (musl or glibc static linking)
- Document minimum kernel version requirements and TLS limitation explicitly
- Deliver: v1 release artifact — self-contained static binary with performance characterization
- Pitfalls to prevent: uprobe hot-path overhead (Pitfall 7), connection pool exhaustion (Pitfall 8)
- Research flag: STANDARD PATTERN

---

## Confidence Assessment

| Area | Confidence | Notes |
|------|------------|-------|
| Stack | HIGH | Core technologies verified against official libbpf releases, kernel docs, and production tool source (Datadog, Pixie). One unresolved tension: io_uring vs epoll for replay worker pool — both have solid backing but contradict each other in STACK.md vs ARCHITECTURE.md |
| Features | HIGH | Competitive landscape well-researched; MVP boundary is clear and defensible; TLS deferral is explicitly scoped |
| Architecture | HIGH | Component boundaries sourced from multiple production tools (Pixie, eCapture, Datadog, Apache Iggy); build order is dependency-driven and correct |
| Pitfalls | HIGH | Sources include Trail of Bits, Speedscale production post-mortem, Pixie blog, kernel docs; all critical pitfalls have concrete prevention strategies |

**Overall: HIGH**

---

## Gaps to Address During Planning

1. **io_uring vs epoll for replay workers** — STACK.md recommends epoll (citing wrk benchmarks at 750K req/s); ARCHITECTURE.md recommends io_uring (citing completion-based model, batch submission, zero-copy send_zc). Resolution: benchmark both approaches in Phase 4 task research; default to epoll for kernel 5.8-5.19, optionally upgrade to io_uring send_zc on kernel 6.0+ as a config flag.

2. **TLS capture scope for v1** — Research confirms that almost all production HTTP is TLS. PITFALLS.md recommends "document plaintext-only as v1 limitation" while FEATURES.md lists TLS uprobe capture as a v1 MVP item. This is a requirements decision, not a technical gap. Needs explicit resolution in requirements definition.

3. **Session ID format in capture file** — Architecture Component 6 notes the format "is not yet finalized" for session correlation. Phase 1 (format spec) must resolve this before any other phase can proceed.

4. **Kubernetes deployment scope** — FEATURES.md defers daemonset packaging to v2+, but PITFALLS.md covers daemonset-specific pitfalls (stale map cleanup, PSA capabilities) in depth. If Kubernetes is a near-term requirement, Phase 6 needs a Kubernetes sub-phase.

---

## Sources (Aggregated)

**High confidence / official:**
- libbpf v1.7.0 release: https://github.com/libbpf/libbpf/releases
- BPF ring buffer (libbpf maintainer): https://nakryiko.com/posts/bpf-ringbuf/
- BPF ring buffer kernel docs: https://www.kernel.org/doc/html/next/bpf/ringbuf.html
- libbpf-bootstrap: https://github.com/libbpf/libbpf-bootstrap
- CO-RE libbpf overview: https://libbpf.readthedocs.io/en/latest/libbpf_overview.html
- wrk HTTP benchmarking (C/epoll reference): https://github.com/wg/wrk
- io_uring networking patterns: https://github.com/axboe/liburing/wiki/io_uring-and-networking-in-2023
- Thread-per-core + io_uring (Apache Iggy): https://iggy.apache.org/blogs/2026/02/27/thread-per-core-io_uring/
- eBPF verifier docs: https://docs.kernel.org/bpf/verifier.html

**Medium confidence / practitioner:**
- Pixie eBPF HTTP tracing: https://blog.px.dev/ebpf-http-tracing/
- Pixie SSL/TLS uprobe tracing: https://blog.px.dev/ebpf-openssl-tracing/
- Datadog production eBPF capture: https://www.datadoghq.com/blog/ebpf-guide/
- Speedscale production post-mortem: https://speedscale.com/blog/what-i-learned-from-building-an-ebpf-based-traffic-capture-application/
- eCapture architecture (production SSL capture): https://ecapture.cc/en/2-architecture/2.9-ebpf-maps-and-data-structures.html
- Trail of Bits eBPF pitfalls: https://blog.trailofbits.com/2023/09/25/pitfalls-of-relying-on-ebpf-for-security-monitoring-and-some-solutions/
- GoReplay: https://goreplay.org/
- Kubeshark: https://github.com/kubeshark/kubeshark
