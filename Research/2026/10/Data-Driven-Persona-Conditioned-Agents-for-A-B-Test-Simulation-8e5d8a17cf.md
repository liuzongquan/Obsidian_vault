---
title: "Data-Driven Persona-Conditioned Agents for A/B Test Simulation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.01038"
tags: ["A/B测试模拟", "数据驱动人设", "智能体"]
---

# Data-Driven Persona-Conditioned Agents for A/B Test Simulation

提出用数据驱动人设LLM智能体模拟A/B测试结果，在40个测试上方向准确率达0.75-0.80。

[阅读原文](https://arxiv.org/abs/2609.01038)

## 内容

arXiv:2609.01038v2 Announce Type: replace
Abstract: A/B testing is the gold standard for evaluating product changes, but each experiment requires real user traffic, engineering effort, and weeks of measurement. We propose a simulation framework that predicts A/B test outcomes using LLM-powered agents conditioned on data-driven personas grounded in real user behavioral signals. Unlike prior work that relies on synthetic or rule-based personas, our agents are constructed from anonymized behavioral data - activity patterns, engagement signals, and inferred demographics - enabling more faithful population modeling. We frame A/B test simulation as a structured question task and systematically study (i) question design formats, (ii) the impact of persona data source and domain alignment, (iii) the trade-off between per-persona behavioral depth and population diversity, and (iv) efficient population subsampling. On a benchmark of 40 A/B tests spanning two metric types, our best configuration achieves 0.75-0.80 directional accuracy depending on the test metric, demonstrating that data-driven personas are a viable path toward fast, low-cost experiment pre-screening.
