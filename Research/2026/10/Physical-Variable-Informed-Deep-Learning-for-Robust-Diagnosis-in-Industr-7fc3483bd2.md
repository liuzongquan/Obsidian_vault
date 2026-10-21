---
title: "Physical-Variable-Informed Deep Learning for Robust Diagnosis in Industrial Fluid Transport Systems"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.27891"
tags: ["PhyNet", "故障诊断", "跨注意力"]
---

# Physical-Variable-Informed Deep Learning for Robust Diagnosis in Industrial Fluid Transport Systems

提出物理变量引导的PhyNet框架，用物理-响应跨注意力处理采样异构，在四个基准上表现最佳。

[阅读原文](https://arxiv.org/abs/2610.27891)

## 内容

arXiv:2610.27891v1 Announce Type: cross
Abstract: Industrial fluid transport systems are monitored through heterogeneous sensing streams, but robust fault diagnosis remains difficult because response signals vary with operating conditions and differ from physical variables in sampling rate, observation duration and data granularity. To address these challenges, we propose a physical-variable-informed deep learning framework (PhyNet) for robust fault diagnosis under real-world sampling heterogeneity. PhyNet treats physical variables as global operating constraints and response signals as local diagnostic evidence. Its physical-to-response cross-attention mechanism connects sequence-level physical-variable tokens with a learnable global response token, enabling interaction without strict temporal alignment. Across four benchmarks, including three real-world cavitation datasets and one public two-phase-flow dataset, PhyNet achieves the best performance across all evaluated metrics. Class-wise analyses, together with attention and masking analyses, show improved discrimination of ambiguous states and indicate that physical variables meaningfully constrain local response interpretation. These findings demonstrate a deployment-oriented approach to robust diagnosis in heterogeneous industrial environments.
