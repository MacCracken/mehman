# Changelog

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

## [1.2.0] - 2026-12-24

### Changed — toolchain `6.7.18` → `6.7.24`, kavach `3.14.9` → `3.14.10`, sigil `3.13.15` → `3.14.9`

kavach 3.14.10 pins cyrius 6.7.24 too. sigil comes from the 6.7.24 stdlib snapshot; kavach declares sigil 3.14.10, which
differs from it in Windows code only. `lib/` goes from 77 modules to 72 (`lib/unicode/` is gone, `alloc_scope` and `cpuid`
are new), and from 20 to 21 sandbox-off.

- **A second guest survives an allocator reset.** kavach kept tables on the caller's heap. At v1.1.2, running a guest,
  calling `alloc_reset()`, allocating over that memory and running another guest crashed the host (139). kavach 3.14.10
  keeps them in static storage, and the second guest runs.
- **The smoke binary shrinks from 3,502,504 to 2,145,488 bytes**, with no `CYRIUS_DCE`, while static data grows from
  663,424 to 1,512,032 bytes, which the build warns about.
- **The three benchmarks are faster**, on code that did not change (fastest of eight alternating runs against v1.1.2 as
  released): the 4 KiB capture blit takes 11.79 µs for 14.46, a key event 8.5 ns for 16.5, a resize 16.0 ns for 26.3.

### Added — `guest_set_nonblocking`, so a host need not wait for a guest that stops reading or writing

A live guest decides when it reads and when it writes, and a host waited for it in `guest_send_*` and `guest_read` for as
long as it liked. The roadmap had this waiting on kavach, and it did not need to. See
[ADR 0010](docs/adr/0010-let-a-host-refuse-to-wait-for-a-live-guest.md).

- **`guest_set_nonblocking(g)`**, after `guest_start`, holds for that guest's life. A send to a guest whose stdin is full
  returns the new `MehmanError.GUEST_BUSY` (8, appended, so no value moves) with nothing delivered, and `guest_read`
  returns -11 when there is nothing new. The end of a guest's output still reads 0.
- **It sets both ends or neither.** Where a pipe refuses, the call returns `EXEC_FAILED` and leaves the guest as it was.
- **Opt-in.** A guest that is never given the call behaves as it did.
- **It has nothing to do on agnos.** kavach starts no live guest there, so `guest_start` fails and this call answers
  `EXEC_FAILED`, as for any guest that is not started. The roadmap has it.
- Measured with a guest running `/bin/sleep 3`, which took 21,840 key events in each case:

| | the next send | longest send |
|---|---|---|
| v1.1.2 | waits, then `EXEC_FAILED` | 2,904 ms |
| 1.2.0, without the call | waits, then `EXEC_FAILED` | 2,920 ms |
| 1.2.0, with it | `GUEST_BUSY` | 1.5 ms |

### Fixed — a live guest that exits no longer kills an aarch64 host

v1.1.2 said a guest that exits on its own no longer kills the host. That held on x86-64 only. The aarch64 arm wrote
`rt_sigtimedwait` as a raw 137, which the compiler reads as x86-64's number and turned into `statfs`, with a warning. The
SIGPIPE stayed pending and killed the host with status 141 as soon as the signal mask came back. aarch64 now takes it
through a signalfd, and where no descriptor is left for one, SIGPIPE stays blocked on that thread. Run under
`qemu-aarch64`: 141 at v1.1.2, `EXEC_FAILED` and a living host now.

### Fixed — `dist/mehman.cyr` holds mehman

`cyrius distlib` drops local includes, and `[lib] modules` named only `src/main.cyr`, which is includes. So the bundle in
v1.0.3 to v1.1.2 was 75 lines of comments with no function in it, and a program built against it failed on the first
mehman name. `[lib] modules` names the five source modules now. The bundle holds all 40 functions and needs
`[deps.kavach]` beside it; the README shows how. A consumer that lists `src/` modules, as aethersafha does, is unaffected.

### CI

- **A bundle step** checks `dist/` against its sources and builds and runs `programs/bundle_smoke.cyr` on it.
- **A guest-exit step** runs `programs/guest_exit_smoke.cyr` on x86-64 and, under `qemu-user`, on aarch64. The suite itself
  cannot run there, because `qemu-user` loads no seccomp filter.
- **The build-and-test job stops after 20 minutes.** It runs live guests, and one that never answered would have held it for
  GitHub's six hours.
- **The toolchain installer is downloaded, then run**, in both workflows. In `curl … | sh` a failed download is an empty
  script, which succeeds, and the job stopped later at a missing `cyrius`.

### Tests and docs

- **47 new asserts, 188 in all**: the non-blocking guest, a delivered resize, and `guest_abi` and
  `shim_input_pointer_button`, which no test called.
- **The self-exiting-guest test waits for the guest to be gone.** It took the end of a guest's output to mean its stdin had
  closed too. On a loaded machine 16 to 26 % of the sends made at that moment were still taken, at v1.1.2 and now, so the
  test could fail by chance.
- **The test programs build for agnos**: they end in `SYS_EXIT`, not a literal 60, which is another call there, and the suite
  removes its scratch file with `xunlink`. The suite cannot pass there while no guest starts.
- **`programs/smoke.cyr` said that CI builds it to catch a regression in the bundle.** It never touched the bundle, which is
  how an empty one went unnoticed. `programs/bundle_smoke.cyr` is that test now.
- **`docs/benchmarks.md` told a reader to run `cyrius lib sync --full`**, which this repo does not do. `docs/api.md` named
  kavach 3.7.0 as the requirement. ADR 0007 said a sandbox-off resolve leaves `cyrius.lock` alone; it rewrites it, and a
  plain `cyrius deps` puts it back.

### Checked — what the kavach move does not change

- **Binary frames over stdout are still blocked.** 256 KiB of random bytes and a 256×256 XRGB gradient return
  `EXEC_BLOCKED`; a solid colour passes. That waits on a binary path through kavach's gate.
- **A guest still reads what its uid can.** `policy_basic()` names no filesystem rule. Both are on the roadmap.

Verified on `ubuntu:26.04` from a clean copy of the tree: every step of both workflows but the release's own packaging, with
the toolchain the new install step fetches. Build, the four smokes, **188 asserts**, `cyrius distlib --check` and the
sandbox-off build pass. `cyrius deps --verify` (72 of 72), `cyrius deps --locked`, fuzz and the 3 benches pass too, and every
program and test here builds with `--agnos` and `--aarch64`. Twenty deliberate breaks of the new code each fail the suite or
the guest-exit smoke, and none of them hangs it; one more, taking `SFD_NONBLOCK` off the aarch64 signalfd, passes both.
`cyrius distlib` lists 33 names as undefined for `x86_64-windows`: kavach uses every one, and neither project is built for
Windows.

