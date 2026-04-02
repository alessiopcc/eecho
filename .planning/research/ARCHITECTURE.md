# Architecture Patterns

**Domain:** eBPF-based HTTP traffic capture and high-performance replay
**Researched:** 2026-04-02
**Confidence:** HIGH (core eBPF patterns verified against kernel docs, libbpf docs, and production tools like Datadog, Pixie, eCapture)

---

## Recommended Architecture

The system splits cleanly into two independent binaries (capture daemon and replay tool) sharing a common capture file format library. This is the same topology used by GoReplay, tcpreplay, and Pixie — a producer-consumer split across kernel space, userspace daemon, storage, and replay engine.

```
┌─────────────────────────────────────────────────────────────────┐
│  KERNEL SPACE                                                   │
│                                                                 │
│  ┌──────────────┐   ┌──────────────┐   ┌──────────────────┐   │
│  │ kprobe/      │   │ uprobe       │   │  BPF Maps        │   │
│  │ tracepoint   │   │ (SSL libs)   │   │  (conn_info_map) │   │
│  │ hooks        │   │              │   │  HASH: fd→conn   │   │
│  └──────┬───────┘   └──────┬───────┘   └──────────────────┘   │
│         │                  │                                    │
│         └──────────────────▼────────────────────────────┐      │
│                     BPF_MAP_TYPE_RINGBUF                 │      │
│                     (shared MPSC ring)                   │      │
└──────────────────────────────────────────────────────────┼──────┘
                                                           │ mmap
┌──────────────────────────────────────────────────────────▼──────┐
│  USERSPACE CAPTURE DAEMON (eecho-capture)                       │
│                                                                 │
│  ┌────────────────┐   ┌──────────────────┐   ┌─────────────┐  │
│  │ BPF Loader     │   │ Ring Buffer       │   │ Session      │  │
│  │ (libbpf +      │   │ Consumer          │   │ Assembler    │  │
│  │  BPF skeleton) │   │ ring_buffer__poll │   │ (req/resp    │  │
│  └────────────────┘   └──────────┬───────┘   │  correlation)│  │
│                                  │           └──────┬───────┘  │
│                                  └──────────────────┘          │
│                                                    │            │
│                              ┌─────────────────────▼─────────┐ │
│                              │ File Writer                    │ │
│                              │ (buffered sequential writes)   │ │
│                              └─────────────────────┬─────────┘ │
└────────────────────────────────────────────────────┼────────────┘
                                                     │
                          ┌──────────────────────────▼─────────┐
                          │  CAPTURE FILE (.eecho binary)       │
                          │  File header + record stream        │
                          │  (sequential, fixed + var fields)   │
                          └──────────────────────────┬──────────┘
                                                     │
┌────────────────────────────────────────────────────▼────────────┐
│  USERSPACE REPLAY ENGINE (eecho-replay)                         │
│                                                                 │
│  ┌────────────────┐   ┌──────────────────┐   ┌─────────────┐  │
│  │ File Reader    │   │ Timing           │   │ Request      │  │
│  │ (sequential    │   │ Controller       │   │ Queue        │  │
│  │  mmap or read) │   │ (exact/pattern   │   │ (lock-free   │  │
│  └───────┬────────┘   │  mode)           │   │  MPSC)       │  │
│          └────────────┴──────────────────┘   └──────┬───────┘  │
│                                                      │          │
│  ┌───────────────────────────────────────────────────▼───────┐  │
│  │ Worker Thread Pool (thread-per-core)                      │  │
│  │ Each thread: io_uring ring + connection pool              │  │
│  │ No cross-thread sharing of rings (avoids sync overhead)   │  │
│  └───────────────────────────────────────────────────────────┘  │
│                              │                                  │
└──────────────────────────────┼──────────────────────────────────┘
                               │ TCP connections
                    ┌──────────▼───────────┐
                    │  TARGET HOST         │
                    │  (HTTP server under  │
                    │   load test)         │
                    └──────────────────────┘
```

