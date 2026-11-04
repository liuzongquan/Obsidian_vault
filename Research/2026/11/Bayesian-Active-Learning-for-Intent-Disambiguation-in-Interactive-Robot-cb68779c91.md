---
title: "Bayesian Active Learning for Intent Disambiguation in Interactive Robot Planning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.34270"
tags: ["意图消歧", "STL规范", "贝叶斯主动学习"]
---

# Bayesian Active Learning for Intent Disambiguation in Interactive Robot Planning

将澄清建模为对STL任务规范的主动学习，用LLM生成候选规范与问题，贝叶斯优化选查询后交由形式化规划器。

[阅读原文](https://arxiv.org/abs/2609.34270)

## 内容

arXiv:2609.34270v2 Announce Type: replace-cross
Abstract: Interactive robot planning requires robots to infer and execute human intentions from natural language instructions that are often ambiguous, incomplete, or underspecified. Although large language models (LLMs) provide a powerful interface for clarification, relying on the generative model to drive an multi-turn conversation can introduce systematic failures. We propose a Bayesian framework that treats clarification as an active learning problem over grounded Signal Temporal Logic (STL) task specifications. Our method uses LLMs to initialize candidate formal specifications and translate informative contrasts into natural-language clarification questions, while Bayesian optimization maintains uncertainty estimation over user intent and selects queries that maximize information gain. After convergence, the inferred STL specification is passed to a formal planner to synthesize a verifiable robot trajectory. Across four simulated and real-world task domains, our approach generally achieves higher task satisfaction and requires fewer clarification rounds than LLM baselines, while helping smaller models close the performance gap against larger reasoning models.
