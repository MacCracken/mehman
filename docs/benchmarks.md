# mehman — Benchmarks

The swallow-stage **compute** hot paths on the per-frame / per-event path,
measured with `cyrius bench tests/mehman.bcyr` (the stdlib `bench` harness —
batched tight loops that amortize the `clock_gettime` start/stop overhead). The
kavach-sandboxed run/capture itself (`mehman_sandbox_capture_guest`) is
**syscall-bound** (`fork` + `exec` + `waitpid`), not a micro-benchmark, so it is
deliberately not timed here.

## Results

x86_64 Linux on a busy machine, 2026-12-24: eight alternating runs of each binary
pinned to one CPU, the fastest of each.

| Benchmark | v1.1.2 (cyrius 6.7.18) | v1.2.0 (cyrius 6.7.24) | iters | what it is |
|---|---|---|---|---|
| `surface_blit_bytes` (4 KiB capture) | 14.46 µs | **11.79 µs** | 200,000 | copy + zero-fill 4 KiB into a surface buffer — the M2 capture sink |
| `shim_encode_input` (key) | 16.5 ns | **8.5 ns** | 2,000,000 | translate a key event → the guest wire (3-byte encode) — the M3 shim |
| `shim_encode_resize` | 26.3 ns | **16.0 ns** | 2,000,000 | translate a resize event → the guest wire (5-byte u16-LE encode) |

The code measured is the same in both, so the difference is the compiler's. An earlier
table here, from cyrius 6.3.40 on a quiet machine, had 5.865 µs, 13 ns and 14 ns; it does
not compare with this one.

## Reading these

- **Event translation is effectively free** (under 20 ns/event): the M3 shim adds
  negligible per-event cost — a compositor can encode thousands of input/resize
  events per frame without concern.
- **Capture blit** is the per-frame cost that matters: ~330 MiB/s in this run for the
  current byte-by-byte copy + zero-fill, ~666 MiB/s in the quiet one. A 1080p XRGB8888
  frame (~7.9 MiB) takes 12 to 24 ms at those rates — acceptable for the
  stdout-as-framebuffer MVP
  ([ADR 0004](adr/0004-m2-surface-capture-stdout-as-framebuffer.md)), and the
  obvious first optimization (word-sized copy, or `memcpy`-class stdlib) once
  real-pixel capture lands.

## Reproduce

```sh
cyrius deps
cyrius bench tests/mehman.bcyr
```
