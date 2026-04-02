# Technology Stack

**Project:** eecho — eBPF HTTP traffic capture and replay
**Researched:** 2026-04-02
**Confidence:** HIGH (core stack verified against official sources and recent releases)

---

## Recommended Stack

### eBPF Kernel Programs (C)

| Technology | Version | Purpose | Why |
|------------|---------|---------|-----|
| Clang/LLVM | >= 12 (16+ preferred) | Compile C eBPF programs to BPF bytecode | Only production-grade compiler for eBPF; LLVM backend produces correct BPF ELF objects with CO-RE relocations |
| libbpf | 1.7.0 (March 2025) | Load/attach BPF programs, manage maps, handle CO-RE relocations | Production standard; 9x lower memory than BCC; compile-once-run-everywhere without LLVM on target; official upstream mirror at libbpf/libbpf |
| bpftool | latest (bundled via libbpf-bootstrap) | Generate vmlinux.h and BPF skeleton headers (.skel.h) at build time | Eliminates kernel-headers dependency; skeleton provides type-safe C API to BPF maps and programs |
| BPF CO-RE + BTF | kernel >= 5.8 | Portable eBPF — programs run on any BTF-enabled kernel without recompile | Mandatory for production deployment across heterogeneous node kernels; avoids shipping LLVM to target hosts |

**eBPF program types to use:**
- `SEC("tracepoint/syscalls/sys_enter_read")` / `sys_exit_read` — capture HTTP request payload at read() exit (socket fd data)
- `SEC("tracepoint/syscalls/sys_enter_write")` / `sys_exit_write` — capture HTTP response payload at write() entry
- `SEC("tracepoint/syscalls/sys_enter_accept4")` / `sys_exit_accept4` — track connection lifecycle
- `SEC("tracepoint/syscalls/sys_enter_close")` — clean up connection state

Tracepoints (not kprobes) are preferred because they are ABI-stable across kernel versions. For TLS (HTTPS) traffic, uprobes on `SSL_read`/`SSL_write` in libssl are the standard approach (see PITFALLS.md).

**Event delivery: BPF Ring Buffer** (`BPF_MAP_TYPE_RINGBUF`, kernel 5.8+)

The ring buffer is the correct choice over perf buffer for this workload: shared across CPUs (preserves ordering), zero-copy mmap'd reads in userspace, no "notify only every Nth sample" workaround needed, and demonstrated higher throughput in high-event-rate scenarios.

### Build System

| Technology | Version | Purpose | Why |
|------------|---------|---------|-----|
| GNU Make | system | Orchestrate multi-step BPF build pipeline | libbpf-bootstrap's proven Makefile pattern handles: clang → BPF ELF → bpftool gen skeleton → gcc compile userspace |
| libbpf-bootstrap | HEAD (git submodule) | Project scaffolding and reference Makefile | The official starting point from the libbpf maintainer; bundles libbpf and bpftool to avoid distro version drift |

**Do not use CMake** for this project. The BPF compilation pipeline (clang with `-target bpf` flags, skeleton generation, then userspace compilation) has unusual rules that libbpf-bootstrap's Makefile already encodes correctly. Adding CMake indirection creates maintenance friction without benefit.

### Userspace — Capture Agent (C)

| Technology | Version | Purpose | Why |
|------------|---------|---------|-----|
| libbpf | 1.7.0 | Load eBPF programs, poll ring buffer | Same library used by kernel side; single dependency |
| libelf | system | Required transitive dep of libbpf | Parse BPF ELF objects |
| zlib | system | Required transitive dep of libbpf | Decompress BTF sections |
| libc (POSIX) | system | Ring buffer mmap, file I/O, signal handling | No additional deps needed for capture agent |

The capture agent is intentionally minimal: open BPF programs via skeleton, poll the ring buffer in a tight loop, write events to the capture file, handle SIGTERM cleanly. No external event loop library is needed — libbpf's `ring_buffer__poll()` wraps epoll internally.

### Userspace — Replay Tool (C)

