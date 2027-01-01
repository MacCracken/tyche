# tyche — Public API (1.x FROZEN)

> **Frozen at v1.0.0 (2026-07-05).** A clean freeze — no behavior change from
> 0.1.1; this documents what four shipping consumers (attn11, tarka, rosnet's
> `t_randn`, anukūlana via rosnet) have exercised unchanged since extraction.
> Additions land in 1.x releases. `_`-prefixed symbols are internal (one
> documented exception below).

**⚠ STATISTICAL, NOT CRYPTOGRAPHIC** — xorshift64 is trivially predictable.
Keys/nonces/tokens/salts → sigil's CSPRNG. tyche is for reproducible-by-seed
sampling: ML init, dropout, Monte Carlo, rollout draws.

## The surface

| fn | contract |
|----|----------|
| `rng_seed(s)` | seed the process-global stream; splitmix64-finalized so small/sequential seeds decorrelate; a seed finalizing to 0 bumps to 1 (xorshift's fixed point). Same seed → same stream (the reproducibility contract; see *Stream stability* for the one correction since 1.0.0). |
| `rng_u64()` | next 64-bit value (Marsaglia xorshift64, shift triple 13/7/17) |
| `rng_uniform()` | f64 in [0,1): the top 53 bits of `rng_u64()` times 2^-53 (exact) |
| `rng_normal()` | standard normal f64 (Marsaglia polar; no sin/cos). Defined bit for bit as `v1 · sqrt((−2 · ln s) / s)` in IEEE-754 binary64, with `ln` computed by tyche's own `_rng_ln` from basic operations — the correctly rounded value on all but one of 10,000,000 draws checked (a hard case 2^-74 from a rounding midpoint) |

### Streams of the caller's own (since 1.2.4)

| fn | contract |
|----|----------|
| `rng_stream_seed(st, seed, stream)` | begin stream number `stream` of `seed`, each any i64. For one seed no two streams begin at the same state (but for the one in 2^64 that would begin at 0 and is bumped to 1), and neighbouring numbers are unrelated. Stream 0 is **not** the global stream of the same seed |
| `rng_stream_u64(st)` | `rng_u64` on the state at `st` |
| `rng_stream_uniform(st)` | `rng_uniform` on the state at `st` |
| `rng_stream_normal(st)` | `rng_normal` on the state at `st` |

`st` is the address of eight bytes that the caller owns, such as a field of a
struct or `&own` for `var own: i64[1]`:

```cyrius
var own: i64[1];
rng_stream_seed(&own, 42, 0);
var x = rng_stream_u64(&own);      # nobody else's draws or seeding change this
```

They are the whole state of the stream: who saves the one i64 goes on later with
the draws that would have come. Any i64 may be written there, and 0 steps as state
1, as below. From the same state these functions give the same bits as the four
above, so *Stream stability* holds for them as well. Where a stream begins is part
of the contract, too: [ADR 0002](adr/0002-streams-of-the-callers-own.md).

They read and write nothing but those eight bytes. So streams don't move each
other or the global one, and threads that each draw from their own get the same
numbers in every run. Two threads must not draw from one stream at once.

## Contract notes (frozen semantics)

- **One process-global stream** (`_rng_state`) behind the first four functions.
  Everybody in the process who calls them shares it. Who needs draws that nobody
  else can move, or draws from several threads, takes a stream of their own.
- **State capture exception**: checkpointing consumers read/write `_rng_state`
  directly (attn11's proven save/restore path). That one internal is
  load-bearing and freezes WITH the surface: it stays a single i64 cell, and it
  is the *whole* stream state — `rng_normal` keeps no cached second variate.
  Unseeded, it starts at `88172645463325252`, so the unseeded stream is
  deterministic too. Any i64 may be written into it. The API never produces 0,
  xorshift's fixed point. A written 0, such as a zeroed or failed checkpoint
  restore, steps as state 1 (since 1.2.2; through 1.2.1 it froze the stream at 0
  and `rng_normal` never returned).
- **Determinism is bit-exact across platforms.** Integer ops wrap mod 2^64, and
  every f64 operation in the stream is a single correctly rounded IEEE-754 op
  (add, sub, mul, div, sqrt — SSE2 on x86_64, scalar FP on aarch64, never fused).
  tyche uses **no transcendental builtin**: cyrius lowers `f64_ln`, `f64_exp` and
  friends to x87 on x86_64 but to looser software polyfills on aarch64, so their
  bits differ by target. `rng_normal`'s logarithm is tyche's own `_rng_ln`
  (internal, not API), built from the basic ops. CI runs the known-answer suite
  on x86_64 and on aarch64 under qemu; `scripts/kat_reference.py` reproduces
  every stream from the algorithms and an operation-for-operation port of
  `_rng_ln`.

## Stream stability

`rng_seed`, `rng_u64`, `rng_uniform` and `_rng_state` produce the same bits as
at 0.1.0, from every state the API can reach. The one addition is 1.2.2's rule
for a state of 0, which no seed produces, so it reaches only a 0 written into
`_rng_state`. `rng_normal` changed once, in **1.1.0**, to honour the cross-platform
contract above: through 1.0.3 it called `f64_ln`, so ~34% of aarch64 draws
differed from x86_64 in the low bits, and on x86_64 the x87 logarithm misrounded
about 1 draw in 9,250. From 1.1.0 every target produces one stream. On x86_64,
99.989% of draws are unchanged from 1.0.3, and each of the others (1–3 ulp) is a
draw where x87 had misrounded `ln(s)` — checked over 10,000,000 draws. Pin
`tag = "1.0.3"` only if an old x86_64 run must be bit-reproduced.

## Algorithms / provenance

Marsaglia (2003) xorshift64 · Steele/Lea/Flood (2014) splitmix64 finalizer ·
Marsaglia & Bray (1964) polar normal · Dekker (1971) double-double arithmetic
for `_rng_ln`. See `docs/development/sources.md`.