---

## Component Boundaries

### Component 1: eBPF Kernel Programs (C)

**Responsibility:** Intercept HTTP traffic at the kernel boundary with minimal overhead. Two probe strategies work in concert:

- **Syscall tracepoints** (`sys_enter_accept4`, `sys_exit_accept4`, `sys_enter_read`, `sys_enter_write`, `sys_enter_close`) — captures plaintext HTTP on non-TLS connections. The accept4 entry+return pair captures the socket metadata and assigned file descriptor atomically.
- **Uprobes on SSL library functions** (`SSL_read`, `SSL_write` in libssl; `gnutls_record_send`/`recv` in GnuTLS) — captures plaintext before encryption. This is the only viable approach for TLS; kprobes see only encrypted bytes and are useless for HTTP content capture.

**State maintained in kernel:** A `BPF_MAP_TYPE_HASH` keyed by `(pid, fd)` stores connection metadata (remote IP, port, local port, protocol). This allows each write/read event to be annotated with connection identity without a userspace round-trip. LRU variant is preferred to bound memory under connection churn.

**Output:** Events written to `BPF_MAP_TYPE_RINGBUF` using `bpf_ringbuf_reserve()` / `bpf_ringbuf_submit()`. The reserve/submit pattern writes directly into shared memory mapped to userspace — no copy, no extra syscall for consumption.

**Does not communicate with:** File writer, replay engine, anything outside the BPF maps and ring buffer.

---

### Component 2: BPF Loader (C, libbpf)

**Responsibility:** Load and attach eBPF programs to their hook points. Manages the program lifecycle: open ELF object → create maps → load/verify programs → attach probes → tear down on exit.

Uses libbpf's BPF skeleton pattern (`bpftool gen skeleton`) to embed compiled BPF bytecode directly into the binary, eliminating runtime `.o` file distribution. The skeleton provides type-safe, generated C accessors for all maps and programs.

**Communicates with:** eBPF kernel programs (via kernel APIs), Ring Buffer Consumer (hands over ring buffer file descriptor after setup).

**Does not communicate with:** Session Assembler, File Writer, Replay Engine.

---

### Component 3: Ring Buffer Consumer (C, libbpf)

**Responsibility:** Poll the shared ring buffer and dispatch raw events to the Session Assembler. Uses `ring_buffer__poll()` from libbpf which internally uses `epoll` on the ring buffer fd.

Back pressure strategy: when `bpf_ringbuf_reserve()` returns NULL in kernel space, the event is dropped and a drop counter map is incremented. The consumer reads this counter and surfaces it as a metric. The userspace consumer should be lean — do as little as possible per event and hand off to a queue; any blocking here starves the kernel-side producers.

**Communicates with:** eBPF Kernel Programs (reads from ring buffer mmap), Session Assembler (writes raw events to internal queue).

---

### Component 4: Session Assembler (C)

**Responsibility:** Correlate fragmented syscall events into complete HTTP request records. A single HTTP request may arrive as multiple `write` events (chunked sends) across multiple calls. The assembler tracks per-connection state using an in-process hash map keyed by `(pid, fd)`.

Key correlations performed:
- Match `accept4` fd to connection metadata from BPF conn_info_map
- Accumulate `write` payloads per fd until a complete HTTP request is detected (Content-Length, chunked transfer, or connection close)
- Stamp each record with: wall-clock timestamp (from kernel bpf_ktime_get_ns converted to wall time), source connection info, HTTP method/path (parsed from first buffer), body bytes, total size

Incomplete sessions (connection dropped mid-request) are discarded or emitted with a truncation flag.

**Communicates with:** Ring Buffer Consumer (receives events), File Writer (emits completed request records).

---

### Component 5: File Writer (C)

**Responsibility:** Serialize completed request records to the capture file in the custom binary format. Uses buffered sequential writes — the only I/O pattern that matters for write throughput. A ring buffer in userspace decouples the assembler from I/O latency spikes.

