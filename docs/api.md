# mehman — Public API (v1.0)

The frozen public surface of the mehman swallow-stage backend. Every exported
symbol a consumer (aethersafha) depends on is listed here; all are exercised by
`tests/mehman.tcyr`. Two consumption tiers:

- **Dependency-free** (`src/types.cyr`, `src/surface.cyr`, `src/shim.cyr`) — the
  error / capability / guest-spec / surface / event vocabulary. Consumable
  standalone (no kavach); a consumer declares `[deps.mehman] modules = [...]`
  without enabling the `sandbox` feature. ⭐ Since v1.0.2 this tier is **built and
  run on every push** (`programs/surface_smoke.cyr`, the CI `surface-only` job) —
  before that it was a claim, and a broken one; see
  [ADR 0007](adr/0007-make-the-sandbox-off-build-real.md).
- **Sandbox** (`src/sandbox.cyr`, `src/guest.cyr`) — the kavach-backed execution:
  run/capture and the live guest lifecycle. Requires the `sandbox` feature: kavach,
  at the tag `cyrius.cyml` pins. `dist/mehman.cyr` holds both tiers, so it is this one.

Pointer-typed values are `i64`. Constructors return `0` on OOM / invalid input.
`MehmanError` codes: `OK`(0) is success; a returned pointer of `0` is failure.

## `src/types.cyr` — foundation vocabulary (dep-free)

| Symbol | Signature | Description |
|---|---|---|
| `MehmanError` | enum | `OK`, `INVALID_SPEC`, `SANDBOX_CREATE_FAILED`, `EXEC_FAILED`, `EXEC_BLOCKED`, `GUEST_REAP_FAILED`, `CAPABILITY_DENIED`, `GUEST_TIMED_OUT`, `GUEST_BUSY` |
| `mehman_err_name` | `(code) -> cstr` | human name for a `MehmanError` |
| `mehman_err_print` | `(code, detail) -> 0` | print `mehman: <name>[: <detail>]` to stderr |
| `MehmanCaps` | struct | bounded capability set: `native_protocol`, `mediated_io` |
| `caps_swallow_default` | `() -> MehmanCaps*` | the swallow contract (no native protocol; mediated I/O) |
| `caps_is_swallow_valid` | `(caps) -> i64` | 1 iff native-protocol denied AND I/O mediated |
| `MehmanGuestSpec` | struct | `command` (cstr), `caps` (MehmanCaps*) |
| `guest_spec_new` | `(command, caps) -> MehmanGuestSpec*` | build a guest spec |
| `guest_spec_is_valid` | `(spec) -> i64` | 1 iff non-empty command + valid swallow caps |

## `src/surface.cyr` — foreign-surface descriptor (dep-free)

| Symbol | Signature | Description |
|---|---|---|
| `MehmanPixelFormat` | enum | `XRGB8888` (= bhumi `BHUMI_FMT_XRGB8888`) |
| `MehmanSurface` | struct | `width`, `height`, `format`, `stride`, `buffer` |
| `surface_new` | `(w, h, format, stride, buffer) -> MehmanSurface*` | build a surface descriptor |
| `surface_is_valid` | `(surface) -> i64` | 1 iff known format, sane dims, stride ≥ w·bpp, non-null buffer |
| `mehman_format_bpp` | `(format) -> i64` | bytes per pixel (4 for XRGB8888; 0 unknown) |
| `surface_size_bytes` | `(surface) -> i64` | `stride * height` |
| `surface_blit_bytes` | `(surface, src, len) -> i64` | copy ≤`len` into the buffer (clamp + zero-fill); the capture sink |

## `src/shim.cyr` — M3 event translation (dep-free)

