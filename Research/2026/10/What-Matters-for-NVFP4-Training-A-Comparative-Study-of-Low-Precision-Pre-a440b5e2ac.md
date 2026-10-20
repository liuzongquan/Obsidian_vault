---
title: "What Matters for NVFP4 Training? A Comparative Study of Low-Precision Pretraining Recipes"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.24343"
tags: ["NVFP4", "低精度预训练", "30B MoE"]
---

# What Matters for NVFP4 Training? A Comparative Study of Low-Precision Pretraining Recipes

系统比较NVFP4训练配方，在8B稠密与30B-A3B MoE上训练至1T token，给出当前规模最接近BF16的FP4配方。

[阅读原文](https://arxiv.org/abs/2610.24343)

## 内容

arXiv:2610.24343v1 Announce Type: cross
Abstract: Training large language models directly in 4-bit floating-point (FP) formats promises substantial improvements in throughput and energy efficiency. While some recipe design choices have been validated at scale, many promising approaches remain untested beyond small models and short token horizons, leaving open the question of which trends will hold. We present a systematic comparison of recent NVFP4 recipes at medium model scale, evaluating dense 8B and 30B-A3B MoE models trained for up to 1T tokens, with a focus on which ingredients are necessary for accuracy recovery. We propose a final recipe grounded in the principles behind established stable NVFP4 training at scale, incorporating state-of-the-art techniques such as unbiased gradient estimation with lower quantization error than stochastic rounding. To the best of our knowledge, this is the strongest FP4 training result demonstrated at this scale to date in loss gap to BF16. Through ablation studies, we find that: (i) each technique in the optimized recipe measurably improves loss trajectory, (ii) selective high-precision layers are necessary for recovering accuracy at scale, (iii) not all tensors in the backward pass benefit equally from de-biasing, leaving room to apply complementary error-reduction techniques to the remaining tensors.
