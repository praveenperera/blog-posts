---
title: "Model Checking TLA+ on a GPU: 1.36 Billion PaxosCommit States in 3.65 Seconds"
author: Praveen Perera
tags: tla+, formal-methods, model-checking, gpu, cuda, rust
description: How compiling a TLA+ spec into a flat, bit-packed no_std Rust state machine took PaxosCommit from 4 hours 40 minutes in TLC to 3.65 seconds on an RTX 5090, with TLC's exact state counts
---

I've been looking at workloads outside AI where a single desktop GPU could make a real difference, and explicit-state model checking for TLA+ stood out. I built [tla-gpu-model-checker][1] to test whether it actually works. It compiles a TLA+ spec and its TLC config into a flat, bit-packed `no_std` Rust state machine, then runs breadth-first search over it on an NVIDIA GPU or on every core of a CPU. Both run the same generated code. It's Apache-2.0 research code.

The rule I set from the start was that speed doesn't count unless the answers match TLC. For every model TLC finished, the checker reports the same number of distinct states, the same number of generated states, and the same search depth.

| Model | Distinct states | TLC (24 workers) | Generated CPU (24 threads) | RTX 5090 |
| ----- | --------------: | ---------------: | -------------------------: | -------: |
| EWD998, N = 4 | 248,006,200 | 401.5 s | 5.93 s | 0.121 s |
| LamportMutex, N = 4, maxClock = 5 | 561,679,480 | 1,824 s | 16.55 s | 0.473 s |
| PaxosCommit, RM = 3 | 1,357,590,081 | 4 h 40 min | 74.9 s | 3.65 s |
| KeyValueStore `MCKVSSafetyLarge` | 594,616,815 | not run | not run | 3.93 s |
| EWD998, N = 4, pending ≤ 5 | 2,127,805,446 | not run | not run | 3.91 s |

