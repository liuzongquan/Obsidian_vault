---
title: "Chain of Faith: Policy-Internal Rewards for Reasoning Reliance"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.02672"
tags: ["CoF", "推理依赖", "GRPO"]
---

# Chain of Faith: Policy-Internal Rewards for Reasoning Reliance

比较四种策略内部奖励以促使模型依赖思维链，发现可提高对推理编辑的依赖但准确率与鲁棒性存在权衡。

[阅读原文](https://arxiv.org/abs/2611.02672)

## 内容

arXiv:2611.02672v1 Announce Type: new
Abstract: Chain-of-thought (CoT) explanations can sound plausible while having little influence on a model's final answer. We study four rewards that use the policy's own signals to encourage reliance on generated reasoning: gradient sensitivity, confidence gaps, progressive confidence gains, and reasoning--prompt swaps. We add each reward to group relative policy optimization (GRPO) and evaluate two small instruction-tuned models on GSM8K and StrategyQA using reasoning edits, paraphrases, and prompt hints. Several configurations increase answer reliance to reasoning edits, while effects on accuracy and paraphrase robustness vary. We also observe answer copying at a high reward weight and high reliance in decomposition settings with poor task accuracy. The study compares practical objectives for reasoning reliance, confirms the trade-off between reliance and performance, and proposes four lightweight rewards that can improve reasoning reliance.
