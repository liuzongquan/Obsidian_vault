---
title: "SDVD Fine-Tuning with One Trainable Scale per Singular Value"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00071"
tags: ["SDVD", "奇异值缩放", "参数高效微调"]
---

# SDVD Fine-Tuning with One Trainable Scale per Singular Value

提出SDVD，每个奇异值仅训练一个缩放，参数少于0.015%并保持性能。

[阅读原文](https://arxiv.org/abs/2612.00071)

## 内容

arXiv:2612.00071v1 Announce Type: cross
Abstract: An adapter with a small trainable budget must allocate its parameters to update directions that matter for the task. We introduce Singular Diagonal Value Decomposition (SDVD), which adapts a frozen projection as U diag(ell) Sigma V^T with one trainable scale per singular value. A centered residual preserves the pretrained function at initialization, and task checkpoints contain only the scale vectors. We evaluate SDVD in single-task and shared multi-task settings on Qwen3 and Llama backbones up to 8B parameters. Across these backbones, SDVD trains fewer than 0.015% of the base parameters. On Llama 3.2 1B, SDVD uses 5% of rank-four LoRA's trainable parameters and achieves similar scores on task-specific TabFact and shared multi-task HiTab. On Qwen3-0.6B WikiSQL, SDVD improves exact match over three equal-budget alternatives across three seeds. With more training data, it ties IA3 on exact match with 40% fewer trainable parameters. The results identify tasks on which tuning one scale per singular direction achieves comparable performance with substantially fewer trainable parameters.
