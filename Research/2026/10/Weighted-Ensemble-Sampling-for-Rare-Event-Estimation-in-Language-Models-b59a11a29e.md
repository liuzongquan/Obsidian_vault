---
title: "Weighted Ensemble Sampling for Rare-Event Estimation in Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19202"
tags: ["Weighted Ensemble", "稀有事件估计", "蒙特卡洛采样"]
---

# Weighted Ensemble Sampling for Rare-Event Estimation in Language Models

提出免训练Weighted Ensemble框架，仅从原始语言模型采样并周期性把预算重分配到更可能触发稀有事件的prefix，利用LLM内部表征作引导信号。

[阅读原文](https://arxiv.org/abs/2610.19202)

## 内容

arXiv:2610.19202v1 Announce Type: new
Abstract: Rare but severe failures of large language models can become practically significant at deployment scale. Estimating their probabilities with direct Monte Carlo sampling is highly inefficient, while proposal-based methods typically require auxiliary learning of an additional proposal distribution. We introduce \textbf{Weighted Ensemble (WE)}, a training-free framework for rare-event estimation in language models. WE samples exclusively from the original language model and improves upon direct Monte Carlo by periodically reallocating the sampling budget toward prefixes that appear more likely to reach the target rare event. To guide this reallocation without learning a separate proposal distribution, we exploit internal LLM representations as prefix-level signals and empirically validate their effectiveness. We provide a theoretical analysis of the proposed algorithm. Experiments on safety-related tasks spanning both small-scale and modern large-scale LLMs demonstrate that WE improves the efficiency and reliability of rare-event probability estimation.
