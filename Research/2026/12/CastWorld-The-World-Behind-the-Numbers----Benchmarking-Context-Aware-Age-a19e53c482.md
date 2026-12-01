---
title: "CastWorld: The World Behind the Numbers -- Benchmarking Context-Aware Agentic Time Series Forecasting"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.15262"
tags: ["CastWorld", "时序预测", "Agent基准"]
---

# CastWorld: The World Behind the Numbers -- Benchmarking Context-Aware Agentic Time Series Forecasting

发布CastWorld智能体时序预测基准，覆盖8个领域25个真实数据集并集成49个工具与自适应循环。

[阅读原文](https://arxiv.org/abs/2611.15262)

## 内容

arXiv:2611.15262v3 Announce Type: replace-cross
Abstract: Agentic time series forecasting extends conventional approaches beyond one-shot numerical prediction toward autonomous, context-aware interaction. However, existing benchmarks offer limited integrated support for multidimensional real-world context modeling, a standardized forecasting harness, and systematic evaluation of agentic forecasting. In this paper, we introduce CastWorld, an agentic benchmark for context-aware time series forecasting. First, we enrich 25 real-world datasets across eight domains with exogenous variables, events, domain knowledge, and historical cases using a construction pipeline that jointly assesses scientific validity and predictive utility. Second, a standardized forecasting harness integrates 49 core tools, domain-specific tools, and a state-adaptive loop. The loop tracks forecast versions, allowing intermediate forecasts to guide evidence gathering and new evidence to inform revision and final selection. Third, model-level evaluation assesses forecast quality, process execution, behavioral trustworthiness, and resource efficiency through decision trajectories and forecast-version histories. Also, system-level evaluation compares predictive accuracy across forecasting systems. Experiments reveal that most models exhibit limited capacity for continuous context acquisition during iterative forecasting. Deficiencies in forecasting tool selection and use constrain predictive gains. Forecast self-evaluation is also insufficient for consistently identifying and submitting the best generated forecast version. CastWorld provides a unified foundational platform for evaluating the entire agentic time series forecasting process in real-world environments.
