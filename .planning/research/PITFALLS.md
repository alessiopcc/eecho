# Domain Pitfalls: eBPF HTTP Traffic Capture and Replay

**Domain:** eBPF-based HTTP capture + high-performance replay tool
**Researched:** 2026-04-02
**Confidence:** HIGH (multiple authoritative sources, confirmed by production post-mortems and official kernel docs)

---

## Critical Pitfalls

Mistakes that cause rewrites, silent data loss, or production system damage.

---

### Pitfall 1: Wrong Capture Attachment Point — Plaintext vs Encrypted Traffic

**What goes wrong:**
Attaching to kernel-level syscall tracepoints (`sys_enter_write`, `sys_enter_read`) only captures **plaintext** traffic. If the production service uses HTTPS/TLS — which virtually all production HTTP services do — the kprobe sees encrypted ciphertext at the syscall layer, not the HTTP text.

**Why it happens:**
TLS is applied in userspace libraries (OpenSSL, BoringSSL, GnuTLS) before the data reaches the `write()` syscall. kprobes sit below this encryption boundary.

**Consequences:**
- All captured "HTTP" traffic is encrypted binary garbage
- The capture tool appears to work (it captures data) but the data is unreadable
- Discovered late, requiring fundamental architectural pivot to uprobe-based SSL interception

**Prevention:**
Decide on TLS handling strategy in Phase 1 before writing a single capture probe. Options:
1. **uprobe on `SSL_write`/`SSL_read`** in OpenSSL/BoringSSL: captures plaintext before encryption. Requires detecting which TLS library is in use per-process.
2. **Restrict to plaintext services only**: document this as a v1 limitation.
3. **Network-layer capture + key material**: impractical in most cases.

For eecho v1, option 2 (capture plaintext HTTP only) is the defensible scoped choice. Document it explicitly and add a detection warning if TLS is detected on the target socket.

**Detection:**
If captured payloads don't start with `GET `, `POST `, `PUT `, `HTTP/`, or similar HTTP method/version prefixes, TLS is likely in play.

**Phase:** Phase 1 (eBPF capture foundation)

---

### Pitfall 2: eBPF Stack Overflow — HTTP Body Capture

**What goes wrong:**
An eBPF program stack is hard-limited to 512 bytes (256 bytes when tail calls are involved). Any attempt to declare a local buffer larger than this causes the verifier to reject the program at load time — not at runtime.

**Why it happens:**
HTTP request headers plus a non-trivial body easily exceed 512 bytes. Developers new to eBPF instinctively declare `char buf[4096]` on the stack, identical to userspace code.

**Consequences:**
- Program fails to load with a cryptic verifier error
- Incorrect fix is to truncate to 512 bytes, silently dropping body data
- Correct fix requires restructuring to use per-CPU maps as scratch buffers

**Prevention:**
Use `BPF_MAP_TYPE_PERCPU_ARRAY` as a scratch buffer for any data exceeding ~200 bytes. The pattern:
```c
struct {
    __uint(type, BPF_MAP_TYPE_PERCPU_ARRAY);
    __uint(max_entries, 1);
    __type(key, u32);
    __type(value, struct http_event); // up to ~64KB per CPU
} scratch_map SEC(".maps");
```
Look up key `0`, write into the map value, then submit via ring buffer. Never allocate large buffers on the eBPF stack.

**Detection:**
Verifier load error: `"Looks like the BPF stack limit of 512 bytes is exceeded"` or `"invalid stack access off=-NNN size=NNN"`.

**Phase:** Phase 1 (eBPF capture foundation)

---

### Pitfall 3: Multi-Syscall HTTP Body Fragmentation

**What goes wrong:**
A single HTTP request body is not guaranteed to arrive in a single `write()` syscall. The application may split a large POST body across multiple syscalls, or the kernel may fragment it. Each eBPF probe fires per-syscall, so you capture fragments, not complete requests.

**Why it happens:**
eBPF programs are event-driven, invoked once per kernel function call. There is no built-in HTTP state machine — you are intercepting raw byte streams.

**Consequences:**
- Bodies over ~4-16KB are almost always split
- Captured "requests" are incomplete — body is truncated or missing
- Replay sends malformed requests to the target server, causing 400 errors that aren't present in production
- Particularly severe for REST APIs with large JSON payloads or file uploads

