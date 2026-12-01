---
title: "Causal Discovery Bench: Can LLMs Autonomously Conduct Effective Experiments?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.09934"
tags: ["Causal-Discovery-Bench", "实验设计", "因果发现"]
---

# Causal Discovery Bench: Can LLMs Autonomously Conduct Effective Experiments?

构建可验证沙盒基准，用6727个episode评估13个模型的自主实验设计与因果发现，94.4%的错误归于实验设计。

[阅读原文](https://arxiv.org/abs/2611.09934)

## 内容

arXiv:2611.09934v2 Announce Type: replace-cross
Abstract: As large language model (LLM) agents are adopted for autonomous research, they must not only reason over existing evidence, but also design informative experiments, allocate resources, analyze sequential observations, and decide when to stop and conclude. Yet these capabilities remain poorly measured. We introduce Causal-Discovery-Bench, a verifiable sandbox with configurable linear and nonlinear causal structure and resource constraints to evaluate sequential experimental design, causal discovery, and treatment-effect estimation without domain-semantic cues. Across 6,727 episodes (3,802 linear and 2,925 nonlinear) with 13 models from 5 vendors, we analyze agent behavior along 40 metrics in seven families. Performance shows a four-level difficulty hierarchy spanning single-experiment design, sequential exploration of causal relationships, resource-aware experimentation balancing cost and statistical power, and autonomous resolution of conflicting evidence. We find a substantial gap between inferring causation from curated evidence and discovering it through autonomous experimentation: agents' trajectories attribute 94.4% of attributed errors in the linear setting (84.5% nonlinear) to experimental design rather than downstream inference, corroborated by our ablations. Moreover, among episodes with stored observational rows, agents had sufficient data to identify the causal parents yet failed to construct an estimator in 80% of linear cases (68% nonlinear). Larger budgets mainly improve coverage without ensuring controlled experimentation in the linear setting, but increase controlled experiments and reduce dose-response estimation errors in the nonlinear setting. In contrast, basic statistical tools substantially improve performance across multiple model families, while advanced tools provide little additional benefit when models lack prerequisite lower-level capabilities.
