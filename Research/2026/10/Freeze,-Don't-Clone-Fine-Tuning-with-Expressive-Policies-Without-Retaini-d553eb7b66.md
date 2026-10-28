---
title: "Freeze, Don't Clone: Fine-Tuning with Expressive Policies Without Retaining Offline Data"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.36247"
tags: ["离线强化学习", "行为克隆", "微调"]
---

# Freeze, Don't Clone: Fine-Tuning with Expressive Policies Without Retaining Offline Data

论文发现无离线数据微调时应冻结预训练行为先验，避免在线BC引发表征塌缩。

[阅读原文](https://arxiv.org/abs/2610.36247)

## 内容

arXiv:2610.36247v1 Announce Type: cross
Abstract: Offline-to-online reinforcement learning uses offline pretraining to accelerate subsequent online learning. While many methods assume the offline dataset remains available throughout fine-tuning, there are many settings where this is not the case. Prior work attributes failures in this setting primarily to critic recalibration under distribution shift. We identify a complementary actor-side failure: once the offline data disappears, continued behavioral cloning (BC) no longer preserves the offline behavior distribution and instead refits the behavioral model to the agent's limited, and nonstationary, online experience. We demonstrate that stopping online behavioral fitting while preserving the pretrained expressive prior substantially improves no-retention fine-tuning across implicit flow Q-learning (IFQL), flow Q-learning (FQL), and action-chunked RL (QC) on seven OGBench domains. We trace this failure to a behavioral feedback loop: continuing online behavioral cloning rapidly erases the pretrained prior, inducing representational collapse and action diversity loss that starves the critic of useful exploration. Freezing the prior breaks this cycle, preserving offline coverage while allowing value learning to drive continuous improvement.
