---
title: "How Reliable Is Visual Token Selection? Rethinking Pruning in Multimodal LLMs"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.20505"
tags: ["CoRePruner", "视觉token剪枝", "MLLM效率"]
---

# How Reliable Is Visual Token Selection? Rethinking Pruning in Multimodal LLMs

指出注意力式视觉token选择在扰动下不稳定，提出免训练CoRePruner，激进剪枝下性能更优。

[阅读原文](https://arxiv.org/abs/2611.20505)

## 内容

arXiv:2611.20505v1 Announce Type: new
Abstract: Visual token pruning improves the efficiency of multimodal large language models (MLLMs) by removing redundant visual tokens, yet the reliability of existing selection signals has not been systematically examined. We analyze token selection under semantics-preserving perturbations and across representative pruning criteria, revealing two limitations. First, attention-based importance shifts non-uniformly under perturbations, so magnitude alone cannot distinguish stable evidence from unstable saliency (local instability). Second, attention- and diversity-based methods select substantially different subsets despite comparable performance, showing that useful evidence is not confined to a unique subset (global inconsistency). These findings motivate reliable token-set construction. We instantiate this perspective in CoRePruner, a training-free framework combining instruction-aware diversity with reliability-aware attention. Across image benchmarks, multiple MLLM architectures, and token budgets, CoRePruner improves performance, especially under aggressive pruning, and remains competitive on video benchmarks. Our results establish reliability as a central consideration in visual token selection.
