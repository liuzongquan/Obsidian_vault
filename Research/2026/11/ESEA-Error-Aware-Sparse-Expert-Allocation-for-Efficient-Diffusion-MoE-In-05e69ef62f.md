---
title: "ESEA: Error-Aware Sparse Expert Allocation for Efficient Diffusion MoE Inference"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36930"
tags: ["ESEA", "扩散MoE", "专家稀疏"]
---

# ESEA: Error-Aware Sparse Expert Allocation for Efficient Diffusion MoE Inference

提出免训练的ESEA，按专家相似度调整路由并以动态规划在时间步与层间联合分配专家预算，在HunyuanImage-3.0等扩散MoE上同预算下最优。

[阅读原文](https://arxiv.org/abs/2611.36930)

## 内容

arXiv:2611.36930v1 Announce Type: new
Abstract: Mixture-of-Experts (MoE) has emerged as a promising paradigm for scaling diffusion models, yet activating a fixed number of experts for all tokens leaves computational redundancy. Existing expert skipping methods mainly target LLMs and overlook the iterative denoising nature of diffusion models, leading to degraded generation quality when directly applied to diffusion MoE models. We analyze the underlying error mechanisms and identify three insights: (i) approximation error depends on expert similarity; (ii) local errors exhibit timestep-layer heterogeneity and cross-prompt consistency; (iii) the impacts of local errors on global error vary across timesteps. Based on these insights, we propose ESEA (Error-Aware Sparse Expert Allocation), a training-free method for diffusion MoE inference. ESEA first adjusts routing weights based on expert similarity to reduce approximation error, then weights calibrated 3D local errors tensor to reflect their timestep-dependent impacts on global error. Finally, dynamic programming minimizes the weighted local error, jointly allocating experts across timesteps and layers under a fixed total expert budget. The routing weight adjustment strategy and expert allocation are determined offline, introducing negligible overhead during inference. Extensive experiments on HunyuanImage-3.0-Instruct, its distilled variant, and LingBot-Video demonstrate that ESEA achieves the best performance among the compared methods under the same expert budget.