## [1.1.2] - 2026-11-08

### Changed — kavach `3.14.6` → `3.14.9`

The newest release, on the same cyrius 6.7.18 pin and sigil 3.13.15. `lib/kavach.cyr` and `lib/sigil.cyr` are
byte-identical to their tags, and `lib/` stays at 77 modules (20 sandbox-off).

- ⚠ **A one-shot guest has no network now**, where the kernel has landlock ABI v4 (Linux 6.7). `config_new()` gives it
  `policy_basic()`, which denies network, and kavach 3.14.8 enforces that with no namespace: TCP connects and binds, UDP
  and every other family but AF_UNIX and AF_NETLINK read EACCES. Through 3.14.7 the denial needed a namespace, which
  mehman never asked for, so a guest had the host's network. Measured below.
- **A guest run as root holds kavach's twelve capabilities**, not all of them, and each guest is in a landlock domain of
  its own. Measured as root on `ubuntu:26.04`: `CapEff` `00000000a00405fb`.
- **A one-shot guest stops costing 1 MiB.** kavach 3.14.7 gives each result a copy of what the guest wrote. `alloc_used()`
  per `mehman_sandbox_run_guest` of `/bin/true`, averaged over 50 runs: 1,051,136 B at 1.1.1, 2,688 B now. That memory
  was never freed, so a compositor running guests in a loop grew without bound.

### Fixed — a live guest was not sandboxed

`guest_start` called kavach's `persistent_spawn`, which applies no seccomp, no landlock and no capability bound. The
roadmap's boundary is that a foreign app is *always* kavach-sandboxed, and on this path it never was. It now calls
`persistent_spawn_confined` with `policy_basic()`, the policy a one-shot guest gets. See
[ADR 0009](docs/adr/0009-confine-live-guests-and-survive-their-exit.md).

Measured from inside a guest, as uid 1000 on Linux 7.2.14, with a real listener on loopback:

| | one-shot, 1.1.1 | one-shot, 1.1.2 | live, 1.1.1 | live, 1.1.2 |
|---|---|---|---|---|
| TCP connect to the listener | **connects** | EACCES | **connects** | EACCES |
| UDP socket | **opens** | EACCES | **opens** | EACCES |
| `NoNewPrivs` | 1 | 1 | **0** | 1 |
| `Seccomp` | 2 | 2 | **0** | 2 |

The 1.1.2 columns read the same as root on `ubuntu:26.04`.

- ⚠ **A live guest that relied on the network, or on a syscall the filter denies, stops working.** This is a behaviour
  change inside the frozen API, accepted because the old behaviour broke the stated boundary.
- **`guest_start` initialises kavach first**, as the one-shot path does, because the filter is built from its tables.

### Fixed — a live guest that exits on its own no longer kills the host

A write to the stdin of a guest that has exited raises SIGPIPE, whose default action kills the writer, so the next event
sent to such a guest ended the compositor with status 141. A guest decides when it exits, so this was a guest-triggered
crash. The 2026-07-03 audit recorded it as finding 5 and waited on a stdlib wrapper.

- **`guest_send_input` and `guest_send_resize` block SIGPIPE on the calling thread for the write**, and take it if the
  write raised it. They return `EXEC_FAILED`.
- ⚠ **They used to return `OK` whatever the write did.** A caller now sees a guest that has gone. No `MehmanError` value
  moved.
- **Not `signal_ignore(SIGPIPE)`,** which the audit suggested. SIG_IGN is process-wide and survives `execve`, so every
  later guest would inherit it. Measured: after a held send, `/usr/bin/seq` past the 1 MiB output cap still exits 141.

### Fixed — a capture no longer stops at the first NUL

`mehman_sandbox_capture_guest` and `guest_run` copy kavach's stored byte count, where they used `strlen`. kavach 3.14.9 added
that count: through 3.14.8 no real capture stored one, so its accessor fell back to `strlen` too. Measured through
`mehman_sandbox_capture_guest`:

| Guest stdout | kavach 3.14.8, `strlen` | kavach 3.14.9 |
|---|---|---|
| `ABC\0DE` | 3 bytes | all 6 |
| `ok\0AKIAIOSFODNN7EXAMPLE` | `OK`: the gate stopped at the NUL | `EXEC_BLOCKED` |
| 256 KiB of random bytes | `OK`, clipped at the first NUL, 8 ms | `EXEC_BLOCKED`, 153 ms |

- ⚠ **This does not make binary frames work, and a guest writing them now fails where it passed clipped.** kavach's gate
  reads all of a guest's stdout as text, and its code scanner has two-byte rules such as `$(` that pixel data matches by
  chance. A 256×256 XRGB gradient also reads QUARANTINE at the gate; a solid colour passes. Text guests are unaffected. See
  the note on [ADR 0004](docs/adr/0004-m2-surface-capture-stdout-as-framebuffer.md).

### Checked — what the kavach move does not change

- **Every kavach call mehman makes keeps its signature.** `SANDBOX_POLICY_SIZE`, `EXEC_RESULT_SIZE` and the rest grew by
  appending, and mehman reads those structs only through accessors.
- **Still true of a guest, and measured here:** `policy_basic()` names no filesystem rule, so a live guest reads
  `/etc/os-release`. A guest that stops reading its stdin holds up a send once the pipe is full: 21,841 key events into a
  `/bin/sleep 3` guest blocked for 3,002 ms, then returned `EXEC_FAILED`. Both are on the roadmap.
- **Stale `DEFERRED` notes corrected** in `src/shim.cyr`, `src/surface.cyr`, `src/main.cyr` and `state.md`. They described
  the code before v1.0.0.

Verified the way CI runs, against the released 3.14.9 tag: a copy of the tracked files, an empty `lib/`, no sibling
checkout. Build, both smokes, **141 asserts** (18 new), 3 benches, fuzz, `cyrius distlib --check`, `cyrius deps --verify` (77
of 77) and `cyrius deps --locked` all pass, and the test, smoke, surface-smoke and fuzz binaries pass on `ubuntu:26.04`.
Seven deliberate breaks of the new code each fail the suite, two of them by dying of SIGPIPE. Benches match 1.1.1's.

## [1.1.1] - 2026-11-06

### Changed — toolchain `6.7.9` → `6.7.18`, kavach `3.14.0` → `3.14.6`, sigil `3.13.11` → `3.13.15`