File is opened with `O_WRONLY | O_CREAT | O_APPEND`. Write buffer is flushed on a configurable size threshold or time interval. On SIGTERM/SIGINT, flush and write a file footer with record count and capture stats.

**Communicates with:** Session Assembler (receives records), disk (writes capture file).

---

### Component 6: Capture File (binary format, shared schema)

**Responsibility:** Durable, sequentially-readable record of captured HTTP requests. The format is the contract between capture and replay; changes here break both tools.

Designed for sequential read speed: fixed-size file header, then a stream of variable-length records. No index by default (linear scan is sufficient for replay). An optional index file can be generated separately for random-access use cases.

Record layout (design, not yet finalized):
```
[magic 4B][version 2B][flags 2B][timestamp_ns 8B][method 1B][url_len 2B]
[headers_len 2B][body_len 4B][url bytes][headers bytes][body bytes]
```

Timestamp is absolute nanoseconds since Unix epoch, recorded at the moment the first byte of the request was observed by the kernel. This enables exact-pace replay by computing inter-request deltas.

**Does not communicate with anything** — it is a passive artifact. Capture daemon writes; replay engine reads.

---

### Component 7: File Reader + Timing Controller (C, replay binary)

**Responsibility:** Open capture file, read records sequentially, and emit them to the Request Queue at the correct cadence for the selected replay mode.

Two modes:
- **Exact mode:** Compute delta between consecutive record timestamps, sleep for that duration before emitting next request. Reproduces production request rate including natural bursts and quiet periods.
- **Pattern mode:** Ignore inter-request timing; emit as fast as the worker pool can consume (rate limited by a token bucket or configurable RPS target). Focuses on endpoint/method/payload distribution rather than timing.

The reader should `mmap` the file for sequential reads on large captures — avoids syscall overhead for each record. On Linux, `madvise(MADV_SEQUENTIAL)` on the mapped region instructs the kernel to prefetch pages aggressively.

**Communicates with:** Capture File (reads), Request Queue (writes), Timing Controller (inline, same goroutine/thread).

---

### Component 8: Request Queue (lock-free MPSC, C)

**Responsibility:** Decouple the single File Reader from the multi-threaded worker pool. A single-producer, multi-consumer lock-free queue (or a bounded ring buffer) holds deserialized request structs ready for dispatch.

The queue is the back-pressure boundary between the reader (single-threaded, timing-constrained) and the workers (throughput-maximizing). If the queue fills, the reader must block — this is the correct behavior: don't read ahead of what workers can send.

**Communicates with:** File Reader (receives requests), Worker Threads (distributes requests).

---

### Component 9: Worker Thread Pool with io_uring (C)

**Responsibility:** Send HTTP requests to the target host as fast as hardware allows. This is the component responsible for NIC saturation.

Architecture: thread-per-core. Each thread owns its own `io_uring` ring (submission + completion queues). No ring sharing between threads — this eliminates all cross-thread synchronization on the hot path. Each thread maintains its own connection pool to the target.

io_uring chosen over epoll because:
- Completion-based rather than notification-based — submission and completion are decoupled
- Batched submission (`io_uring_enter()` submits N operations, amortizing syscall cost across all N)
- Zero-copy send via `IORING_OP_SEND_ZC` (available kernel 6.0+) eliminates buffer copies on the TX path
- Measurably lower p99 latency under saturation vs. epoll (verified in liburing benchmarks)

Each worker thread flow:
1. Dequeue N requests from Request Queue
2. Submit N `IORING_OP_SEND` (or `SEND_ZC`) operations to io_uring SQ
3. Call `io_uring_submit_and_wait()` for completions
4. Process completions (record latency, check status)
5. Repeat

**Communicates with:** Request Queue (consumes requests), target host (TCP connections).

---

## Data Flow

