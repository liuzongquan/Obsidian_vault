---
title: "Hybrid-Recast: Converting Qwen3 to a GQA-Mamba2 Hybrid"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04818"
tags: ["Hybrid-Recast", "Qwen3", "Mamba2"]
---

# Hybrid-Recast: Converting Qwen3 to a GQA-Mamba2 Hybrid

将Qwen3-8B的17层GQA替换为Mamba2，保留约97%性能且缓存内存降35-46%。

[阅读原文](https://arxiv.org/abs/2612.04818)

## 内容

arXiv:2612.04818v1 Announce Type: new
Abstract: Hybrid-Recast converts a pretrained Transformer into a hybrid attention and state-space model. Starting from Qwen3-8B, we replace grouped-query attention (GQA) with Mamba2 in 17 of its 36 decoder layers and retain GQA in the other 19. We transfer pretrained weights and train the resulting Qwen3-Hybrid-Mamba2-8B model in four stages to recover performance after conversion.
The four stages use approximately 15 billion tokens in total, equivalent to 0.042% of the 36 trillion pretraining tokens reported for Qwen3. The hybrid model scores 93.48 on GSM8K and 90.70 on MMLU-Redux under our evaluation protocol, retaining 97.5% and 97.7% of the corresponding Qwen3-8B scores.
Including the fixed Mamba2 states, the hybrid model requires 35.0% less cache memory per request at 1,024 cached tokens and 45.7% less at 8,192, calculated from BF16 tensor sizes. We also reduce communication during distillation by transferring teacher hidden states and applying the teacher's output projection on the student side. At the same global batch size and sequence length, this change reduces the measured time per distillation step from 394.8 s to 9.3 s.