The newest release of each, and they agree: kavach 3.14.6 pins cyrius 6.7.18 and declares sigil
3.13.15, which the 6.7.18 stdlib snapshot ships. `lib/kavach.cyr` and `lib/sigil.cyr` are
byte-identical to their tags. mehman's own change is `GUEST_TIMED_OUT`, below.

- **`lib/` goes from 69 modules to 77**, seven of them in `lib/unicode/`, which bayan 1.11.1 includes.
  That directory means an empty tree is now `rm -rf lib`, not `rm lib/*.cyr`.
- **The smoke binary grows from 3,075,440 to 3,464,464 bytes**, with no `CYRIUS_DCE`, while static
  data falls from 981,872 to 662,944 bytes. sigil's static-storage array warning is gone.
- **Security fixes arrive with the toolchain and sigil:** CYRIUS-2026-0036 to 0050.

### Changed — a guest killed at its deadline returns `MehmanError.GUEST_TIMED_OUT`, not `OK`

kavach 3.14.4 reads the deadline on every capture pass, and no longer blocks on a guest that has
closed its output. mehman sets no timeout, so a one-shot guest gets kavach's default of 30 s. A kill
used to read as success, because `_mehman_run_guest` ignored kavach's `ExecResult.timed_out`. It now
returns the new `GUEST_TIMED_OUT` (7), appended so no existing value moves. Measured through
`mehman_sandbox_capture_guest` on `ubuntu:26.04`, with a guest that closes stdout and stderr and
sleeps 40 s:

| | ran for | `out_exit_code` | return |
|---|---|---|---|
| 1.1.0 (kavach 3.14.0) | 40,003 ms | 0 | `OK` |
| 1.1.1 (kavach 3.14.6) | 30,002 ms | 137 | `GUEST_TIMED_OUT` |

- ⚠ **A caller that reads every non-`OK` return as "the guest never ran" now sees a guest that ran
  and was killed.** Through 1.1.0 a guest killed at the deadline returned `OK`.
- **What the run did is still reported:** `out_exit_code` is 137, and output written before the kill
  reaches the surface.
- **`guest_run` records the status and does not move to `RUNNING`,** because the guest has been
  reaped. It may be run again or evicted.
- **kavach's externalization gate runs first.** A killed guest whose output is quarantined returns
  `EXEC_BLOCKED`.
- **Guests started with `guest_start` have no deadline** and are unchanged.
- **The kill path is tested for the first time:** 14 new asserts against real guests. The private
  `_mehman_deadline_ms` lets the suite shorten the deadline to 200 ms; it is not API. See
  [ADR 0008](docs/adr/0008-report-a-deadline-kill-as-its-own-error.md).

### Checked — what else the kavach and cyrius moves touch

- **kavach's other behaviour changes do not apply.** They cover a rootfs, OCI, gVisor, WASM and
  attestation, and mehman runs the PROCESS backend with no rootfs. Every kavach call mehman makes
  keeps its signature. `sandbox_create` is the only one whose body changed: it initialises a new
  field. The capture underneath them moved to a struct, which is how the deadline above arrived.
- **The guest's seccomp filter is unchanged.** kavach moved the deny list to a table; compared row
  by row against 3.14.0 it is the same 28 entries in the same order.
- **Ordinary guests measure the same on both:** `/bin/echo`, `/bin/false`, `/bin/sleep 1`, and
  `/usr/bin/seq` past the 1 MiB output cap (exit 141 on both).
- **cyrius 6.7.10 – 6.7.18 needs no change here.** Of the 828 items in its migration notes, the 210
  that touch what mehman uses (`#derive(accessors)`, enums, bare arrays, `#define`, top-level `var`s,
  the CLI) ask for nothing, and all four compile units report 0 `duplicate fn`, layout or `undefined`
  warnings. `cyrius lint`'s new write-length rule finds nothing.

Verified the way CI runs: a copy of the tracked files, an empty `lib/`, no sibling checkout. Build,
both smokes, **123 asserts**, 3 benches, fuzz, `cyrius distlib --check`, `cyrius deps --verify` (77 of
77) and `cyrius deps --locked` all pass, and the test, smoke, surface-smoke and fuzz binaries pass on
`ubuntu:26.04`. Four deliberate breaks of the deadline code each fail the suite. Interleaved benches
against 1.1.0 show no change.

## [1.1.0] - 2026-11-06

### Changed — toolchain `6.6.20` → `6.7.9`, the 6.7 language minor

kavach stays at `3.14.0`, the release pinned to cyrius 6.7.9, so its pin and this repo's agree
again. No mehman source change, and the public API is unchanged.

- **sigil is 3.13.11 in the build as well as the lock.** The 6.7.9 stdlib snapshot ships it, so
  `lib/sigil.cyr` is byte-identical to `3.13.11:dist/sigil.cyr`. 1.0.5 recorded 3.13.11 and compiled
  3.13.10.
- **`path = "../kavach"` is a dev override now.** From cyrius 6.7.6 a default resolve builds the tag
  and prints a `hint:` naming the checkout it skipped. A plain `cyrius build` or `cyrius test` with
  the sibling at 3.14.6 left `lib/kavach.cyr` and `cyrius.lock` untouched, so the workarounds through
  1.0.5 for resolving from a tag are gone. `--local` / `CYRIUS_LOCAL=1` reads the sibling.
- **The 4095-byte `[deps]` warning is removed from `cyrius.cyml` and `state.md`.** cyrius has read
  the whole manifest since 6.6.17, so the rule was already out of date at 1.0.5.

### Checked — the 6.7.x changes a green build would not show

6.7.3 to 6.7.9 change what some compiling code computes: a lone `!` was silently dropped until
6.7.3, narrow `*T` dereferences change width at 6.7.8, and unary `-` / `~` on a constant bind
differently at 6.7.9. mehman's sources, programs and tests have no `!`, no narrow `*T`, no
dereferences, no `bool`, no `impl` and no `for`, and their only unary-looking form is `0 - 1`. None
of these changes reach mehman's own code.

Verified the way CI runs: a copy of the tracked files, an empty `lib/`, no sibling checkout. Build,
both smokes, **109 asserts**, 3 benches, fuzz, `cyrius distlib --check`, `cyrius deps --verify` (69 of
69) and `cyrius deps --locked` all pass, and the test, smoke, surface-smoke and fuzz binaries pass on
`ubuntu:26.04`. Interleaved benches against 1.0.5 show no change.

## [1.0.5] - 2026-11-06

### Changed — toolchain `6.6.10` → `6.6.20`, kavach `3.13.1` → `3.14.0`

kavach 3.14.0's own pin is cyrius 6.7.9, above this repo's 6.6.20, and that is deliberate: see the
Fixed entry. No mehman source change.

