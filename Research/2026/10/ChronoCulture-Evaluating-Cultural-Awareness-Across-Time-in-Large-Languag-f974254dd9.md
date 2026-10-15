---
title: "ChronoCulture: Evaluating Cultural Awareness Across Time in Large Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.20472"
tags: ["ChronoCulture", "文化感知", "时间"]
---

# ChronoCulture: Evaluating Cultural Awareness Across Time in Large Language Models

构建基于72国纵向调查的ChronoCulture基准，发现LLM能预测某时点态度却难以捕捉态度随时间的变化。

[阅读原文](https://arxiv.org/abs/2610.20472)

## 内容

arXiv:2610.20472v1 Announce Type: new
Abstract: Cultural attitudes and social norms evolve over time, yet most cultural benchmarks for large language models (LLMs) treat culture as a static attribute of a country or region. We introduce ChronoCulture, a benchmark of 10,360 temporal pairs built from longitudinal survey data across 72 countries. Each pair contains the same survey question asked in the same country in an older and a newer year, with full population response distributions as ground truth. Across six LLMs, we find that models can often predict a country's attitudes at one point in time but do not reliably capture how those attitudes change. Their predictions for different years tend to stay close together, failing to capture much of the observed change. Specifying the intended year in the prompt also offers little overall improvement in alignment with survey responses. These findings suggest that models often present a largely static picture of cultural attitudes, highlighting the need to evaluate cultural awareness across time.
