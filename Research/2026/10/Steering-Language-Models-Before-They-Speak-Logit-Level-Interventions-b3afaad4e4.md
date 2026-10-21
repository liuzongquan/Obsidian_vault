---
title: "Steering Language Models Before They Speak: Logit-Level Interventions"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2601.10960"
tags: ["SWAI", "logit干预", "可控生成"]
---

# Steering Language Models Before They Speak: Logit-Level Interventions

提出免训练logit空间干预方法SWAI，用语料统计偏置top-K候选，改善可读性礼貌毒性控制。

[阅读原文](https://arxiv.org/abs/2601.10960)

## 内容

arXiv:2601.10960v3 Announce Type: replace
Abstract: Controllable generation requires language models to realize output characteristics such as reading level, politeness, and toxicity. Existing steering methods are often indirect, require access to internal activations, or depend on auxiliary trained models. We propose SWAI, a training-free inference-time method that addresses these limitations by steering directly in logit space using corpus-derived token statistics. SWAI computes z-normalized one-vs-rest log-odds scores from labeled corpora and biases high-scoring tokens only within the model's top-K candidate set, allowing control to favor target-characteristic tokens while preserving contextually plausible choices. Across readability, politeness, and toxicity control, SWAI consistently improves over prompt-based and prior logit-level baselines without modifying model parameters, accessing internal layers, or training an auxiliary model. Selectivity and lookup-table ablations show that the gains come from target-specific statistical scores rather than generic logit perturbation. These results indicate that effective steering does not require learned controllers when the logit intervention is guided by target-specific statistics under high-probability candidates.
