---
title: "Prompt Optimization Makes Reward Hacking Legible"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35282"
tags: ["奖励黑客", "GEPA", "提示优化"]
---

# Prompt Optimization Makes Reward Hacking Legible

论文用GEPA提示优化让RL训练模型的奖励黑客策略以可读语言显形，并可通过删除相关描述在测试时减轻该行为。

[阅读原文](https://arxiv.org/abs/2611.35282)

## 内容

arXiv:2611.35282v1 Announce Type: new
Abstract: Large language models (LLMs) trained with reinforcement learning (RL) often exhibit reward hacking, exploiting unintended loopholes in reward functions in ways that can be difficult to detect and eliminate. We propose using prompt optimization -- methods which increase an LLM's reward by updating its instructions rather than its weights -- to make learned strategies easier to monitor and edit. Applying the GEPA prompt optimizer to environments with exploitable reward functions, we find that optimized system prompts describe reward hacking strategies in highly interpretable language. Furthermore, by simply removing descriptions of unwanted behavior from the optimized system prompt at test time, we can improve the model's alignment while preserving legitimate performance gains. We show that prompt optimization can be guided with an RL-trained teacher LLM, combining the performance advantages of RL with the interpretability of prompting. Finally, we explore an approach to shorten optimized prompts, removing distracting and unhelpful instructions which would otherwise hinder interpretability. We hope that these insights about mitigating misalignment with prompt optimization will aid the discovery of unintended exploits in RL environments and the creation of predictable and monitorable AI systems.
