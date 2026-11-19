---
title: "Meta$^n$: Recursive Self-Improvement through Emergent Depth"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.24735"
tags: ["Meta^n", "递归自我改进", "ARC-AGI-2"]
---

# Meta$^n$: Recursive Self-Improvement through Emergent Depth

提出Meta^n，通过固定元操作Ω对自身产物递归，在八个基准家族超越已有自改进智能体，ARC-AGI-2唯一非零。

[阅读原文](https://arxiv.org/abs/2608.24735)

## 内容

arXiv:2608.24735v2 Announce Type: replace
Abstract: Self-improving LLM agents refine answers, not the process that produces those answers. Systems that add a meta-level hold that level fixed, and those that edit themselves must leave part of their own editing machinery untouched to stay stable, capping the meta-depth they realize at roughly two. We present Meta$^n$, which keeps the meta-operation fixed and recurses on its input instead. That operation, $\Omega$, is applied repeatedly to its own products, reading the traces of the solver stack below together with the code that produced them, then writing the next layer as a strategic pre-process and a library of callable helpers. Because $\Omega$ never changes, it cannot destabilize the system, and because its input strictly grows, each layer reasons from a higher vantage than the last. Depth is set by convergence rather than fixed in advance, and an evolutionary archive searches over layer chains. Across two backbones, Meta$^n$ outperforms prior self-improving agents on all eight benchmark families. The sharpest case is ARC-AGI-2, built to resist skill memorization, where it alone scores above zero. Ablations indicate that most of the gain from recursion comes from the conditioning each layer passes to the next, and distinct layer roles emerge with depth although no prompt prescribes them. Code available at https://github.com/minnesotanlp/meta-n