```
KERNEL (eBPF probes)
  |
  |  struct http_event_t { pid, fd, ts_ns, type, payload[MAX_BUF], len }
  |  written via bpf_ringbuf_reserve() / bpf_ringbuf_submit()
  v
BPF_MAP_TYPE_RINGBUF (shared memory, mmap to userspace)
  |
  |  ring_buffer__poll() callback fires per event
  v
Ring Buffer Consumer (userspace, single thread)
  |
  |  raw event structs pushed to internal queue
  v
Session Assembler
  |
  |  correlates events by (pid,fd), buffers partial payloads
  |  emits struct capture_record { ts_ns, method, url, headers, body }
  v
File Writer (buffered, async flush)
  |
  |  serializes to binary format, sequential appends
  v
.eecho capture file (disk)
  |
  |  (separate invocation: eecho replay)
  |
  v
File Reader + Timing Controller
  |
  |  mmap sequential read, emits records with timing delay
  v
Request Queue (lock-free ring)
  |
  |  dequeued by each worker thread
  v
Worker Thread 0..N (io_uring, thread-per-core)
  |
  |  batched io_uring submissions
  v
Target HTTP Server
```

---

## Patterns to Follow

### Pattern 1: BPF Skeleton for Program Distribution

**What:** Generate a C header with `bpftool gen skeleton capture.bpf.o > capture.skel.h`, embed BPF bytecode at compile time.

**When:** Always. Do not distribute separate `.o` files. The skeleton gives type-safe map/program accessors and single-binary deployment.

```c
// Generated usage
struct capture_bpf *obj = capture_bpf__open_and_load();
capture_bpf__attach(obj);
// maps accessible as obj->maps.conn_info_map
// programs as obj->progs.trace_accept4
```

### Pattern 2: Reserve/Submit Over Output for Ring Buffer

**What:** Use `bpf_ringbuf_reserve()` + `bpf_ringbuf_submit()` rather than `bpf_ringbuf_output()`.

**When:** Always, when writing events from eBPF programs.

The reserve/submit API writes directly into the shared memory region. No intermediate copy. `output()` copies from a stack variable — unnecessary when the event struct can be built in-place in the reserved slot.

```c
struct http_event_t *e = bpf_ringbuf_reserve(&events, sizeof(*e), 0);
if (!e) {
    __sync_fetch_and_add(&drop_count, 1);
    return 0;
}
// populate e directly
bpf_ringbuf_submit(e, 0);
```

### Pattern 3: LRU Hash for Connection State

**What:** Use `BPF_MAP_TYPE_LRU_HASH` (not plain `HASH`) for the `conn_info_map`.

**When:** Any map keyed by connection identity (pid+fd, sock pointer).

LRU hash auto-evicts stale entries under memory pressure without userspace intervention. Under high connection churn (short-lived HTTP connections), a plain hash will exhaust max_entries and start returning -ENOSPC. LRU handles this gracefully.

### Pattern 4: Thread-Per-Core with Dedicated io_uring Rings

**What:** Spawn N worker threads equal to logical CPU count. Each thread creates its own `io_uring` instance. No sharing.

**When:** Replay engine worker pool.

Sharing an io_uring ring between threads requires synchronization. Thread-local rings require zero synchronization on the hot path, improve cache locality, and scale linearly with cores. This is the architecture validated by ScyllaDB, Redpanda, and Apache Iggy.

### Pattern 5: madvise SEQUENTIAL for Capture File Reading

**What:** After `mmap()` of the capture file, call `madvise(addr, len, MADV_SEQUENTIAL)`.

**When:** Replay file reader on large captures.

Instructs the kernel to aggressively read-ahead pages. For sequential replay of large captures (>1GB), this eliminates most page fault stalls and keeps the replay engine's read path off the critical latency path.

---

## Anti-Patterns to Avoid

### Anti-Pattern 1: Using kprobes for TLS/HTTPS Capture

**What:** Attaching kprobes to `tcp_sendmsg` or similar kernel network functions to capture HTTP content.

