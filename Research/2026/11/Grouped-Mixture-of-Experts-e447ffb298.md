---
title: "Grouped Mixture-of-Experts"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36205"
tags: ["GMoE", "混合专家", "稀疏扩展"]
---

# Grouped Mixture-of-Experts

提出分组混合专家GMoE并配套训练对齐参数化，幂律拟合显示细粒度MoE需约1.79倍稀疏度才达同等验证损失，69B规模13基准全胜。

[阅读原文](https://arxiv.org/abs/2611.36205)

## 内容

arXiv:2611.36205v1 Announce Type: cross
Abstract: Fine-grained expert segmentation has become a cornerstone of modern mixture-of-experts (MoE) architectures. Extending this design along an orthogonal dimension, we introduce Grouped Mixture-of-Experts (GMoE), which projects the hidden state into multiple low-dimensional groups, each with an independent router and dedicated expert pool, before merging their outputs back into the residual stream. To integrate this grouped architecture into established fine-grained MoE training recipes, we develop a training-aligned parameterization that enables their reuse without additional hyperparameter tuning. Together, the architecture and its tailored parameterization improve sparsity scaling at a constant active-compute budget. Power-law fits indicate that fine-grained MoE requires approximately 1.79 times GMoE's sparsity ratio to achieve the same validation loss. Scaling up to 69B parameters, GMoE outperforms its fine-grained baseline on all 13 benchmarks after 5T training tokens and surpasses LatentMoE on 10 of 13 benchmarks after 1.4T tokens. At the systems level, placing each group's expert pool on a single rank under expert parallelism keeps dispatch and combine local, eliminating routing-dependent workload imbalance across ranks, while kernel optimizations further accelerate local execution. Collectively, these results demonstrate that GMoE improves both model performance and distributed training efficiency.
