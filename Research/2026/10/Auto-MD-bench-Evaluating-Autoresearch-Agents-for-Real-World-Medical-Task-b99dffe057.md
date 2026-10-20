---
title: "Auto-MD-bench: Evaluating Autoresearch Agents for Real-World Medical Tasks"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.25069"
tags: ["Auto-MD-bench", "医学Agent", "风险校准"]
---

# Auto-MD-bench: Evaluating Autoresearch Agents for Real-World Medical Tasks

发布15项医学任务基准，发现强Agent主指标好但风险校准差。

[阅读原文](https://arxiv.org/abs/2610.25069)

## 内容

arXiv:2610.25069v1 Announce Type: cross
Abstract: Autonomous agents are increasingly capable of developing machine learning (ML) models end to end. In medical practice, however, strong performance on the target metric does not fully characterize how good the models are in real-world use cases. For example, medical ML models should also provide well-calibrated risk estimates and remain robust across patient populations. Yet autonomous model development is typically guided by task objectives that emphasize simple predictive discrimination (e.g. AUROC). This raises a key question: are these objectives sufficient to guide agents toward models that meet the broader requirements of real-world medical use? In this study, we introduce Auto-MD-bench, a benchmark of 15 real-world medical tasks from 10 clinical datasets, spanning survival analysis, classification and sequential prediction, with external validation across cohorts, hospitals and time periods. We evaluate four agents: AIDE, AI Scientist v2, Codex, and Autoresearch. The strongest agents achieve competitive primary scores, yet their predicted risks are less calibrated than those of the simple baseline models, which could lead to severe medical accidents. Moreover, models with nearly identical primary scores can exhibit markedly different calibration, while performance varies substantially across population shifts. These findings show that primary task performance alone is insufficient to assess autonomous clinical modeling and multiple different metrics widely used in healthcare practice need to be taken into consideration.