**Prevention:**
Implement a userspace HTTP reassembly layer. The kernel-side probe captures raw bytes and a connection identifier (PID + FD or socket cookie). The userspace consumer maintains per-connection state machines that accumulate fragments until `Content-Length` is satisfied or a chunked transfer encoding terminator is seen.

Key data: use `bpf_get_current_pid_tgid()` and socket cookie (`bpf_get_socket_cookie()`) as the stream correlation key.

**Detection:**
During testing, POST requests with bodies >8KB have truncated or missing bodies in the capture file. Check with: replay one known large request and compare Content-Length header to actual received body length at target.

**Phase:** Phase 1-2 (capture + binary format design must accommodate incomplete events)

---

### Pitfall 4: Ring Buffer Undersizing Causes Silent Data Loss

**What goes wrong:**
The eBPF ring buffer (or perf buffer) between kernel and userspace is fixed-size. If userspace cannot consume events fast enough — during traffic spikes, on a slow disk write, or under CPU contention — the ring buffer fills and new events are dropped. Dropped events are lost permanently.

**Why it happens:**
Ring buffer sizing is done at program load time. Teams size for average traffic, not peak traffic. The kernel drops new events silently when the buffer is full; the loss counter is only visible if you read it.

**Consequences:**
- Captured traffic files are randomly incomplete — no error, no warning in the default path
- The replay represents a skewed subset of real traffic (high-frequency endpoints underrepresented)
- Load tests appear valid but miss hot paths
- Worst case: captures look complete during low-traffic periods but silently drop 30-40% during peak hours

**Prevention:**
- Size the ring buffer for peak burst capacity, not average. Start with 64MB (`1 << 26`), tune based on observed drop counters.
- Ring buffer must be power-of-two sized in bytes.
- Prefer `BPF_MAP_TYPE_RINGBUF` over `BPF_MAP_TYPE_PERF_EVENT_ARRAY`: ring buffer is shared across CPUs (more efficient), and the kernel documentation confirms it should be the default choice for kernel-to-userspace data transfer.
- Expose the drop counter as a metric. Read `BPF_MAP_TYPE_RINGBUF` stats or the perf buffer `LostSamples` field and surface this in the capture CLI as a warning.
- The disk write path for the capture file must never block the ring buffer consumer. Use a dedicated writer thread with an internal queue.

**Detection:**
Poll the ring buffer drop counter periodically during capture. Any non-zero count is data loss. Warning signs: CPU-bound userspace process, slow disk I/O, high-frequency endpoints.

**Phase:** Phase 1-2 (buffer sizing in capture, disk writer design in binary format phase)

---

### Pitfall 5: eBPF Verifier Rejecting Valid-Looking Programs

**What goes wrong:**
The eBPF verifier statically analyzes all possible execution paths. Programs that are logically safe can be rejected because the verifier cannot prove safety. Common triggers:

- Forgetting to NULL-check the return value of `bpf_map_lookup_elem()` before dereferencing
- Unbounded loops (the verifier cannot determine termination)
- Reading from a map pointer that the verifier considers "scalar" due to a 32-bit intermediate assignment
- Data-dependent array indices without masking (verifier cannot bound the access)
- Accessing `ctx->data` past `ctx->data_end` without an explicit bounds check

**Why it happens:**
The verifier is a conservative static analyzer, not a full theorem prover. It tracks types and pointer validity through the program. LLVM compiler output can produce patterns the verifier incorrectly classifies.

**Consequences:**
- Program fails to load; production capture tool cannot start
- Error messages are often opaque (`"R3 type=inv expected=fp"` without context)
- "Fixing" the verifier error by adding unnecessary checks can change program behavior

**Prevention:**
- Always null-check every `bpf_map_lookup_elem()` result before use
- Use `bpf_probe_read_kernel()` / `bpf_probe_read_user()` for all memory reads — never direct dereference
- Mask array indices with bitwise AND before use: `idx = idx & (MAX_ENTRIES - 1)`
- Use `verifier_log` (set `BPF_LOG_LEVEL2`) and read the full log — it shows the register state at the rejection point
- Test with the oldest target kernel, not the newest; verifier rules tighten across versions