- **Resolved from the tag, not the sibling.** `path = "../kavach"` wins over `tag` below cyrius
  6.7.6, and the sibling checkout is at 3.14.6. `lib/` and `cyrius.lock` were resolved with the
  sibling out of the way. `lib/kavach.cyr` is byte-identical to `3.14.0:dist/kavach.cyr`.
- **sigil stays 3.13.10 in the build.** kavach 3.14.0 declares sigil 3.13.11, so `cyrius.lock`
  records that tag, but the 6.6.20 stdlib snapshot's `lib/sigil.cyr` wins and 3.13.11 is not built.
  What compiles is byte-identical to `3.13.10:dist/sigil.cyr`.
- **`cyrius.lock` was regenerated from nothing.** A tag bump keeps the old tag's commit row, so the
  file was deleted first. It now holds two commit rows, kavach 3.14.0 and sigil 3.13.11.
- **`lib/` goes from 73 modules to 69.** kavach's `dist/kavach.deps` shrinks from 37 leaves to 16:
  `args`, `fs`, `hashmap_fast` and `math` (with their platform variants) drop out, and `poison` and
  `tls_hostid` come in. The sandbox-off resolve is 20 modules.
- **`dist/mehman.deps` is deleted.** Since cyrius 6.6.18 `distlib` derives a sidecar only from what
  compiling the bundle needs, and this bundle needs no stdlib leaf.

Verified the way CI runs: a copy of the tracked files, an empty `lib/`, no sibling checkout. Build,
smoke, surface smoke, **109 asserts**, 3 benches, fuzz, `cyrius distlib --check` and
`cyrius deps --verify` (69 of 69) all pass. The test, smoke and fuzz binaries also pass on
`ubuntu:26.04`. Benches show no change against 1.0.4: `surface_blit_bytes` 6.2–6.5 µs across runs,
`shim_encode_input` 9 ns, `shim_encode_resize` 14–15 ns.

### Fixed — foreign guests could not run on Ubuntu 25.10 and later

Since kavach 3.12.7 a pinned exec named its program `/dev/fd/N`, and uutils' multicall binary
refuses to run under that name, so a uutils guest exited 1 with no output. `confine_capture` and
`persistent_spawn` both pin, so both mehman guest paths were affected. Ubuntu's coreutils are uutils
since 25.10 and `ubuntu-latest` is now 26.04, so this release on kavach 3.13.3 (`4b926fb`) failed
CI on 9 assertions: `/bin/echo`'s output never arrived and `/bin/cat` never echoed.

kavach 3.14.0 execs through `/proc/self/fd/N` instead. Its bundle is 3.13.3's plus that fix, a
version line and a reworded comment, and its sidecar is identical. kavach shipped the fix only
alongside its move to cyrius 6.7.9, so mehman takes the tag and stays on cyrius 6.6.20. Pinning CI
to `ubuntu-24.04`, as kavach 3.13.3 did, was not taken: it would hide a defect that is real on any
current Ubuntu host.

Measured on `ubuntu:26.04`: 3.13.3 reproduces CI's 9 failures, and 3.14.0 passes 109 of 109.
`/bin/echo hi` goes from exit 1 with no output to exit 0 with its output captured.

`/bin/true` on 26.04 is GNU (`gnutrue`), which is why its assertions passed. `/bin/false` is uutils:
under 3.13.3 it was refused and exited 1, the value the test expects, so that assertion passed
without the guest ever running.

### Checked — duplicate fns under cyrius 6.6.20's last-definition rule

From 6.6.20 every call binds a redefined fn's last definition, which can change what runs. cyrius's
6.6.3 sweep recorded 19 same-arity duplicates in this repo. At this pin the compiler reports
**0 `duplicate fn`** for `programs/smoke.cyr` and `tests/mehman.{tcyr,bcyr,fcyr}`, so nothing
changes binding. The roadmap item is closed.

## [1.0.4] - 2026-09-29

### Changed — kavach `3.12.5` → `3.13.1`, toolchain `6.6.2` → `6.6.10`

Build, both smokes and the test suite re-verified at the new pins (see the Fixed entry).

### Fixed — two `struct SpawnedProcess` layouts in the sandbox build

kavach 3.12.5's bundle declares `struct SpawnedProcess` twice with different layouts. The
compiler only warns (`lib/kavach.cyr:11411:8: struct 'SpawnedProcess' redefined with a
different layout — the FIRST definition is the one used`) and the build still reports OK, so
every field access through the second definition used the first one's offsets. kavach
de-duplicated it at 3.12.9. The pin moves to kavach **3.13.1**, which needs cyrius ≥ 6.6.6,
so the toolchain moves to the released **6.6.10**. No mehman source change.

`lib/kavach.cyr` was resolved from the TAG, not from `path = "../kavach"`: the sibling
checkout is two commits past 3.13.1, and `path` wins over `tag`. The vendored bundle is
byte-identical to kavach's `3.13.1:dist/kavach.cyr`, and `cyrius.lock` is the tag-mode lock
CI writes (`commit 472d6ca… kavach … 3.13.1`).

`dist/mehman.deps` shrinks from 22 leaves to mehman's own 6. That is cyrius 6.6.10's
`distlib`, not the kavach bump: the same toolchain writes the same 6 with the old pin.
kavach's leaves come from kavach's own sidecar.

### Fixed — `src/sandbox.cyr` named two kavach enum members by stale spellings

- `Backend.PROCESS` (twice) is now `KavachBackend.PROCESS`, and `KavachError.OK` is now
  `KavachError.KAVACH_ERR_OK`. kavach renamed `enum Backend` to `KavachBackend`, and its error
  members are `KAVACH_ERR_*`. Up to 6.6.10 the compiler ignored the qualifier of `X.NAME`, so
  both still compiled. `.OK` resolved to whichever global `OK` came last, which is
  `MehmanError.OK`. It only worked because both values are 0. cyrius 6.6.11 checks the
  qualifier and refuses both spellings (`'Backend' is not an enum`, `'OK' is not a variant of
  'KavachError'`). On 6.6.10 the fixed source builds a binary byte-identical to the old one;
  on 6.6.11 it now builds at all. The toolchain pin stays `6.6.10`.

### Added — CI fails on a struct layout redefinition

The Build step now fails when the compiler reports `redefined with a different layout`,
because the build itself exits 0 on it. Verified to fail against the 3.12.5 pin.

## [1.0.3] - 2026-09-11

### Changed

- **Toolchain `6.5.27` → `6.6.2`.** No source change; the value form needed none.
  Build, tests, and any bench/fuzz/distlib target the repo ships re-verified at the new pin.


## [1.0.2] — 2026-08-18

