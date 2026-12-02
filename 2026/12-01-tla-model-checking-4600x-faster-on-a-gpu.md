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

I've been looking for non-AI workloads where a single desktop GPU makes a huge difference, and TLA+ model checking stood out. Checking a distributed protocol spec means walking millions or billions of reachable states, and almost all of that work is parallel.

So I built [warpspec][1] (Apache-2.0) to see how fast a GPU could actually push it. It compiles a TLA+ spec and its `.cfg` file into a fixed-size, bit-packed `no_std` Rust state machine, then searches the state graph on an NVIDIA GPU or across every core of a CPU. Both targets run the exact same generated code and print TLC-format counterexample traces when something breaks.

My one hard rule was that speed doesn't count unless the answers match TLC. On every model both checkers finish, warpspec reports the exact same distinct states, generated states, and search depth.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/posts/warpspec-speedup-dark.svg">
  <img src="../images/posts/warpspec-speedup-light.svg" alt="warpspec is 4,600× faster than TLC on PaxosCommit RM = 3: TLC on 24 workers 4 h 40 min, tla-mc on 24 cores 1 h 31 min, warpspec on 24 CPU threads 74.9 s, warpspec on an RTX 5090 3.65 s, on a linear scale; EWD998 is 3,318× and LamportMutex 3,856× faster than TLC.">
</picture>

| Model | Distinct states | TLC (24 workers) | warpspec CPU (24 threads) | warpspec RTX 5090 |
| ----- | --------------: | ---------------: | ------------------------: | ----------------: |
| EWD998, N = 4 | 248,006,200 | 401.5 s | 5.93 s | 0.121 s |
| LamportMutex, N = 4, maxClock = 5 | 561,679,480 | 1,824 s | 16.55 s | 0.473 s |
| PaxosCommit, RM = 3 | 1,357,590,081 | 4 h 40 min | 74.9 s | 3.65 s |
| KeyValueStore `MCKVSSafetyLarge` | 594,616,815 | — | — | 3.93 s |
| EWD998, N = 4, pending ≤ 5 | 2,127,805,446 | — | — | 3.91 s |

The CPU and GPU columns are search time; TLC's are its reported totals. I didn't run TLC on the last two rows, and they don't fit in RAM on the CPU checker. Full benchmark tables and verification notes are in [docs/benchmarks.md][7].

## Table of Contents