| Symbol | Signature | Description |
|---|---|---|
| `MehmanInputKind` | enum | `INPUT_KEY`, `INPUT_POINTER_BUTTON`, `INPUT_POINTER_MOTION` |
| `MehmanLifecycle` | enum | `LIFECYCLE_MAP/UNMAP/FOCUS/UNFOCUS/CLOSE` |
| `MehmanAbi` | enum | `ABI_SWALLOW` (the per-foreign-ABI extension point) |
| `MehmanInputEvent` | struct | `kind`, `code`, `pressed`, `x`, `y` |
| `shim_input_key` | `(hid_usage, pressed) -> MehmanInputEvent*` | build a key event |
| `shim_input_pointer_button` | `(button, pressed) -> MehmanInputEvent*` | build a pointer-button event |
| `shim_input_pointer_motion` | `(x, y) -> MehmanInputEvent*` | build a motion event |
| `shim_encode_input` | `(abi, ev, out) -> i64` | encode an input event → wire bytes; bytes written (0 = null/unsupported) |
| `shim_encode_resize` | `(abi, w, h, out) -> i64` | encode a resize event → wire |
| `shim_encode_lifecycle` | `(abi, event, out) -> i64` | encode a lifecycle event → wire |

Swallow wire: key `[0x01,code,pressed]`, pointer-button `[0x02,btn,pressed]`,
motion `[0x03,x:u16le,y:u16le]`, resize `[0x10,w:u16le,h:u16le]`, lifecycle
`[0x20,kind]`.

## `src/sandbox.cyr` — kavach-backed execution (`sandbox` feature)

| Symbol | Signature | Description |
|---|---|---|
| `mehman_sandbox_run_guest` | `(spec, out_exit_code) -> MehmanError` | run a guest one-shot under kavach PROCESS backend; reap |
| `mehman_sandbox_capture_guest` | `(spec, surface, out_exit_code) -> MehmanError` | one-shot run + capture the guest's output into the surface buffer (M2) |

`out_exit_code` is the guest's own exit status — `/bin/false` gives 1 — since
mehman v1.0.2 / kavach 3.11.4. ⚠ Through v1.0.1 it was a coarse exec status
(0 = ran + captured, 1 = exec failed) and explicitly **not** `WEXITSTATUS`;
kavach 3.11.4 began decoding the real status on both its capture paths. Use the
`MehmanError` return to decide whether the run succeeded, and this value to
decide what the guest itself reported. See ADR 0002's superseding note.

