---
title: "Parallel Thinking for Large Language Model with Path Diversity"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.29501"
tags: ["DPT", "并行思考", "路径多样性"]
---

# Parallel Thinking for Large Language Model with Path Diversity

提出DPT强化学习方法，惩罚并行推理路径前缀相似度以提升路径多样性。

[阅读原文](https://arxiv.org/abs/2610.29501)

## 内容

arXiv:2610.29501v1 Announce Type: new
Abstract: Parallel thinking has emerged as a promising paradigm for enhancing the reasoning capabilities of Large Language Models (LLMs) by exploring multiple reasoning paths simultaneously. However, we identify that parallel thinking via Reinforcement Learning (RL) typically suffers from the mode collapse of reasoning paths, where parallel thinking trajectories degenerate into similar ones. This homogeneity undermines the fundamental motivation of parallel thinking, that is, maintaining multiple hypotheses concurrently to prevent premature loss into a suboptimal solution. In this paper, we propose Diverse Parallel Thinking (DPT), a simple yet effective RL approach for parallel thinking designed to encourage path diversity. DPT rewards the model to develop distinct reasoning strategies by penalizing the prefix similarity of parallel thinking paths, thereby enhancing a more comprehensive exploration of the reasoning space. We conduct various experiments and analyses across multiple reasoning benchmarks to demonstrate the effectiveness of DPT. Results show that DPT successfully outperforms previous parallel thinking methods, achieving state-of-the-art performance over baselines. We validate path diversity as a key element to improve parallel thinking. Our code is available at https://github.com/JiaruQian/DPT.