**Why bad:** By the time data reaches the kernel network stack, TLS has already encrypted it. Kprobes see ciphertext, not HTTP. All real HTTP content for TLS-enabled services is invisible at the kernel network layer.

**Instead:** Attach uprobes to `SSL_write` / `SSL_read` in userspace libssl (or equivalent). This intercepts plaintext before the TLS library encrypts it. Verified approach used by Pixie, eCapture, Datadog agent.

### Anti-Pattern 2: Per-CPU Perf Buffer Instead of Ring Buffer

**What:** Using `BPF_MAP_TYPE_PERF_EVENT_ARRAY` (the older per-CPU perf buffer).

**Why bad:** Each CPU gets an independent buffer. Under event bursts, one CPU's buffer may overflow while another is empty. Events from different CPUs arrive out-of-order in userspace, requiring reordering. Memory allocation is per-CPU * buffer_size, which is wasteful on high-core-count machines.

**Instead:** Use `BPF_MAP_TYPE_RINGBUF`. Single shared buffer, in-order delivery, better memory efficiency, same or better throughput. Available since kernel 5.8. The original author's benchmarks show ringbuf beats perfbuf in all production-relevant scenarios.

### Anti-Pattern 3: Shared io_uring Ring Across Replay Worker Threads

**What:** Creating one io_uring instance and sharing it across all worker threads with a mutex.

**Why bad:** The lock on the submission queue becomes the throughput bottleneck at high request rates. The entire purpose of io_uring's ring design is to be lock-free in the single-producer case. Adding a lock defeats this.

**Instead:** Thread-per-core, each with a dedicated io_uring ring. Scale horizontally by adding cores, not by contending on a shared ring.

### Anti-Pattern 4: Parsing HTTP in the eBPF Program

**What:** Attempting to fully parse HTTP headers and extract method/path/headers inside the BPF program.

**Why bad:** eBPF programs have a 512-byte stack limit, no dynamic memory allocation, and a limited instruction count (1M instructions in recent kernels, but verifier complexity still bites). HTTP headers routinely exceed 512 bytes. Complex parsing logic risks failing BPF verification.

**Instead:** Capture raw payload bytes (up to a configurable limit, e.g., 16KB using a `PERCPU_ARRAY` as a scratch buffer) and perform HTTP parsing in userspace in the Session Assembler. Keep kernel-side logic to: detect the start of an HTTP request (check for `GET `, `POST `, etc. in first few bytes), record connection metadata, and emit the raw buffer.

### Anti-Pattern 5: Text-Based Capture Format (JSON, HAR)

**What:** Storing captured requests as HAR (JSON) or newline-delimited JSON.

**Why bad:** JSON parsing is the bottleneck in the replay read path. At 100K+ req/s replay rates, parsing overhead consumes CPU that should be driving io_uring submissions. HAR files also 3-5x inflate storage size vs. a compact binary format, reducing effective replay read throughput.

**Instead:** Custom binary format with fixed-size header fields and length-prefixed variable fields. Sequential binary reads from mmap'd file require no parsing — just pointer arithmetic and length reads.

---

## Scalability Considerations

| Concern | At 1K req/s | At 100K req/s | At 1M req/s (NIC saturation target) |
|---------|-------------|---------------|--------------------------------------|
| Ring buffer size | 4MB sufficient | 16-64MB recommended | 128MB+; tune to burst size |
| Worker threads | 2-4 sufficient | N = logical CPUs | N = logical CPUs; batch size tuning critical |
| Connection pool per worker | 10-50 conns | 200-500 conns | 1000+ conns; TCP_DEFER_ACCEPT, SO_REUSEPORT on target |
| io_uring batch size | 16 ops/batch | 64-256 ops/batch | 512-1024 ops/batch; SQPOLL kernel thread for zero-syscall path |
| File read strategy | fread() fine | mmap + SEQUENTIAL | mmap + SEQUENTIAL + prefault |
| BPF drop counter | Log only | Alert if >0.1% | Increase ring buffer; profile consumer |