**Detection:**
Load-time error via `bpf()` syscall. Use `libbpf`'s built-in error printing or `bpftool prog load` with verbose flag.

**Phase:** Phase 1 (fundamental — must be resolved before any capture works)

---

### Pitfall 6: Kernel Version Fragility Without BTF/CO-RE

**What goes wrong:**
eBPF programs that directly access kernel struct fields by hardcoded byte offsets break silently when deployed on a different kernel version — the struct layout changed but the offset did not.

**Why it happens:**
Kernel data structures change between versions. Accessing `task_struct->pid` at offset 0x3f0 works on kernel 5.15 but is wrong on 6.1. Without CO-RE (Compile Once - Run Everywhere), the binary embeds these offsets at compile time.

**Consequences:**
- Tool works in CI (single kernel) and silently reads garbage in production (different kernel)
- No runtime error — wrong data is captured and stored
- Kubernetes clusters frequently run heterogeneous kernel versions across nodes

**Prevention:**
- Use libbpf + CO-RE from the start. Annotate struct accesses with `BPF_CORE_READ()` macro instead of direct dereference.
- Require BTF support on target kernels (Linux 5.2+ with `CONFIG_DEBUG_INFO_BTF=y`). Check at startup: `access("/sys/kernel/btf/vmlinux", R_OK)`.
- For pre-5.2 kernels (e.g., some LTS distros), use BTFHub to ship external BTF files.
- Document minimum kernel version requirements clearly: kernel 5.8+ recommended (ring buffer support added), 5.2+ required for CO-RE.

**Detection:**
Wrong kernel: `libbpf` loader prints `"failed to find valid kernel BTF"` or silently falls back to non-relocatable mode.

**Phase:** Phase 1 (architectural decision affects all subsequent kernel code)

---

### Pitfall 7: Capture Probe Overhead on Hot Paths

**What goes wrong:**
Attaching uprobes to frequently-called functions in a hot loop causes measurable latency increases due to aggregated context-switch overhead. Each uprobe invocation triggers a kernel-mode context switch.

**Why it happens:**
Each uprobe fires once per function call. A single uprobe on a function called 100K times/second on 16 CPU cores = 1.6M context switches/second. This is not negligible.

**Consequences:**
- The "low overhead" promise of eBPF breaks down for high-frequency hooks
- Service latency increases by 5-20% under production load
- The capture tool itself causes the performance degradation it was designed to avoid

**Prevention:**
- Prefer socket-filter or syscall tracepoints over uprobes for HTTP capture: one `sys_enter_write` probe captures all HTTP writes regardless of library.
- Filter aggressively in the eBPF program before copying data: check port numbers, protocol hints, first bytes of payload before doing expensive copies.
- For uprobe use, measure overhead before shipping: inject into a staging environment under production-like load and measure p99 latency delta.
- Add a CPU-usage circuit breaker in the capture CLI: if the eBPF overhead exceeds a configurable threshold, emit a warning and optionally throttle.

**Detection:**
p99 latency regression on the captured service. Measure with and without the capture tool under identical load. Also check `perf stat` on the eBPF overhead directly.

**Phase:** Phase 1-3 (detection in capture phase, validation during performance testing phase)

---

## Moderate Pitfalls

---

### Pitfall 8: Replay Connection Pool Exhaustion

**What goes wrong:**
At NIC-saturating replay speeds, the replay tool opens tens of thousands of concurrent TCP connections. The target server, OS ephemeral port range, or the replayer itself hits resource limits before the NIC saturates.

**Why it happens:**
Default Linux ephemeral port range is 32768–60999 (28,231 ports). At high concurrency, this exhausts quickly. Additionally, `TIME_WAIT` state keeps closed connections in the OS for 60 seconds by default.

**Consequences:**
- `connect()` calls fail with `EADDRNOTAVAIL` — misleading error that looks like a network issue
- Replay throughput plateaus far below NIC capacity
- The bottleneck is invisible without socket-level metrics

**Prevention:**
- Tune OS limits early: `net.ipv4.ip_local_port_range = 1024 65535`, `net.ipv4.tcp_tw_reuse = 1`
- Implement HTTP keep-alive in the replay tool: reuse connections per logical session rather than one TCP connection per request
- Add `SO_REUSEADDR` and `SO_REUSEPORT` to replay sockets
- Monitor `ss -s` output (TIME_WAIT count) during load tests in development

