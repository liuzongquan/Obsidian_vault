---
title: "JEPA-ICL: Progress-Aligned Latent Plans for In-Context Robotic Manipulation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30516"
tags: ["JEPA-ICL", "机器人操作", "示范学习"]
---

# JEPA-ICL: Progress-Aligned Latent Plans for In-Context Robotic Manipulation

提出JEPA-ICL，在JEPA特征空间预测有序未来状态作为计划并为示范定位进度对齐上下文，LIBERO-Plus成功率由62.9%升至73.2%。

[阅读原文](https://arxiv.org/abs/2611.30516)

## 内容

arXiv:2611.30516v2 Announce Type: replace-cross
Abstract: Demonstrations show how a task can be completed, but differences in embodiment, appearance, and execution speed make it difficult to identify the guidance relevant to the robot's current progress. We introduce JEPA-ICL, a vision-language-action framework that couples predictive planning with demonstration learning. The policy learns to plan by predicting ordered future states in JEPA feature space up to subtask completion, capturing what remains to be accomplished. These plans guide action generation and locate relevant stages in demonstrations, whose JEPA-supervised content features provide progress-aligned context. Learning from this context, in turn, updates the shared policy that produces the plans and actions. This coupling connects anticipating the robot's own execution with reusing demonstrated experience. On the Imitator Game, JEPA-ICL achieves 80.0% seen-task success under C15 pretraining, outperforming Zero-WAM by 12.0 percentage points. Without contextual demonstrations, JEPA-ICL outperforms the VLA-JEPA variant without human-video pretraining, improving success rates from 96.1% to 97.6% on LIBERO and from 62.9% to 73.2% on LIBERO-Plus. With demonstration-based training and contextual guidance at inference, LIBERO-Plus success further increases from 73.2% to 75.2%.
