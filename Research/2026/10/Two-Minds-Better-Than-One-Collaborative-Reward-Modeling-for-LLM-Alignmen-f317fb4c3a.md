---
title: "Two Minds Better Than One: Collaborative Reward Modeling for LLM Alignment"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-19T12:00:00+08:00"
link: "https://arxiv.org/abs/2505.10597"
tags: ["CRM", "奖励模型", "偏好噪声"]
---

# Two Minds Better Than One: Collaborative Reward Modeling for LLM Alignment

提出协同奖励建模CRM，双奖励模型互审样本加课程学习，在40%偏好噪声下RewardBench泛化最高提升9.94分。

[阅读原文](https://arxiv.org/abs/2505.10597)

## 内容

arXiv:2505.10597v3 Announce Type: replace-cross
Abstract: Reward models (RMs) are central to aligning large language models (LLMs) with human values, yet noisy preference feedback can induce reward misgeneralization through spurious correlations and overfitting. We characterize the training dynamics of preference pairs and uncover a distinctive optimization signature of noise: persistently high losses, sharp temporal fluctuations, and irregular gradient updates. Our analyses further show that excluding such pairs improves downstream alignment. In practice, however, reliable preferences are not known a priori, and self-filtering based on a model's own training signals can amplify confirmation bias. To address this challenge, we introduce Collaborative Reward Modeling (CRM), an online framework for identifying reliable preferences. CRM couples cross-model peer review with curriculum learning: two RMs evaluate each other's sample selections, while curriculum keeps their learning progress synchronized. Across extensive experiments, CRM improves RM generalization by up to 9.94 points on RewardBench under 40% preference noise. CRM further generalizes to implicit-reward alignment, offering a robust and broadly applicable approach to learning from imperfect feedback.
