---
title: "FusionArbiter: Evidence-Constrained Agentic Reasoning for Reliable Remote Sensing Image Fusion"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00848"
tags: ["FusionArbiter", "遥感融合", "证据约束"]
---

# FusionArbiter: Evidence-Constrained Agentic Reasoning for Reliable Remote Sensing Image Fusion

提出证据约束的智能体框架FusionArbiter，把遥感融合实验假设转为可验证约束程序，约束程序准确率92.37%。

[阅读原文](https://arxiv.org/abs/2612.00848)

## 内容

arXiv:2612.00848v1 Announce Type: new
Abstract: Remote sensing image fusion (RSIF) performance depends on sensor observations, model implementations, checkpoints, and evaluation protocols, yet high reconstruction quality alone does not establish the validity of experimental conclusions. The fundamental challenge lies not in variations across experimental conditions, but in transferring assumptions and evidence between settings without verifying their continued applicability. We propose FusionArbiter, an evidence-constrained agentic framework that transforms implementation-dependent assumptions into verifiable experimental decisions. A source-conditioned learner generates typed constraint programs with traceable evidence pointers and abstention, while evidence-grounded verification guides stage-aware action arbitration and dependency-aware reassessment. Result admissibility and comparability checks, together with checkpoint selection, further distinguish experimental eligibility from quality preference. Across eight fusion architectures and six datasets (all derived from real satellite data, including on-orbit data from the recently launched DFHY-HS satellite), FusionArbiter achieves 92.37\% constraint-program accuracy and 95.00\% verified workflow completion. Compared with full recomputation, dependency-aware reassessment reduces re-executed operations by 64.4\%. Sensor- and metric-dependent model rankings further reveal the conditional nature of fusion performance comparisons. By establishing the evidential basis of experimental decisions, FusionArbiter advances RSIF beyond performance measurement toward verifiable and scientifically justified conclusions.