Toolchain + dependency refresh, one **semantics change inherited from kavach** in a value this repo
documented in seven places as being something else, and the fix for a build configuration this
project has **claimed since 2026-07-03 and never once built**.

### Changed — toolchain pin `6.5.5` → `6.5.27`, kavach `3.11.0` → `3.11.14`

Both to the current ecosystem. Build, smoke, **surface smoke** (25 checks), **109-assert** suite,
3 benches and the fuzz harness all green — `surface_blit_bytes` ~5.85 µs / 4 KiB,
`shim_encode_input` 14 ns, `shim_encode_resize` 14 ns, unchanged from v1.0.0's recorded numbers.
`[deps]` sits at byte 917 of `cyrius.cyml`, inside the 4095-byte window `_auto_deps` scans (see the
note at the end).

### Fixed — `out_exit_code` is the guest's real `WEXITSTATUS`, and had been for four kavach patches

⚠ **The value changed meaning; no mehman source change caused it.** Through v1.0.1
`mehman_sandbox_run_guest` / `mehman_sandbox_capture_guest` documented `out_exit_code` as a *coarse
exec status* — `0` = ran and output captured, `1` = exec failed — and **explicitly not** the guest's
`WEXITSTATUS`. That was accurate when written: kavach's unconfined capture path used the stdlib
`exec_capture`, which waits on the child and discards the status, and `backend_capture_finish`
hardcoded `0`.

**kavach 3.11.4** routed both the confined and unconfined paths through `confine_capture`, which
decodes the wait status. So `/bin/false` now reports **1** and `/bin/ls` on a missing path reports
**2** — the guest's own exit code, which is what a sandbox host should have been reporting all
along. A host that cannot distinguish a failed guest from a successful one is precisely the defect
kavach fixed.

⛔ **It took four patch releases to notice, and the reason is the same one that produced the 1.0.1
incident — inverted.** mehman's declared `[deps.kavach] tag` was **3.11.0**, pinned before the
change, while every local build resolves through `path = "../kavach"`, which wins. So CI compiled
the old kavach and stayed green on the old assertion, while developers compiled a kavach that had
already flipped. At 1.0.1 the path hid *corrected source* behind a *stale tag*; here it hid a
*corrected dependency* behind one. ⭐ Same root cause both times: **a `path` override does not just
pin a version, it disables the tag as a test.**

Updated everywhere the old contract was stated — [`src/sandbox.cyr`](src/sandbox.cyr) (public doc
comment + the store site), [`docs/api.md`](docs/api.md),
[`docs/development/roadmap.md`](docs/development/roadmap.md) (the M1 caveat is now marked resolved),
[`docs/development/state.md`](docs/development/state.md), and
[`tests/mehman.tcyr`](tests/mehman.tcyr), whose assertion now expects `1` and carries a note not to
"restore" the `0`. [ADR 0002](docs/adr/0002-consume-kavach-3.6.0-and-land-m1.md) gets a
**superseding note** rather than a rewrite: its constraint 2 is resolved upstream, but the decision
it recorded on 2026-07-03 stands.

**Consumer impact — low but real.** aethersafha stores the value (`FGN_EXIT`) and exposes it via
`foreign_exit_status()`, but branches only on the `MehmanError` return, so no control flow changes
there. Any consumer branching on `out_exit_code == 0` to mean "the guest ran" must switch to the
`MehmanError` return for that question.

### Changed — CI builds the dependency graph a consumer actually gets

⛔ **`cyrius lib sync --full` ran before `cyrius deps` in both workflows, and it was hiding
dependency gaps.** It was justified as "required since the toolchain stopped auto-vendoring stdlib
on bare `cyrius deps`" — not true at 6.5.27, and keeping it was worse than redundant: `--full`
copies the **entire** pinned snapshot (**102** modules) while `cyrius deps` resolves the **69** the
manifest actually reaches. CI therefore compiled against modules the manifest never asked for, so it
could stay green on a gap that breaks every consumer resolving mehman normally. Removed from
`ci.yml` and `release.yml`; `cyrius deps` alone now vendors 69 modules and everything passes. The
surviving step carries a comment saying not to reinstate it to fix a missing symbol — declare the
module instead.

`lib/` was likewise re-vendored locally from empty, dropping the same 33 leftover modules.

⭐ **It was hiding one, and the next section is it.** The gap this step had been masking was a
missing `sakshi` declaration, which is why the sandbox-off build had never compiled. CI also gained
a second job, `surface-only`, which builds that configuration — see below.

### Fixed — `--no-default-features` did not build, and never had

⛔ **A configuration this project has claimed since 2026-07-03 had never been built once.**
[ADR 0003](docs/adr/0003-feature-gate-kavach-for-standalone-surface-consumption.md) put
`[deps.kavach]` behind a default-on `sandbox` feature so consumers of mehman's surface/type contract
would not inherit the `kavach → sandhi → TLS` cascade, and its manifest comment pointed at
`programs/surface_smoke.cyr` as the sandbox-off entry point. **That file did not exist, no CI job
built the configuration, and the configuration did not compile.** Verified broken at both 6.5.5 /
kavach 3.11.0 and 6.5.27 / kavach 3.11.14 — long-standing, not a regression. Two independent faults,
either alone fatal:

1. **`sakshi` was never declared in `[deps].stdlib`.** `lib/sandhi.cyr` calls `sakshi_span_enter` /
   `sakshi_span_exit` / `sakshi_span_depth`. In the default build the active kavach dep's
   `dist/kavach.deps` sidecar supplies `sakshi` anyway; with the feature off there is no sidecar, and
   mehman's own list never had it → `refusing to emit binary with 2 reachable undefined function(s)`.
2. **`src/main.cyr` included `lib/kavach.cyr` unconditionally.** With the dep inactive that file is
   never vendored → `error: cannot open include file: lib/kavach.cyr`, even after fixing (1).

⭐ **THE ROOT CAUSE IS A HAND-COPIED DEPENDENCY LIST.** `[deps].stdlib` was the dep-free base **plus
a hand-maintained snapshot of kavach's stdlib** (31 leaves — `sandhi`, `tls`, `net`, `keccak`,
`async`, `thread_local`, …). `cyrius deps` already reads kavach's sidecar and pulls those leaves
automatically, so the copy bought nothing and was free to drift from the real list. It had. Same
shape as the `lib sync --full` removal above: **a second source of truth for a dependency graph does
not stay true, and the build that would have caught it was the one nobody ran.**

