---
title: "Where Position Matters: Profiling-Guided Layer-Wise RoPE Allocation in Transformers"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.39223"
tags: ["RoPE", "层间分配", "MLA"]
---

# Where Position Matters: Profiling-Guided Layer-Wise RoPE Allocation in Transformers

提出按层画像分配RoPE覆盖，在固定预算下改善验证损失并分析MLA资源权衡。

[阅读原文](https://arxiv.org/abs/2610.39223)

## 内容

arXiv:2610.39223v1 Announce Type: cross
Abstract: Rotary Position Embedding (RoPE) typically uses uniform coverage across Transformer layers despite heterogeneous positional requirements. Phase-off interventions reveal non-uniform, model-specific rotary-phase dependence, while coverage interventions relate it to coverage-upgrade benefits. We propose profiling-guided layer-wise RoPE allocation, assigning high/low coverage under a fixed budget using early coverage-benefit profiles. The framework supports fixed-width query/key representations and physical rotary-dimension allocation in Multi-head Latent Attention (MLA). Normalized-depth mapping transfers profiles within model families, enabling small-model measurements to guide larger-model allocations before pretraining. A brief analysis relates selection and transfer to score calibration and inter-layer interactions. From-scratch experiments demonstrate validation-loss improvements over available budget-matched baselines, while analytical resource accounting identifies favorable quality--storage--compute trade-offs for physical MLA. These results connect positional demand to transferable, efficient architecture design.
