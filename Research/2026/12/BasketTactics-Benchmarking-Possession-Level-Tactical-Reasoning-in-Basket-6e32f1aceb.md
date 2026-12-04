---
title: "BasketTactics: Benchmarking Possession-Level Tactical Reasoning in Basketball"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40744"
tags: ["BasketTactics", "战术推理", "篮球"]
---

# BasketTactics: Benchmarking Possession-Level Tactical Reasoning in Basketball

构建1968个回合、近4万问答对的篮球战术推理基准，评测10个零样本多模态模型的前瞻与复盘能力。

[阅读原文](https://arxiv.org/abs/2611.40744)

## 内容

arXiv:2611.40744v2 Announce Type: replace
Abstract: Understanding basketball tactics requires reasoning about how coordinated actions and defensive responses shape a possession. Such reasoning also requires assessing tactical execution separately from scoring outcomes, since a favorable opportunity may end in a miss while a disrupted play may still score. However, existing sports benchmarks provide limited assessment of these requirements and rarely pair anticipation with retrospective analysis of the same possession. We introduce BasketTactics, a benchmark comprising 1,968 basketball possessions and 39,954 question-answer pairs. Given video prefixes ending at task-specific observation cutoffs, models predict actions, tactics, and possession outcomes, identify participating players, and justify predictions using only observed evidence. Using complete videos of the same possessions, models reconstruct offensive and defensive execution, assess tactical objective attainment separately from scoring outcomes, and provide diagnoses and adjustment recommendations. Evaluation of ten zero-shot multimodal large language models and one fine-tuned variant reveals difficulties in anticipating possession development and reconstructing offensive and defensive execution. Error analysis identifies incomplete evidence in predictive explanations and visual perception errors in retrospective reviews.
