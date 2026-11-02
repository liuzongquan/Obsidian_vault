---
title: "ThinkSafe: Self-Generated Safety Alignment for Reasoning Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2601.23143"
tags: ["ThinkSafe", "安全对齐", "推理模型"]
---

# ThinkSafe: Self-Generated Safety Alignment for Reasoning Models

ThinkSafe从冻结学生模型自生成安全对齐数据，用拒绝引导与安全过滤微调，在DeepSeek-R1蒸馏和Qwen3上提升安全且保持推理。

[阅读原文](https://arxiv.org/abs/2601.23143)

## 内容

arXiv:2601.23143v5 Announce Type: replace
Abstract: Large reasoning models achieve strong performance through reinforcement learning but can suffer safety degradation. External teacher distillation can restore safety yet may compromise reasoning performance. We formalize safety realignment as a KL projection: the student's native filter-accepted distribution is uniquely KL-optimal, while teacher targets incur excess KL when they differ. Guided by this analysis, we propose ThinkSafe, which generates safety-alignment data from the frozen student without external teachers. Refusal steering elicits safety reasoning, and a safety guard filters the responses before offline fine-tuning. Our analysis bounds steering-induced target distortion and gives a sufficient condition for lower average target KL than teacher distillation. Experiments on DeepSeek-R1-Distill and Qwen3 show substantial safety improvements with competitive reasoning performance. On Qwen3-0.6B, ThinkSafe achieves better safety and comparable reasoning to GRPO in about one-seventh of the wall-clock time, including data generation. Code, models, and datasets are available at https://github.com/seanie12/ThinkSafe and https://huggingface.co/Seanie-lee/collections.