⚠ **ADR 0003 half-saw fault (1) and mis-attributed it**, recording that a mehman-side
`--no-default-features` build was "not a faithful guard" because mehman's `lib/` carried "a
pinned-snapshot `sakshi` that misses `sakshi_span_*`". The vendored `sakshi` **defines** those
symbols fine; there was no version skew. The module was simply never declared, so its `include` was
never prepended. A version-skew story is unfixable and excuses the gap; a missing manifest line is a
one-word fix. That excuse is what let the claim stand unbuilt for six weeks. ADR 0003 now carries a
correction block.

Fixed by, in order of what each unblocks:

- **`[deps].stdlib` is mehman's own needs only** — six leaves (`alloc`, `assert`, `bench`, `string`,
  `syscalls`, `vec`), down from 31. kavach's transitive set comes from `dist/kavach.deps`, which is
  generated from kavach and cannot drift from it.
- **`src/main.cyr` guards the kavach-dependent includes** with `#ifndef MEHMAN_NO_SANDBOX`
  (`lib/kavach.cyr`, `src/sandbox.cyr`, `src/guest.cyr`). The light half — `types` / `surface` /
  `shim`, the contract aethersafha imports — is unconditional.
- **`programs/surface_smoke.cyr` now exists**: sets `#define MEHMAN_NO_SANDBOX 1` and runs 25 checks
  over the light half (capability contract, spec validation, surface descriptor + blit incl. the
  zero-filled tail, and the full M3 wire). Exit 0, or 1 with a per-failure line on stderr.
- **CI gates it** — the new `surface-only` job. Separate on purpose: `cyrius deps` vendors additively
  and never prunes, so resolving sandbox-off *after* the default resolve would link against all 69
  heavy modules still sitting in `lib/` and make the guard vacuous.

⚠ **THE FEATURE HAS TWO HALVES AND THE TOOLCHAIN CANNOT JOIN THEM.** `[features]` gates dependency
*resolution* only — there is no feature→`#define` bridge (the table is read solely by the resolver's
`_dep_feature_active` gate). A sandbox-off build needs `--no-default-features` **and**
`#define MEHMAN_NO_SANDBOX 1`. The define lives in the entry file, not a CI `-D`, so
`surface_smoke.cyr` builds light however it is invoked. Building the sandbox-**on** entry point
(`programs/smoke.cyr`) with `--no-default-features` still fails, by design; the include chain in
`src/main.cyr` carries a table of which entry takes which flags.

**Verified**: sandbox-off resolves from an empty `lib/` to **18 modules** — no kavach, sigil,
sandhi, sakshi, tls, thread_local or async — builds clean and runs green. The guard bit immediately
on a *second* undeclared leaf, `vec` (`lib/bench.cyr` + `lib/fmt.cyr` call `vec_len`/`vec_get`),
which the sidecar had also been masking. Its boundary, measured rather than assumed: a kavach
reference in the light half hard-fails only on a **reachable** path; an unreachable one is a warning
the build survives, and `--strict` does not upgrade it. See
[ADR 0007](docs/adr/0007-make-the-sandbox-off-build-real.md).

### Note — a manifest hazard worth knowing about

`cyrius build` reaches the dep resolver through `_auto_deps`, which reads only the **first 4095
bytes** of `cyrius.cyml` looking for `[deps]` / `[deps.`. Push the marker past that — by adding a
comment above it — and nothing is prepended, with no diagnostic naming the manifest, while
`cyrius deps` (which reads 32767 bytes) still succeeds and fully populates `lib/`. ⚠ mehman **is
now documenting the dep list in place** — the ceiling stopped being hypothetical the moment this
release rewrote `[deps]` with its own commentary. `[deps]` moved from byte **362** to byte **917**;
all commentary sits BELOW the marker for this reason, and `cyrius.cyml` says so at the top of the
section. Filed upstream from kavach as
`docs/development/issues/2026-08-17-auto-deps-4095-byte-manifest-window.md`.

## [1.0.1] — 2026-08-02

Ships a fix that has been sitting in `src/` uncut since kavach 3.8.2, and which every consumer
resolving mehman **by tag** has been failing on.

### Fixed — the 1.0.0 tag called `backend_name`, which kavach renamed away

kavach **3.8.2** renamed `backend_name` → `os_backend_name` to end a collision with ai-hwaccel's
own `backend_name` (a *different* enum space — `backend_name(Backend.OCI)` → `"intel-npu"`). This
repo's `src/sandbox.cyr:88` was updated to follow, and then **never cut**. So the published 1.0.0
tag still calls the old name, and against any kavach ≥ 3.8.2 that symbol does not exist.

⛔ **THE VERSION FILE AGREED WITH THE TAG WHILE THE SOURCE DID NOT, which is why no drift check
caught it.** `VERSION` said 1.0.0, the consumer declared `tag = "1.0.0"`, and a survey comparing the
two reports a match. The content had moved underneath both. **A version number is only evidence
about the tag if every source change bumps it.**

⚠ **`path` masked it in every local build.** Consumers declare `path = "../mehman"` alongside the
tag and **the path wins**, so every developer compiled the corrected working tree while CI — which
has no sibling checkouts and resolves purely from git — compiled the stale tag. It surfaced as
`undefined function 'backend_name'` in the aethersafha compositor's CI, in a repo that had changed
nothing related. ⭐ The general rule: a `path` override does not just pin a version, it **disables
the tag as a test**, so the first honest build of the declared graph is the one that runs in CI.

### Fixed — this repo did not build at all

`cyrius build` failed with `undefined function 'thread_local_alloc'`. The symbol is in cyrius
6.5.5's stdlib and **not** in 6.3.40's, and the vendored `lib/` snapshot was taken at the old pin —
the stale-vendored-lib trap. kavach's `dist/` is generated against a current toolchain, so it
reasonably expects a current stdlib. Fixed by pin **6.3.40 → 6.5.5** plus `cyrius lib sync --full`.

### Changed — `[deps.kavach]` tag 3.7.0 → 3.11.0

⚠ The declared tag was **3.7.0**, which is the last kavach that still defined `backend_name` — so
this repo's own manifest disagreed with its own source, in the same direction and for the same
reason. Resolving mehman's graph from tags alone would have failed even without a consumer.

### Verified

Build green (`programs/smoke.cyr`); **109 tests pass, 0 fail**.

## [1.0.0] — 2026-07-03

**mehman 1.0** — the swallow stage is complete. A foreign-ABI app runs sandboxed
under kavach, its surface is captured for the compositor, and compositor events
are delivered to it **live**. Roadmap milestones M1–M4 are all in, and every v1.0
criterion is met (frozen + documented API, tests, benchmarks, a green downstream
consumer, complete changelog, security-audit pass).

