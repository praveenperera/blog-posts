---
title: "Does an AI agent spend more writing GPU kernels in Rust? I measured cuda-oxide against CUDA C++"
author: Praveen Perera
tags: cuda, rust, cuda-oxide, agents
description: "What Claude Code spends writing the same GPU kernels in cuda-oxide and CUDA C++: same making cost, same kernel speed, plus a cost to learn cuda-oxide."
twitter:
  image: https://praveenperera.com/images/posts/cuda-oxide-agent-cost-og.png
  image:width: "2400"
  image:height: "1260"
  image:alt: "An agent writes Rust GPU kernels for the same cost as C++, plus $0.60 to $0.90 a session to learn cuda-oxide. Mean cost per session, CUDA C++ against cuda-oxide: 3 small kernels $0.72 vs $1.38, 8 ViT kernels $1.02 vs $1.89, window attention $0.61 vs $1.23, window attention 10% faster $3.73 vs $5.47"
  card: summary_large_image
---

> **Note:** I ran these sessions on November 2 on a pre-0.4 version of cuda-oxide. Versions 0.4 and 0.5 have shipped since then, fixing both bugs below. I haven't rerun the tasks, though I expect most of the results still hold.

After I wrote about [moving speakrs onto Rust GPU kernels](/blog/writing-gpu-kernels-in-rust-speakrs-60x-faster-than-pyannote/), a [cuda-oxide](https://github.com/NVIDIA/cuda-rust) maintainer asked whether anyone had measured how many tokens an agent spends writing kernels in cuda-oxide compared to CUDA C++. I hadn't. So I ran 34 Claude Code sessions across four kernel tasks, half in CUDA C++ and half in cuda-oxide, and every one of them passed. Making the kernel cost about the same in both languages, and **the kernels ran at the same speed**. The extra spend on cuda-oxide comes from the agent learning the API, about $0.60 to $0.90 a session on short tasks and up to $1.83 on long ones, since everything it reads stays in context. Total cost for cuda-oxide came out to about 1.9× C++ on the short tasks and 1.5× on the hardest one.

The agents wrote every kernel. I wrote the tasks: the specs, the reference kernels to match or beat, and the evaluator that checks correctness and times them on an RTX 5090.

## Contents

- [The result](#the-result)
- [How I measured it](#how-i-measured-it)
- [The kernels are the same](#the-kernels-are-the-same)
- [Where the learning cost comes from](#where-the-learning-cost-comes-from)
- [Most of the hard task's cost is tuning after the pass](#most-of-the-hard-tasks-cost-is-tuning-after-the-pass)
- [Two cuda-oxide bugs](#two-cuda-oxide-bugs)
- [What this doesn't cover](#what-this-doesnt-cover)

## The result

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/posts/cuda-oxide-cost-split-dark.svg">
  <img src="../images/posts/cuda-oxide-cost-split-light.svg" alt="Mean cost per session, CUDA C++ against cuda-oxide, split into making the kernel and learning the API. 3 small kernels: $0.72 against $1.38 ($0.77 making + $0.61 learning); 8 ViT kernels: $1.02 ($0.99 + $0.03) against $1.89 ($1.19 + $0.70); window attention: $0.61 ($0.58 + $0.03) against $1.23 ($0.47 + $0.76); window attention 10% faster: $3.73 ($3.68 + $0.05) against $5.47 ($4.03 + $1.44).">
</picture>

| Task | Runs per language | C++ total | C++ making | cuda-oxide total | cuda-oxide making | cuda-oxide learning |
|---|---:|---:|---:|---:|---:|---:|
| 3 small kernels, split-KV attention combine | 4 | $0.72 | $0.72 | $1.38 | $0.77 | $0.61 |
| 8 ViT kernels, within 1.10× of a tuned reference | 5 | $1.02 | $0.99 | $1.89 | $1.19 | $0.70 |
| Window attention, within 1.10× of FlashAttention-2 | 5 | $0.61 | $0.58 | $1.23 | **$0.47** | $0.76 |
| Window attention, at most 0.90× of the same reference | 3 | $3.73 | $3.68 | $5.47 | $4.03 | $1.44 |

Costs are means per session at API prices. On every task, the gap in making cost is smaller than the spread between runs. The widest gap is 1.2× on the eight-kernel task, where C++ sessions alone ranged from $0.73 to $1.58. On the first window-attention task, cuda-oxide was cheaper to make. Starting on the second task, the C++ sessions read a skill file too, which is where their $0.03 to $0.05 of learning comes from.

## How I measured it

Each session ran headless Claude Code with Opus 5.5 at high effort in a fresh container with no GPU. The agent got a spec, a reference to match or beat, and one tool, `gpu-eval`, which sent its PTX to an RTX 5090 and ran an ABI check, an f64 correctness check, a compute-sanitizer memcheck, and timing against the reference. A run finished when `gpu-eval` printed `RESULT: PASS`.

The C++ sessions used nvcc 13.2. The cuda-oxide sessions used my fork, which was upstream from late October plus 12 fixes from my ports, with the backend prebuilt so setup cost no tokens. Most of those fixes have since landed upstream. Starting on the second task, both sides got the same GPU kernel skill file. The cuda-oxide copy included API notes, and the C++ copy swapped those for language-neutral build checks.

I split each session's cost into learning and making. Learning covers every API call that only reads cuda-oxide material or the skill, plus what later calls pay to keep carrying that material in context. Making is everything else: writing, building, testing, and tuning.

The four tasks get harder as they go:

1. Three small split-KV attention combine kernels (head dimensions 32, 64, and 256) from another model I ported to cuda-oxide.
2. Eight ViT kernels (layernorm, masked softmax, bias plus GELU, transpose, bilinear resize, RoPE with a QKV split, f32 to bf16, and a row gather), each within 1.10× of tuned C++ versions.
3. A fused FlashAttention-style window-attention kernel for bf16 windows of 576 tokens, within 1.10× of a FlashAttention-2 reference I wrote that runs at about 197 TFLOP/s (using `mma.sync` tensor cores, `ldmatrix`, double-buffered `cp.async`, and swizzled shared memory).
4. The same window-attention kernel, at most 0.90× the reference's time. I ran this one twice because the first spec carried over a rule from the easier task that decided which sessions passed, so I dropped that round and used the rerun.

## The kernels are the same

I re-timed all the final kernels back-to-back on the same card, three rounds each, so the ratios come from the same state of the GPU.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/posts/cuda-oxide-kernel-speed-dark.svg">
  <img src="../images/posts/cuda-oxide-kernel-speed-light.svg" alt="Kernel time over the reference's time on an RTX 5090, lower is faster, with the reference marked at 1.00×: 0.988× for CUDA C++ and 0.985× for cuda-oxide on the eight ViT kernels, 0.980× and 0.993× on window attention, and 0.824× and 0.828× on window attention 10% faster.">
</picture>

The attention kernels are where I expected the languages to separate. They use hardware features the simpler kernels never touch: tensor-core `mma.sync`, `ldmatrix`, async copies, and swizzled shared memory. They didn't separate. Both languages produced the FlashAttention-2 design with no stack frames, and the Rust kernels did all of it with cuda-oxide's own intrinsics and no inline PTX.

## Where the learning cost comes from

The extra spend is context. A cuda-oxide session reads 26K to 76K tokens of source, docs, and examples before writing a kernel, takes about twice as many turns, and then carries all of that context on every later call. Output tokens stay close to C++.

Because that context rides along on every turn, the learning cost grows with the session. On the short tasks it ran $0.55 to $0.89. On the 10%-faster task, where sessions made 25 to 60 `gpu-eval` calls, it grew to $1.02 to $1.83. Its share of the total still shrinks on longer runs, which is why cuda-oxide dropped from about 1.9× C++ on the short tasks to 1.5× on the hardest one.

The skill helps. On the first task, running cuda-oxide without it cost $0.76 to $0.94 on average to learn, compared to $0.60 with it, about a third less. Even with those notes, the agents still went digging through source and examples each session. A short, dense API reference would cut that fee, since anything an agent doesn't have to read isn't carried through every later turn.

## Most of the hard task's cost is tuning after the pass

On the 10%-faster task, every session passed within its first two full checks and then kept tuning, running 7 to 65 `gpu-eval` calls for C++ and 25 to 60 for cuda-oxide. The cheapest C++ session stopped early and cost $1.08. The most expensive kept going and cost $6.63. How long a session kept tuning mattered more for cost than the language did.

I haven't confirmed why they kept going. The gate sits close to the ±1.5% run-to-run timing noise, which rewards extra margin. With the same skill on the 1.10× attention task, sessions stopped at the first pass.

## Two cuda-oxide bugs

The cuda-oxide runs hit two bugs with no C++ equivalent. Both reproduced on upstream too, so I filed them; they're fixed in cuda-oxide 0.4:

- [#1704](https://github.com/NVIDIA/cuda-rust/issues/1704): calling `libm::sqrtf` pulled `libm`'s x86 `sqrtss` inline assembly into device code and broke codegen with `"InlineAsm not yet implemented"`. Using `f32::sqrt` avoided it, and [#1733](https://github.com/NVIDIA/cuda-rust/pull/1733) fixed the bug.
- [#1705](https://github.com/NVIDIA/cuda-rust/issues/1705): a constant-trip loop with a large body (like one calling `erff`) stayed rolled, and any register array it indexed went to a `.local` stack frame. nvcc and clang unroll the same four-step loop in C++ with no frame. `#[unroll]` worked around it, and I fixed it in [#1732](https://github.com/NVIDIA/cuda-rust/pull/1732) to unroll these loops the way clang does.

I put both workarounds in the skill for the later tasks, and neither bug shows up in the later final kernels.

## What this doesn't cover

- I only tested one model at one effort level. Other agents might learn the API faster or slower.
- Each task only had three to five sessions per language. On the harder tasks, runs in the same language varied by 2× or more, so any gap under about 20% is noise.
- The cuda-oxide runs used my fork and the skill file. On the first task, upstream cuda-oxide with no skill cost 2.25× C++, compared to 1.9× for the fork with the skill, while making cost stayed about the same.
- These tasks are 90 to 830 lines of kernel code. My full model ports have dozens of kernels and hit compiler bugs that tasks this size never reach.

If you've measured this with another model or agent, I'd like to see your numbers.
