---
title: "Paved with True Intents: Intent-Aware Training Improves LLM Safety Classification Across Training Regimes"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-19T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.27210"
tags: ["AIMS", "意图建模", "安全分类器"]
---

# Paved with True Intents: Intent-Aware Training Improves LLM Safety Classification Across Training Regimes

构建1724条难例的AIMS意图标注数据集，显示显式建模用户意图可提升多训练范式下的LLM安全分类表现，GRPO奖励意图忠实度最优。

[阅读原文](https://arxiv.org/abs/2606.27210)

## 内容

arXiv:2606.27210v2 Announce Type: replace
Abstract: We argue that safety classifiers should model user intent as an explicit signal between the prompt and the final label. To study this, we introduce AIMS, a human-annotated dataset of 1,724 difficult safety prompts, each paired with an intent description and harm label. We use AIMS to evaluate intent-aware training across supervised fine-tuning, preference learning, reasoning distillation, and reinforcement learning. Despite its size, AIMS enables competitive safety classifiers across training regimes: DPO from model-generated intent errors improves over SFT, and intent-conditioned distillation outperforms reasoning-only distillation in most teacher-student pairs. Most notably, directly rewarding intent faithfulness with GRPO yields the strongest average performance across five external safety benchmarks, while our intent-aware models form the inference latency-F1 Pareto frontier. These results show that faithful intent modeling is a compact, high-quality supervision signal for more robust safety classifiers.
