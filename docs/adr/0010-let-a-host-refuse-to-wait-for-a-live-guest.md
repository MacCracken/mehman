# 0010 — Let a host refuse to wait for a live guest

**Status**: Accepted
**Date**: 2026-12-24

## Context

A live guest decides when it reads its stdin and when it writes its stdout. Both ends the host holds were blocking, so a
guest that stopped doing either held the host in the call. Measured at v1.1.2 with a guest running `/bin/sleep 3`: 21,840
key events went into its pipe, and the next send returned 2.9 s later, when the guest exited. `guest_read` waits the same
way for a guest that says nothing. A compositor calls both from its frame loop, and the guest is foreign and untrusted.

[ADR 0006](0006-m3-live-delivery-persistent-guest.md) listed a non-blocking read as a follow-on, and
[ADR 0009](0009-confine-live-guests-and-survive-their-exit.md) recorded the send. The roadmap had both waiting on kavach.
They did not have to: kavach's `PersistentGuest_stdin_fd` and `PersistentGuest_stdout_fd` name the host's ends, and the
stdlib has `fd_set_nonblocking`.

The API is frozen at v1.0: additive changes only within 1.x.

## Decision

**`guest_set_nonblocking(g)`**, called after `guest_start`, sets `O_NONBLOCK` on both of the host's ends for the life of that
guest, or on neither: where one end refuses, the other gets its flags back and the call returns `EXEC_FAILED`. From then on:

- `guest_send_input` and `guest_send_resize` return the new `MehmanError.GUEST_BUSY` (8, appended) when the guest's stdin
  has no room. Nothing was delivered: a wire event is at most 5 bytes, and a pipe takes a write that small whole or not at
  all.
- `guest_read` returns -EAGAIN (-11) when the guest has written nothing new. The end of its output is still 0.

A guest that is never given the call behaves as before. What to do with an event that comes back `GUEST_BUSY`, keep it, drop
it or evict the guest, is the compositor's to decide.

## Consequences

- **Positive** — in a frame loop that makes the call, a guest that stops reading or writing no longer makes a send or a
  read wait.
- **Negative** — a hostile guest can still delay a call. `O_NONBLOCK` ends only the wait for room or for data. The kernel
  also takes the pipe's lock for each read and write, and a guest keeps that lock while its own read of the pipe faults on
  memory it has made slow. Measured on Linux 7.3.9 with a guest that reads its stdin into a 1 GiB mapping while its second
  thread fills that mapping and punches it out again: of about 7,700 sends in 10 s the longest took 231 to 244 ms in four
  runs, six or seven took over 16 ms, and every one returned `OK`. With 3 GiB the longest took 682 and 698 ms in two runs.
  The same 1 GiB guest without the punching: 2.9 ms at most in four runs. A guest that reads its own output pipe that way
  held `guest_read` for 223 and 240 ms in two.
- **Negative** — it is opt-in, so a host that does not know of it can still be held. Making it the default would have made
  `guest_read` answer -11 where callers wait for output, and dropped events where a send used to wait.
- **Neutral** — nothing changes on agnos, where no host is held because there is no live guest: kavach 3.14.10 starts none,
  so `guest_start` returns `SANDBOX_CREATE_FAILED` and this call `EXEC_FAILED`. Once kavach does, this needs an agnos arm. A
  descriptor there has no status flags to set; the kernel takes the wish not to wait with each read and write.
- **Neutral** — there is no call to go back to waiting. `guest_evict` is unchanged. It closes the guest's stdin,
  kills it and waits until the kernel has taken it down, not for it to read or write. That took up to 0.33 s for the 1 GiB
  guests above and 0.89 s for one of 3 GiB.

## Alternatives considered

- **Ask first** (`guest_can_send`, `guest_can_read`, over the stdlib's `fd_wait_ready`). Smaller, and wrong against a hostile
  guest: it can open its own stdin for writing and fill it between the question and the write. Measured: a guest running
  `cp /dev/zero /proc/self/fd/0` had a full stdin with the host having sent nothing. `O_NONBLOCK` belongs to the host's end
  of the pipe, which the guest does not hold, and the write itself finds the pipe full: with it, every send to that guest
  returned `GUEST_BUSY` once the guest had filled its stdin.
- **A deadline on each send.** Any wait at all is a guest's to spend, once per event.
- **`GUEST_BUSY` by default.** See the third consequence.
- **Wait for kavach's `persistent_send` to grow a non-blocking form.** Its descriptors are the same ones, and the choice to
  wait or not is the host's.
