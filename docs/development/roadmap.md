# mehman — Roadmap

> Milestone plan through v1.0. State lives in [`state.md`](state.md);
> this file is the sequencing — what ships, in what order, against
> what dependency gates.

## v1.0 criteria

_Define before tagging v0.1.0:_

- [x] Public API frozen — every exported symbol documented ([`docs/api.md`](../api.md)) and tested
- [x] Test coverage adequate for the surface area — 109 asserts across M1–M4 + delivery at v1.0.x
- [x] Benchmarks captured in `docs/benchmarks.md`
- [x] At least one downstream consumer green — aethersafha 0.4.0 consumes mehman
      (types / surface / sandbox) and hosts+runs+captures a live foreign guest
- [x] CHANGELOG complete from v0.1.0 onward
- [x] Security audit pass ([`docs/audit/2026-07-03-audit.md`](../audit/2026-07-03-audit.md))

## Milestones

### M0 — Scaffold + foundation (v0.1.0) — ✅ shipped 2026-07-02

- `cyrius init` scaffold landed (2026-06-29)
- Doc-tree per [first-party-documentation.md](https://github.com/MacCracken/agnosticos/blob/main/docs/development/applications/first-party-documentation.md)
- ADRs / architecture notes / guides / examples folders ready
- **Foundation vocabulary** `src/types.cyr` (`MehmanError` / `MehmanCaps` /
  `MehmanGuestSpec` + validators) — the dependency-free surface M1 builds on;
  22-assert validation suite. First release cut 2026-07-02.

> **Gating note**: mehman is **post-MVP** (the swallow stage). Real milestone
> work starts only after [`bhumi`](https://github.com/MacCracken/bhumi) (the
> platform backend) is consumable by aethersafha and the swallow stage is on the
> AGNOS maturity arc. Until then this repo is a scaffolded seam.

### M1 — Sandboxed foreign host (v0.2.0) — ✅ shipped 2026-07-03

`src/sandbox.cyr` — spawn a foreign-ABI binary under a **kavach** sandbox with a
bounded capability set (no native protocol access; mediated I/O only).
Acceptance: a trivial foreign binary runs sandboxed and is reaped cleanly — ✅
met (`mehman_sandbox_run_guest` runs + reaps `/bin/true` / `/bin/false` via
kavach's PROCESS backend; 28-assert suite green).

> **Shipped v0.2.0 (2026-07-03)**: unblocked once kavach **3.6.0** shipped a
> consumable `dist/kavach.cyr` bundle. mehman consumes it via `[deps.kavach]`
> (plus kavach's transitive stdlib) and drives the sandbox lifecycle. The former
> blocker (kavach not consumable) is resolved — see
> [ADR 0002](../adr/0002-consume-kavach-3.6.0-and-land-m1.md), following on from
> [ADR 0001](../adr/0001-defer-m1-until-kavach-is-consumable.md). ✅ The
> `WEXITSTATUS` caveat is **RESOLVED upstream** as of v1.0.2: kavach 3.11.4
> decodes the guest's real exit status on both capture paths, so M1 now surfaces
> the guest's own exit code rather than a coarse exec status.

### M2 — Foreign-surface capture (v0.3.0) — ✅ shipped 2026-07-03

`src/surface.cyr` + `src/sandbox.cyr` — run the guest and capture its rendered
buffer, exposed to the compositor as a native surface via aethersafha.
Acceptance: a foreign app's output reaches a compositor-hosted surface — ✅ met
(`mehman_sandbox_capture_guest` captures `/bin/echo` output into the surface
buffer aethersafha's `foreign.cyr` backs a window with; 58-assert suite green).

> **Shipped v0.3.0 (2026-07-03)**: the M2 handoff —
> `mehman_sandbox_capture_guest(spec, surface, out_exit_code)` — runs a foreign
> guest under the kavach PROCESS sandbox and captures its output into the surface
> buffer (`surface_blit_bytes`). aethersafha 0.4.0 has the compositor side
> (`foreign.cyr`: guest spec + surface + hosted window + `foreign_run`) and wires
> `foreign_run` to this capture. mehman's surface/type contract is also consumable
> standalone (kavach feature-gated, [ADR 0003](../adr/0003-feature-gate-kavach-for-standalone-surface-consumption.md)).
> ⚠ That standalone claim was **unbuildable until v1.0.2** — the entry point ADR
> 0003 named did not exist and the configuration did not compile. It is now built
> and run on every push (`programs/surface_smoke.cyr`, CI `surface-only`); see
> [ADR 0007](../adr/0007-make-the-sandbox-off-build-real.md).
> **Capture model is stdout-as-framebuffer** (MVP seam — [ADR 0004](../adr/0004-m2-surface-capture-stdout-as-framebuffer.md));
> real pixel fidelity (shared-memory handoff or an M3 shim) is the follow-on.
>
> **Foundation shipped in v0.2.1 (2026-07-03)**: `src/surface.cyr` defines the
> producer-side `MehmanSurface` descriptor (`MehmanPixelFormat.XRGB8888`,
> width/height/stride/buffer + validators), value-aligned with bhumi's pixel
> model — the contract aethersafha imports.
> the **buffer capture** (a PROCESS-backend guest emits stdout, not pixels — no
> foreign-render path yet) and the **aethersafha handoff** (aethersafha 0.1.0
> defers consuming mehman — "Bite G", post-MVP — with no surface-import API yet).

### M3 — Protocol shim (v0.4.0 foundation → v1.0.0 delivery) — ✅ complete 2026-07-03

`src/shim.cyr` — per-foreign-ABI translation of input/resize/lifecycle events
between the compositor and the guest. Acceptance: a guest receives input and
resizes correctly — **✅ met**.

> **Foundation shipped v0.4.0**: `src/shim.cyr` — the event vocabulary
> (`MehmanInputEvent`/`MehmanInputKind`, `MehmanLifecycle`, `MehmanAbi`) + per-ABI
> **translation** (`shim_encode_input`/`_resize`/`_lifecycle` → the swallow-ABI
> byte wire, byte-tested), dependency-free.
>
> **Live delivery shipped v1.0.0**: the deferred half landed once **kavach 3.7.0**
> added a persistent-guest execution model (live stdin/stdout). mehman's
> `guest_start` / `guest_send_input` / `guest_send_resize` / `guest_read`
> (`src/guest.cyr`) shim-encode compositor events and deliver them to a live
> guest. **Verified end-to-end**: an input event is delivered to a running
> `/bin/cat` guest and read back byte-for-byte. See
> [ADR 0005](../adr/0005-m3-shim-event-wire-and-deferred-delivery.md) and
> [ADR 0006](../adr/0006-m3-live-delivery-persistent-guest.md).

### M4 — Guest lifecycle (v0.5.0) — ✅ shipped 2026-07-03 (in v0.4.0)

`src/guest.cyr` — spawn / map / evict orchestration folded into the single
backend handle aethersafha drives. Acceptance: guests can be launched and
evicted under compositor control (first downstream consumer green). Removes the
`mehman_scaffold_ok` sentinel.

> **Shipped in v0.4.0 (2026-07-03)** — ahead of its planned v0.5.0 slot:
> `src/guest.cyr` — `MehmanGuest` bundles
> the spec (M1) + surface (M2) + ABI (M3) behind `guest_spawn` / `guest_map` /
> `guest_run` (launch under kavach + capture) / `guest_evict`, a
> `CREATED → MAPPED → RUNNING → EVICTED` state machine. **Acceptance met**: a guest
> is launched and evicted under compositor control (verified — `/bin/echo` spawned,
> run+captured, evicted). The `mehman_scaffold_ok` sentinel is **retired**.
> aethersafha (the downstream consumer) is green; adopting the `MehmanGuest` handle
> in its `foreign.cyr` is a follow-on.

## Open follow-ons

M1–M4 are shipped and the v1.0 criteria are met, so no milestone is open. These remain, by what each waits on:

- **Binary frames over stdout** — waits on kavach. A capture runs by the true byte count since v1.1.2, but kavach's gate reads
  all of a guest's stdout as text and quarantines most pixel data (`EXEC_BLOCKED`). That needs a binary path through the gate
  (on kavach's roadmap), or the shared-memory handoff below. See the note on
  [ADR 0004](../adr/0004-m2-surface-capture-stdout-as-framebuffer.md). Still so at kavach 3.14.10, measured 2026-12-24: 256 KiB
  of random bytes and a 256×256 XRGB gradient are blocked, a solid colour passes.
- **A filesystem bound for guests** — `policy_basic()` names no landlock rule, so a guest reads what its uid can. Needs a
  decision on what a guest may see.
- **Real pixels** — a shared-memory handoff, so a guest that renders is captured. Stdout is still the framebuffer.
- **aethersafha adopts `MehmanGuest`** in its `foreign.cyr` — its repo. It hosts a one-shot guest through
  `mehman_sandbox_capture_guest` today. When it drives a live one, it calls `guest_set_nonblocking`.
- **A streaming scan of live guest output** — audit finding 4.
- **Guests on agnos** — waits on kavach. Its process backend and its persistent guests are Linux code. Built with `--agnos` and
  run under `mirshi` at kavach 3.14.10, `guest_start` returns `SANDBOX_CREATE_FAILED`, and `guest_run` returns `OK` with exit
  code 1 though no guest ran. Not run on the agnos kernel. `guest_set_nonblocking` then needs an agnos arm (ADR 0010).

Closed at v1.2.0: a guest that stops reading or writing cannot stall a host that called `guest_set_nonblocking`
([ADR 0010](../adr/0010-let-a-host-refuse-to-wait-for-a-live-guest.md)). This was listed as waiting on kavach and did not
need it. A guest that exits no longer kills an aarch64 host.

Closed at v1.1.2: live guests are confined, a guest that exits no longer kills an x86-64 host
([ADR 0009](../adr/0009-confine-live-guests-and-survive-their-exit.md)), and a capture no longer stops at the first NUL.

## Out of scope (for v1.0)

- **An X.Org / XWayland port.** mehman hosts foreign-*ABI* apps; it does not implement the X11 wire protocol. AGNOS has no native X11 client corpus.
- **The platform backend.** Pixels-out / events-in / seat against the kernel is [`bhumi`](https://github.com/MacCracken/bhumi)'s job.
- **The native Wayland protocol / client lifecycle.** That stays in aethersafha; mehman only sources foreign surfaces.
- **Un-sandboxed foreign execution.** Foreign apps are *always* kavach-sandboxed — that boundary never collapses.

## Recorded by cyrius 6.7.6 (2026-10-08)

- ✅ **Git first** — closed at v1.1.0, on cyrius 6.7.9. `path` beside `git` / `tag` is a dev override: a default
  `cyrius deps` / `build` resolves the tag, and `--local` / `CYRIUS_LOCAL=1` reads the sibling. CI has no lock guard
  or `sed`-the-path-out step to convert to `cyrius deps --locked`.

## Moved from cyrius's roadmap (2026-10-08) — for the next cyrius pin move

cyrius no longer carries this repo's follow-ups; the items below were moved here from its roadmap. Each
applies from the cyrius version it names. Everything else that changes between this repo's pin and cyrius
6.7.6 is in cyrius's `CHANGELOG.md` and `docs/development/ecosystem-migration.md`.

- ✅ **Same-arity duplicate fns** — closed at v1.0.5. cyrius's 6.6.3 sweep recorded **19** in this repo's build.
  Since cyrius **6.6.20** every call binds the LAST definition, so a duplicate whose body differs changes what
  runs. At the 6.6.20 pin the compiler reports **0 `duplicate fn`** for the smoke, test, bench and fuzz units.
