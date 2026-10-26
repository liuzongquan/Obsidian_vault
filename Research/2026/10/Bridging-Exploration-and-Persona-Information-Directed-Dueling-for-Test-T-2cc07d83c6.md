---
title: "Bridging Exploration and Persona: Information-Directed Dueling for Test-Time Agent Personalization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-10-26T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.24385"
tags: ["persona选择", "测试时个性化", "dueling bandit"]
---

# Bridging Exploration and Persona: Information-Directed Dueling for Test-Time Agent Personalization

提出ID-TAP神经对决bandit框架，用二元比较信号在大型persona空间做测试时个性化选择。

[阅读原文](https://arxiv.org/abs/2610.24385)

## 内容

arXiv:2610.24385v2 Announce Type: replace
Abstract: Effective test-time personalization requires LLM agents to adapt to query-dependent user preferences from lightweight interaction. We study persona selection with binary comparisons between candidate responses as the online signal. We present ID-TAP, a scalable, IDS-inspired neural dueling-bandit framework for large discrete persona spaces. ID-TAP combines a query-conditioned neural utility model with a lightweight Bradley-Terry explorer, and transfers comparison evidence across related queries through similarity-weighted warm starts. The neural model shares statistical strength across queries while preserving query-specific scores, and efficient BT updates score hypothetical challengers. Across seven user-conditioned generation benchmarks under reference- and model-based preference simulators, ID-TAP achieves the strongest aggregate performance among the evaluated baselines within a fixed ten-round comparison budget. These results support information-directed challenger selection as an effective design for test-time persona adaptation.
