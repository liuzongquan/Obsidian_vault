---
title: "Leaner Training, Lower Leakage: Revisiting Memorization in LLM Fine-Tuning with LoRA"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2506.20856"
tags: ["LoRA", "记忆化", "微调隐私"]
---

# Leaner Training, Lower Leakage: Revisiting Memorization in LLM Fine-Tuning with LoRA

重新审视LoRA微调的记忆化，发现模型规模与数据重复的影响趋势不同于全量微调，LoRA显著降低记忆风险且保持任务表现。

[阅读原文](https://arxiv.org/abs/2506.20856)

## 内容

arXiv:2506.20856v1 Announce Type: cross
Abstract: Memorization in large language models (LLMs) makes them vulnerable to data extraction attacks. While pre-training memorization has been extensively studied, fewer works have explored its impact in fine-tuning, particularly for LoRA fine-tuning, a widely adopted parameter-efficient method.
In this work, we re-examine memorization in fine-tuning and uncover a surprising divergence from prior findings across different fine-tuning strategies. Factors such as model scale and data duplication, which strongly influence memorization in pre-training and full fine-tuning, do not follow the same trend in LoRA fine-tuning. Using a more relaxed similarity-based memorization metric, we demonstrate that LoRA significantly reduces memorization risks compared to full fine-tuning, while still maintaining strong task performance.
