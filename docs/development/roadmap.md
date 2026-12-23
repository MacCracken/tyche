# tyche — Roadmap

> Open work only, in the order to do it. What shipped is in
> [`CHANGELOG.md`](../../CHANGELOG.md); the current version, source map, tests and
> toolchain are in [`state.md`](state.md).

tyche is small, frozen and well tested. Nothing is broken. Eight repos declare it
directly: agnosai, amuzesh, attn11, prajna, rosnet, tarka, tentib and vansh. The
one speed problem is the normal generator, and one name clash keeps tyche out of
programs that use dhvani.

To check a change, run `cyrius test tests`, `cyrius test tests --aarch64`, the
fuzz harness as `.github/workflows/ci.yml` runs it, `cyrius distlib` (CI fails on
a stale `dist/`), and `./scripts/bench-history.sh` before and after in one
session.

## Rules for every 1.x release

- **The four functions and `_rng_state` are frozen** ([`docs/api.md`](../api.md)).
  A 1.x release only adds.
- **The stream is frozen.** The same seed gives the same bits on every target, in
  every release. Use only the basic f64 operations named in
  [`CONTRIBUTING.md`](../../CONTRIBUTING.md), *Numeric rules*.
- **A change that keeps every bit is a patch.** A fast path that falls back to
  today's code is one, if a test proves the two agree.
- **A change that moves any draw is Breaking.** Replacing `_rng_ln` with a
  different algorithm is such a change: today's rounds about one draw in ten
  million the other way, and a replacement would disagree on hard cases. It needs
  the known-answer vectors to hold, a 10M-draw comparison with every differing
  draw accounted for, and a Breaking entry like 1.1.0's.

## Start here

### 1. A fast first phase for `_rng_ln`, with today's code as the fallback

**Today.** `rng_normal` cost 331 ns in the 1.2.2 record (92 ns at 1.0.3) and 221 ns
on a quiet machine on 2026-12-22. More than 80 % of it is `_rng_ln`: about 220 f64
operations. The heaviest user found is attn11's `--hearing`, which draws 600 steps
× 32 clips × 2,176 samples, about 42 million normals. That is about 10 s of a 59 s
run (2026-12-22).

ADR 0001 and [`docs/benchmarks.md`](../benchmarks.md) say that a different
algorithm changes the stream and that two phases do not pay. Both are true of
what was considered then: a full replacement, and a first phase good to only
0.2 ulp. Neither is true of a more accurate first phase that falls back to the
existing code.

**Approach.** Compute a fast value with a known error, and return it only when the
rounding is beyond doubt.

1. Index a 128-entry table by the top seven mantissa bits. Each entry holds a
   short reciprocal r (10 bits) and −ln r as a high and a low part. The high
   parts of −ln r and of ln 2 are multiples of 2^-42, so that k·ln 2 − ln r adds
   up exactly in the high part.
2. Split the mantissa m at its top 22 bits. Then u = m·r − 1 is exact in two
   parts.
3. Add a degree-9 series for ln(1 + u). Keep the sum as high + low.
4. Subtract and add an error margin to the low part and round both sums. If they
   are equal, return that value. If not, call today's `_rng_ln`. Call it as well
   when |k·ln 2 − ln r| is below 2^-7, where x is close to 1.

The margin covers the fast phase's error plus the old code's own (about 2^-70, by
its comment). When the test passes, no rounding boundary lies within reach of
either, so both give the same double. In every other case the old code runs. The
stream cannot change.

Put it in a function of its own that `rng_normal` calls. `_rng_ln` stays as it is:
it is the fallback, and the known-answer vectors and the fuzz harness test it by
name.

Measured 2026-12-22 on a Ryzen 7 5800H, with a margin of |ln x| · 2^-66 + 2^-68:

| Check | Result |
|---|---|
| C port, 200 million inputs from the polar method | 0 differ, 0.82 % took the slow path |
| C port, 50 million inputs over all binades | 0 differ, 0.03 % took the slow path |
| the same with the margin set to zero | 28 of 200 million differ, so the check can fail |
| Cyrius, one million `rng_normal` draws | identical |
| Cyrius, `rng_normal` | 236 → 64 ns on a quiet machine; 317–327 → 82–108 ns on a busy one |

That would save about 7 s of attn11's 59 s, by arithmetic; attn11 was not rebuilt.

**Decide while writing it.** How the 384 constants (3 KB) get there: static data,
or a module array filled on first use. The library needs no stdlib module today;
keep it so.

**First step.** Write the fast phase's error bound on paper (table, series,
dropped terms) and set the margin from it. The prototype's margin rests on a
sketch, not a proof. Then extend `scripts/kat_reference.py` to compare both paths
on its vectors. Do the long comparison in Cyrius or C: at the times above, 100
million draws through both paths take about half a minute, and Python would need
far longer.

**Done when.**

- The known-answer vectors are unchanged on x86_64 and aarch64.
- At least 100 million draws compare equal to the old code, and the same
  comparison fails when the margin is set to zero.
- `rng_normal` takes less than half of the old code's time in the same session.
- attn11's `--hearing` prints the same results and is timed before and after.
- ADR 0001 has a dated note, not a rewrite, and `docs/benchmarks.md` says why a
  two-phase evaluation pays after all.

