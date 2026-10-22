---
title: "A Robust Evaluation of Probe Robustness: Lessons for Reliable OOD Uncertainty Quantification"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2604.11662"
tags: ["ProbeDrift", "不确定性估计", "OOD"]
---

# A Robust Evaluation of Probe Robustness: Lessons for Reliable OOD Uncertainty Quantification

提出ProbeDrift框架训练2000余个探针系统评测不确定性探针鲁棒性，发现现有方法在远OOD场景下明显失效。

[阅读原文](https://arxiv.org/abs/2604.11662)

## 内容

arXiv:2604.11662v3 Announce Type: replace
Abstract: Recent work has shown that the hidden states of large language models contain signals useful for uncertainty estimation, motivating a growing interest in efficient probe-based approaches. Yet it remains unclear how robust existing methods are, with prior work reporting conflicting conclusions under substantially different evaluation settings. We address this by introducing ProbeDrift, a systematic evaluation framework for supervised uncertainty probes covering a wide range of OOD settings across models, tasks, and distributional shifts. Using ProbeDrift, we train over 2,000 probes to disentangle the effect of key design choices, showing poor robustness of current methods beyond near-OOD settings. We find that robustness is driven by design decisions that have a largely invisible effect in-distribution, including the choice of feature type, aggregation strategy, and training signal. We argue that robust uncertainty estimation requires robust evaluation. To support this, we release ProbeDrift as a lightweight Python library that contains the train and test splits underpinning our extensive evaluation. We also show how insights from our evaluation can directly lead to more robust methods through a simple Hybrid Back-Off (HBO) strategy.
