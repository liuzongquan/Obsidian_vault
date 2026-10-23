---
title: "Memory-Aware Reward Modeling: Learning Human Preferences for LLM Memory Use"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.31272"
tags: ["记忆奖励模型", "用户偏好", "ChatGPT记忆"]
---

# Memory-Aware Reward Modeling: Learning Human Preferences for LLM Memory Use

基于87名用户约1000组成对判断发现记忆条件化回复并不总被偏好，提出记忆感知奖励模型，偏好预测准确率72.8%。

[阅读原文](https://arxiv.org/abs/2610.31272)

## 内容

arXiv:2610.31272v1 Announce Type: cross
Abstract: Memory enables language model assistants to maintain continuity across sessions and generate personalized responses, but knowing more about a user does not necessarily produce responses they prefer. Existing evaluations assess memory capabilities without directly establishing whether memory use benefits the user. To study this gap, we collect approximately 1,000 pairwise judgments from 87 participants using their own ChatGPT queries and personal memories. We find that memory-conditioned responses are not consistently preferred over responses generated without memory and in some cases, users strongly prefer the latter. Automatic evaluators also show limited agreement with users and favor memory-conditioned responses substantially more often than users do. Motivated by these gaps, we introduce a memory-aware reward model that learns from user judgments, achieving 72.8\% preference prediction accuracy and outperforming the existing baselines. Our findings motivate evaluation and optimization objectives that align memory use with the preferences of the people whose information is being used.