A guest killed at its deadline (kavach's default, 30 s) returns
`MehmanError.GUEST_TIMED_OUT`, with `out_exit_code` 137 and whatever it wrote before
the kill still in the surface. kavach's externalization gate runs first: a killed
guest whose output is quarantined returns `EXEC_BLOCKED`, with `out_exit_code`
untouched. See [ADR 0008](adr/0008-report-a-deadline-kill-as-its-own-error.md).

## `src/guest.cyr` — guest lifecycle + M3 delivery (`sandbox` feature)

| Symbol | Signature | Description |
|---|---|---|
| `MehmanGuestState` | enum | `GUEST_CREATED/MAPPED/RUNNING/EVICTED` |
| `MehmanGuest` | struct | `spec`, `surface`, `abi`, `state`, `exit_code`, `handle` |
| `guest_spawn` | `(command, w, h) -> MehmanGuest*` | build spec + XRGB8888 surface + swallow ABI (CREATED) |
| `guest_map` | `(g) -> MehmanError` | CREATED/MAPPED → MAPPED |
| `guest_run` | `(g) -> MehmanError` | one-shot run + capture (M2); → RUNNING, except a guest killed at its deadline (`GUEST_TIMED_OUT`), which keeps its state |
| `guest_start` | `(g) -> MehmanError` | **launch a persistent live guest** (M3) under `policy_basic()`; → RUNNING, sets `handle`; always `SANDBOX_CREATE_FAILED` on agnos |
| `guest_set_nonblocking` | `(g) -> MehmanError` | **stop waiting for this live guest to read or write** (v1.2.0): sends return `GUEST_BUSY`, reads -11; after `guest_start`, for that guest's life; `EXEC_FAILED`, with nothing changed, if not started or a pipe refuses |
| `guest_send_input` | `(g, event) -> MehmanError` | **shim-encode + deliver an input event** to the live guest; `EXEC_FAILED` if not started or gone; waits while its stdin is full, or `GUEST_BUSY` |
| `guest_send_resize` | `(g, w, h) -> MehmanError` | shim-encode + deliver a resize event; same returns |
| `guest_read` | `(g, buf, len) -> i64` | read the live guest's output, waiting for some: bytes, 0 at its end, -1 if null / not started; non-blocking, -11 (-EAGAIN) when there is nothing new |
| `guest_evict` | `(g) -> MehmanError` | terminate + reap the live handle; → EVICTED |
| `guest_spec/surface/abi/state/exit_code/handle` | `(g) -> i64` | field accessors |

**A host with a frame loop calls `guest_set_nonblocking` on every live guest.** A guest
decides when it reads and when it writes, and by default one that stops holds its host
in `guest_send_*` or `guest_read` for as long as it likes. `GUEST_BUSY` means nothing of
that event was delivered: keep it, drop it, or evict the guest. See
[ADR 0010](adr/0010-let-a-host-refuse-to-wait-for-a-live-guest.md).

**Guests run on Linux only.** kavach (3.14.10) starts none on agnos. There `guest_start`
returns `SANDBOX_CREATE_FAILED`, so a send and `guest_set_nonblocking` return
`EXEC_FAILED`, as for any guest that is not started. ⚠ A one-shot run returns `OK` there,
with exit code 1 and an empty surface, though no guest ran.

## Consuming mehman

See the [README](../README.md)'s two "Consume" sections. The
dep-free tier needs no kavach; the sandbox tier requires the `sandbox` feature and
the kavach tag `cyrius.cyml` pins. Stability: this surface is **frozen at v1.0** —
additive changes only within 1.x.

⚠ **`mehman_sandbox_run_guest` / `mehman_sandbox_capture_guest`: `out_exit_code`
changed meaning at v1.0.2.** It is now the guest's own `WEXITSTATUS` (kavach
3.11.4), not the coarse "ran / didn't" exec status documented through v1.0.1.
Branch on the `MehmanError` return to learn whether the run succeeded; read
`out_exit_code` as the guest's status. Not an API-shape change — a semantics
change inherited from kavach — but callers that tested `out_exit_code == 0` for
success must move that test to the return value.

⚠ **`mehman_sandbox_run_guest` / `mehman_sandbox_capture_guest` / `guest_run`: a guest
killed at its deadline stopped returning `OK` at v1.1.1.** It returns the new
`GUEST_TIMED_OUT`. No existing `MehmanError` value moved, so the shape is additive,
but a caller that reads every non-`OK` return as "the guest never ran" now sees a
guest that ran and was killed.

⚠ **Guests changed what they can do at v1.1.2** (kavach 3.14.9,
[ADR 0009](adr/0009-confine-live-guests-and-survive-their-exit.md)). Where the kernel
has landlock ABI v4, one-shot and live guests have no network. Live guests now run
under seccomp and `no_new_privs`, as one-shot guests always did. `guest_send_input`
and `guest_send_resize` return `EXEC_FAILED` for a guest that has exited, where they
returned `OK`, and that guest no longer kills the host with SIGPIPE. Neither path
bounds the filesystem: a guest reads what its uid can.
`mehman_sandbox_capture_guest` and `guest_run` capture past a NUL, and a guest writing
binary to stdout may return `EXEC_BLOCKED` where it passed clipped: kavach's gate reads
all of it as text.

⚠ **Through v1.1.2 a live guest that exited could still kill an aarch64 host** with
SIGPIPE; the v1.1.2 repair worked on x86-64 only. Fixed at v1.2.0.
