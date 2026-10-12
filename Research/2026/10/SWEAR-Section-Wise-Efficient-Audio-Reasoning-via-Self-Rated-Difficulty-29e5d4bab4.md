---
title: "SWEAR: Section-Wise Efficient Audio Reasoning via Self-Rated Difficulty"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.13081"
tags: ["SWEAR", "音频推理", "难度感知"]
---

# SWEAR: Section-Wise Efficient Audio Reasoning via Self-Rated Difficulty

提出难度感知音频推理框架SWEAR，从离线评估导出五维难度分与压缩推理痕迹，在MMAU-test-mini与MMAR上提升准确率同时显著减少生成token。

[阅读原文](https://arxiv.org/abs/2610.13081)

## 内容

arXiv:2610.13081v1 Announce Type: new
Abstract: Recent work on large audio-language models (LALMs) explores adaptive reasoning to balance accuracy and efficiency. However, existing approaches often rely on coarse-grained difficulty estimation, overlooking the diverse factors that determine reasoning effort. We address this limitation by deriving five-dimensional difficulty scores and compressed reasoning traces from complementary offline assessments. Based on this characterization, we propose SWEAR, a difficulty-aware reasoning framework that learns difficulty signals during supervised fine-tuning and uses reinforcement learning to adapt reasoning allocation across reasoning stages. Experiments on MMAU-test-mini and MMAR show that SWEAR improves accuracy while substantially reducing generated tokens, shortening reasoning for easy instances without sacrificing performance on difficult ones.
