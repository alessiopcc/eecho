# Roadmap: eecho

## Overview

eecho delivers eBPF-based HTTP traffic capture and NIC-saturating replay in five sequential phases, each building directly on the last. The binary capture format is designed first because every other component depends on it. The eBPF kernel programs come next, then the userspace pipeline that assembles HTTP sessions and writes the format to disk. The replay engine reads that format and fires requests at a target. The final phase integrates everything into a single polished CLI binary, adds observability surfaces, and validates that the system meets its hard performance bar.

## Phases

**Phase Numbering:**
- Integer phases (1, 2, 3): Planned milestone work
- Decimal phases (2.1, 2.2): Urgent insertions (marked with INSERTED)

Decimal phases appear between their surrounding integers in numeric order.

- [ ] **Phase 1: Capture Format** - Design and implement the versioned binary capture format that all other components share
- [ ] **Phase 2: eBPF Capture Core** - Implement BPF kernel programs and userspace ring buffer consumer that emit raw HTTP events
- [ ] **Phase 3: Session Assembly and File Writing** - Reassemble fragmented HTTP streams and write complete records to the capture format
- [ ] **Phase 4: Replay Engine** - Build the high-throughput file reader, timing controller, and worker pool that saturates the NIC
- [ ] **Phase 5: CLI, Observability, and Static Binary** - Integrate all components under one CLI, expose drop counters and progress, and produce a self-contained static binary

## Phase Details

### Phase 1: Capture Format
**Goal**: The binary capture format is fully specified and validated — every component that reads or writes traffic has a stable, versioned contract
**Depends on**: Nothing (first phase)
**Requirements**: FMT-01, FMT-02, FMT-03, FMT-04
**Success Criteria** (what must be TRUE):
  1. A capture file written by one version of the tool can be parsed by a reader compiled against the same header — roundtrip read/write produces identical records
  2. Running `eecho inspect capture.bin` prints a human-readable summary of the file (record count, time range, methods, URLs)
  3. The file header contains a magic byte sequence and a version field that a reader can check before attempting to parse records
  4. Timestamps stored in the format have nanosecond precision, readable back to the original value without rounding
**Plans**: TBD

### Phase 2: eBPF Capture Core
**Goal**: Raw HTTP request events (method, URL, headers, partial body) are delivered from kernel space to userspace via the ring buffer with no silent data loss
**Depends on**: Phase 1
**Requirements**: CAPT-01, CAPT-06, CAPT-07
**Success Criteria** (what must be TRUE):
  1. Running the capture daemon against a host serving HTTP/1.1 traffic produces raw event structs printed to stdout — method, URL, and headers visible for each request
  2. HTTP bodies fragmented across multiple write() syscalls are correctly reassembled before the event is delivered to userspace
  3. Running the capture daemon against a high-traffic host shows no measurable latency increase on the captured service (capture overhead is within acceptable production bounds)
  4. The ring buffer drop counter is non-zero only when the ring truly overflows — no phantom drops, no silent discards
**Plans**: TBD

### Phase 3: Session Assembly and File Writing
**Goal**: The end-to-end capture pipeline writes valid, complete `.eecho` binary files from live HTTP traffic — `eecho capture` is functional
**Depends on**: Phase 2
**Requirements**: CAPT-02, CAPT-03, CAPT-04, CAPT-05
**Success Criteria** (what must be TRUE):
  1. Running `eecho capture --port 8080 --out traffic.bin` produces a valid binary file that `eecho inspect` can parse and summarize
  2. Sending SIGTERM or SIGINT to a running capture stops it cleanly — buffers are flushed, file is closed, and no partial records appear in the output
  3. Capture can be limited by duration (`--duration 60s`) or request count (`--max-requests 10000`) and stops at the configured limit without data corruption
  4. Capture can be filtered to a specific port — requests on other ports do not appear in the output file
  5. Errors (insufficient privilege, missing BTF, ring buffer overflow) are reported to stderr with a non-zero exit code and a message that describes the problem
**Plans**: TBD

### Phase 4: Replay Engine
**Goal**: Captured traffic can be replayed against a target at production pace and at throughput that saturates the network interface
**Depends on**: Phase 3
**Requirements**: REPL-01, REPL-02, REPL-03, REPL-04, REPL-05
**Success Criteria** (what must be TRUE):
  1. Running `eecho replay --target http://staging:8080 traffic.bin` fires all captured requests at the target and exits cleanly when the file is exhausted
  2. In exact-pace mode, the inter-request timing in replay matches the captured inter-request timing within a measurable tolerance
  3. In pattern-based mode, replay distributes requests across captured endpoints and methods according to the proportions in the capture file — without requiring literal request bodies
  4. Replay throughput reaches NIC saturation (or a documented bottleneck is identified that is not the replay engine itself) on a loopback or direct-connect test
  5. Replay prints periodic progress lines to stderr showing requests replayed, current rate, and percentage complete
**Plans**: TBD

### Phase 5: CLI, Observability, and Static Binary
**Goal**: All capabilities are accessible through a single, self-contained binary with no runtime dependencies — the v1 release artifact is complete
**Depends on**: Phase 4
**Requirements**: CLI-01, CLI-02, CLI-03
**Success Criteria** (what must be TRUE):
  1. A single binary provides `eecho capture`, `eecho replay`, and `eecho inspect` subcommands — running any subcommand without required arguments prints usage
  2. The binary runs on any Linux 5.8+ host without installing additional libraries — confirmed by copying the binary to a fresh environment and running it
  3. During capture, the operator can see the ring buffer drop counter in the terminal output — the counter increments visibly when the ring overflows under load
**Plans**: TBD

## Progress

**Execution Order:**
Phases execute in numeric order: 1 → 2 → 3 → 4 → 5

| Phase | Plans Complete | Status | Completed |
|-------|----------------|--------|-----------|
| 1. Capture Format | 0/TBD | Not started | - |
| 2. eBPF Capture Core | 0/TBD | Not started | - |
| 3. Session Assembly and File Writing | 0/TBD | Not started | - |
| 4. Replay Engine | 0/TBD | Not started | - |
| 5. CLI, Observability, and Static Binary | 0/TBD | Not started | - |