| Technology | Version | Purpose | Why |
|------------|---------|---------|-----|
| epoll (POSIX) | kernel interface | Non-blocking I/O multiplexing for concurrent HTTP connections | wrk (the closest prior art) uses epoll + multithread and achieves 750K+ req/s on a single machine; proven architecture for NIC-saturating throughput |
| pthreads | system | Worker thread pool for parallel request sending | One thread per CPU core, each with its own epoll fd; mirrors wrk's architecture |
| libc socket API | system | TCP connection management | No dependency needed; raw POSIX sockets with `MSG_NOSIGNAL` |

**Why epoll over io_uring for the replay tool:** io_uring outperforms epoll in ping-pong (request/reply) workloads but underperforms in streaming mode. HTTP replay is a streaming workload — many connections sending many requests continuously. The wrk/wrk2 benchmark tools (written in C with epoll) demonstrate NIC-saturation at 750K+ req/s, which is the architecture model to follow. io_uring's multishot accept and send_zc features are interesting for *server* code but don't materially help a *client* sender.

### Capture File Format

| Technology | Version | Purpose | Why |
|------------|---------|---------|-----|
| Custom binary (hand-rolled) | — | Capture file serialization | Zero parse overhead on sequential read: fixed-size header + length-prefixed records. No schema library needed. FlatBuffers/Cap'n Proto add dependency and code-gen complexity with no gain — the read pattern is purely sequential, not random-access |
| mmap (POSIX) | — | Read capture file during replay | Sequential mmap with `MADV_SEQUENTIAL` achieves near-memory-bandwidth read speed; avoids syscall overhead of read() in tight loop |

### Kubernetes Packaging

| Technology | Version | Purpose | Why |
|------------|---------|---------|-----|
| Static linking (musl or glibc static) | — | Self-contained binary for daemonset | eBPF tools distributed as static binaries can be dropped into any container image; no library version mismatch |
| Docker multi-stage build | — | Build environment isolation | Stage 1: clang + kernel headers + libbpf-bootstrap build. Stage 2: scratch/distroless runtime image with static binary |

---

## Alternatives Considered

| Category | Recommended | Alternative | Why Not |
|----------|-------------|-------------|---------|
| Userspace eBPF library | libbpf (C) | BCC (Python/C++) | BCC requires LLVM + Python on every target host; 80MB memory vs 9MB for libbpf; errors only caught at runtime; deprecated path for production tools |
| Userspace eBPF library | libbpf (C) | Aya (Rust) | Aya's CO-RE support relies on experimental LLVM Rust backend features; less mature than libbpf for production; project requires C for eBPF kernel side anyway, mixing Rust userspace adds complexity without clear benefit |
| Userspace eBPF library | libbpf (C) | libbpf-rs (Rust) | Acceptable if Rust is chosen for userspace; wraps libbpf correctly and has first-class CO-RE support. Choose this if the team has strong Rust preference, but C is the simpler path given eBPF programs are C |
| Event delivery | BPF Ring Buffer | BPF Perf Buffer | Perf buffer is per-CPU (loses ordering), requires copy, and needs "notify every Nth" hacks for high-throughput; ring buffer is strictly better for this use case on kernel 5.8+ |
| HTTP capture hook | Syscall tracepoints | kprobes | kprobes are not ABI-stable; kernel internals change between versions. Tracepoints are the stable, documented interface. Socket filter (`SEC("socket")`) is another option but requires raw socket setup and cannot easily correlate with process/fd metadata |
| HTTP capture hook | Syscall tracepoints | Socket filter | Socket filters see the packet at the network layer but don't have easy access to fd/pid metadata needed for connection tracking. Tracepoints on read/write give payload + fd + pid in one place |
| Replay event loop | epoll | io_uring | io_uring is slower than epoll in streaming/throughput mode; optimizes for latency not raw throughput; adds kernel version requirement (5.1+ for basic ops, but advanced features need 5.19+); epoll is proven by wrk to be NIC-capable |
| Replay event loop | epoll | libuv / libevent | External event loop libraries add dependency and indirection; raw epoll is ~100 lines and exactly what wrk uses; no benefit for a focused replay tool |
| Build system | GNU Make | CMake | BPF multi-step pipeline (clang → bpftool → gcc) does not map cleanly to CMake's model; libbpf-bootstrap's Makefile is the established, maintained pattern |
| Capture format | Custom binary | HAR (JSON) | JSON parsing overhead at replay time would bottleneck before the NIC; HAR is a browser-oriented format not designed for high-speed replay |
| Capture format | Custom binary | pcap/pcapng | pcap captures at the packet layer requiring TCP reassembly at replay time; adds complexity without benefit since eBPF gives us application-layer data directly |
| Capture format | Custom binary | FlatBuffers | Adds code-gen step and external dependency; sequential binary records are trivially read without a schema library; overkill for a single-writer single-reader file format |

