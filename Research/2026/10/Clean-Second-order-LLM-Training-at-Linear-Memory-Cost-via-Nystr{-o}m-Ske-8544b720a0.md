---
title: "Clean: Second-order LLM Training at Linear Memory Cost via Nystr{\\\"o}m Sketching"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 85
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.04204"
tags: ["二阶优化", "Nyström", "显存优化"]
---

# Clean: Second-order LLM Training at Linear Memory Cost via Nystr{\"o}m Sketching

提出Clean优化器，用Nyström草图把二阶优化显存降到线性，单张80GB GPU可预训练13B模型。

[阅读原文](https://arxiv.org/abs/2610.04204)

## 内容

arXiv:2610.04204v3 Announce Type: replace-cross
Abstract: Training large language models (LLMs) entails a fundamental trade-off: memory-efficient optimizers such as Adam discard cross-parameter curvature, whereas full-curvature methods such as SOAP can accelerate convergence at prohibitive memory costs. We introduce Clean, a memory-efficient and full-curvature optimizer designed to resolve this bottleneck. Clean leverages the randomized Nystrom method to accurately approximate the left and right preconditioners in SOAP, and to reduce the optimizer's memory complexity from quadratic to linear in terms of model dimensions. We subsequently reintegrate the off-subspace components to capture curvature information beyond the low-rank approximation, preserving rich curvature at minimal memory cost. We further propose Q-Clean, a low-precision variant that aggressively compresses optimizer states. Q-Clean reduces optimizer memory consumption by over 50% compared to Muon when pre-training a LLaMA-1.3B architecture, all while maintaining strong and competitive predictive performance. Notably, Clean operates with a smaller optimizer-state footprint than standard AdamW while reaching AdamW's final performance 26% faster in wall-clock time. Furthermore, our methods uniquely enable the pre-training of a 13B-parameter model on a single 80GB GPU, providing a scalable, efficient, and accessible approach to large-scale model optimization.
