---
title: "Train at Moving Edge: Online-Verified Prompt Selection for Efficient RL Training of Large Reasoning Model"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2603.25184"
tags: ["HIVE", "GRPO", "提示筛选"]
---

# Train at Moving Edge: Online-Verified Prompt Selection for Efficient RL Training of Large Reasoning Model

利用历史奖励轨迹与提示熵做双阶段筛选，只选高收益提示做rollout，提升RL训练数据效率。

[阅读原文](https://arxiv.org/abs/2603.25184)

## 内容

arXiv:2603.25184v4 Announce Type: replace-cross
Abstract: Reinforcement learning (RL) has become essential for post-training large language models (LLMs) in reasoning tasks. While scaling rollouts can stabilize training and enhance performance, the computational overhead is a critical issue. In algorithms like GRPO, multiple rollouts per prompt incur prohibitive costs, as a large portion of prompts provide negligible gradients and are thus of low utility. To address this problem, we investigate how to select high-utility prompts before the rollout phase. Our experimental analysis reveals that sample utility is non-uniform and evolving: the strongest learning signals concentrate at the ``learning edge", the intersection of intermediate difficulty and high uncertainty, which shifts as training proceeds. Motivated by this, we propose HIVE (History-Informed and online-VErified prompt selection), a dual-stage framework for data-efficient RL. HIVE utilizes historical reward trajectories for coarse selection and employs prompt entropy as a real-time proxy to prune instances with stale utility. By evaluating HIVE across multiple math reasoning benchmarks and models, we show that HIVE yields significant rollout efficiency without compromising performance.
