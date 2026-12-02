---
title: "Right Fact, Wrong Person: Tracing Shared-Source Retrieval Across Model Scales and Architectures"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01038"
tags: ["共享来源检索", "注意力机制", "知识编辑"]
---

# Right Fact, Wrong Person: Tracing Shared-Source Retrieval Across Model Scales and Architectures

发现多模型在两人共享事实时出现检索串扰，定位到指针检索回路，阻断后修复96.4%的串扰。

[阅读原文](https://arxiv.org/abs/2612.01038)

## 内容

arXiv:2612.01038v1 Announce Type: new
Abstract: When a language model answers accurately about two people, standard evaluation assumes it read each person independently. We show this routinely fails when two people share a fact (e.g., "Amanda is from Russia. Ivy is from Russia."). Across ten open-weight models (4B-32B; Qwen3, Gemma3, Qwen2.5, and hybrid Qwen3.5), updating only Amanda to France causes nine models to misreport "Paris" for the unchanged partner Ivy (spillover), with 99.1% occurring only when Amanda precedes Ivy. We trace this to <0.9% of attention heads implementing Shared-Source Pointer Retrieval: Ivy's local memory stays intact (97.8% retains Russia through the final layer), yet Early Pointer Heads (at or below the calibrated edit layer $L\_{\mathrm{write}}$) write a same/shared pointer before any edit, and sparse Late Readout Heads (8-20 softmax heads above $L\_{\mathrm{write}}$) steer the final question along a 3D positional subspace (encoding sentence slot) onto Amanda's value. Stage 1 Pointer Blocking rescues 96.4% of spillovers, Stage 2 3D Query Steering using four fixed 3D steering vectors repairs up to 100%, and reversing that push swaps distinct-country answers in up to 99.5% of pairs. Finally, this frozen circuit transfers zero-shot across six editing paradigms (ROME, MEMIT, AlphaEdit, CAA, 3-shot IKE, and 0-shot updates), exposing a clean double dissociation between Stage 1 Pointer Blocking and Stage 2 3D Query Steering.
