# Getting started with mehman

## Build

```sh
cyrius deps                                            # resolve sibling deps
cyrius build programs/smoke.cyr build/mehman-smoke       # compile-link smoke
cyrius distlib                                         # produce dist/mehman.cyr
cyrius test                                            # run tests/*.tcyr
```

## Layout

- `src/main.cyr` — the include chain, for the programs and tests here. The code is in the sibling `src/` files.
- `programs/smoke.cyr` — minimal smoke of the include chain. CI builds this on every push.
- `programs/bundle_smoke.cyr` — the same for `dist/mehman.cyr`: it includes the bundle and runs two guests.
- `programs/guest_exit_smoke.cyr` — a guest that exits must not end its host, on x86-64 and on aarch64.
- `programs/surface_smoke.cyr` — the sandbox-off build. See the [README](../../README.md).
- `tests/mehman.tcyr` — test cases. Use `assert_eq` / `assert` and exit with `assert_summary()`.
- `dist/mehman.cyr` — single-file bundle produced by `cyrius distlib` from `[lib] modules`. A consumer declares it with `[deps.mehman] modules = ["dist/mehman.cyr"]` and `[deps.kavach]` beside it.

## Adding a feature

1. Edit the module it belongs in. A new module goes in two lists: the include chain in `src/main.cyr`, and `[lib] modules` in `cyrius.cyml`, which is what the bundle holds.
2. Add a test case to `tests/mehman.tcyr`.
3. Run `cyrius test`.
4. `cyrius distlib` to regenerate the bundle.
5. Bump `VERSION` and add a CHANGELOG entry before tagging.

See [`../adr/template.md`](../adr/template.md) when a non-trivial design choice deserves an ADR.
