# joshua needs a stream of its own: the per-stream handles of the roadmap have a consumer

**Status:** 🟢 **RESOLVED in 1.2.4** (2027-01-01): `rng_stream_seed`, `rng_stream_u64`, `rng_stream_uniform` and `rng_stream_normal` ([ADR 0002](../../../adr/0002-streams-of-the-callers-own.md)). The repro exits 0. It was verified against tyche 1.2.3, cyrius 6.7.24, x86_64, where it exited 1.
**Filed:** 2027-01-01, by joshua's Rust → Cyrius port (`joshua/docs/development/joshua-port-plan.md` §7, K14). The maintainer has decided that joshua takes its random numbers from tyche.
**Severity:** Low for tyche, whose contract says all of this. joshua keeps a generator of its own until it is there.

## Summary

joshua runs simulations that can be replayed: the same seed gives the same run, to the last byte. A program can have several at once. A server plays one while a recording of another is checked, and joshua's own tests run two side by side. Other libraries in the program draw as well; agnosai depends on tyche.

tyche has one stream for the whole process. Whoever draws in between moves everybody's numbers on, and whoever seeds begins everybody's anew:

| A simulation's three draws from seed 7 | Alone | With one draw by somebody else after the first |
|---|---|---|
| first | 0x17e7bd6464a1fc0c | 0x17e7bd6464a1fc0c |
| second | 0xaeacd0bfc27e3cf4 | 0x899195771ef17d8d |
| third | 0x899195771ef17d8d | 0xaac1ce00db4e5c36 |

The roadmap waits for somebody who draws from more than one thread. joshua needs the handles on a single thread already.

## Reproduction

[`repros/2027-01-01-joshua-needs-a-stream-of-its-own.cyr`](../repros/2027-01-01-joshua-needs-a-stream-of-its-own.cyr), from the tyche root:

```sh
cyrius build docs/development/issues/repros/2027-01-01-joshua-needs-a-stream-of-its-own.cyr build/own-stream
./build/own-stream; echo "exit=$?"
# exit=1
```

## What joshua needs

It is what the roadmap describes:

- **Eight bytes of state that the caller owns**, in the struct of a simulation. They are the whole state, so that a simulation is saved and loaded with one number, as attn11 does it with `_rng_state`.
- **Seeding from a seed and the number of a stream.** joshua begins a stream of its own for a tick when a game asks for it.
- **The four functions on such a state**: seeding, a 64-bit number, one from 0 to 1, and a normal one.
- The same bits as the global functions would give from the same state, on every target.

**Names:** garjan 2.9.2 has `rng_new`, `rng_restore`, `rng_next_u32`, `rng_next_f32`, `rng_poisson`, `rng_to_json` and `rng_seed`. kiran's sound brings garjan into a game, so new names should be none of these. `rng_seed` clashes today: filed in garjan, `2027-01-01-rng-seed-is-also-tyches-name.md`.

**Not needed:** random access into a stream, or any change to the four functions that are there.

## Consumer side

joshua has PCG32 in its own `src/rng.cyr`, as its Rust version had, and drops it when this is released.