**Detection:**
`connect() failed: EADDRNOTAVAIL` errors in replay logs. `ss -s` showing large TIME_WAIT count. Replay throughput plateau well below expected NIC speed.

**Phase:** Phase 3 (replay tool performance phase)

---

### Pitfall 9: Timing Accuracy Collapse Under Acceleration

**What goes wrong:**
"Exact reproduction mode" breaks when the gap between requests in captured traffic is larger than the replay tool's scheduling precision. `nanosleep()` and `clock_nanosleep()` have scheduling jitter of 50-500µs depending on kernel timer resolution. At 1x speed this is tolerable; at 10x speed relative timing gaps shrink and jitter dominates.

**Why it happens:**
Production HTTP traffic has natural gaps — user think time, backend latency. These gaps are recorded as timestamps in the capture file. Replaying at production pace requires sleeping for these gaps, but OS timers are not precise enough for microsecond-level gaps.

**Consequences:**
- "Exact" replay is actually ±1ms from real timing — often fine for load testing but breaks for timing-sensitive correctness tests
- Under acceleration (future feature), timing collapses completely

**Prevention:**
- Use `CLOCK_MONOTONIC` with `clock_nanosleep()` — better precision than `usleep()`/`nanosleep()`
- For gaps under 100µs, consider busy-wait spinning as an option (trades CPU for timing accuracy)
- Store capture timestamps as nanoseconds from epoch in the binary format, not relative deltas — this avoids accumulation error in replay
- Document achievable timing precision in the CLI help text

**Detection:**
Measure replay timing accuracy against capture file timestamps using a reference endpoint that logs receipt time. Histogram the delta. If p99 delta > 2ms for "exact" mode, scheduling precision is the bottleneck.

**Phase:** Phase 2 (binary format must store timestamps with nanosecond resolution), Phase 3 (replay implementation)

---

### Pitfall 10: Binary Capture Format Without Version Header

**What goes wrong:**
The capture file format evolves (new fields added, record types extended). Older replay tools cannot read files written by newer capture tools — or worse, they silently interpret the new bytes incorrectly.

**Why it happens:**
Binary format versioning is treated as an afterthought. The first iteration writes raw structs directly; when fields are added, the struct layout changes and all existing captures become unreadable.

**Consequences:**
- Valuable production captures become unreadable after a tool update
- "It works" in single-version development, breaks silently in mixed environments
- Kubernetes daemonsets may run mixed versions during rolling upgrades

**Prevention:**
- Write a fixed-layout magic number + format version in the first 16 bytes of every capture file
- Use forward-compatible record framing: `[type: u8][length: u32][data: bytes]` allows readers to skip unknown record types
- Never change the layout of an existing record type — add new record types instead
- Add a compatibility check at replay startup: reject files with incompatible format versions with a clear error

**Detection:**
Replay tool crashes or produces garbage output when reading captures from a different tool version. File starts with unexpected bytes.

**Phase:** Phase 2 (binary format design — must be right before any data is stored)

---

### Pitfall 11: eBPF Map Memory Not Released After Crash

**What goes wrong:**
When the capture tool crashes (SIGSEGV, OOM kill), eBPF maps and programs remain loaded in the kernel. On the next start, the tool creates new maps rather than reusing the orphaned ones, consuming double memory. Over multiple crash-restart cycles, kernel memory grows unbounded.

**Why it happens:**
eBPF objects are reference-counted. If the userspace process holds no pinned references and crashes, objects with file descriptors still open are released. But pinned objects (in `/sys/fs/bpf/`) persist until explicitly deleted or reboot.

**Consequences:**
- Memory pressure on the capture host over time
- `/sys/fs/bpf/` fills with stale pin entries
- On Kubernetes, DaemonSet restarts after OOMKill leave orphaned state

**Prevention:**
- Use pinning deliberately: pin objects under a well-known path (e.g., `/sys/fs/bpf/eecho/`) and check-then-reuse on startup rather than always creating new maps
- On graceful shutdown, unpin all objects
- Add a `eecho cleanup` CLI command that removes all pinned objects
- In the DaemonSet spec, run the cleanup command in the `preStop` lifecycle hook