### Added
- **M3 live event delivery** (`src/guest.cyr`): `guest_start` launches a
  **persistent live guest** (kavach 3.7.0), and `guest_send_input` /
  `guest_send_resize` shim-encode a compositor event and stream it to the guest's
  stdin; `guest_read` reads its output; `guest_evict` terminates + reaps the live
  handle. Completes M3 (delivery was deferred in 0.4.0). **Verified end-to-end**:
  an input event delivered to a running `/bin/cat` guest is read back
  byte-for-byte. See [ADR 0006](docs/adr/0006-m3-live-delivery-persistent-guest.md).
  109 asserts, all passing.
- `docs/api.md` — the **frozen public API** reference (every exported symbol,
  by module + consumption tier).
- `docs/audit/2026-07-03-audit.md` — a **security-audit pass** of the swallow-stage
  trust boundary (no high/medium findings; two documented low-severity streaming
  notes).

### Changed
- `[deps.kavach]` `3.6.1` → **`3.7.0`** — the persistent-guest execution model
  (live stdin/stdout) M3 delivery streams events over.

## [0.5.0] — 2026-07-03

Hardening toward v1.0: real benchmarks of the swallow-stage compute hot paths
(satisfying the "benchmarks captured" v1.0 criterion) and the kavach dependency
aligned to 3.6.1. No swallow-stage API change — the M1–M4 surface is stable, and
the downstream consumer (aethersafha) is green.

### Added
- `docs/benchmarks.md` + a real `tests/mehman.bcyr` — benchmarks of the
  swallow-stage compute hot paths (surface capture blit ~666 MiB/s; M3 event
  translation ~13–14 ns/event), replacing the no-op bench stub. Satisfies the
  v1.0 "benchmarks captured" criterion.

### Changed
- `[deps.kavach]` `3.6.0` → `3.6.1` (kavach's toolchain-pin maintenance release;
  the consumable `dist/kavach.cyr` is byte-identical apart from its version
  header, so this is inert — mehman's 96-assert suite is unchanged).

## [0.4.0] — 2026-07-03

Milestone **M3 protocol shim (foundation) + M4 guest lifecycle** — the swallow
stage's compositor↔guest seam. M3's event *translation* lands (a per-ABI wire;
live delivery deferred), and M4's `MehmanGuest` lifecycle (spawn / map / run /
evict) becomes mehman's real public surface, retiring the scaffold sentinel. With
this, roadmap milestones M1–M4 are all in.

### Added
- **M4 — guest lifecycle** (`src/guest.cyr`): `MehmanGuest`, the single backend
  handle the compositor drives — `guest_spawn` (spec + surface + ABI), `guest_map`,
  `guest_run` (launch under a kavach PROCESS sandbox + capture the surface),
  `guest_evict`, over a `CREATED → MAPPED → RUNNING → EVICTED` state machine (+
  `guest_spec` / `guest_surface` / `guest_state` / `guest_exit_code` accessors).
  **Acceptance met**: a guest is launched and evicted under compositor control —
  verified (`/bin/echo` spawned → run+captured → evicted; an evicted guest rejects
  further map/run). 16 new asserts (96 total).
- **M3 foundation — protocol shim** (`src/shim.cyr`): the compositor↔guest event
  vocabulary (`MehmanInputEvent` + `MehmanInputKind`, `MehmanLifecycle`,
  `MehmanAbi`) and the per-foreign-ABI **translation** — `shim_encode_input` /
  `shim_encode_resize` / `shim_encode_lifecycle` encode input (key / pointer),
  resize, and lifecycle events into the swallow-ABI byte wire, plus the
  `shim_input_key` / `shim_input_pointer_button` / `shim_input_pointer_motion`
  constructors. Dependency-free (a consumer translates events without the sandbox
  surface); grounded in aethersafha's HID-usage / window-geometry model. 22 new
  asserts (80 total).
- **Delivery deferred**: a kavach PROCESS-backend guest is one-shot (no live
  stdin), so streaming the encoded events to a running guest awaits a
  persistent-guest execution model. M3's acceptance ("a guest receives input and
  resizes correctly") lands with delivery — see
  [ADR 0005](docs/adr/0005-m3-shim-event-wire-and-deferred-delivery.md).

### Removed
- The `mehman_scaffold_ok` scaffold sentinel — `src/guest.cyr` is now the real
  public surface, so the library header no longer needs the proof-of-compile stub
  (the roadmap retires it at M4).

## [0.3.1] — 2026-07-03

### Changed
- Toolchain pin `6.3.5` → `6.3.40`, aligning mehman with the ecosystem
  (aethersafha and kavach both on 6.3.x). Build + the 58-assert suite verified
  green under 6.3.40; also clears the 6.3.5-snapshot `sakshi_span_*` version skew.

## [0.3.0] — 2026-07-03

Milestone **M2 — foreign-surface capture**. mehman runs a foreign guest under a
kavach sandbox and captures its surface into the compositor's buffer — the swallow
handoff — and its surface/type contract is now consumable standalone (kavach
feature-gated). aethersafha 0.4.0 hosts foreign apps on this seam.

### Added
- **M2 handoff** — `mehman_sandbox_capture_guest(spec, surface, out_exit_code)`
  (`src/sandbox.cyr`): runs a foreign guest under the kavach PROCESS sandbox **and
  captures its rendered surface into `surface`'s pixel buffer**, then reaps — the
  swallow stage's whole act (run a foreign binary sandboxed, capture its surface,
  hand the populated buffer to the compositor). This is the capture aethersafha
  0.4.0's `foreign.cyr` waits on to back its hosted window with guest content.
  Verified end-to-end: `/bin/echo AB` runs sandboxed and `"AB\n"` lands in the
  surface buffer.
- `surface_blit_bytes(surface, src, len)` (`src/surface.cyr`) — the dependency-free
  byte sink (copy + clamp-to-buffer + zero-fill) the capture path fills.
- **Capture model / caveat**: kavach's PROCESS backend gives the guest's stdout as
  a NUL-terminated cstr, so the swallow-stage MVP treats stdout **as** the guest's
  framebuffer (binary XRGB8888 with embedded NUL truncates at the first NUL). True
  framebuffer capture (shared-memory handoff, or kavach exposing the raw byte
  count) is a future refinement — see [ADR 0004](docs/adr/0004-m2-surface-capture-stdout-as-framebuffer.md).

