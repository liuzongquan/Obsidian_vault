---
title: "Bellman-Consistent Trajectory RL for LLM Arithmetic Reasoning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21060"
tags: ["TBRM", "强化学习", "算术推理"]
---

# Bellman-Consistent Trajectory RL for LLM Arithmetic Reasoning

提出轨迹贝尔曼残差最小化TBRM-RLOO，将稀疏奖励转为稠密信号，Countdown任务Pass@16达76-84%。

[阅读原文](https://arxiv.org/abs/2610.21060)

## 内容

arXiv:2610.21060v1 Announce Type: cross
Abstract: To address sparse terminal rewards in LLM arithmetic reasoning, we propose a Bellman-consistent trajectory RL method. Our framework introduces Trajectory Bellman Residual Minimization (TBRM) to transform sparse rewards into dense token-level signals. We integrate a Reinforce Leave-One-Out (RLOO) group strategy to reduce gradient variance of Bellman residuals and use hindsight goal relabeling to accelerate intermediate learning. Evaluated on the Countdown task, our method alleviates optimization bottlenecks and stabilizes gradient variance significantly better than GRPO. The TBRM-RLOO framework boosts Pass@1 to 0.55--0.64 and achieves a state-of-the-art Pass@16 accuracy of 76.0--84.0\%, outperforming the SFT, IPO/DPO, and RLOO baselines. Our approach demonstrates exceptional single-sample efficiency and successfully circumvents standard performance plateaus via test-time scaling.
