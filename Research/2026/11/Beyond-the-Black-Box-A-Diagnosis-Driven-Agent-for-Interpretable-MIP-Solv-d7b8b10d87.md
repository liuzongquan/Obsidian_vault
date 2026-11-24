---
title: "Beyond the Black Box: A Diagnosis-Driven Agent for Interpretable MIP Solver Tuning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30670"
tags: ["APEC", "MIP调优", "可解释"]
---

# Beyond the Black Box: A Diagnosis-Driven Agent for Interpretable MIP Solver Tuning

提出日志驱动的MIP求解器调优智能体，在MIPLIB 2017上较默认配置提速1.58倍且参数改动少38%。

[阅读原文](https://arxiv.org/abs/2611.30670)

## 内容

arXiv:2611.30670v1 Announce Type: new
Abstract: Tuning a mixed-integer programming (MIP) solver is an instance-specific problem, where a poor configuration can increase solving time by orders of magnitude.
Existing Bayesian optimization tuners treat solver tuning as a black-box optimization problem: each evaluation returns a single score, allowing the tuner to learn which configuration is faster, but not why.
Inspired by the use of profilers in GPU-kernel optimization, we introduce APEC (Agent for Per-instance Explainable Configuration), a log-grounded tuning agent for MIP solvers.
APEC has three layers: a deterministic layer that profiles each log, an interpretation layer that guides hypothesis-driven diagnosis, and a system layer that controls evaluation, enabling more reliable and interpretable solver tuning.
On the full MIPLIB 2017 benchmark set, APEC achieves a 1.58X improvement over the default configuration with over 38% fewer parameter changes than the baselines, making the results easier to read.
