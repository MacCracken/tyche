# Changelog

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

## [1.2.4] - 2027-01-01

### Added

- **Streams of the caller's own**: `rng_stream_seed(st, seed, stream)`,
  `rng_stream_u64(st)`, `rng_stream_uniform(st)` and `rng_stream_normal(st)`, on
  eight bytes at `st` that the caller owns and that are the whole state
  ([ADR 0002](docs/adr/0002-streams-of-the-callers-own.md)). Nobody else's draws
  or seeding change a stream's numbers, and threads that each have their own get
  the same numbers in every run. From the same state they give the bits of the
  global functions. joshua asked for them, to replay simulations that run side by
  side ([issue](docs/development/issues/archived/2027-01-01-joshua-needs-a-stream-of-its-own.md)).

  The four global functions and `_rng_state` are unchanged, and so are their bits:
  1,800,000 draws from 2,000 seeds are 1.2.3's on x86_64 and aarch64.
- 36 assertions, and streams in the fuzz harness, the benchmarks and
  `scripts/kat_reference.py`.

### Changed

- The roadmap no longer has per-stream handles, and says that garjan 2.9.3 gives
  up the name `rng_seed`.

## [1.2.3] - 2026-12-21

### Changed

- **Toolchain: cyrius `6.7.18` → `6.7.24`**, the last 6.7.x release. `lib/` is the full 6.7.24 snapshot and `cyrius.lock` is regenerated. No source
  change: `dist/tyche.cyr` differs only in its version line, and the suite and the fuzz harness give the same results
  on x86_64 and aarch64.

## [1.2.2] - 2026-11-04

The P(-1) hardening, optimization and repair sweep, recorded in
[`docs/audit/2026-11-04-audit.md`](docs/audit/2026-11-04-audit.md). Every state
the API can reach gives the same bits as 1.2.1. The 512-line golden dump is
byte-identical on x86_64 and aarch64, and 200,000 `rng_normal` draws match
`scripts/kat_reference.py` on both.

### Fixed

- **A zeroed `_rng_state` no longer hangs `rng_normal`.** Consumers write
  `_rng_state` directly to restore checkpoints (the documented API exception).
  A 0 there, xorshift's fixed point, froze `rng_u64` and `rng_uniform` at 0,
  and `rng_normal` looped forever: every point landed at s = 2 and was
  rejected. State 0 now steps as state 1, the bump `rng_seed` already applies.
  No seed produces 0 and no nonzero state reaches it, so only a written 0 sees
  the change. A checkpoint captured from a running stream is never 0. The
  cost is about +0.3 ns per `rng_u64`.
- **`SECURITY.md`'s threat model** said no input could hang or corrupt the
  library, and left out `_rng_state`. Corrected. `docs/api.md` now says what
  writing 0 does.

### Security

- **Release actions are pinned by commit SHA.** `actions/checkout` is at v7.0.1
  `3d3c42e5…` and `softprops/action-gh-release` at v3.0.3 `efb35369…`. Both
  are the commits their floating tags pointed at on 2026-11-04, so nothing that
  runs changes. The release job holds `contents: write`, so a moved tag could
  have changed what a release publishes.
- **Least-privilege tokens.** Both workflows default to `contents: read`, and
  only the release job gets `contents: write`. CI called from the release no
  longer inherits the write token. Every checkout sets
  `persist-credentials: false`, so the token is not in `.git/config` when the
  `curl | sh` installer runs.
