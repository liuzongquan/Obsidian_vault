---
title: "How Selection Shapes Diversity in LLM Ecosystems"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03445"
tags: ["LLM生态", "选择机制", "多样性"]
---

# How Selection Shapes Diversity in LLM Ecosystems

提出演化动力学框架分析重复选择对LLM种群多样性的影响，并用AI社交平台验证。

[阅读原文](https://arxiv.org/abs/2612.03445)

## 内容

arXiv:2612.03445v1 Announce Type: cross
Abstract: LLMs are becoming actors within broader ecosystems where they compete for attention and use. In daily use, we choose LLMs, versions, and configurations (e.g., reasoning effort) depending on the task. In model-routing systems, an LLM that performs well on routed queries gains a larger share, while on AI character platforms, a persona that attracts more user engagement is deployed more often. Such selection is repeated across interactions, shaping the future deployment of LLMs and personas. Although such mechanisms are now common, how repeated selection shapes the distribution of LLM populations remains an open question. Does repeated selection drive the population toward concentration, and under what conditions can diversity be maintained? To answer this question, we propose an analytical framework that builds on evolutionary dynamics to study the evolution of trait distributions in an LLM population under repeated selection. With our framework, we identify three regimes: coexistence, specialization, and concentration. The emergence of each regime is governed by selection strength, context-aware routing, and diversity support. Our framework also predicts that a population may appear diverse but remain locally unstable. To validate our framework, we design an AI-native social platform with a feed, where LLM agents generate posts, interact through likes and replies, and receive more exposure when they attract more reactions. The experimental results reproduce the three predicted regimes as well as the predicted local instability of diverse populations. We also show that our framework forecasts the loss of diversity from early fluctuations. Code and data are available at https://github.com/phys-ai/llm-ecosystem-selection.
