---
title: "DecompDreamer: A Composition-Aware Curriculum for Structured 3D Asset Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2503.11981"
tags: ["DecompDreamer", "组合式3D", "课程优化"]
---

# DecompDreamer: A Composition-Aware Curriculum for Structured 3D Asset Generation

DecompDreamer将组合式文生3D重构为优化调度，先建结构骨架再精修组件以缓解梯度冲突。

[阅读原文](https://arxiv.org/abs/2503.11981)

## 内容

arXiv:2503.11981v3 Announce Type: replace
Abstract: Current text-to-3D methods excel at generating single objects but falter on compositional prompts. We argue this failure is fundamental to their optimization schedules, as simultaneous or iterative heuristics predictably collapse under a combinatorial explosion of conflicting gradients, leading to entangled geometry or catastrophic divergence. In this paper, we reframe the core challenge of compositional generation as one of optimization scheduling. We introduce DecompDreamer, a framework built on a novel staged optimization strategy that functions as an implicit curriculum. Our method first establishes a coherent structural scaffold by prioritizing inter-object relationships before shifting to the high-fidelity refinement of individual components. This temporal decoupling of competing objectives provides a robust solution to gradient conflict. Qualitative and quantitative evaluations on diverse compositional prompts demonstrate that DecompDreamer outperforms state-of-the-art methods in fidelity, disentanglement, and spatial coherence.
