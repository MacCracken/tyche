# 0002 — Streams of the caller's own

**Status**: Accepted
**Date**: 2027-01-01

## Context

tyche had one stream for the whole process. Whoever draws in between moves
everybody's numbers on, and whoever seeds begins everybody's anew. The roadmap
had handles waiting for a consumer that draws from several threads. joshua needs
them on a single thread already: it replays simulations to the last byte, runs
several of them side by side, and shares the process with other libraries that
draw.

The four functions and `_rng_state` are frozen, names and bits. So the only way
is to add. Two things had to be chosen: what a handle is, and where a stream
begins.

## Decision

A stream is **eight bytes that the caller owns**, and four functions take their
address: `rng_stream_seed(st, seed, stream)`, `rng_stream_u64(st)`,
`rng_stream_uniform(st)` and `rng_stream_normal(st)`. From the same state they
give the same bits as the global functions. tyche allocates nothing and keeps
nothing, and the eight bytes are the whole state.

A stream begins at **the output number `stream`, counted from 0, of a splitmix64
generator whose state is `rng_seed`'s finalizer applied to `seed`**:

    state = mix(mix(seed + g) + (stream + 1) · g),   g = 0x9E3779B97F4A7C15

with a result of 0 bumped to 1. Blackman and Vigna suggest outputs of a SplitMix
generator as the state of their xorshift descendants
([xoshiro256plus.c](https://prng.di.unimi.it/xoshiro256plus.c)), and `mix` is the
finalizer that tyche has already.

## Consequences

- **Positive** — Draws are reproducible whoever else draws, and however many
  threads there are. Eight threads gave the digests that the same streams give
  one after the other. A stream is saved and loaded as one number. The global
  functions and their code are untouched: 1,800,000 draws from 2,000 seeds are
  1.2.3's on x86_64 and aarch64.
- **Negative** — The polar loop is there twice, once for each kind of state. The
  suite holds both to the same bits over 2,000 rounds, and the fuzz harness for
  each of its seeds.
- **Neutral** — For one seed, `mix` is one to one, so no two of the 2^64 streams
  begin at the same state (but for the one that is bumped). All streams lie on
  the one cycle of 2^64 − 1 states, so two can run into each other: with k
  streams of L draws the chance is about k²L / 2^64. It is 1 in 18,000 for 1,000
  streams of a billion draws, and 1 in 18 for a million streams of a million.
  Streams of different seeds are no different in this.

## Alternatives considered

- **`state = mix(seed) + stream`, or the seed's state stepped a little further.**
  Numbering streams without mixing gives neighbours whose first draws are alike.
  The suite's test of neighbouring streams fails on it.
- **Stream 0 is the global stream of the same seed.** Tempting, but a program
  that uses both with one seed would draw everything twice without noticing. Who
  wants to go on from the global stream copies `_rng_state` into a state of their
  own.
- **Jumping ahead on the cycle**, 2^32 draws for each stream. It rules out that
  streams meet, as long as none is longer than that, and costs a 64 × 64 matrix
  of bits for each jump, or a table. The chance above is small enough for what
  tyche is for.
- **A counter-based generator** (Philox, Squares). Any draw could be computed
  directly. That is a second generator to test and document, and nobody has asked
  for random access.
- **A struct from `alloc`, with a constructor.** The library would need the
  stdlib for its first time, and a caller couldn't put the state where the rest
  of theirs is.
- **Global functions that call the new ones with `&_rng_state`.** One loop less,
  for a call more in code that is frozen and measured.