### Changed
- **Feature-gate kavach** — migrated to cyrius dependency-model lever 2 (v6.3.1):
  `[deps.kavach]` is now `optional = true` behind a default-on `sandbox` feature
  (`[features] default = ["sandbox"]`, `sandbox = ["kavach"]`). mehman's own build
  and tests keep the sandbox host; a **consumer** of the surface/type contract
  (e.g. aethersafha) builds without enabling `sandbox` and gets **no kavach →
  sandhi → TLS cascade**. Verified: a clean-room consumer resolves to 21 lib files
  (no kavach/sigil/sandhi/tls/thread_local/async) and builds + runs against
  `MehmanSurface`. Removes aethersafha's documented "Bite G" blocker. See
  [ADR 0003](docs/adr/0003-feature-gate-kavach-for-standalone-surface-consumption.md).
- CI / release: run `cyrius lib sync --full` before `cyrius deps` (the gitignored
  `lib/` must be re-vendored from the pin; newer toolchains no longer auto-vendor
  stdlib on bare `cyrius deps`).

## [0.2.1] — 2026-07-03

M2 **foundation** (the dep-free surface descriptor) plus a build-hygiene change.
The full M2 milestone (buffer capture + aethersafha handoff) remains v0.3.0.

### Added
- `src/surface.cyr` — **M2 foundation**: the `MehmanSurface` foreign-surface
  descriptor (width / height / pixel format / stride / buffer handle) +
  `MehmanPixelFormat` (XRGB8888, value-aligned with bhumi's `BHUMI_FMT_XRGB8888`
  so no format remap on handoff), plus `surface_new` / `surface_is_valid` /
  `mehman_format_bpp` / `surface_size_bytes`. This is the producer-side surface
  contract aethersafha will import. **Descriptor + validation only** — the buffer
  capture (shared-memory handoff) and the aethersafha handoff are deferred (gated
  on aethersafha's "Bite G" and on a guest producing pixels, not stdout). Adds 15
  asserts (43 total).

### Changed
- Stop committing the resolved `lib/` — it is now gitignored and regenerated by
  `cyrius deps` from the toolchain pin + the tracked `cyrius.lock` (matching
  kavach/sigil/patra). Release tarballs (`git archive`) no longer ship `lib/`;
  CI and consumers run `cyrius deps`. This also trims the vendored footprint to
  mehman's actual 58-file dependency closure (was 99, incl. scaffold cruft).

## [0.2.0] — 2026-07-03

Milestone **M1 — sandboxed foreign host**. mehman now runs a foreign-ABI binary
as a guest inside a kavach sandbox and reaps it cleanly — the swallow stage's
core act. Depends on kavach 3.6.0 (now consumable as a dist bundle).

### Added
- `src/sandbox.cyr` — `mehman_sandbox_run_guest(spec, out_exit_code)`: validates
  the guest against the swallow-stage capability contract, then drives kavach's
  PROCESS-backend lifecycle (`kavach_init` → `config_new` →
  `config_backend(PROCESS)` → `sandbox_create` → `sandbox_transition(RUNNING)` →
  `sandbox_exec` → `sandbox_destroy`), mapping kavach failure signals onto the
  `MehmanError` namespace. **M1 acceptance met**: a trivial foreign binary
  (`/bin/true`, `/bin/false`) runs sandboxed and is reaped cleanly.
- `tests/mehman.tcyr` — M1 host group (spec rejection pre-init; real
  fork+exec+reap of `/bin/true`/`/bin/false`). **28 asserts total, all passing.**

### Changed
- Consume **kavach 3.6.0** via `[deps.kavach]` (git + `../kavach` path,
  `modules = ["dist/kavach.cyr"]`), source-included in `src/main.cyr`'s chain
  after `src/types.cyr`. `[deps].stdlib` expanded to kavach's full transitive
  set (required to link the bundle). See [ADR 0002](docs/adr/0002-consume-kavach-3.6.0-and-land-m1.md).

### Notes
- kavach's PROCESS backend reports a coarse exec status via `out_exit_code`
  (0 = ran + output captured, 1 = exec failed) — **not** the guest's own
  `WEXITSTATUS`. Documented in `src/sandbox.cyr`; true guest-exit propagation is
  a future kavach concern. M2 (foreign-surface capture) remains gated on
  aethersafha.
- Known-benign integration warnings from the heavy kavach bundle: `duplicate fn`
  (`syserr_*`/`err_*`, last-def-wins), a `lib/sandhi.cyr` arg-count warning on a
  credential path M1 does not exercise, and ~13 MB static scan tables.

## [0.1.0] — 2026-07-02

First release. Scaffold + the dependency-free foundation vocabulary the
swallow-stage modules build on. The M1 sandboxed foreign host is designed but
deferred to v0.2.0 (see Notes).

### Added
- Initial project scaffold (`cyrius init --lib --agent`, pin 6.3.5).
- Project identity: sovereign **compat / "swallow"-stage surface backend** for
  the AGNOS compositor (aethersafha) — hosts foreign-app surfaces as guests in a
  kavach sandbox. The legitimate successor to XWayland's *actual* job, done the
  sovereign way (run a foreign-ABI binary sandboxed, capture its surface) —
  **not** an X.Org port, **not** X11→Wayland translation. Post-MVP; `bhumi`
  (the platform backend) ships first.
- Architecture map in `src/main.cyr`: planned `sandbox` (kavach host) /
  `surface` (capture) / `shim` (per-ABI translation) / `guest` (lifecycle)
  modules.
- `src/types.cyr` — foundation vocabulary shared by every swallow-stage module,
  replacing "scaffold only" with a real (dependency-free) surface:
  - `MehmanError` enum + `mehman_err_name` / `mehman_err_print` — a single error
    namespace for all of mehman; diagnostics to stderr via the stdlib writer.
  - `MehmanCaps` bounded capability set + `caps_swallow_default` /
    `caps_is_swallow_valid` — models the swallow-stage contract (no native-
    protocol access; mediated I/O) as a checkable record, not a comment.
  - `MehmanGuestSpec` guest descriptor + `guest_spec_new` / `guest_spec_is_valid`
    — the minimal, validated input the M1 sandbox host will consume.
- `src/main.cyr` now source-includes `src/types.cyr` at the head of the module
  chain (ordered for single-pass forward-reference resolution). The
  `mehman_scaffold_ok` sentinel is retained (the roadmap removes it at M4).
- `tests/mehman.tcyr` — validation suite for the error namespace, capability
  contract (including rejection paths), and guest-spec validation (22 asserts
  total, up from 2).

### Notes
- M1 (`src/sandbox.cyr`, the kavach-sandboxed foreign host) is designed against
  kavach's `sandbox_create` / `sandbox_exec` / `sandbox_destroy` surface but is
  **deferred** to v0.2.0: kavach is not yet consumable as a Cyrius library
  dependency. See [ADR 0001](docs/adr/0001-defer-m1-until-kavach-is-consumable.md)
  and the M1 status note in [`docs/development/state.md`](docs/development/state.md).
