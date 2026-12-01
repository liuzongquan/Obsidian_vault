---
title: "Model or Scaffold? Decomposing the Ability of AI Coding Agents with Explanatory Item Response Theory"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41619"
tags: ["IRT分解", "编码智能体", "模型-脚手架"]
---

# Model or Scaffold? Decomposing the Ability of AI Coding Agents with Explanatory Item Response Theory

用解释性项目反应理论分解编码智能体能力，模型贡献81%至91%方差，脚手架5%至14%。

[阅读原文](https://arxiv.org/abs/2611.41619)

## 内容

arXiv:2611.41619v1 Announce Type: new
Abstract: A coding agent is a language model inside a scaffold, the program that gives the model its tools, prompts and retries. Leaderboards report one resolve rate per agent and cannot say how much belongs to the model and how much to the scaffold. We frame the question as a cross-classified explanatory item response model: Model, scaffold and the model-scaffold pair are crossed random effects on ability, and tasks are random items. Fitted as a generalized linear mixed model, it gives a variance partition, a likelihood ratio test of additivity, and standard errors for abilities and predictions. We apply it to simulated leaderboards, 166 runs of SWE-bench Verified and 143 runs of Terminal-Bench 2.0. On all SWE-bench runs, model and scaffold are largely confounded, because most models appear in only one scaffold. Where models and scaffolds cross, the model carries 81% to 91% of the ability variance, the scaffold 5% to 14% and the pair 4% to 5%. Ability is not strictly additive, but the departure is small: A held-out run is predicted from its model and scaffold within 4 to 7 percentage points. Adaptive testing recovers full-benchmark ability from 25 tasks with a correlation of .98.