---

## Suggested Build Order

Components have hard dependencies. Build in this order to enable incremental testing:

```
Phase 1: Capture File Format (Component 6)
  └── No dependencies. Define record schema first.
      Both capture daemon and replay tool depend on this.
      Changing it later is expensive.

Phase 2: eBPF Kernel Programs (Component 1)
  └── Depends on: nothing (standalone C programs)
      Validate with bpftool prog load + manual test
      Test TLS capture (uprobe on SSL_write) separately

Phase 3: BPF Loader + Ring Buffer Consumer (Components 2+3)
  └── Depends on: eBPF Kernel Programs
      Can print raw events to stdout to verify kernel-side works

Phase 4: Session Assembler (Component 4)
  └── Depends on: Ring Buffer Consumer
      Test with replayed events from Phase 3 stdout dump

Phase 5: File Writer (Component 5)
  └── Depends on: Session Assembler, Capture File Format
      End-to-end capture pipeline complete after this phase

Phase 6: File Reader + Timing Controller (Component 7)
  └── Depends on: Capture File Format
      Can start in parallel with Phase 2; only needs format spec

Phase 7: Request Queue (Component 8)
  └── Depends on: nothing (pure data structure)
      Implement and unit-test independently

Phase 8: Worker Thread Pool (Component 9)
  └── Depends on: Request Queue
      Start with single-threaded io_uring, then scale to thread-per-core
      NIC saturation validation happens here

Phase 9: CLI wrappers + Kubernetes packaging
  └── Depends on: all components
```

---

## Sources

- [BPF Ring Buffer — Andrii Nakryiko's Blog](https://nakryiko.com/posts/bpf-ringbuf/) — definitive ring buffer design reference (author is Linux BPF maintainer)
- [L7 Tracing with eBPF: HTTP and Beyond — eunomia](https://eunomia.dev/tutorials/23-http/) — socket filter and syscall tracepoint approaches
- [Debugging with eBPF Part 3: Tracing SSL/TLS — Pixie Labs](https://blog.px.dev/ebpf-openssl-tracing/) — uprobe-based TLS capture architecture
- [Debugging with eBPF Part 2: HTTP Request/Response Tracing — Pixie Labs](https://blog.px.dev/ebpf-http-tracing/) — fd-based session correlation
- [A Practical Guide to Capturing Production Traffic with eBPF — Datadog](https://www.datadoghq.com/blog/ebpf-guide/) — production-grade capture patterns
- [libbpf Overview — Linux Kernel Docs](https://docs.kernel.org/bpf/libbpf/libbpf_overview.html) — BPF skeleton and program lifecycle
- [BPF_MAP_TYPE_RINGBUF — eBPF Docs](https://docs.ebpf.io/linux/map-type/BPF_MAP_TYPE_RINGBUF/) — map type reference
- [io_uring and networking in 2023 — axboe/liburing Wiki](https://github.com/axboe/liburing/wiki/io_uring-and-networking-in-2023) — io_uring networking patterns
- [Why you should use io_uring for network I/O — Red Hat Developer](https://developers.redhat.com/articles/2023/04/12/why-you-should-use-iouring-network-io) — io_uring vs epoll comparison
- [Thread-per-core architecture with io_uring — Apache Iggy](https://iggy.apache.org/blogs/2026/02/27/thread-per-core-io_uring/) — validated thread-per-core + io_uring design
- [Correlating Network Events and Process Context using eBPF Maps](https://howtech.substack.com/p/correlating-network-events-and-process) — BPF map correlation patterns
- [Different Ways to Deliver Kernel Events from eBPF to User Space — iximiuz Labs](https://labs.iximiuz.com/tutorials/user-space-event-delivery-2197d020) — event delivery mechanisms
- [eCapture Architecture — ecapture.cc](https://ecapture.cc/en/2-architecture/2.9-ebpf-maps-and-data-structures.html) — production eBPF SSL capture tool architecture
