---
title: "Health-SCORE: Improving Open-Ended Health LLMs Using Scalable Rubric-Based Rewards"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2601.18706"
tags: ["Health-SCORE", "元评分标准", "医疗RL"]
---

# Health-SCORE: Improving Open-Ended Health LLMs Using Scalable Rubric-Based Rewards

提出可复用的元评分标准框架Health-SCORE，作为开放式医疗问答的强化学习奖励与推理期提示，效果接近人工实例级奖励。

[阅读原文](https://arxiv.org/abs/2601.18706)

## 内容

arXiv:2601.18706v3 Announce Type: replace
Abstract: Reinforcement learning is a powerful approach for improving language models, but applying it to open-ended domains such as healthcare remains challenging because high-quality responses are often multidimensional, context-dependent, and difficult to capture with a single reward signal. Rubrics offer a natural form of supervision by providing a structured representation of the criteria that define a strong response. Existing rubric-based approaches, however, often rely on instance-specific criteria, creating two important limitations: (1) such rubrics are typically unavailable for unseen examples at test time; and (2) constructing new rubrics for every instance incurs substantial reward design costs. We introduce Health-SCORE, a scalable framework that captures recurring principles of response quality in the form of reusable meta-rubrics. Rather than relying on manually constructed instance-level criteria, Health-SCORE captures generalizable principles that can be applied across examples, tasks, and healthcare datasets. These meta-rubrics support two forms of model improvement: they can serve as structured, safety-aware reward signals for reinforcement learning during post-training, and they can be incorporated directly into prompts to guide model behavior at inference time. Across several open-ended healthcare benchmarks, models trained with Health-SCORE achieve performance competitive with models trained using human-authored instance-level rewards, while substantially reducing reward-design costs and improving generalizability.
