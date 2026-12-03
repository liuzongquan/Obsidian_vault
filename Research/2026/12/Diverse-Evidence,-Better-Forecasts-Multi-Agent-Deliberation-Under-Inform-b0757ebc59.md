---
title: "Diverse Evidence, Better Forecasts: Multi-Agent Deliberation Under Information Asymmetry"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.01661"
tags: ["InfoDelphi", "信息不对称", "多智能体预测"]
---

# Diverse Evidence, Better Forecasts: Multi-Agent Deliberation Under Information Asymmetry

提出信息不对称的多智能体审议框架InfoDelphi，在两个预测基准上Brier分数分别优于最强基线13%和18%。

[阅读原文](https://arxiv.org/abs/2607.01661)

## 内容

arXiv:2607.01661v2 Announce Type: replace
Abstract: Multi-agent systems are increasingly used for forecasting future events, as deliberation among multiple LLMs is believed to improve reasoning and calibration. Yet existing approaches overlook a critical design choice: what information each agent receives. When all agents are given identical evidence, deliberation collapses into herding rather than genuine belief revision, leaving multi-agent systems little better than a single agent. We identify this as a fundamental gap and propose designed information asymmetry to close it: by partitioning evidence into a shared public pool and disjoint private subsets, we give each agent exclusive knowledge that can reach others only through deliberation. We theoretically show that public/private evidence partitioning reduces inter-agent error correlation, and instantiate this principle in InfoDelphi, a framework combining relevance-aware evidence routing, rationale-based iterative deliberation, and calibrated asymmetric-shrinkage aggregation. On PolyGym, a benchmark of 250 binary questions from real-world prediction markets, and on FutureX, InfoDelphi beats the strongest baseline by 13% and 18% in Brier score. Ablation experiments confirm that removing information asymmetry eliminates most of the deliberation gains, so input diversity, not deliberation alone, drives the improvement.
