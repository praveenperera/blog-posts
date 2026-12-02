---
title: "TLA+ Model Checking 4,600× Faster on a GPU: PaxosCommit in 3.65 Seconds"
author: Praveen Perera
tags: tla+, formal-methods, model-checking, gpu, cuda, rust
description: How compiling a TLA+ spec into fixed-size, bit-packed Rust took PaxosCommit from 4 hours 40 minutes in TLC to 3.65 seconds on an RTX 5090, with TLC's exact state counts
twitter:
  image: https://praveenperera.com/images/posts/warpspec-4600x-og.png
  image:width: "2400"
  image:height: "1260"
  image:alt: "warpspec is 4,600× faster than TLC on PaxosCommit RM = 3: TLC 4 h 40 min, tla-mc 1 h 31 min, warpspec CPU 74.9 s, warpspec RTX 5090 3.65 s"
  card: summary_large_image
---

I've been looking for non-AI workloads where a single desktop GPU makes a big difference, and TLA+ model checking looked like a good fit. Checking a distributed protocol spec means walking through millions or billions of reachable states, and almost all of that work can run in parallel.

So I built [warpspec][1] to find out how fast a GPU could go. It compiles a TLA+ spec and its `.cfg` file into a fixed-size, bit-packed `no_std` Rust state machine, then searches the state graph on an NVIDIA GPU or on every core of a CPU. Both run the same generated code and print TLC-format counterexample traces when a check fails. It's open source under Apache-2.0.

Speed doesn't matter if the answers are wrong, so I held it to TLC's numbers. On every model both checkers finish, warpspec reports the exact same distinct states, generated states, and search depth. Anything else is a bug.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/posts/warpspec-speedup-dark.svg">
  <img src="../images/posts/warpspec-speedup-light.svg" alt="warpspec is 4,600× faster than TLC on PaxosCommit RM = 3: TLC on 24 workers 4 h 40 min, tla-mc on 24 cores 1 h 31 min, warpspec on 24 CPU threads 74.9 s, warpspec on an RTX 5090 3.65 s, on a linear scale; EWD998 is 3,318× and LamportMutex 3,856× faster than TLC.">
</picture>

| Model | Distinct states | TLC (24 workers) | warpspec CPU (24 threads) | warpspec RTX 5090 |
| ----- | --------------: | ---------------: | ------------------------: | ----------------: |
| EWD998, N = 4 | 248,006,200 | 401.5 s (1×) | 5.93 s (68×) | 0.121 s (3,318×) |
| LamportMutex, N = 4, maxClock = 5 | 561,679,480 | 1,824 s (1×) | 16.55 s (110×) | 0.473 s (3,856×) |
| PaxosCommit, RM = 3 | 1,357,590,081 | 4 h 40 min (1×) | 74.9 s (224×) | 3.65 s (4,600×) |
| KeyValueStore `MCKVSSafetyLarge` | 594,616,815 | — | — | 3.93 s |
| EWD998, N = 4, pending ≤ 5 | 2,127,805,446 | — | — | 3.91 s |

CPU and GPU times are search time; TLC's are its reported totals. I didn't run TLC on the last two rows, and neither fits in RAM on the CPU checker. Full tables and verification notes are in [docs/benchmarks.md][7].

## Table of Contents

