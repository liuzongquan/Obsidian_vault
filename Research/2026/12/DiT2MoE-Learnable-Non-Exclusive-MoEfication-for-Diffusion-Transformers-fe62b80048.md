---
title: "DiT2MoE: Learnable Non-Exclusive MoEfication for Diffusion Transformers"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38039"
tags: ["DiT2MoE", "扩散Transformer", "专家稀疏化"]
---

# DiT2MoE: Learnable Non-Exclusive MoEfication for Diffusion Transformers

两阶段提示蒸馏把DiT稠密FFN转为非独占MoE，每token仅激活37.5%权重并保留94.9%-99.8%生成质量。

[阅读原文](https://arxiv.org/abs/2611.38039)

## 内容

arXiv:2611.38039v1 Announce Type: cross
Abstract: Diffusion transformers achieve impressive generation quality, but their high inference costs limit efficient deployment. MoEfication offers a promising approach to reducing per-step computation by converting pretrained dense FFNs into sparse mixture-of-experts (MoE) layers. However, existing MoEfication methods often impose restrictive expert assignments and rely on reconstruction-oriented distillation, limiting architectural flexibility and slowing generation-quality recovery. To address these limitations, we propose DiT2MoE, a two-stage prompt-only distillation framework for MoEfication of diffusion transformers. Stage 1 jointly learns non-exclusive expert assignments and content-based routing, while introducing lightweight timestep modulation to adjust the contributions of selected experts. This process uses velocity reconstruction with frozen FFN weights to provide a faithful sparse initialization. Building on this initialization, Stage 2 accelerates generation-quality recovery through distribution matching and perceptual supervision on student-generated trajectories. On Qwen-Image-2512 with a 4-step Lightning sampler, DiT2MoE retains 94.9\%--99.8\% of the dense model's scores across GenEval, DPG-Bench, CLIP, and ImageReward, while activating only 37.5\% of the converted FFN weights per token with approximately 400 A800 GPU-hours of training. We further demonstrate end-to-end inference speedups in realistic deployment settings with an optimized expert kernel.