**Sources.** LLVM's double `log` has this structure
([its notes](https://llvm.googlesource.com/llvm-project/libc/+/0056a8d841369e55ce82342d6fc415e48d25adaa/docs/math/log.rst)):
a 128-entry table, a rounding test, then an accurate phase. Its fast phase
succeeds about 99.93 % of the time for inputs from 0.5 to 2
([D150131](https://reviews.llvm.org/D150131?id=520446)).

### 2. Say in the docs what the generator is weak at

**Today.** `docs/api.md` warns that the stream is not cryptographic. It does not
say that it fails statistical tests. Vigna's study finds that this shift triple,
13/7/17, "fails systematically several tests", and that every plain xorshift64
generator fails the matrix-rank test
([1402.6246](https://ar5iv.arxiv.org/html/1402.6246)).

**Approach.** One sentence beside the `rng_u64` row in `docs/api.md`, no code. The
weakness does not matter for weight initialization, sampling or noise. It can
matter to someone who uses many raw bits of `rng_u64` in a linear way, such as
random binary matrices or hashing. The stream is frozen, so a better generator
would be a new function, not a change.

**Done when.** The page names the weakness and what it affects.

## Waiting

### `rng_seed` is also defined by garjan

**Today.** tyche cannot be linked beside dhvani. dhvani brings in garjan 2.8.0,
which defines `rng_seed(self, seed)`; tyche defines `rng_seed(s)`. A scratch build
of jalwa 1.5.2 with tyche and amuzesh added (2026-12-22) stops with:

```
error:lib/garjan.cyr:854:1: duplicate fn 'rng_seed' disagrees about arity:
this one takes 2, the one in lib/tyche.cyr takes 1
```

So a program that uses dhvani cannot use what needs tyche either: amuzesh, whose
fit calls `rng_seed(seed)`, and rosnet's `t_randn`. jalwa meets it first, because
it wants amuzesh's clustering for its album palette. An amuzesh bundle that never
calls tyche would be enough for jalwa, but the clash would remain.

**Waits for** garjan to rename its function. tyche's name is frozen and eight
repos build on it. garjan calls its own in two places (`rng_new` in
`src/rng.cyr`, and `src/modal.cyr`) and in one test; dhvani does not call it. The
rename still changes a public garjan name, so it is garjan's maintainer's
decision. jalwa or amuzesh would ask.

**Done when.** A program that declares dhvani and tyche builds with no duplicate
error, and both suites pass unchanged.

### Per-stream handles

**Today.** There is one process-wide stream, so results cannot stay reproducible
once several threads draw. `src/rng.cyr` and `docs/api.md` flag handles as the
way out.

**Waits for** a consumer that draws random numbers from more than one thread (the
SMP arc). On 2026-12-22 no consumer's source did.

**Approach.** An eight-byte state that the caller owns, and four functions that
take it. Additive: the four frozen functions stay as they are. Seed each stream
from a hash of (seed, stream number) through the splitmix64 finalizer `rng_seed`
already uses. Numbering streams 1, 2, 3 without hashing is a known mistake.

A counter-based generator (Philox, Squares) would let any worker compute any draw
directly ([overview](https://en.wikipedia.org/wiki/Counter-based_random_number_generator)).
It is a second generator to test and document, so take it only if a consumer needs
random access into a stream.

**First step when asked.** An ADR, then the four functions in `src/rng.cyr`.

**Done when.** Results do not depend on the number of threads or their order, and
the global functions give today's stream bit for bit.

## Looked at and not worth it

- **Replacing xorshift64 behind the same names.** Breaks every seeded result in
  eight repos, for no known need.
- **A ziggurat normal.** Changes the whole stream and still needs a logarithm in
  its tail (ADR 0001).
- **Keeping the second normal of each pair.** Changes the stream, and adds hidden
  state beside `_rng_state`, which checkpoints save as the whole state.
- **A cheaper logarithm good to 1 ulp** (fdlibm's). Would move 3 to 4 % of draws
  (ADR 0001).
- **A table-driven logarithm as a replacement.** About a third of the operations,
  but it would move draws on rare hard cases (`docs/benchmarks.md`). The first
  phase above uses such a table and moves none.
- **A crude first phase** (about 0.2 ulp). About 40 % of calls would fall through
  to the slow path.

## Out of scope

- **Cryptographic randomness** — sigil's domain; tyche is statistical only.
- **A shared stream across threads** — the answer is per-stream handles, not
  locking the global stream.

## Small corrections to make

- `docs/development/state.md`, *Consumers*: agnosai, amuzesh, attn11, prajna,
  rosnet, tarka and tentib declare 1.2.2, vansh declares 1.2.3, and all eight pin
  cyrius 6.7.24. The text still names seven, on 1.0.1 and 1.1.0.
- `CLAUDE.md`, *Documentation*: this file is no longer "Milestones through v1.0".
  It holds the open work.
- `.github/workflows/release.yml`: move softprops/action-gh-release from v3.0.3
  to v3.0.4, with the commit SHA in akshara's workflow, when the file is next
  touched.