- [Why TLC is slow](#why-tlc-is-slow)
- [Packing a spec into fixed integers](#packing-a-spec-into-fixed-integers)
- [Why the obvious GPU kernel was slow](#why-the-obvious-gpu-kernel-was-slow)
- [Sharing the model between CPU and GPU](#sharing-the-model-between-cpu-and-gpu)
- [Fitting 2 billion states in 32 GB](#fitting-2-billion-states-in-32-gb)
- [Traces, liveness, and real-world specs](#traces-liveness-and-real-world-specs)
- [Limitations](#limitations)
- [Trying it](#trying-it)

## Why TLC is slow

TLC does a straightforward breadth-first search: start from `Init`, evaluate `Next` on each state, check invariants, store a 64-bit fingerprint in a seen set, and stop when a level finds nothing new.

The graph search itself barely registers. When I profiled TLC on EWD998, 76% of the time went into computing next states and 22% into hashing and checking the seen set. The state queue was 0.4%.

The real cost is dynamic typing. TLC interprets TLA+ over arbitrary nested sets, records, functions, and sequences. That lets it check almost any spec without asking for types, but it burns a lot of CPU. Faster Rust checkers like [tla-mc][2] (which compiles TLA+ to Rust) and [everystate][10] (a zero-Java Rust interpreter) are much quicker than TLC, though both still keep dynamic value trees underneath.

On PaxosCommit with `RM = 2` on a single thread, `tla-mc` took 26.9 s, `everystate` took 25.8 s, and warpspec's generated CPU code took about 0.5 s. Under callgrind, `tla-mc` ran ~27,800 instructions per next state compared to 284 for warpspec. Most of that gap comes from walking value trees to hash them, scanning message sets linearly, and allocating copies of records.

To get past that ceiling, warpspec gives up dynamic TLA+ values and packs every state into a fixed array of `u64`s.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/posts/warpspec-bit-packing-dark.svg">
  <img src="../images/posts/warpspec-bit-packing-light.svg" alt="warpspec's bit-packed state runs 88× fewer instructions than a dynamic value tree on PaxosCommit RM = 2. tla-mc uses 27,800 instructions per state and 26.9 s, mostly hashing (31.9%), set membership (18.8%), building values (18%) and checking PCTypeOK (15.0%). warpspec uses 284 instructions per state and about 0.5 s, with the whole state in three 64-bit words: msgs fills words 0 and 1 and the start of word 2, followed by rm, aState and padding.">
</picture>

## Packing a spec into fixed integers

The compiler (`tla-gpu-gen`, reusing `tla-mc`'s parser and module loader) evaluates every constant from the `.cfg` file up front, then figures out a fixed type for each variable from `TypeOK` (or by expanding from `Init` and `Next` if there isn't one). Take PaxosCommit's type invariant:

```tla
PCTypeOK ==
  /\ rmState \in [RM -> {"working", "prepared", "committed", "aborted"}]
  /\ aState  \in [RM -> [Acceptor -> [mbal : Ballot,
                                      bal  : Ballot \cup {-1},
                                      val  : {"prepared", "aborted", "none"}]]]
  /\ msgs \in SUBSET Message
```

Once the constants are concrete, every type flattens into fixed bit fields. Finite sets become bitsets (one bit per possible member), strings and model values become enums, records and fixed-key functions flatten into individual fields, bounded sequences become a length plus fixed slots, and integers shift to zero and take only as many bits as their range needs. If an integer has no static bound, warpspec reserves a few bits and checks for overflow at runtime so nothing wraps silently.

For PaxosCommit with two resource managers, `Message` has 144 possible records. `msgs` becomes a 144-bit bitset, and the entire state packs into three 64-bit integers (24 bytes):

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

With three resource managers, it's five words (40 bytes). Adding a message to `msgs` turns into one bitwise OR, and membership is one bitwise AND. Everything constant gets folded away at compile time, leaving plain `no_std` Rust bit math over a `[u64; W]` array with zero allocations.

Even before touching a GPU, that flat layout makes a huge difference. Running the generated code on 24 CPU cores is 13× to 73× faster than `tla-mc` (74.9 s vs 5,460 s on PaxosCommit `RM = 3`) and 47× to 123× faster than `everystate` on models that fit in memory.

## Why the obvious GPU kernel was slow

Before building the compiler, I wrote GPU kernels by hand for EWD998 and LamportMutex using Rust and [cuda-oxide][3] (`NVIDIA/cuda-rust`). I wanted to make sure a GPU could stay well ahead of the exact same compiled code on 24 CPU cores.

Each GPU thread grabs one state from the current frontier, computes its next states, hashes each one, and tries to insert it into a global hash table with a 64-bit atomic compare-and-swap. If the state is new, it checks the invariants and appends it to the next frontier.

On EWD998, the GPU was 48× faster than 24 CPU threads, but that state fit in a single 61-bit integer. LamportMutex was the real test: nested FIFO channels of records, 64 bytes per state. I set a bar before going further: if the GPU couldn't beat 24 CPU cores by at least 10× on LamportMutex, I'd drop the project.

My first LamportMutex kernel put the hash, table insert, and frontier append directly inside each of the 28 action branches, which is the normal way you'd write it on a CPU. It only beat 24 CPU cores by 3.6× to 3.8×.

Profiling with Nsight Compute made the reason obvious right away: duplicating that insert path across 28 branches blew out the GPU's instruction cache. Warps were spending ~95% of their time stalled waiting to fetch instructions, with fewer than 4 of 32 threads active on average.

The fix was splitting each step in two. First, a thread figures out which actions are enabled and packs them into a bitmask. Then it loops over the set bits, builds each next state in registers, and funnels every one through a single shared emit path:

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

That jumped the hand-written LamportMutex kernel from 4.21 s down to 0.568 s (26.9× over 24 CPU cores). Later, the compiler beat my hand-written version too (0.473 s), mostly because it packed the state into 48 bytes instead of my 64.

Funny enough, the exact same split made the CPU build 3% slower. And on an NVIDIA L40S, the gap was even wider than on the 5090: PaxosCommit `RM = 3` took 40.23 s with per-action inserts versus 4.80 s with the single output path.

## Sharing the model between CPU and GPU

Writing the whole stack in Rust with [cuda-oxide][3] meant I only had to generate each model once.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/posts/warpspec-architecture-dark.svg">
  <img src="../images/posts/warpspec-architecture-light.svg" alt="warpspec pipeline: a TLA+ spec and .cfg go through tla-gpu-gen into one no_std Rust file, which drives both a multi-core CPU driver (liveness, TLC-format traces) and cuda-oxide CUDA kernels.">
</picture>

Each generated file is plain `no_std` Rust that pushes next states into a tiny `Sink` trait:

```rust
pub trait Sink {
    fn generated(&mut self);
    fn emit(&mut self, s: &State);
    fn overflow(&mut self);
}
```

The CPU driver implements `Sink` with a hash table and a `Vec`; the GPU kernel implements it with atomic compare-and-swap into VRAM. Because Rust monomorphizes `successors` for each sink, there are no virtual calls and everything inlines into one GPU kernel.

That single-model setup saved a ton of debugging time. I could track down count mismatches against TLC, run callgrind, and test hundreds of specs on CPU with normal Rust tooling. If the GPU ever disagreed with the CPU, I knew the bug was in the GPU driver, not the state machine.

I reused the same driver-only build setup I used in [speakrs][9]: `cuda-oxide` compiles the Rust kernels to PTX offline, and the host binary loads them via [cudarc][8], so running the prebuilt GPU models only needs stable Rust and an NVIDIA driver, no CUDA toolkit.

## Fitting 2 billion states in 32 GB

Because the seen-states table and frontier buffers all live in VRAM, GPU memory is the main ceiling.

By default, warpspec uses a flat table of 8-byte slots: lossless reversible hashing when a state fits under 64 bits, and 64-bit fingerprints (like TLC) when it's larger. PaxosCommit `RM = 3` (1.36 billion states) uses about 26.4 GB of the RTX 5090's 32 GB this way.

For bigger state spaces, there's a compact bucketed table that takes about 5.9 bytes per state at 90% full, expanding a BFS level first and inserting in a separate lock-free pass. That's what lets `EWD998, pending ≤ 5` (2.13 billion states, 23.8 billion generated) finish in 3.91 s on one 5090.

warpspec also supports TLC's `SYMMETRY` option by permuting symmetric IDs and hashing the smallest canonical form. That collapses equivalent states on specs like `KeyValueStore` (`MCKVSSafetyLarge`, 594.6M distinct states in 3.93 s).

## Traces, liveness, and real-world specs

To print counterexample traces without slowing down the search, neither the CPU nor GPU records parent pointers during the main run. If an invariant fails or the model deadlocks, the host replays a bounded CPU breadth-first search down to that depth with parent pointers turned on, then decodes the packed integers back into a TLC-format shortest trace. The GPU hot path never even compiles the trace code.

On the CPU, warpspec also checks temporal liveness and fairness (`WF`, `SF`, `[]`, `<>`, `~>`, `ENABLED`, and action properties). The GPU path is safety-only for now, though you can pass `--skip-liveness` to check a liveness spec's safety invariants on the GPU.

Benchmarking only specs I picked myself felt too easy, so I ran the compiler against all 191 exhaustive-search configs in [tlaplus/Examples][4] (with `CommunityModules`, `TLCExt`, and `Randomization` bundled in). warpspec compiles 152 of them and matches TLC v1.8.0 with zero wrong counts or verdicts. It refuses the other 39 at compile time with an error naming the unsupported construct.

PaxosCommit was my held-out test: I built the compiler without looking at it, then pointed it at the spec to see what broke. It shook out a few real gaps (like recursive functions inside `LET` and subtle TLC branch-counting rules), and its `RM = 3` config became the 1.36-billion-state benchmark.

## Limitations

TLC is still what you want for general TLA+: it handles the whole language, supports `VIEW`, spills to disk, and checks liveness on huge graphs. If you want a fast zero-Java drop-in checker with no compile step, [everystate][10] is great for everyday iteration, and [Apalache][5] tackles big models symbolically with an SMT solver. (There's also prior GPU model-checking work like GPUexplore 3.0 for SLCO state machines, though I haven't found another GPU checker for TLA+.)

warpspec is for when you want TLC's exact exhaustive check on a model that's too slow to run often, and your state has a fixed shape. A few practical limits to know up front:

- Everything has to fit in VRAM (or RAM on CPU), with no disk spill yet.
- GPU mode is safety-only; liveness and fairness run on CPU.
- It uses `tla-mc`'s parser instead of SANY and needs fixed types (from `TypeOK` or `Init`). Features like `VIEW`, infinite sets, runtime recursion, and stateful parameterized `INSTANCE` are refused at compile time. If warpspec isn't sure it can match TLC, it errors out instead of guessing.
- Editing a spec means recompiling Rust. Dependencies are cached after the first ~6 s build and incremental compiles take ~1.5 s on CPU, so it's still much faster than TLC on big models, though TLC or `everystate` will beat it end-to-end on tiny 1-second specs.

## Trying it

The CPU checker runs on Linux (x86_64 and arm64) and macOS (Apple silicon) with no GPU needed. You'll need a Rust toolchain (1.89+) and a C compiler since it compiles each spec to native code under the hood.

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

If you have an NVIDIA GPU (CUDA 12.8+ driver) and `cuda-oxide` installed (`cargo xtask build install-oxide`), `warpspec check` uses the GPU automatically and falls back to all CPU cores otherwise. You can also run the prebuilt benchmarks straight from a checkout (committed PTX targets RTX 50-series / `sm_120`; other architectures need a quick PTX rebuild):

```bash
git clone https://github.com/praveenperera/warpspec && cd warpspec
cargo run --release --manifest-path host/Cargo.toml -- gen-cpu-bfs --model ewd998_n3 --threads 8
cargo run --release --manifest-path host/Cargo.toml --features gpu -- gen-gpu-bfs --model ewd998_n3
```

For the full breakdown of how the compiler, traces, and PTX builds work, see [docs/architecture.md][6]. All benchmark runs, `tla-mc`/`everystate` numbers, and reproduction commands are in [docs/benchmarks.md][7].

Next up, I want to replace `tla-mc`'s parser so coverage matches SANY without needing Java, infer types automatically without requiring `TypeOK`, add a batched RAM/NVMe spill tier to push past 32 GB of VRAM, and move liveness checking onto the GPU.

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
