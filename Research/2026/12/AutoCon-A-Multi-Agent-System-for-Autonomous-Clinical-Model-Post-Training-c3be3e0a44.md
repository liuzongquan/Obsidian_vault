---
title: "AutoCon: A Multi-Agent System for Autonomous Clinical Model Post-Training"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02354"
tags: ["AutoCon", "临床后训练", "多智能体"]
---

# AutoCon: A Multi-Agent System for Autonomous Clinical Model Post-Training

提出AutoCon多智能体自主临床后训练框架，分离提案、预算、执行与诊断；在MIMIC-IV上模板版三项指标均值最高且失败率0%。

[阅读原文](https://arxiv.org/abs/2612.02354)

## 内容

arXiv:2612.02354v1 Announce Type: new
Abstract: Autonomous post-training has the potential to reduce the manual effort required to adapt foundation models to specialized clinical tasks, but it must operate under practical deployment constraints common in healthcare, including restricted internet access, reliance on open-source tooling, fixed computational budgets, and the need for reproducible experimentation. We present AutoCon, a multi-agent framework for autonomous post-training that separates experiment proposal, budget admission, execution, and diagnosis while preserving the ability to implement open-ended methods. Within this constrained setting, we compare three autonomy regimes under a common five-hour wall-clock budget: an unconstrained coding-agent baseline, literature-open AutoCon-OE, and template-based AutoCon-T. We evaluate a Sparse-EHR mixture-of-experts model for longitudinal ICD-code prediction on MIMIC-IV, running for each target metric (macro $F\_1$, precision, and recall). AutoCon-T achieves the highest mean result across all three metrics. The baseline fails to produce a score for 48% of initiated experiments, compared with 9% for AutoCon-OE and 0% for AutoCon-T. AutoCon-T and AutoCon-OE also consume approximately $72\times$ and $11\times$ fewer LLM tokens than the baseline, respectively. Our findings suggest that, in this clinical post-training task, structured orchestration improved operational reliability and resource efficiency relative to a fully autonomous coding-agent baseline. Within the controlled workflow, template access encouraged exploitation of working methods, whereas literature access encouraged broader exploration.
