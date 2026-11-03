---
title: "Automated Reformulation of Robust Optimization via Memory-Augmented Large Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.11813"
tags: ["AutoREM", "鲁棒优化", "经验记忆"]
---

# Automated Reformulation of Robust Optimization via Memory-Augmented Large Language Models

提出AutoRO-Bench基准与免调优记忆增强框架AutoREM，通过反思失败轨迹构建经验记忆，提升鲁棒优化重构的准确率与效率。

[阅读原文](https://arxiv.org/abs/2605.11813)

## 内容

arXiv:2605.11813v2 Announce Type: replace
Abstract: Robust optimization (RO) provides a principled framework for decision-making under uncertainty, but its practical use is often limited by the need to manually reformulate uncertain optimization models into tractable deterministic counterparts. Recent large language models (LLMs) have been shown promising for automating optimization formulation, yet RO reformulation remains challenging because it requires precise multi-step reasoning and mathematically consistent transformations. To facilitate systematic evaluation of LLM-based reformulation, for which no dedicated benchmark currently exists, we develop AutoRO-Bench, a benchmark featuring an automated data generation pipeline for the core RO reformulation task and a curated dataset for the RO application task. To address the reformulation challenge, we propose Automated Reformulation with Experience Memory (AutoREM), a tuning-free memory-augmented framework that autonomously builds a structured textual experience memory by reflecting on past failed trajectories through a tailored offline adaptation procedure. AutoREM requires neither domain-specific expert knowledge nor parameter updates, and the resulting memory readily transfers across different base LLMs. Experimental results show that AutoREM consistently improves the accuracy and efficiency of RO reformulation across in-distribution datasets, out-of-distribution datasets, and diverse base LLMs.