**Detection:**
`bpftool map list` shows increasing number of maps across restarts. `/sys/fs/bpf/eecho/` contains stale entries.

**Phase:** Phase 4 (Kubernetes/operational hardening phase)

---

### Pitfall 12: HTTP/1.1 Pipelining and Multiplexed Sessions Corrupt Replay

**What goes wrong:**
Production HTTP/1.1 keep-alive connections multiplex multiple requests over a single TCP connection sequentially. If the capture tool associates requests with connections by socket FD alone, and the replay tool opens one connection per captured connection, request ordering within a session is broken — response correlation is lost.

**Why it happens:**
The capture tool sees bytes flowing on a socket. Without parsing the HTTP protocol envelope (Content-Length, chunked encoding, request/response pairing), it cannot tell where one request ends and the next begins on the same persistent connection.

**Consequences:**
- Stateful API sequences (login → get token → use token) fail because requests are replayed out of order
- The target server returns 401/403 errors that never appear in production
- Hard to distinguish from "real" failures in replay output

**Prevention:**
- Implement a minimal HTTP/1.1 state machine in userspace for reassembly: parse `Content-Length` and `Transfer-Encoding: chunked` to determine message boundaries per connection
- Store session ID in the capture format: all requests from a logical session share a session ID, preserving intra-session ordering during replay
- Replay must honor session ordering: requests within a session are replayed sequentially, but different sessions can be parallelized

**Detection:**
Stateful API tests fail during replay. A sequence of requests that succeed in production fails with authentication errors in replay. Compare request ordering in the capture file against the ordering at the target server's logs.

**Phase:** Phase 1 (capture must extract session structure), Phase 3 (replay must respect it)

---

## Minor Pitfalls

---

### Pitfall 13: Verifier Complexity Limit (1M Instructions)

**What goes wrong:**
Complex eBPF programs with many helper calls, nested conditionals, and loops hit the verifier's instruction complexity limit (1 million instructions to verify, not execute). The verifier rejects the program even though it runs fine logically.

**Prevention:**
Split complex programs into multiple eBPF programs chained via tail calls (`bpf_tail_call`). Each link in the chain has a fresh complexity budget.

**Phase:** Phase 1

---

### Pitfall 14: Kubernetes Privileged Pod Rejection by PSA

**What goes wrong:**
eBPF programs require `CAP_BPF` (or `CAP_SYS_ADMIN` on older kernels). Clusters using Pod Security Admission (PSA) in `restricted` profile reject pods requesting these capabilities without namespace-level exceptions.

**Prevention:**
Document required capabilities explicitly: `CAP_BPF`, `CAP_PERFMON`, `NET_ADMIN`. Provide two DaemonSet manifests: one with `privileged: true` for permissive clusters, one with minimal capabilities for restricted clusters. Test both in CI.

**Phase:** Phase 4 (Kubernetes deployment phase)

---

### Pitfall 15: `bpf_probe_read_user` Fails on Paged-Out Memory

**What goes wrong:**
eBPF runs with page faults disabled. If the userspace buffer being read is swapped out to disk, `bpf_probe_read_user()` silently fails and returns zeros rather than triggering a page fault to load the data.

**Prevention:**
Always check the return value of `bpf_probe_read_user()` — non-zero indicates failure. Log these failures via a counter map and expose them in the capture stats output. Accept that a small percentage of events will have zero-filled data under memory pressure.

**Phase:** Phase 1

---

### Pitfall 16: Endianness in Binary Capture Format

**What goes wrong:**
The capture format stores multi-byte integers in native byte order. On x86 (little-endian) machines this is fine. If the format is ever read on a big-endian system, all integers are misinterpreted.

**Prevention:**
Define the capture format as explicitly little-endian (network byte order is big-endian and unfamiliar; little-endian matches x86 and avoids `ntohl` overhead on the hot read path). Document this in the format spec. Use `htole32()`/`le32toh()` at write/read boundaries in C, or `u32::from_le_bytes()` in Rust.

**Phase:** Phase 2 (binary format design)

---

### Pitfall 17: kRetProbe Orphaning Under High Concurrency

