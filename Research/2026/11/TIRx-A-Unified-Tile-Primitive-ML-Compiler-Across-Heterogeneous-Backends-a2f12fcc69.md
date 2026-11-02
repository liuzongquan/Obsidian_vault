---
title: "TIRx: A Unified Tile Primitive ML Compiler Across Heterogeneous Backends"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2601.19092"
tags: ["TIRx", "ML编译器", "瓦片原语"]
---

# TIRx: A Unified Tile Primitive ML Compiler Across Heterogeneous Backends

TIRx通过显式执行域、张量布局和瓦片原语调度构建跨GPU与AI加速器的ML编译器，在最新硬件上达到厂商级性能并减少底层代码。

[阅读原文](https://arxiv.org/abs/2601.19092)

## 内容

arXiv:2601.19092v3 Announce Type: replace-cross
Abstract: Modern ML kernels evolve rapidly with new optimizations and hardware features. ML compiler abstractions must accommodate richer memory hierarchies, more forms of thread cooperation, and increasingly heterogeneous backends while retaining the control required for peak performance. We present TIRx, an ML compiler for GPUs and AI accelerators that exposes these ingredients through explicit interfaces. TIRx introduces an explicit execution-scope abstraction that captures participating hardware teams at multiple granularities. It also uses tensor layouts to map logical tensors to heterogeneous hardware spaces through named axes and shard/replica/offset semantics. Finally, it introduces tile-primitive dispatch, which lowers high-level operations to efficient implementations according to scope, layout, and backend. This design preserves native-level control while automating recurring address calculation, operand preparation, and instruction-loop generation. Our evaluation shows vendor-level performance across the latest GPUs and AI accelerators, while native-code case studies show substantial reductions in low-level implementation code.
