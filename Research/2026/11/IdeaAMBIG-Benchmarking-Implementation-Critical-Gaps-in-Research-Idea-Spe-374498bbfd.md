---
title: "IdeaAMBIG: Benchmarking Implementation-Critical Gaps in Research-Idea Specifications"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 75
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.10539"
tags: ["IdeaAMBIG", "缺陷定位", "研究想法"]
---

# IdeaAMBIG: Benchmarking Implementation-Critical Gaps in Research-Idea Specifications

发布IdeaAMBIG基准660例，评估LLM判断研究想法可实现性，最佳模型缺陷召回仅9.6%。

[阅读原文](https://arxiv.org/abs/2609.10539)

## 内容

arXiv:2609.10539v2 Announce Type: replace
Abstract: A research idea may be novel and scientifically plausible, yet its proposed method may remain insufficiently specified for faithful implementation. We study codification readiness: whether a research-method specification provides sufficient information for faithful implementation without unsupported assumptions. We introduce IdeaAMBIG, a benchmark of 660 evidence-grounded instances comprising 163 real-world gaps from reproducibility reports and GitHub issues and 497 controlled synthetic gaps injected into codification-ready references. IdeaAMBIG evaluates three capabilities: codification-readiness assessment, defect localization, and clarification action generation, separating defect discovery from clarification given the defect. Across 13 LLMs, the best model achieves 9.6% Macro Defect Recovery Rate on real-world instances. When given the annotated defect, it achieves 80.6% Macro Clarification Action Success Rate. These results identify defect discovery as a key bottleneck for research automation, with models better able to formulate clarification actions once the defect is known.