- [Why TLC is slow](#why-tlc-is-slow)
- [Packing each state into a few integers](#packing-each-state-into-a-few-integers)
- [The first GPU kernel was slow](#the-first-gpu-kernel-was-slow)
- [One model for CPU and GPU](#one-model-for-cpu-and-gpu)
- [Fitting 2 billion states in 32 GB](#fitting-2-billion-states-in-32-gb)
- [Testing against real specs](#testing-against-real-specs)
- [When to use something else](#when-to-use-something-else)
- [Trying it](#trying-it)
- [What's next](#whats-next)

## Why TLC is slow

TLC does a plain breadth-first search. It starts from `Init`, evaluates `Next` on each state, checks invariants, stores a 64-bit fingerprint in a seen set, and stops when a level turns up nothing new.

The search loop itself is cheap. When I profiled TLC on EWD998, 76% of the time went to computing next states and 22% to hashing and checking the seen set. The state queue was 0.4%.

Most of the cost is dynamic typing. TLC interprets TLA+ over arbitrary nested sets, records, functions, and sequences. That's why it can check almost any spec without asking you for types, but it burns a lot of CPU doing it. Rust checkers like [tla-mc][2] (which compiles TLA+ to Rust) and [everystate][10] (a zero-Java Rust interpreter) are much faster than TLC, though both still keep dynamic value trees underneath.

On single-threaded PaxosCommit (`RM = 2`), both `tla-mc` and `everystate` take around 26 seconds, while warpspec's generated CPU code finishes in half a second. Almost all of that gap is walking value trees to hash them, scanning message sets linearly, and allocating copies of records.

So warpspec drops dynamic TLA+ values and packs every state into a fixed array of `u64`s.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/posts/warpspec-bit-packing-dark.svg">
  <img src="../images/posts/warpspec-bit-packing-light.svg" alt="warpspec's bit-packed state runs 88× fewer instructions than a dynamic value tree on PaxosCommit RM = 2. tla-mc uses 27,800 instructions per state and 26.9 s, mostly hashing (31.9%), set membership (18.8%), building values (18%) and checking PCTypeOK (15.0%). warpspec uses 284 instructions per state and about 0.5 s, with the whole state in three 64-bit words: msgs fills words 0 and 1 and the start of word 2, followed by rm, aState and padding.">
</picture>

## Packing each state into a few integers

The compiler, `tla-gpu-gen`, reuses `tla-mc`'s parser and module loader. It evaluates every constant from the `.cfg` file up front, then works out a fixed type for each variable from `TypeOK` (or by expanding from `Init` and `Next` when there isn't one). Here's PaxosCommit's type invariant:

```tla
PCTypeOK ==
  /\ rmState \in [RM -> {"working", "prepared", "committed", "aborted"}]
  /\ aState  \in [RM -> [Acceptor -> [mbal : Ballot,
                                      bal  : Ballot \cup {-1},
                                      val  : {"prepared", "aborted", "none"}]]]
  /\ msgs \in SUBSET Message
```

Once the constants are filled in, everything flattens into fixed bit fields: finite sets become bitsets (one bit per possible member), strings and model values become enums, records and fixed-key functions split into individual fields, and bounded sequences turn into a length plus fixed slots. Integers shift to start at zero and take only the bits their range needs. When an integer has no static bound, warpspec reserves a few bits and checks for overflow at runtime so nothing wraps silently.

With two resource managers, PaxosCommit's `Message` has 144 possible records. `msgs` becomes a 144-bit bitset, and the whole state fits in three 64-bit integers (24 bytes):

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

With three resource managers it's five words (40 bytes). Adding a message to `msgs` is one bitwise OR, and checking membership is one bitwise AND. Everything constant gets folded away at compile time, leaving plain `no_std` Rust doing bit math on a `[u64; W]` array with no allocations.

That layout pays off before a GPU is even involved. On 24 CPU cores, the generated code is 13× to 73× faster than `tla-mc`, and 47× to 123× faster than `everystate` on models that fit in memory.

## The first GPU kernel was slow

Before writing the compiler, I hand-wrote GPU kernels for EWD998 and LamportMutex in Rust with [cuda-oxide][3]. I wanted to know whether a GPU could stay well ahead of the same compiled code running on 24 CPU cores.

Each GPU thread takes one state from the current frontier, computes its next states, hashes each one, and tries to insert it into a global hash table with a 64-bit atomic compare-and-swap. If the state is new, the thread checks the invariants and appends it to the next frontier.

EWD998 looked great at first—the GPU was 48× faster than 24 CPU threads—but its entire state fits in 61 bits, which is an easy case. LamportMutex was the harder test: nested FIFO channels of records, 64 bytes per state. Before building a full compiler, I set a bar: if the GPU couldn't beat 24 CPU cores by at least 10× on LamportMutex, I'd drop the project.

My first LamportMutex kernel put the hash, table insert, and frontier append inside each of the 28 action branches, which is how you'd normally write it on a CPU. It beat 24 CPU cores by only 3.6× to 3.8×.

Nsight Compute showed why. Copying that insert path into 28 branches blew out the GPU's instruction cache. Warps spent ~95% of their time stalled waiting on instruction fetch, and on average fewer than 4 of 32 threads were active.

I split each step in two. First a thread works out which actions are enabled and packs them into a bitmask. Then it loops over the set bits, builds each next state in registers, and sends every one through a single shared emit path:

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/posts/warpspec-gpu-kernel-dark.svg">
  <img src="../images/posts/warpspec-gpu-kernel-light.svg" alt="Restructuring the GPU kernel made LamportMutex 7.4× faster on an RTX 5090. Copying the guard, build, hash, CAS insert, invariant and append code into each of the 28 actions took 4.21 s (3.6× over 24 CPU cores), with about 95% of cycles stalled on instruction fetch. Checking enabled actions into a bitmask, then building each next state and sending it through one hash, insert and append path, took 0.568 s (26.9× over 24 CPU cores).">
</picture>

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

That dropped LamportMutex from 4.21 s down to 0.568 s (26.9× over 24 CPU cores). Later, the compiler beat my hand-written kernel too at 0.473 s, mostly because it packed the state into 48 bytes instead of my 64.

The same split made the CPU build 3% slower. On an NVIDIA L40S the gap was even wider than on the 5090, dropping PaxosCommit `RM = 3` from ~40 s down to 4.8 s.

## One model for CPU and GPU

Since the whole stack is Rust, with [cuda-oxide][3] for the kernels, I only had to generate each model once.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/posts/warpspec-architecture-dark.svg">
  <img src="../images/posts/warpspec-architecture-light.svg" alt="warpspec pipeline: a TLA+ spec and .cfg go through tla-gpu-gen into one no_std Rust file, which drives both a multi-core CPU driver (liveness, TLC-format traces) and cuda-oxide CUDA kernels.">
</picture>

Each generated file is plain `no_std` Rust that pushes next states into a small `Sink` trait:

```rust
pub trait Sink {
    fn generated(&mut self);
    fn emit(&mut self, s: &State);
    fn overflow(&mut self);
}
```

The CPU driver implements `Sink` with a hash table and a `Vec`. The GPU kernel implements it with atomic compare-and-swap into VRAM. Rust monomorphizes `successors` for each sink, so there are no virtual calls and everything inlines into one GPU kernel.

Having one model saved me a lot of debugging. I could chase count mismatches against TLC, run callgrind, and test hundreds of specs on the CPU with normal Rust tooling. When the GPU disagreed with the CPU, I knew the bug was in the GPU driver and not the state machine.

The build setup is the same driver-only one I used in [speakrs][9]. `cuda-oxide` compiles the Rust kernels to PTX offline, and the host binary loads them with [cudarc][8]. Running the prebuilt GPU models only needs stable Rust and an NVIDIA driver, not the CUDA toolkit.

Splitting CPU and GPU work also made counterexample traces straightforward. Recording parent pointers during the main search would slow everything down, so neither driver does it. Only when an invariant fails or the model deadlocks does the host replay a bounded CPU search to that depth with parent pointers on, then decode the packed integers back into a TLC-format shortest trace. The GPU build never even compiles the trace code.

The CPU driver also handles temporal liveness and fairness (`WF`, `SF`, `[]`, `<>`, `~>`, `ENABLED`, and action properties). GPU mode is safety-only for now, though `--skip-liveness` lets you run a liveness spec's safety invariants on the GPU.

## Fitting 2 billion states in 32 GB

The seen-states table and the frontier buffers all live in VRAM, so GPU memory is the main limit.

By default warpspec uses a flat table of 8-byte slots. States under 64 bits get a lossless reversible hash, and larger ones get a 64-bit fingerprint, like TLC. PaxosCommit `RM = 3` uses about 26.4 GB of the RTX 5090's 32 GB this way.

For bigger state spaces there's a compact bucketed table that takes about 5.9 bytes per state at 90% full. It expands a BFS level first, then inserts in a separate lock-free pass, which is how `EWD998, pending ≤ 5` fits over 2.1 billion states on one 5090.

warpspec also supports TLC's `SYMMETRY` option. It permutes symmetric IDs and hashes the smallest canonical form, which collapses equivalent states on specs like `KeyValueStore`.

## Testing against real specs

Benchmarks on specs I picked myself didn't prove much, so I ran the compiler against all 191 exhaustive-search configs in [tlaplus/Examples][4], with `CommunityModules`, `TLCExt`, and `Randomization` bundled in. warpspec compiles 152 of them and matches TLC with zero wrong counts or verdicts. It refuses the other 39 at compile time with an error naming the unsupported construct.

I kept PaxosCommit out on purpose. I built the compiler without looking at it, then pointed it at the spec to see what broke. It turned up a few real gaps, like recursive functions inside `LET` and some subtle TLC branch-counting rules, and its `RM = 3` config became the 1.36-billion-state benchmark.

## When to use something else

For general TLA+, use TLC. It handles the whole language, supports `VIEW`, spills to disk, and checks liveness on huge graphs. If you want a fast zero-Java drop-in checker with no compile step, [everystate][10] is great for everyday iteration. [Apalache][5] checks big models symbolically with an SMT solver.

warpspec is for when you want TLC's exact exhaustive check on a model that's too slow to run often, and your state has a fixed shape. (GPUexplore 3.0 does model-specific CUDA generation for SLCO state machines, though I haven't found another GPU checker for TLA+.)

A few practical limits to know up front:

- Everything has to fit in VRAM, or RAM on the CPU. There's no disk spill yet.
- It uses `tla-mc`'s parser instead of SANY and needs fixed types, from `TypeOK` or `Init`. `VIEW`, infinite sets, runtime recursion, and stateful parameterized `INSTANCE` are refused at compile time. If warpspec isn't sure it can match TLC, it errors out instead of guessing.
- Editing a spec means recompiling Rust. After the first ~6 s build caches dependencies, edits compile in ~1.5 s on CPU—still way faster than TLC on big models, though TLC or `everystate` will beat it on tiny 1-second specs.

## Trying it

The CPU checker runs on Linux (x86_64 and arm64) and macOS (Apple silicon), no GPU needed. You'll need a Rust toolchain (1.89+) and a C compiler, since it compiles each spec to native code.

```bash
npx warpspec check Spec.tla
# or install globally:
npm install -g warpspec
# or standalone installer (~/.local/bin):
curl -LSfs https://github.com/praveenperera/warpspec/releases/latest/download/install.sh | sh
```

`warpspec check` finds the `.cfg` file next to your spec, compiles and caches the runner in `~/.cache/warpspec`, and prints TLC-style output (or `--json` for scripts):

```bash
warpspec check specs/lamport_mutex/MCLamportMutex.tla
```

```text
Model checking completed. No error has been found.
2729079 states generated, 724274 distinct states found, 0 states left on queue.
The depth of the complete state graph search is 61.
```

If you have an NVIDIA GPU (CUDA 12.8+ driver) and `cuda-oxide` installed (`cargo xtask build install-oxide`), `warpspec check` uses the GPU automatically. Otherwise it falls back to all CPU cores. You can also run the prebuilt benchmarks from a checkout. The committed PTX targets RTX 50-series (`sm_120`), and other architectures need a quick PTX rebuild:

```bash
git clone https://github.com/praveenperera/warpspec && cd warpspec
cargo run --release --manifest-path host/Cargo.toml -- gen-cpu-bfs --model ewd998_n3 --threads 8
cargo run --release --manifest-path host/Cargo.toml --features gpu -- gen-gpu-bfs --model ewd998_n3
```

[docs/architecture.md][6] covers the compiler, traces, and PTX builds, and [docs/benchmarks.md][7] has all the benchmark runs and reproduction commands.

## What's next

Most of the limitations above are on my list:

- Replace `tla-mc`'s parser, either with SANY or with a Rust parser tested against SANY for full parity, so warpspec stays zero-Java by default.
- Infer variable types and integer bounds automatically so specs don't need a `TypeOK` invariant, and support `VIEW` and stateful parameterized `INSTANCE` (modules with variables).
- Check models that don't fit in 32 GB of VRAM. Random writes over PCIe are far too slow for a hash table, so getting to 5 or 10 billion states on one workstation GPU needs a batched spill tier to host RAM and NVMe.
- Move fairness and temporal liveness checking onto the GPU, so big models don't have to fall back to safety-only there.
- Add a remote backend that sends GPU checks to a hosted GPU runner, so you can run billion-state checks from a laptop without an NVIDIA card.
- Plug warpspec into FuzzTLA as a third independent checker alongside TLC and Apalache.

[1]: https://github.com/praveenperera/warpspec
[2]: https://github.com/ddalton/tla-mc
[3]: https://github.com/NVIDIA/cuda-rust
[4]: https://github.com/tlaplus/Examples
[5]: https://apalache-mc.org/
[6]: https://github.com/praveenperera/warpspec/blob/master/docs/architecture.md
[7]: https://github.com/praveenperera/warpspec/blob/master/docs/benchmarks.md
[8]: https://github.com/chelsea0x3b/cudarc
[9]: https://praveenperera.com/blog/writing-gpu-kernels-in-rust-speakrs-60x-faster-than-pyannote/#the-driver-only-build
[10]: https://github.com/mattzcarey/everystate