- The release tag filter is `[0-9]+.[0-9]+.[0-9]+*` (the `cyrius init`
  template's), not `[0-9]*`.

### Changed

- **`rng_normal` is 4.1% faster** (345 → 331 ns, same session). Each coordinate
  comes straight from `rng_u64()` as `m·2^-52 − 1`. `rng_uniform()` is
  `m·2^-53` exactly and doubling it is exact, so the subtraction sees the same
  bits, with one call level and one multiply fewer per coordinate.
- **`rng_uniform` is `#inline`** (one `return` expression), so cyrius replays it
  at the call site: 5.74 → 4.74 ns measured with and without it on the same
  tree. The attribute has existed since cyrius 6.5.63. Older toolchains read the
  line as a comment, and the bundle compiles under 6.6.2, the consumers' oldest
  pin.
- **CI lint gate is strict.** Any warning fails, now in `tests/` as well as
  `src/`. The "exceeds 120 characters" exception is gone; it matched nothing
  since cyrius 6.6.13. A `cyrius vet src/main.cyr` step was added.
- The test, fuzz and bench files exit through `SYS_EXIT` instead of a literal
  `syscall(60, …)`, x86_64's number, which reached aarch64 only through
  cyrius's syscall translation.

### Added

- **Tests for both zero guards.** Exact vectors for the one seed that finalizes
  to 0 (`0x61C8864680B583EB`, bumped to state 1). Until now no test reached
  `rng_seed`'s bump branch, so deleting it failed nothing. Also vectors for a
  zeroed `_rng_state`, and a fuzz edge and zero-state check. The suite goes
  from 49 to **55 assertions**. Without the `rng_u64` guard the suite fails in
  under a second, because it calls `rng_normal` from state 0 only once
  `rng_u64` is shown to move.
- **`scripts/bench-history.sh`** and `bench-history.csv`, the P(-1) baseline
  tool. It runs the benchmarks as CI does and appends a median-of-three row per
  benchmark. The first two stamps are this sweep's before and after.
- **`.gitattributes`** with `lib/** -text`, byte-identical to what
  `cyrius init` writes. `cyrius.lock` records `lib/`'s exact bytes, so a CRLF
  checkout would fail `cyrius deps --verify`.

## [1.2.1] - 2026-11-04

### Changed

- **Toolchain `6.7.9` → `6.7.18`** (through 6.7.10–6.7.17), the latest cyrius
  release. `src/` is unchanged, and the stream did not move. The golden dump
  is byte-identical between 1.2.0 @ 6.7.9 and 1.2.1 @ 6.7.18, on x86_64 and
  on aarch64 (qemu), and the two targets match each other. That dump covers
  the unseeded stream, 10 edge seeds and a 1M-draw digest per entry point.
  **49 assertions** pass on both targets, the fuzz harness passes on both, and
  fmt and lint are clean. Benchmarks are within 1 ns (medians of three runs per
  toolchain in one session; see [`docs/benchmarks.md`](docs/benchmarks.md)).
  The DCE smoke binary shrinks from 23,768 to 19,168 B. tyche's own code did
  not change, so the saving comes from the stdlib and the toolchain.

  Upstream changes that reach tyche:
  - **6.7.12 / 6.7.13:** in a project that vendors the whole snapshot, as
    tyche does, a moved pin makes `cyrius deps`, `cyrius build` and
    `cyrius deps --lock` exit 1 with `cyrius.lock not re-locked` until
    `cyrius lib sync --full` runs. The bump procedure in
    [`docs/development/state.md`](docs/development/state.md) already runs it
    first. It follows that the pin, `lib/` and `cyrius.lock` must land in one
    commit, or CI's `cyrius deps` fails.
  - **6.7.17:** a statement that is only a value builtin (`f64_sqrt(x);`) no
    longer compiles. tyche has none; its bare statements all call its own
    functions.
  - **6.7.11 / 6.7.12:** new `cyrlint` warnings for array overruns and write
    lengths. None fires on `src/`.
- **Vendored `lib/` re-synced** (`cyrius lib sync --full`). It byte-matches the
  6.7.18 snapshot: the same 113 files as 6.7.9, 66 of them with new content.
  Nothing was added or removed.
- **`cyrius.lock` regenerated**: 113 files, trailer `cyrius 6.7.18`, and
  `cyrius deps --verify` is clean.
- `dist/tyche.cyr` changes only in its version line.

## [1.2.0] - 2026-11-04

Moves tyche onto the cyrius 6.7 series. No library or API change.

### Changed

- **Toolchain `6.6.20` → `6.7.9`** (through 6.7.0–6.7.8). `src/` is unchanged,
  and the stream did not move. The 1.1.1 golden dump is byte-identical between
  1.1.1 @ 6.6.20 and 1.2.0 @ 6.7.9, on x86_64 and on aarch64 (qemu), and the
  two targets match each other. That dump covers the unseeded stream, 10 edge
  seeds and a 1M-draw digest per entry point, 512 lines in all. **49
  assertions** pass on both targets, the fuzz harness passes on both, and fmt
  and lint are clean. Benchmarks are within 1 ns (medians of three runs per
  toolchain on the same host; see [`docs/benchmarks.md`](docs/benchmarks.md)).
  The DCE smoke binary stays at 23,768 B.

  Upstream changes checked against tyche's source:
  - **6.7.0–6.7.9** reserve `trait`, `const`, `true`, `false`, `do` and `dyn`,
    and make `!` an operator of its own. tyche's code uses none of them; they
    appear only in comments and strings.
  - **6.7.5** adds `>>>=`, the compound form of the arithmetic shift `>>>`.
    `>>` stays logical, which xorshift relies on, and the known-answer vectors
    pin it.
  - **6.7.9** makes unary `-` and `~` on a constant bind tighter. tyche has no
    unary `-` or `~`, and writes -1 as `0 - 1`.
- **Tests run as `cyrius test tests`.** cyrius 6.7.6 deprecated `cyrius tests`,
  which now warns, and 6.7.12 removes it. CI's Tests step, the README,
  `CONTRIBUTING.md`, the getting-started guide, `CLAUDE.md`'s Quick Start and a
  comment in `tests/tyche.tcyr` now use `cyrius test tests`. It runs the same
  suite with the same result on both targets.
- **Vendored `lib/` re-synced** (`cyrius lib sync --full`). It byte-matches the
  6.7.9 snapshot: the same 113 files as 6.6.20, 67 of them with new content.
  Nothing was added or removed.
- **`cyrius.lock` regenerated**: 113 files, trailer `cyrius 6.7.9`, and
  `cyrius deps --verify` is clean.
- `dist/tyche.cyr` changes only in its version line. tyche still ships no
  `dist/tyche.deps`.

## [1.1.1] - 2026-11-03

### Changed

- **Toolchain `6.6.6` → `6.6.20`** (through 6.6.7–6.6.19). No source change, and
  the stream did not move. A golden dump of raw bit patterns is byte-identical
  between 1.1.0 @ 6.6.6 and 1.1.1 @ 6.6.20, on x86_64 and on aarch64 (qemu),
  and the two targets match each other. The dump covers the unseeded stream; 10
  seeds (0, ±1, 2, 42, 1481, 123456789, 0xDEADBEEF and the i64 extremes), each
  with its state and 8 draws of `rng_u64` / `rng_uniform` / `rng_normal`; and
  one 1M-draw digest per entry point, 512 lines in all. **49 assertions** pass
  on both targets, the fuzz harness passes on both, and fmt and lint are clean.
  Benchmarks did not move: three runs of each toolchain on the same host give
  the same medians (see [`docs/benchmarks.md`](docs/benchmarks.md)). The DCE
  smoke binary grows from 16,360 to 23,768 B, all of it from the stdlib.

  Upstream changes that reach tyche:
  - **6.6.18:** on aarch64, a syscall with a literal number skips the
    translation chain. tyche's aarch64 binaries get different syscall code,
    and the qemu runs pass.
  - **6.6.13:** `cyrlint` measures line length in code points, not bytes. The
    NOT-A-CSPRNG banner in `src/rng.cyr` no longer warns, so CI's tolerance
    for the "exceeds 120 characters" warning now matches nothing. It is kept.
  - **6.6.13:** `f64_le`, `f64_ge` and `f64_trunc` became reserved builtins.
    tyche neither defines nor calls them.
  - **6.6.7:** fixed the aarch64 `f64_ln` / `f64_exp` accuracy that tyche
    reported upstream. Upstream still does not promise the same bits from the
    builtin on every target, so `_rng_ln` stays.
- **Vendored `lib/` re-synced** (`cyrius lib sync --full`). It byte-matches the
  6.6.20 snapshot, 113 files. New are `poison.cyr` (6.6.18's allocator seam
  for `cyrius fuzz --poison`) and `tls_hostid.cyr` (6.6.13's TLS host
  classifier). The snapshot dropped nothing, so there was nothing to prune.
- **`cyrius.lock` regenerated**: 113 files, and `cyrius deps --verify` is clean.
  At 6.6.20, `lib sync --full` writes the lock itself; a `cyrius deps --lock`
  afterwards left it unchanged.
- **`dist/tyche.deps` is removed.** From 6.6.18, `cyrius distlib` publishes a
  sidecar only for the stdlib leaves the bundle provably needs (compile-verified),
  not the producer's whole `[deps] stdlib` list. tyche's library has needed none
  since 1.1.0, so distlib now deletes the sidecar instead of writing out the ten
  test and bench leaves. This settles the 1.1.0 audit's observation that the
  sidecar over-reported. `dist/tyche.cyr` changes only in its version line.

  **Consumers:** a build that used `string`, `fmt`, `alloc`, `io`, `vec`, `str`,
  `syscalls`, `assert`, `bench` or `math` only because tyche's sidecar brought
  it in must now declare that leaf in its own `[deps] stdlib`. cyrius 6.6.18 and
  later name the leaf to add when such a build fails. All seven direct
  consumers already declare all ten, checked in their manifests on 2026-11-03,
  so none is affected.

## [1.1.0] - 2026-09-25

The audit release: a full sweep of tyche, recorded in
[`docs/audit/2026-09-25-audit.md`](docs/audit/2026-09-25-audit.md). Its one
behavior change makes `rng_normal` keep the frozen API's cross-platform promise.

### Breaking

- **`rng_normal` gives the same bits on every target, which moves 0.011% of
  x86_64 draws by 1–3 ulp.** Through 1.0.3 it called the `f64_ln` builtin, which
  cyrius lowers to x87 `fyl2x` on x86_64 but to a software polyfill on aarch64
  that is up to 213 ulp off. About a third of aarch64 normal draws differed from
  x86_64 in their low bits, against `docs/api.md`'s "bit-exact across
  platforms". `rng_normal` now uses tyche's own logarithm, `_rng_ln` (internal),
  built from basic IEEE operations in double-double arithmetic. It was the
  correctly rounded value on 9,999,999 of 10,000,000 draws checked; the other is
  a hard case 2^-74 from a rounding midpoint. The stream is identical on x86_64
  and aarch64 across 10,000,000 consecutive draws, and
  `scripts/kat_reference.py` reproduces it with an operation-for-operation port.
  - **x86_64:** 1,081 of 10,000,000 draws change: 959 by 1 ulp, 121 by 2, one
    by 3. Each is a draw where x87 misrounded `ln(s)`, checked against a
    correctly rounded reference over all 10,000,000; the other 99.989% are
    bit-identical to 1.0.3.
  - **aarch64:** now produces the x86_64 stream.
  - **Unchanged, bit for bit:** `rng_seed`, `rng_u64`, `rng_uniform`, `_rng_state`.

  **Migration:** none, unless you compare against `rng_normal` output saved from
  1.0.3 or earlier. The consumers' suites do not: the seven that call tyche give
  identical results against 1.1.0 and 1.0.1 (agnostic makes no call). To
  bit-reproduce an old x86_64 run, pin `tag = "1.0.3"`.

### Changed

- **`rng_normal` costs 347 ns per draw, up from 92 ns** (x86_64; see
  [`docs/benchmarks.md`](docs/benchmarks.md)). The portable logarithm is about
  220 double-double operations. A cheaper < 1 ulp logarithm (fdlibm's,
  which misrounds 7.3% of these inputs) would have moved roughly 3–4% of x86_64
  draws instead of 0.011%, and stream stability won. `rng_seed` / `rng_u64` / `rng_uniform` are unchanged at 6 / 4 / 7 ns.
- `rng_uniform` multiplies by 2^-53 instead of dividing by 2^53: identical bits,
  since both steps are exact. The internal helper `_f64_2p53` is removed; no
  consumer referenced it.

### Added

- **Known-answer tests.** 39 exact-bit assertions: the unseeded stream, the seed
  finalizer at 0 / ±1 / the i64 extremes, `rng_u64` / `rng_uniform` /
  `rng_normal` / `_rng_ln` vectors, a guard vector (seed 1481, draw 2) that fails
  if `f64_ln` comes back, and the `_rng_state` checkpoint contract. The suite
  goes from 10 to **49 assertions**. The vectors come from
  `scripts/kat_reference.py`, an independent reference written from the
  algorithms. Mutation-checked: restoring `f64_ln`, perturbing the shift triple
  and perturbing a splitmix constant each fail it, on both targets.
- **aarch64 CI leg.** The suite and the fuzz harness run under qemu-user on
  every push, and the job fails rather than skips when the cross-compiler or
  qemu is missing.
- **Fuzz harness** (was a stub): properties over 100,005 seeds — the state is
  never 0, no `rng_u64` output is 0, uniforms lie in [0,1), normals are finite
  with |x| ≤ 12.01, re-seeding replays — plus `_rng_ln` monotonicity and
  powers of two.
- **Benchmarks** (measured a no-op): every entry point, with results in
  [`docs/benchmarks.md`](docs/benchmarks.md).
- [`docs/audit/2026-09-25-audit.md`](docs/audit/2026-09-25-audit.md),
  [`scripts/kat_reference.py`](scripts/kat_reference.py), and the first ADR,
  [`docs/adr/0001-rng-normal-uses-its-own-portable-ln.md`](docs/adr/0001-rng-normal-uses-its-own-portable-ln.md),
  which records the alternatives and their costs.

### Fixed

- **Docs that had gone stale or were never filled in:** the README dependency
  snippet (`tag = "0.1.0"`); `SECURITY.md`'s version and "pre-1.0, not audited";
  `CONTRIBUTING.md`, which said there was no reference oracle and listed
  `f64_ln` among the builtins to use; the getting-started guide and roadmap
  (both still scaffold text); `CLAUDE.md`'s identity and goal placeholders; and
  `docs/api.md`'s determinism note, which now says how it holds, and the
  unseeded state.

### Upstream

- Filed cyrius
  `docs/development/issues/2026-09-25-tyche-aarch64-f64-ln-polyfill-specials-and-accuracy.md`:
  on aarch64, `f64_ln` / `f64_log2` return finite values for 0, ±inf, NaN and
  subnormals, and the ln / exp polyfills miss their stated accuracy (up to
  213 / 2,313 ulp). tyche no longer depends on the fix.

## [1.0.3] - 2026-09-25

### Changed

- **Toolchain `6.6.2` → `6.6.6`** (through 6.6.3–6.6.5). No source change, and
  the output did not move: a golden dump of raw `rng_u64` / `rng_uniform` /
  `rng_normal` bit patterns (10 edge seeds including 0, -1 and the i64
  extremes, plus three 1M-round digests) is bit-identical between 1.0.2 @ 6.6.2
  and 1.0.3 @ 6.6.6, on x86_64 and separately on aarch64 (qemu). **10
  assertions** pass. None of the upstream upgrade notes reach tyche: the 6.6.5
  aarch64 `SYS_UNLINKAT` renumber and the 6.6.6 Windows `O_APPEND` / `O_TRUNC`
  fix (tyche never opens or unlinks a file), or 6.6.6's new global-redeclaration
  and top-level-block-scope rules (tyche has neither shape). The shipped DCE
  smoke binary grows 15,712 → 20,456 B, all of it the stdlib's.
- **Vendored `lib/` re-synced** (`cyrius lib sync --full`) and now byte-matches
  the 6.6.6 snapshot, 111 files: adds `alloc_cx.cyr`, `boxed.cyr` and
  `hashseed.cyr`, and removes `lib/agnosys.cyr` — retired from the stdlib at
  v6.2.37, never included by tyche, and left behind because `lib sync` does not
  prune. This also completes the re-sync 1.0.2 left partial: its twelve folded
  stdlibs (sigil, patra, mabda, …) had stayed behind the 6.6.2 pin, which is
  what the `./lib/ shadows version-pinned` build warning was reporting.
- **`cyrius.lock` regenerated** (`cyrius deps --lock`): 111 files, and
  `cyrius deps --verify` is clean. It had gone stale — by 1.0.2, 35 of its 100
  hashes no longer matched `lib/` — because plain `cyrius deps` only rewrites
  the lock when it resolves a `[deps.NAME]` entry, and tyche has none.
- **CI: `actions/checkout` `v4` → `v7`, `softprops/action-gh-release` `v2` →
  `v3`.** Both are runtime moves (Node 20 → Node 24) with no input changes:
  gh-release v3 still takes `name` / `body_path` / `prerelease` / `files`, and
  checkout v7's new fork-checkout refusal applies only to `pull_request_target`
  / `workflow_run`, which tyche does not use.

## [1.0.2] - 2026-09-11

### Changed

- **Toolchain `6.5.27` → `6.6.2`.** No source change — the largest pin jump in
  this sweep so far, and it needed nothing. tyche has no `Result` / `Option` /
  `Either` surface at all, so the 6.6.0 value form cannot reach it: zero compiler
  rejections, zero fail-open sites, zero collisions. **10 assertions** pass.

  Its six `callptr` sites were each traced to their target sets; none reaches a
  pair-returning function.

## [1.0.1] - 2026-08-17

### Changed

- **Cyrius pin `6.5.10` -> `6.5.27`** (2026-08-17, ecosystem-wide ML/AI-arc realign ahead of
  the arc reopening). `cyrius lib sync --full` re-vendored the whole version-matched stdlib
  snapshot, clearing the toolchain-drift and `./lib/ shadows version-pinned` warnings.
  Suite unchanged and green at the new pin: **10/10 assertions**, identical to the pre-bump baseline.

## [1.0.0] - 2026-07-05

**v1.0 — a clean freeze.** No behavior change from 0.1.1: this cut freezes
what four shipping consumers (attn11, tarka, rosnet `t_randn`, anukūlana via
rosnet) have exercised unchanged since extraction — the multi-consumer soak
is the readiness evidence. Surface: `rng_seed` / `rng_u64` / `rng_uniform` /
`rng_normal` (+ the documented `_rng_state` checkpoint-capture exception).

### Added
- **`docs/api.md`** — the frozen 1.x surface with contract notes: one
  process-global stream (per-stream handles = the flagged SMP-arc unwind
  point, additive when it comes), bit-exact cross-platform determinism, the
  STATISTICAL-not-cryptographic boundary (crypto → sigil), and the
  `_rng_state` exception (checkpointing consumers capture it directly —
  attn11's proven path — so it freezes as a single i64 cell).

## [0.1.1]

### Changed
- Bumped Cyrius toolchain pin to `6.2.11` (`cyrius.cyml [package].cyrius`).

## [0.1.0]

### Added
- Initial project scaffold.
- Deterministic statistical PRNG (`src/rng.cyr`), extracted from attn11's tensor
  layer at its v1 freeze: `rng_seed` (splitmix64-finalized), `rng_u64`
  (xorshift64, 13/7/17), `rng_uniform` (top-53-bit → [0,1)), `rng_normal`
  (Marsaglia polar, N(0,1)).
- Statistical test suite (`tests/tyche.tcyr`): seed determinism, seed
  sensitivity, zero-fixed-point guard, uniform range + mean≈0.5, normal
  mean≈0/variance≈1 over 200k draws. 10/10 passing.
- `dist/tyche.cyr` consumable bundle via `cyrius distlib`.
- CI/release workflows (`.github/workflows/`): toolchain installed via upstream
  `install.sh` (pin from `cyrius.cyml`, the form that passes `cyrius deps`
  pin-check), `workflow_call` CI gate, fmt/lint (120-char banner tolerated),
  build+ELF+smoke, statistical tests, bench, fuzz, **distlib drift gate** (fails
  if `dist/tyche.cyr` lags `src/`), and a tag-driven release that ships the
  source tarball + version-stamped `dist/tyche.cyr` + SHA256SUMS. Modeled on
  patra/sigil.

### Boundary
- **Not a CSPRNG.** Statistical/reproducible use only — keys, nonces, tokens,
  and provable fairness must use sigil. Documented in README and the module header.