---

## Minimum Kernel Requirements

| Feature | Minimum Kernel |
|---------|---------------|
| eBPF + BTF (CO-RE) | 5.4 (BTF), 5.5 (CO-RE) |
| BPF Ring Buffer | 5.8 |
| Syscall tracepoints (stable) | 4.7+ |
| Full feature baseline | **5.8** |

Target Linux 5.8+ as the hard minimum. This covers:
- Ubuntu 20.04 LTS with HWE kernel (5.15+)
- Ubuntu 22.04 LTS (5.15+)
- RHEL 9 (5.14+)
- Most Kubernetes node images from 2021 onward

---

## Installation / Build Dependencies

```bash
# On Ubuntu/Debian build host
apt-get install -y \
  clang-16 llvm-16 \        # eBPF compilation
  libelf-dev \               # libbpf transitive dep
  zlib1g-dev \               # libbpf transitive dep
  gcc make \                 # userspace build
  linux-headers-$(uname -r)  # Not needed with CO-RE, but useful for reference

# libbpf and bpftool bundled as git submodules via libbpf-bootstrap
# No system install of libbpf required — build from submodule for version control

# Project setup
git submodule add https://github.com/libbpf/libbpf-bootstrap .tools/libbpf-bootstrap
# The bootstrap Makefile provides:
#   bpftool btf dump file /sys/kernel/btf/vmlinux format c > vmlinux.h
#   clang -target bpf -g -O2 ... -c prog.bpf.c -o prog.bpf.o
#   bpftool gen skeleton prog.bpf.o > prog.skel.h
#   gcc prog.c -o prog -lbpf -lelf -lz
```

---

## Sources

- libbpf v1.7.0 release: https://github.com/libbpf/libbpf/releases (official, HIGH confidence)
- liburing 2.14 release: https://github.com/axboe/liburing/releases (official, HIGH confidence)
- BPF ring buffer vs perf buffer: https://nakryiko.com/posts/bpf-ringbuf/ (libbpf maintainer Andrii Nakryiko, HIGH confidence)
- BPF ring buffer kernel docs: https://www.kernel.org/doc/html/next/bpf/ringbuf.html (official kernel docs, HIGH confidence)
- libbpf vs BCC production comparison: https://dzone.com/articles/why-we-switched-from-bcc-tools-to-libbpf-tools-for (MEDIUM confidence, multiple sources agree)
- eBPF ecosystem 2024-2025 progress: https://eunomia.dev/blog/2025/02/12/ebpf-ecosystem-progress-in-20242025-a-technical-deep-dive/ (MEDIUM confidence)
- L7 HTTP tracing with tracepoints: https://eunomia.dev/tutorials/23-http/ (MEDIUM confidence, implementation walkthrough)
- Datadog production eBPF HTTP capture: https://www.datadoghq.com/blog/ebpf-guide/ (MEDIUM confidence, real production system)
- eBPF tracepoints vs kprobes vs fprobes: https://labs.iximiuz.com/tutorials/ebpf-tracing-46a570d1 (MEDIUM confidence)
- libbpf-bootstrap project: https://github.com/libbpf/libbpf-bootstrap (official, HIGH confidence)
- CO-RE libbpf overview: https://libbpf.readthedocs.io/en/latest/libbpf_overview.html (official docs, HIGH confidence)
- io_uring vs epoll streaming mode: https://github.com/axboe/liburing/issues/536 (liburing issue tracker, MEDIUM confidence)
- wrk HTTP benchmarking C/epoll: https://github.com/wg/wrk (reference implementation, HIGH confidence)
- Kernel version feature table: https://github.com/iovisor/bcc/blob/master/docs/kernel-versions.md (MEDIUM confidence)
- SSL/TLS uprobe capture: https://medium.com/@yunwei356/ebpf-practical-tutorial-capturing-ssl-tls-plain-text-using-uprobe-fccb010cfd64 (MEDIUM confidence)