**What goes wrong:**
kRetProbes (function return probes) are limited to 4,096 active instances in kernel 6.4.5+. At very high concurrency (thousands of concurrent HTTP requests), the in-flight kRetProbe slots exhaust and some return probes silently fail to fire, orphaning the corresponding entry probe data.

**Prevention:**
Use syscall tracepoints (`tracepoint/syscalls/sys_exit_write`) instead of kRetProbes where possible — tracepoints do not have this limit. If kRetProbes are required, monitor the `missed` counter in `/sys/kernel/debug/kprobes/` and surface it as a warning.

**Phase:** Phase 1

---

## Phase-Specific Warnings

| Phase Topic | Likely Pitfall | Mitigation |
|-------------|---------------|------------|
| eBPF capture probe design | Stack overflow (Pitfall 2), wrong attachment point for TLS (Pitfall 1) | Decide TLS scope first; use percpu scratch maps |
| HTTP stream extraction | Multi-syscall fragmentation (Pitfall 3), verifier rejections (Pitfall 5) | Build userspace reassembly from day 1 |
| Binary format design | No version header (Pitfall 10), endianness (Pitfall 16), timestamp precision (Pitfall 9) | Design format spec before writing code; treat it like a protocol |
| Ring buffer sizing | Silent data loss (Pitfall 4) | Expose drop counter as a first-class metric in the CLI |
| Replay tool performance | Connection pool exhaustion (Pitfall 8) | Tune OS socket limits; implement keep-alive before benchmarking |
| Replay correctness | Session ordering (Pitfall 12), timing accuracy (Pitfall 9) | Capture must store session IDs; replay must respect intra-session ordering |
| Kernel portability | BTF/CO-RE breakage (Pitfall 6) | Use CO-RE from the start; document minimum kernel version |
| Kubernetes deployment | Privileged pod rejection (Pitfall 14), stale map cleanup (Pitfall 11) | Provide minimal-capability manifest; add preStop cleanup hook |
| Production overhead | Uprobe hot-path overhead (Pitfall 7) | Benchmark capture overhead under production-equivalent load before shipping |

---

## Sources

- [Trail of Bits: Pitfalls of relying on eBPF for security monitoring](https://blog.trailofbits.com/2023/09/25/pitfalls-of-relying-on-ebpf-for-security-monitoring-and-some-solutions/)
- [Speedscale: What I Learned From Building an eBPF-Based Traffic Capture Application](https://speedscale.com/blog/what-i-learned-from-building-an-ebpf-based-traffic-capture-application/)
- [Pixie Labs: Tracing full body HTTP request/responses with eBPF](https://blog.px.dev/ebpf-http-tracing/)
- [eunomia: L7 Tracing with eBPF — HTTP via Socket Filters and Syscall Tracepoints](https://eunomia.dev/tutorials/23-http/)
- [Andrii Nakryiko: BPF ring buffer](https://nakryiko.com/posts/bpf-ringbuf/)
- [Linux Kernel docs: BPF ring buffer](https://docs.kernel.org/bpf/ringbuf.html)
- [Linux Kernel docs: eBPF verifier](https://docs.kernel.org/bpf/verifier.html)
- [iximiuz Labs: Portable eBPF programs across kernel versions](https://labs.iximiuz.com/tutorials/portable-ebpf-programs-46216e54)
- [eBPF Docs: BPF CO-RE](https://docs.ebpf.io/concepts/core/)
- [aquasecurity/btfhub](https://github.com/aquasecurity/btfhub)
- [Speedscale: Building a Production-Grade Traffic Capture and Replay System (Part 3)](https://speedscale.com/blog/how-to-build-a-traffic-replay-system/)
- [groundcover: eBPF verifier guide](https://www.groundcover.com/ebpf/ebpf-verifier)
- [KubeFront: eBPF Ring Buffer vs Perf Buffer](https://kubefront.net/system/ebpf/ring-buffer-vs-perf-buffer/)
- [Wiz: Using eBPF in Kubernetes — Security Overview](https://www.wiz.io/academy/container-security/ebpf-in-kubernetes)
- [eunomia: Running eBPF After Application Exits](https://eunomia.dev/tutorials/28-detach/)
