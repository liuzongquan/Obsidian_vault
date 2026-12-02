---
title: "One Forecast, One World: Adaptive Evidence Reasoning for Context-Aware Time Series Forecasting"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01737"
tags: ["AdaCast", "时间序列预测", "证据推理"]
---

# One Forecast, One World: Adaptive Evidence Reasoning for Context-Aware Time Series Forecasting

提出AdaCast智能体式时间序列预测框架，按实例诊断证据缺口并选择性检索验证；实验显示按需证据优于统一信息增强。

[阅读原文](https://arxiv.org/abs/2612.01737)

## 内容

arXiv:2612.01737v1 Announce Type: new
Abstract: Time series forecasting (TSF) is fundamental to decision-making across a wide range of real-world systems. Recent large language model (LLM)-driven TSF methods increasingly augment historical signals with richer contextual information, implicitly assuming that more information improves forecasting performance. However, our empirical investigation challenges this assumption, revealing substantial instance-level predictive heterogeneity: even within the same domain, evidence needs vary across forecasting instances. Uniform information enrichment may instead introduce redundancy, interference, and error propagation. Motivated by this observation, we reformulate LLM-driven TSF as an adaptive evidence reasoning process and propose AdaCast, a state-evolving agentic forecasting framework. AdaCast constructs a hierarchical candidate evidence space covering temporal features, evolution rules, and reasoning experiences, and maintains an explicit forecasting state through an adaptive reasoning loop that diagnoses evidence gaps and determines which evidence to retrieve, filter, integrate, and verify, as well as when to stop. By preparing broadly but reasoning selectively, AdaCast adapts evidence composition and reasoning to each forecasting instance. Extensive experiments demonstrate strong performance against competitive baselines, while further analyses validate adaptive evidence selection and stopping and reveal interpretable evidence utilization patterns. These results suggest that effective context-aware forecasting requires the right evidence for each forecasting instance, rather than simply more evidence. Our code is available at https://github.com/Xiaoyu-Tao/AdaCast.
