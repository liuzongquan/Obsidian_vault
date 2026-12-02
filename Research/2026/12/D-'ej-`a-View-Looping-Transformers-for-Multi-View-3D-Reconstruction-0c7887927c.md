---
title: "D\\'ej\\`a View: Looping Transformers for Multi-View 3D Reconstruction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.30215"
tags: ["DéjàView", "循环Transformer", "3D重建"]
---

# D\'ej\`a View: Looping Transformers for Multi-View 3D Reconstruction

用单个循环transformer块迭代K步替代堆叠层做多视图3D重建，以更少参数在五个基准上匹配或超越更大前馈模型。

[阅读原文](https://arxiv.org/abs/2605.30215)

## 内容

arXiv:2605.30215v3 Announce Type: replace
Abstract: Recent feed-forward 3D reconstruction transformers have scaled to over a billion parameters, following the broader trend of increasing model capacity in computer vision. Yet emerging evidence suggests that contiguous transformer layers often behave like repeated applications of similar operations, and multi-view reconstruction transformers refine their predictions progressively across decoder depth. We posit that model depth partially buys iteration, paid for inefficiently in unique parameters, and instead make that iteration explicit in architecture. Our model, D\'ej\`aView, applies a single looped transformer block recurrently to per-view features for K refinement steps. Trained once, it exposes K as an inference-time compute knob, matching or outperforming substantially larger feed-forward baselines across five reconstruction benchmarks spanning indoor, outdoor, object-centric, and driving scenes, while using a fraction of their parameters and comparable or lower compute. Importantly, the same looped block formulation outperforms an otherwise identical variant with independent per-step parameters under matched training data and compute, suggesting that explicit iteration is not merely a compute-efficient substitute for capacity but a stronger inductive bias for multi-view 3D reconstruction.
