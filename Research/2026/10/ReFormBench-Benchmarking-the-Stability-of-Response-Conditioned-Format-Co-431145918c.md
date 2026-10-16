---
title: "ReFormBench: Benchmarking the Stability of Response-Conditioned Format Correction in Large Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19693"
tags: ["ReFormBench", "格式纠正", "指令遵循"]
---

# ReFormBench: Benchmarking the Stability of Response-Conditioned Format Correction in Large Language Models

发布基于模型自身无约束回答的格式纠正基准 ReFormBench，十个模型 EMCR 介于 34.04%-64.72%。

[阅读原文](https://arxiv.org/abs/2610.19693)

## 内容

arXiv:2610.19693v1 Announce Type: new
Abstract: Reliable use of large language models requires responses to satisfy formatting requirements across changing instructions. Standard compliance scores do not distinguish preserving a model's observed format from correcting it, or reveal whether that correction holds across variants. We introduce ReFormBench, a benchmark that uses each model's unconstrained response to the same question as its formatting baseline. It links targets by feature and require/forbid mode, evaluating their instantiated requirements across variants. ReFormBench comprises 5,000 difficulty-screened three-constraint test instances derived from 910 source questions and covering 66 formatting features. TCPR measures complete instruction compliance, while EMCR measures individual and joint correction of targets opposed to the annotated baseline state. Across ten models, EMCR ranges from 34.04% to 64.72%, and the highest three-target correction estimate is 50.02%. Compliance and correction scores yield different model rankings and task-level profiles. A prompting experiment on Qwen3.5-9B improves both metrics, and the catalog covers over 95% of extracted instances on four additional models. ReFormBench makes response-conditioned correction across instruction variants a measurable dimension of format following. The code and data are available at https://anonymous.4open.science/r/ReFormBench/.
