# Architecture Decision Records

Decisions about mehman — what we chose, the context, and the consequences we accept. Use these when a future reader would reasonably ask *"why did we do it this way?"*

## Conventions

- **Filename**: `NNNN-kebab-case-title.md`, zero-padded to four digits. Never renumber.
- **One decision per ADR.** If a decision supersedes a prior one, add a new ADR and set the old one's status to `Superseded by NNNN`.
- **Status lifecycle**: `Proposed` → `Accepted` → (optionally) `Superseded` or `Deprecated`.
- Use [`template.md`](template.md) as the starting point.

## ADR vs. architecture note vs. guide

| Kind | Lives in | Answers |
|---|---|---|
| ADR | `docs/adr/` | *Why did we choose X over Y?* |
| Architecture note | `docs/architecture/` | *What non-obvious constraint is true about the code?* |
| Guide | `docs/guides/` | *How do I do X?* |

## Index

- [0001 — Land the foundation vocabulary dependency-free; defer M1 until kavach is consumable](0001-defer-m1-until-kavach-is-consumable.md) — *Accepted, 2026-07-02*
- [0002 — Consume kavach 3.6.0 as a dist bundle; land the M1 sandboxed foreign host](0002-consume-kavach-3.6.0-and-land-m1.md) — *Accepted, 2026-07-03 (resolves 0001's M1 deferral)*
- [0003 — Feature-gate kavach so mehman's surface/types are consumable standalone](0003-feature-gate-kavach-for-standalone-surface-consumption.md) — *Accepted, 2026-07-03 (one claim corrected by 0007)*
- [0004 — M2 surface capture: stdout-as-framebuffer (the swallow-stage MVP)](0004-m2-surface-capture-stdout-as-framebuffer.md) — *Accepted, 2026-07-03*
- [0005 — M3 protocol shim: a per-ABI event wire, with delivery deferred](0005-m3-shim-event-wire-and-deferred-delivery.md) — *Accepted, 2026-07-03*
- [0006 — M3 live event delivery via a kavach persistent-guest model](0006-m3-live-delivery-persistent-guest.md) — *Accepted, 2026-07-03 (resolves 0005's deferral)*
- [0007 — Make the sandbox-off build real rather than claimed](0007-make-the-sandbox-off-build-real.md) — *Accepted, 2026-08-18 (makes 0003's claimed configuration executable)*
- [0008 — Report a deadline kill as its own error](0008-report-a-deadline-kill-as-its-own-error.md) — *Accepted, 2026-11-06 (`GUEST_TIMED_OUT` replaces a misleading `OK`)*
- [0009 — Confine live guests, and survive their exit](0009-confine-live-guests-and-survive-their-exit.md) — *Accepted, 2026-11-08 (corrects 0006's unconfined spawn and its SIGPIPE follow-on)*
- [0010 — Let a host refuse to wait for a live guest](0010-let-a-host-refuse-to-wait-for-a-live-guest.md) — *Accepted, 2026-12-24 (closes 0006's non-blocking follow-on and the stall 0009 recorded)*
