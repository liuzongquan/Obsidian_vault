---
title: "What Matters in Quality-Aware VLA Pretraining: A Benchmark and Empirical Study"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.18869"
tags: ["AXIS-Bench", "VLA预训练", "示范质量"]
---

# What Matters in Quality-Aware VLA Pretraining: A Benchmark and Empirical Study

系统比较VLA预训练中示范质量的加权、过滤与条件化用法，发布AXIS-Bench，真机实验中仿真预训练将成功率从9.6%提至31.7%。

[阅读原文](https://arxiv.org/abs/2610.18869)

## 内容

arXiv:2610.18869v1 Announce Type: cross
Abstract: How should demonstration quality be used during vision-language-action (VLA) pretraining to improve performance after target-task fine-tuning? We compare weighting, filtering, and conditioning across reward definitions and label granularities using 5,000 naturally suboptimal human demonstrations and 24 target tasks. Within each VLA, we match demonstrations and training budgets. Additional comparisons examine pretraining data size and the roles of quality tags during fine-tuning and inference. Across three VLAs, we find that approach-aware episode conditioning improves mean success over plain behavioral cloning; conditioning and filtering favor episode and chunk labels, respectively, on average, with model-dependent reversals; and constant-tag fine-tuning improves mean success after conditioned pretraining with either tagged or untagged inference. We introduce AXIS-Bench to support these controlled comparisons. Built on crowdsourced simulation demonstrations, it provides recorded object and contact states for recomputing quality labels on shared trajectories. Replayable trajectories support workspace-aligned rendering and user-defined real-world target tasks. In our real-world experiment, simulation pretraining raises success from 9.6\% to 31.7\%. Project page: https://axis-bench.github.io/.
