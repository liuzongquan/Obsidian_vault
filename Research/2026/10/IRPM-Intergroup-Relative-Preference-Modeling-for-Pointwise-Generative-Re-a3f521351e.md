---
title: "IRPM: Intergroup Relative Preference Modeling for Pointwise Generative Reward Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2601.00677"
tags: ["IRPM", "奖励模型", "组间偏好"]
---

# IRPM: Intergroup Relative Preference Modeling for Pointwise Generative Reward Models

提出IRPM，用组间相对偏好从成对数据训练逐点生成奖励模型，在JudgeBench和RewardBench达SOTA。

[阅读原文](https://arxiv.org/abs/2601.00677)

## 内容

arXiv:2601.00677v3 Announce Type: replace-cross
Abstract: Generative Reward Models (GRMs) have demonstrated strong performance in reward modeling, due to their interpretability and potential for refinement through reinforcement learning (RL). However, widely used pairwise GRMs create a computational bottleneck in reinforcement learning from human feedback (RLHF), when calibrating or aggregating preference signals over n candidates, often incurring O(n^2) pairwise judgments. To address this issue, we propose Intergroup Relative Preference Modeling (IRPM), an RL-based method that extends the Bradley-Terry preference-learning paradigm via intergroup comparisons to train pointwise GRMs from pairwise preference data. IRPM derives a pointwise reward for each response by contrasting groups of chosen vs. rejected samples, enabling pointwise scores comparable across candidate sets and O(n) reward evaluation for a variable number of candidates during RL training, while preserving interpretability and scalability. Experiments show that IRPM achieves state-of-the-art performance among pointwise GRMs on JudgeBench and RewardBench, and approaches the performance of leading pairwise GRMs. In addition, IRPM achieves substantial gains in post-training evaluations, demonstrating its effectiveness. Our models and code are available at https://github.com/XINGYUN-AI-LAB/IRPM.
