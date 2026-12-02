---
title: "Agent-R: Making More Evidence Matter in Agentic Multi-Path Recommendation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01134"
tags: ["Agent-R", "多智能体推荐", "Recall@10"]
---

# Agent-R: Making More Evidence Matter in Agentic Multi-Path Recommendation

提出多智能体推荐框架Agent-R，由规划与排序双智能体协同，Recall@10平均相对提升17.8%。

[阅读原文](https://arxiv.org/abs/2612.01134)

## 内容

arXiv:2612.01134v1 Announce Type: cross
Abstract: Modern recommender systems leverage heterogeneous recommendation pathways to capture different aspects of user preferences, while large language models (LLMs) offer new opportunities for contextual understanding and personalized decision-making. However, richer recommendation evidence does not necessarily translate into better recommendations: relevant items may be overlooked during candidate selection, while retrieved items may remain under-ranked due to insufficient contextual preference modeling. This raises a central challenge for agentic multi-path recommendation: how to effectively coordinate heterogeneous recommendation evidence and translate it into personalized decisions. To address this challenge, we propose Agent-R, a multi-agent recommendation framework that connects two complementary processes: candidate consideration and contextual preference refinement. Specifically, a Planning Agent coordinates heterogeneous recommendation pathways to adapt candidate selection under a fixed budget, while a Ranking Agent leverages user memory, contextual information, and existing recommendation signals to refine personalized rankings. Extensive experiments across diverse recommendation domains demonstrate that Agent-R improves candidate coverage and ranking quality, achieving an average relative improvement of 17.8% in Recall@10 over the strongest multi-route fusion baselines. Further analyses reveal how candidate adaptation and contextual ranking contribute to final recommendations by discovering relevant items and refining personalized preferences.
