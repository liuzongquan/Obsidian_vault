---
title: "Jev for Scientific Decisions: Evaluating Semantic Choices and Their Consequences"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.24965"
tags: ["Jev", "语义决策", "科学工作流"]
---

# Jev for Scientific Decisions: Evaluating Semantic Choices and Their Consequences

评估Jev作为科学语义决策组件，在十个案例中比较十二种模型配置的语义选择与下游结果。

[阅读原文](https://arxiv.org/abs/2609.24965)

## 内容

arXiv:2609.24965v3 Announce Type: replace-cross
Abstract: Scientific workflows often require choosing among known relations before a deterministic calculation can proceed. Whether observations share a culture, treatment or reference standard can change the scientific meaning of the resulting count or comparison. We evaluate Jev as a semantic decision component using a harness that follows its documented guidance and assigns arithmetic to code. The study compares twelve model configurations on twenty source-grounded Choices across ten scientific cases, each repeated five times. We measure semantic selections, downstream outputs and final claim labels separately. Jev matched five other configurations at complete semantic correctness and achieved the lowest observed median latency among successful responses. Across three comparison models, seven wrong selections on one culture-history question changed downstream counts while preserving the correct final label. These results identify a useful role for Jev in prepared scientific decision tasks and show why evaluating that role requires checking the relations and quantities that a workflow will reuse.
