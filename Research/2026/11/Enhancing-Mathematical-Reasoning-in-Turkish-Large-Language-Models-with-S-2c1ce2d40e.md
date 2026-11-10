---
title: "Enhancing Mathematical Reasoning in Turkish Large Language Models with Search-Based Inference and Model Merging"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.10800"
tags: ["土耳其语数学", "模型合并", "MCTS"]
---

# Enhancing Mathematical Reasoning in Turkish Large Language Models with Search-Based Inference and Model Merging

结合LoRA微调、线性权重合并与MCTS搜索，土耳其语GSM8K最高达0.63。

[阅读原文](https://arxiv.org/abs/2611.10800)

## 内容

arXiv:2611.10800v1 Announce Type: cross
Abstract: We improve Turkish mathematical reasoning in Large Language Models by combining LoRA fine-tuning, weight-space model merging, and search-based inference. Using Turkish-Llama 8B-DPO with Turkish translations of MetaMath, NuminaMath, and TigerLab, we find data quality beats scale (Mix-30k best among fine-tuned; large MetaMath underperforms). Linear merging delivers the largest gains (GSM8K up to 0.63), while Ties is modest and Breadcrumbs/Slerp degrade. Search with MCTS and Tree of Thoughts improves mean LLM-judge scores for reasoning quality on a 0-100 scale. Limitations include machine translation, limited scale, and search stochasticity.
