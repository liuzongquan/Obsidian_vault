---
title: "A Case Study of a Multi-Agent Kernel-Optimization Loop That Learns a New AI Accelerator"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.38329"
tags: ["FuriosaAI NPU", "内核优化", "多智能体循环"]
---

# A Case Study of a Multi-Agent Kernel-Optimization Loop That Learns a New AI Accelerator

多智能体循环在稀缺NPU上12天优化Gemma-4-12B解码内核，较官方基线取得9.293倍几何平均加速。

[阅读原文](https://arxiv.org/abs/2610.38329)

## 内容

arXiv:2610.38329v1 Announce Type: cross
Abstract: Frontier large language models write correct CUDA kernels for most single-operator benchmark tasks, yet their accuracy collapses on accelerators whose architecture and programming language they have rarely seen. We present a case study of an LLM agent loop built for such accelerators. Our example is the FuriosaAI RNGD NPU, programmed in a recent, sparsely documented Rust DSL, where the loop optimized three Gemma-4-12B decode kernels over 12 days on a shared, scarce device. The loop builds its own target knowledge: it writes and checks a summary of the DSL documentation, measures the chip with microbenchmarks, records compiler-derived legality rules, and revisits this knowledge when the toolchain changes, rechecking rules and measurements where it can. A role-based search over per-kernel Design Trees explores whole-kernel designs and accumulates small accepted changes in the best version of each kernel. Because device time is scarce and readings are noisy, cheap checks screen new designs before any device run, and late in the run a change was accepted only after repeated comparisons with the best kernel on the device. The final kernels reach a 9.293x geomean speedup over the official baseline, each within 1.25x of the cycles needed just to move its weights. Our prompts, profiler and acceptance test are available at https://github.com/bgchun-fs/multi-agent-kernel-gen-loop.
