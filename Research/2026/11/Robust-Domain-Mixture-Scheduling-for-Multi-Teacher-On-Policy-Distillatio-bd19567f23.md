---
title: "Robust Domain-Mixture Scheduling for Multi-Teacher On-Policy Distillation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.12012"
tags: ["多教师蒸馏", "分布鲁棒优化", "RDS-MOPD"]
---

# Robust Domain-Mixture Scheduling for Multi-Teacher On-Policy Distillation

论文把分布鲁棒优化引入多教师在线策略蒸馏并提出RDS-MOPD，重新设计三部分以抗噪声，在数学、代码与指令跟随基准上多数排名第一。

[阅读原文](https://arxiv.org/abs/2611.12012)

## 内容

arXiv:2611.12012v1 Announce Type: new
Abstract: Multi-teacher on-policy distillation (MOPD) merges the capabilities of multiple domain-expert teachers, such as mathematical reasoning, code generation, and instruction following, into a single compact student. Since all domains share a limited training budget, how to allocate it across domains directly determines the quality of distillation. Existing methods allocate the budget by each domain's learning progress, but offer no guarantee for lagging domains. We therefore introduce distributionally robust optimization (DRO) into MOPD to prioritize the worst-performing domain. However, the per-domain training signals are estimated from a few rollouts and are inherently noisy, so directly applying DRO mistakes noise for the worst case, lets occasional spikes hijack the budget, and protects inherently hard domains rather than truly regressing ones. To address these issues, we propose RDS-MOPD, which keeps the DRO objective and redesigns its three parts: it shifts the allocation only when differences clearly exceed the noise, bounds the influence of any single anomaly, and defines the worst case as the regression from each domain's own best level, all with theoretical guarantees. Experiments show that RDS-MOPD outperforms recent competing methods and ranks first on most mathematical reasoning, code generation, and instruction-following benchmarks.