CPU and GPU times above are search time; TLC's are its reported totals using its default `MSBDiskFPSet` (with `OffHeapDiskFPSet`, TLC runs EWD998 N = 4 in 330.1 s). I didn't run TLC on the last two rows, and they don't fit in the CPU checker's memory on this machine; I explain where their counts come from [below](#fitting-2-billion-states-in-32-gb).

Two things surprised me while building this. First, the flat state layout does a lot of the work before a GPU is even involved: packing each state into a few `u64` words makes the generated code 13× to 73× faster than `tla-mc`'s compiled Rust checker on the same 24 CPU cores. Second, the straightforward GPU kernel was too slow (only 3.6× over 24 CPU cores on LamportMutex) until I split enabling from building and sent every successor through a single emit site, which jumped it to 26.9×. Across the 191 exhaustive-search configs in `tlaplus/Examples`, the generator currently compiles 113 with zero mismatches against TLC and refuses the other 78 at compile time.

## Table of Contents

- [What explicit-state checkers spend their time on](#what-explicit-state-checkers-spend-their-time-on)
- [Compiling the spec to flat words](#compiling-the-spec-to-flat-words)
- [The same code on the CPU](#the-same-code-on-the-cpu)
- [Why the obvious GPU kernel was slow](#why-the-obvious-gpu-kernel-was-slow)
- [Fitting 2 billion states in 32 GB](#fitting-2-billion-states-in-32-gb)
- [Testing against tlaplus/Examples](#testing-against-tlaplusexamples)
- [Limitations](#limitations)
- [Trying it](#trying-it)

## What explicit-state checkers spend their time on

At a high level, TLC runs breadth-first search. It computes the initial states, then works through the state graph one level at a time. For each state it evaluates `Next` to produce every successor, checks the invariants on each new one, and records a 64-bit fingerprint in a set of states already seen. It stops when a level produces nothing new.

The search itself is cheap. The cost is in evaluating the spec. TLC interprets TLA+ over a general value model, where any variable can hold a set of records of functions of sequences. That generality lets TLC check almost any spec you can write without asking for types. On EWD998 with N = 4, a Java Flight Recorder profile of TLC on 24 workers put 76% of samples in next-state interpretation and 22% in fingerprint hashing and the fingerprint set. The state queue was 0.4%.

[tla-mc][2] compiles TLA+ to Rust, which removes the interpreter. It is much faster than TLC: 76.7 s against 401.5 s on EWD998 N = 4, and 36.3 s against 101 s on PaxosCommit with four acceptors. It still keeps a general value model so it can accept general TLA+, and that representation sets its ceiling.

I profiled both checkers on PaxosCommit with RM = 2 (the `tlaplus/Examples` config, 1,321,761 distinct states) on one thread. tla-mc took 26.9 s and the generated code took about 0.5 s. Under callgrind, tla-mc executed 424.0 billion instructions to the generated code's 4.82 billion, about 27,800 against 284 per generated successor.

Where tla-mc's instructions went (inclusive, so the rows overlap):

| Work | Share | What it does in tla-mc | What the generated code does |
| ---- | ----: | ---------------------- | ---------------------------- |
| Fingerprinting successors (`Value::hash`) | 31.9% | Walks the whole value tree, including every record in the message set, about 5,460 instructions per call | Mixes three words |
| Set membership (`Value::contains`) | 18.8% | Linear search with structural comparison over the message set | Tests one bit |
| The `PCTypeOK` invariant | 15.0% | Walks nested functions and records | Checks packed fields |
| Building values (`func_sorted`, `set_merge`, `update`) | about 18% | Builds records, `msgs \cup {m}`, and `EXCEPT` results | Sets bits in a copy of the state |
| The state store (`encode`, `decode_states`, `intern`) | about 14% | Converts values to and from stored states | Stores the words |

Allocation is 8.3% of the total and sits mostly inside the value-building rows. There's no single bottleneck you could patch away. PaxosCommit's `msgs` variable is a set of records that grows as the protocol runs, so hashing, membership, and copying all scale with its size. A packed bitset handles each of them in a few instructions.

The generator trades away full TLA+ generality in exchange for a state that is a fixed array of words.

## Compiling the spec to flat words

The generator, `tla-gpu-gen`, takes a spec and a TLC config and writes one Rust file. It uses tla-mc's lexer, parser, and module loader, and everything after the syntax tree is new.

First, it folds the config's constants and every constant-level definition at generation time. With `RM = {r1, r2, r3}` and `Ballot = {0, 1}`, a set like PaxosCommit's `Message` becomes a finite list of records the generator can enumerate.

Next, it needs a type for each variable. It takes it from a `v \in S` conjunct of an invariant, which is how TLC users already write `TypeOK`. If there isn't one, it uses the `Init` values and widens them by what `Next` assigns until they stop growing. PaxosCommit's type invariant is:

```tla
PCTypeOK ==
  /\ rmState \in [RM -> {"working", "prepared", "committed", "aborted"}]
  /\ aState  \in [RM -> [Acceptor -> [mbal : Ballot,
                                      bal  : Ballot \cup {-1},
                                      val  : {"prepared", "aborted", "none"}]]]
  /\ msgs \in SUBSET Message
```

Each type becomes a fixed-width field:

- **Integers** become offset bit fields sized from their range in `TypeOK`, `Init`, or a `CONSTRAINT`. A side with no bound gets `--int-bits` of room (5 bits by default), and the generated code checks the value on every write. Anything that doesn't fit stops the run with `encoding overflow` rather than wrapping silently.
- **Model values and strings** from a finite set become enums.
- **Records and functions over a fixed domain** flatten into one field per key.
- **Finite sets** become bitsets over every value the set could contain.
- **Sequences** need a length bound such as `Len(s) <= k` and become a length field plus `k` packed elements.

The generator then packs those fields first-fit decreasing into an array of `u64` words. For PaxosCommit with two resource managers, `Message` has 144 members, so `msgs` is a 144-bit set and the whole state is three words. The generator writes the layout at the top of each model file:

```text
Layout, 3 words:
- word 0 bit  0: msgs (set bits 0..64): 64 bits
- word 1 bit  0: msgs (set bits 64..128): 64 bits
- word 2 bit  0: msgs (set bits 128..144): 16 bits
- word 2 bit 16: rmState[r1]: 2 bits
- word 2 bit 18: rmState[r2]: 2 bits
- word 2 bit 20: aState[r1][a1].bal: 2 bits
- word 2 bit 22: aState[r1][a1].val: 2 bits
...
- word 2 bit 49: aState[r2][a3].mbal: 1 bits
```

With three resource managers, `Message` has 215 members and the state is five words, 40 bytes. Adding a known message to `msgs` is one OR, and testing for it is one AND.

EWD998 with three nodes fits in 35 bits of one word. Its counters have no lower bound in the spec, so the generator encodes them down to -28 and checks for overflow:

```text
- word 0 bit  0: counter[0]: 5 bits
- word 0 bit  5: counter[1]: 5 bits
- word 0 bit 10: counter[2]: 5 bits
- word 0 bit 15: token.q: 5 bits
- word 0 bit 20: pending[0]: 2 bits
...
- word 0 bit 34: token.color: 1 bits
```

LamportMutex was the hardest of the benchmark states. Its `network` is a function of functions whose values are FIFO channels of `[type, clock]` records. With `BoundedNetwork` limiting each channel to three messages, each channel is a 17-bit field, and the state for N = 4 is six words, 48 bytes. When I laid it out by hand earlier, I used eight words.

Once the layout is fixed, the generator evaluates each action with the state as the only unknown. Constant parts fold away, and what remains becomes straight-line Rust over the words. Runtime integers carry an interval through arithmetic, so comparisons that the interval decides fold away too. Here is part of EWD998's `PassToken(1)` builder:

```rust
1 => 'b: {
    let v48: u64 = (s[0] >> 15) & 0x1f;
    let v49: i64 = (v48 as i64) + -22;
    let v54: u64 = (s[0] >> 5) & 0x1f;
    let v55: i64 = (v54 as i64) + -28;
    let v58: i64 = v49.wrapping_add(v55);
    // ...
    if !((v58 <= 9)) { break 'b (1 << 2) | CONSTRAINED; }
    if !((v51 >= 0) && (v51 <= 2) && (v58 >= -22)) { break 'b (1 << 2) | OVERFLOW; }
    t[0] = (t[0] & !0xf8000) | (((v58 - -22) as u64) << 15);
    // ...
}
```

The builders don't allocate, and every function is `#[inline(always)]`. Each state is a `Copy` array, `[u64; W]`. The same file compiles for the CPU driver and for the GPU kernel crate.

Matching TLC's generated-state count turned out to be trickier than matching distinct states. TLC treats `\/`, `\E`, `x' \in S`, `IF`, and `CASE` as forks, and counts a successor once for each branch that produces it. My first PaxosCommit model matched TLC's distinct count and depth but generated 16,375,079 states against TLC's 16,959,159. TLC also forks on an `\E` inside an action-level `\A`. The generator now turns a fork whose branches contain no primed variables into a guard plus a count, and emits that successor once per branch so the generated count matches TLC.

## The same code on the CPU

The CPU driver runs the same generated file on `std` threads, using the same open-addressed fingerprint table design as the GPU. On the same 24 cores, against tla-mc's compiled checker (check time only):

| Model | tla-mc compiled | Generated CPU | Ratio |
| ----- | --------------: | ------------: | ----: |
| EWD998, N = 4 | 76.7 s | 5.93 s | 13× |
| LamportMutex, N = 4, maxClock = 5 | 402.9 s | 16.55 s | 24× |
| PaxosCommit, RM = 2, 4 acceptors | 36.3 s | 0.717 s | 51× |
| PaxosCommit, RM = 3 | 5,460 s | 74.9 s | 73× |

The gap is smallest on EWD998, whose state has no sets, and largest on PaxosCommit, where `msgs` is the largest value in the state.

tla-mc agrees with TLC on distinct states and depth for all of these. Its generated-state count is lower on PaxosCommit and EWD998 because it doesn't count the extra branches TLC forks on. That's just a counting difference, and it doesn't change which states it finds.

## Why the obvious GPU kernel was slow

I wrote the first GPU kernels before the generator existed, against hand-written models of EWD998 and LamportMutex. The question was whether a GPU would stay well ahead of the same compiled code on all 24 CPU cores. The kernels are written in Rust and compiled to PTX with [cuda-oxide][3] from `NVIDIA/cuda-rust`.

Each GPU thread expands one state from the current frontier. For each successor it computes the fingerprint, inserts it into an open-addressed table with a 64-bit compare-and-swap, and if the insert added it, checks the invariants and appends the state to the next frontier.

On EWD998 at N = 4, the GPU was 48× faster than the hand-compiled CPU code on 24 threads. My hand-written N = 4 EWD998 state fit in 61 bits of a single word, though, so it could be its own key with no hashing and no wide loads. Before going further I set a kill bar for LamportMutex, with its 64-byte states and channels of records: if the GPU couldn't reach 10× the same code on 24 CPU cores, I'd stop.

The first LamportMutex kernel ran the fingerprint, insert, and append code from inside each of the 28 action instances. That's the natural way to write it for a CPU. On N = 4, maxClock = 4, the GPU version was only 3.8× faster than the CPU. Nsight Compute showed 172.75 cycles per issued instruction, of which 164.7 were warps waiting on instruction fetch. On average 3.69 threads per warp were active, and DRAM throughput was 1.65%. The kernel was bound on instruction-cache misses, with memory almost idle.

The fix was to split enabling from building. Each state first computes a bitmask of enabled actions. The thread then loops over the set bits, and a per-action builder writes the successor into a copy of the state using only register work. Every successor then goes through one emit call. This is the shape the generator writes:

```rust
pub fn successors<S: Sink>(s: &State, p: &Params, sink: &mut S) -> u32 {
    let m = enabled(s);
    let mut n = 0u32;
    let mut w = 0;
    while w < MASK_WORDS {
        let mut b = m[w];
        while b != 0 {
            let k = (w as u32) * 64 + b.trailing_zeros();
            b &= b - 1;
            let mut t = *s;
            let r = build(s, &mut t, k);
            let c = r & 3;
            if c != DISABLED {
                // one emit site; a slot whose fork TLC counts j times emits j times
                let mut j = r >> 2;
                while j > 0 {
                    j -= 1;
                    n += 1;
                    sink.generated();
                    if c == BUILT {
                        sink.emit(&t);
                    } else if c == OVERFLOW {
                        sink.overflow();
                    }
                }
            }
        }
        w += 1;
    }
    n
}
```

One wide BFS level went from 14.52 ms to 2.04 ms. On the hand-written LamportMutex model:

| Configuration | 24 CPU threads | GPU, emit per action | GPU, one emit site |
| ------------- | -------------: | -------------------: | -----------------: |
| N = 4, maxClock = 4 (37.7M states) | 0.858 s | 0.227 s (3.8×) | 0.0345 s (24.9×) |
| N = 4, maxClock = 5 (561.7M states) | 15.31 s | 4.21 s (3.6×) | 0.568 s (26.9×) |

At maxClock = 5, the single-emit kernel is 709× tla-mc's compiled checker and 3,210× TLC. On the CPU, the same change made the code 3% slower, so this is a GPU-specific shape that a compiler has to emit on purpose. The generator writes both versions, and `--inline` runs the per-action one for comparison.

In an interleaved head-to-head run, the generated LamportMutex model finished in 0.473 s against 0.572 s for my hand-written one, mostly because its 48-byte state is smaller than my 64-byte layout. The generated EWD998 model is within 4% of the hand-written one.

The gap between the two kernel shapes depends on the GPU. On PaxosCommit RM = 3, the per-action version is 22% slower on the RTX 5090 (4.45 s against 3.65 s). On an NVIDIA L40S it took 39.2 s against 4.77 s for the single-emit version.

The model file is ordinary `no_std` Rust that the host crate and the kernel crate both include. The build refuses any PTX that contains a `call`, so everything has to inline. The PTX for the RTX 50 series is committed to the repo, so building and running the GPU host only needs stable Rust and an NVIDIA driver, with no CUDA toolkit. Other GPU generations need the PTX rebuilt, which requires cuda-oxide and a CUDA toolkit.

## Fitting 2 billion states in 32 GB

The GPU checker keeps the visited set and the frontier in GPU memory, which makes VRAM the size limit.

The default visited set is an open-addressed table of 8-byte slots. States that pack into fewer than 64 bits are hashed through an invertible 64-bit mixer seeded with bit 63 set, so the fingerprint is a bijection that never collides and never maps a reachable state to `0` (the empty-slot marker). Multi-word states store a 64-bit fingerprint, as TLC does, so a hash collision could hide a state. PaxosCommit RM = 3 used a 1.8-billion-slot table (14.4 GB, 75% full at the end) and two 150-million-state frontier buffers of 40-byte states (12 GB), or 26.4 GB of the card's 32 GB.

For larger runs there is a compact table of 64-byte buckets. Part of each fingerprint selects the bucket, and the bucket stores the rest as a remainder plus 4 placement bits, 40 bits per entry at 2^28 buckets or more. At 0.9 load that is 5.93 bytes per state, or 12.6 GB for 2.13 billion states. Each BFS level is expanded first, then filtered against the set and inserted, so inserts don't need locks.

That's how the `EWD998, pending ≤ 5` row fits: 2,127,805,446 distinct states and 23.8 billion generated in 3.91 s on one RTX 5090. I didn't run TLC on that configuration. Its counts are checked against my hand-written GPU model of the same spec. The same configuration with tighter bounds, 1,566,720,292 states, matches TLC exactly, and TLC took 51 minutes 23 seconds for it.

The KeyValueStore row uses TLC's `SYMMETRY`. The generator closes the config's permutations into a group, as TLC does, and fingerprints the smallest image of each state under that group, so the distinct count is the number of orbits. `MCKVSSafetyLarge` is symmetric over three transaction IDs, so each state has six images, and the whole state fits in one word. It gave 594,616,815 distinct states, 13,385,471,536 generated, and depth 30 in 3.93 s.

`tlaplus/Examples` records a successful 7 hour 16 minute TLC run of `MCKVSSafetyLarge`, but no state counts, so its counts come from repeated GPU runs that agree, including one on a different GPU generation. The same spec matches TLC exactly on `MCKVSSafetySmall` and on `MCKVSSafetyMedium`, which uses the same symmetry over two transaction IDs.

## Testing against tlaplus/Examples

I picked the benchmarks, so they don't say much about how much TLA+ the generator actually handles. To test coverage, I ran it on every exhaustive-search config in the [tlaplus/Examples][4] manifests, 191 in total, with liveness skipped. Each generated model ran on the CPU and was compared with TLC v1.8.0:

| Outcome | Configs |
| ------- | ------: |
| Same distinct, generated, and depth as TLC | 100 |
| Stops on the invariant TLC reports violated | 9 |
| Not compared | 4 |
| **Generated** | **113** |
| Refused at generation | 78 |

Of the 100 exact matches, 53 have liveness properties, so they match for safety only. Of the four not compared, `MCKVSSafetyLarge` ran past the sweep's 600 s CPU limit and one SimplifiedFastPaxos config generated 13.6 MB of Rust that didn't compile in 40 minutes.

When a manifest's depth came from a multi-worker TLC run, I reran TLC with one worker. With several workers, TLC can record a state at a deeper level than BFS order would give it, so EWD840's manifest says depth 10 where a single-worker run says 9. The single-worker logs agreed with the generator in every case.

PaxosCommit was my held-out test. I wrote the generator without looking at it, then pointed it at the spec to see what broke. It needed a few fixes, such as recursive functions defined inside a `LET` and the `\E`-inside-`\A` forking rule described above, but nothing in the spec had to be rejected. Its RM = 3 run is the 1.36 billion state benchmark.

The sweep also caught bugs that looked fine on smaller models. One change gave `AllocatorImplementation` the right distinct count, 17,701, but 56,566 generated states at depth 25 where TLC reports 64,414 at depth 16. Transitions were being lost, and every check against the other models had passed. I backed it out and refused the model until a later fix matched TLC exactly.

I also checked the GPU path on a different architecture, an NVIDIA L40S, with PTX built for it. The 97 configs with under 1 MB of generated Rust gave the same results as the CPU: 89 against TLC's counts and 8 by the violated invariant's name. All 21 configs of the benchmark suite matched TLC with both kernel shapes, and `compute-sanitizer` memcheck was clean on all 20 runs it covers.

## Limitations

These are the limits that matter if you want to try it on your own spec:

- **Compile time and code size.** Because the generator currently unrolls quantifiers and runtime set operations into straight-line Rust, you pay a compile step whenever you edit the spec or change `.cfg` constants. For a large run like `PaxosCommit` RM = 3 (1.8 MB of generated Rust), compiling is a small fraction of TLC's 4 h 40 min runtime, so end-to-end is still much faster. On small specs (where TLC finishes in seconds) or combinatorial specs that unroll into huge Rust files, compiling can take longer than just running TLC: `SimplifiedFastPaxos/FastPaxos.cfg` generated 13.6 MB of Rust that didn't finish `rustc` in 40 minutes (or PTX compilation in 2 hours), even though TLC checks its 25,617 states in 20 seconds. Emitting tight loops over bitsets instead of unrolling large set operations would fix most of that blowup, and hasn't been built yet.
- **Safety only.** It checks invariants and `[]P` properties. Liveness, fairness, and action properties are refused unless you pass `--skip-liveness`, which skips them. `VIEW` is refused.
- **No SANY front end.** Each variable needs a type from a `TypeOK`-style invariant or from its `Init` values. Specs that tla-mc's parser can't read, such as ones using parameterized `INSTANCE`, are refused.
- **Memory.** The visited set and frontier must fit in GPU memory, or in RAM for the CPU checker. There is no spill to host memory or disk yet.
- **No counterexample traces.** A violation reports `invariant violated: <name>` or `deadlock`. When states at the same depth fail different invariants, it names the one earliest in the config, which can differ from the one TLC reaches first.
- **Fingerprint collisions.** Multi-word states use 64-bit fingerprints, as TLC does, and the checker doesn't report collision odds.

The 78 refused configs show where the generator still stops. Most are front-end or type-inference gaps rather than states that can't pack flat:

| Cause | Configs |
| ----- | ------: |
| A variable with no `TypeOK` type whose `Init` gives no usable shape (empty functions or sequences, `Nat`, `Seq(S)`, strings) | 21 |
| A config with neither `SPECIFICATION` nor `INIT`/`NEXT` | 10 |
| Modules the generator doesn't load (`TLCExt`, `Randomization`, one spec's own module) | 7 |
| Parser gaps (`\cdot`, parameterized `INSTANCE`, Bitwise `\|`, one definition form) | 7 |
| `VIEW` | 5 |
| Infinite sets in invariants or actions (`Seq(S)`, `Nat`, `Int`) | 5 |
| Runtime set operations that unroll past the code-size cap | 5 |
| Bitsets over more than 4,096 elements | 3 |
| Generation over 120 s | 2 |
| Other single constructs | 13 |

Each of these stops generation with an error naming the construct. If the generator isn't sure it can match TLC, it refuses the model instead of guessing. At run time the same rule applies: a value outside its encoding, a full fingerprint table, or a full frontier stops the run, and nothing is silently dropped.

Generating model-specific GPU code isn't new. GPUexplore 3.0 (Wijs and Osama, SPIN 2023) generates CUDA code for each model from SLCO models, which are sets of finite-state machines over variables. It writes one next-state function per state machine, stores states in a compressed tree database on the GPU, and checks deadlocks on BEEM models against Spin and LTSmin. TLA+ has sets, functions, sequences, quantifiers, `CHOOSE`, and recursion, with no process structure to split work along, and its users expect TLC's exact counts. I haven't found another GPU checker for TLA+.

TLC is still the reference. It checks liveness, prints traces, and accepts the full language, and the numbers here only matter because they match TLC. [Apalache][5] takes a different route, encoding bounded executions for an SMT solver, and some teams moved to it when TLC ran out of time on large models. This checker is for the case where you want TLC's exhaustive safety check on a model too large to run often, and the spec's state has a fixed shape.

## Trying it

The CPU checker works on any machine with Rust 1.88 or newer, no GPU needed. Each run uses about 1 GiB of RAM.

```bash
git clone https://github.com/praveenperera/tla-gpu-model-checker && cd tla-gpu-model-checker
cargo run --release --manifest-path host/Cargo.toml -- gen-cpu-bfs --model ewd998_n3 --threads 8
cargo run --release --manifest-path host/Cargo.toml -- gen-cpu-bfs --model pc_r2 --threads 8
```

Each run prints one JSON line, and TLC gives the same numbers:

| Model | `distinct` | `generated_all` | `depth` |
| ----- | ---------: | --------------: | ------: |
| `ewd998_n3` | 1,520,618 | 11,238,019 | 59 |
| `pc_r2` | 1,321,761 | 16,959,159 | 28 |

On an RTX 50-series GPU with a driver for CUDA 12.8 or newer:

```bash
cargo run --release --manifest-path host/Cargo.toml --features gpu -- gen-gpu-bfs --model ewd998_n3
```

To check your own spec, generate a model from the spec and its config, register it with the host, and run it:

```bash
REPO=/path/to/tla-gpu-model-checker
cargo run --release --manifest-path "$REPO/gen/Cargo.toml" -- Spec.tla Spec.cfg "$REPO/model/gen/my_spec.rs"
```

[docs/architecture.md][6] covers the full steps, the generator, building the PTX, and the repository layout. [docs/benchmarks.md][7] has the generated-state counts, depths, how each number was measured, and the commands to reproduce them.

[1]: https://github.com/praveenperera/tla-gpu-model-checker
[2]: https://github.com/ddalton/tla-mc
[3]: https://github.com/NVIDIA/cuda-rust
[4]: https://github.com/tlaplus/Examples
[5]: https://apalache-mc.org/
[6]: https://github.com/praveenperera/tla-gpu-model-checker/blob/master/docs/architecture.md
[7]: https://github.com/praveenperera/tla-gpu-model-checker/blob/master/docs/benchmarks.md
