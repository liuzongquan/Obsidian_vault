---
title: "SPAR: Structural Pruning and Action Recovery for Vision-Language-Action Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.26487"
tags: ["SPAR", "VLA剪枝", "π0.5"]
---

# SPAR: Structural Pruning and Action Recovery for Vision-Language-Action Models

提出SPAR，结构化剪枝加强化学习恢复，π0.5语言主干参数减少96%，LIBERO平均成功率升至93.45%。

[阅读原文](https://arxiv.org/abs/2610.26487)

## 内容

arXiv:2610.26487v1 Announce Type: cross
Abstract: The limited onboard computing resources of robots make the inference demands of vision-language-action (VLA) models costly to accommodate. Reducing these demands through aggressive compression, however, can degrade manipulation performance beyond what supervised fine-tuning alone recovers. We present SPAR (Structural Pruning and Action Recovery), which simultaneously prunes the hidden and feed-forward intermediate dimensions of the large language model (LLM) backbone through pruning-aware tuning, then applies reinforcement learning (RL) to recover policy performance. Applied to $\pi\_{0.5}$, SPAR reduces the language backbone from 2.34B to 0.09B parameters and the full model from 3.37B to 1.12B, removing approximately 96% and 67% of their parameters, respectively. At this compression level, RL raises average success across the four LIBERO suites from 84.55% to 93.45%, an 8.90-percentage-point gain. The compressed policy achieves a $1.98\times$ full-policy inference speedup over the unpruned model. These results identify substantial intermediate-dimension redundancy and show that post-pruning RL can recover manipulation performance in compact policies.
