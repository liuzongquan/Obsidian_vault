---
title: "Trust Region Policy Distillation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2607.04751"
tags: ["TOP-D", "信赖域", "策略蒸馏"]
---

# Trust Region Policy Distillation

提出信赖域策略蒸馏TOP-D，动态构造近端教师稳定在线蒸馏，且无额外计算开销。

[阅读原文](https://arxiv.org/abs/2607.04751)

## 内容

arXiv:2607.04751v2 Announce Type: replace-cross
Abstract: Big goals are hard to achieve all at once; breaking them into small steps is wiser. We present Trust Region Policy Distillation (TOP-D), which transforms the notoriously unstable, high-variance On-Policy Distillation (OPD) into a stable training paradigm by dynamically constructing a proximal teacher. Theoretically, we establish a rigorous framework demonstrating that TOP-D inherently controls gradient variance. By providing a formal global convergence analysis alongside a monotonic improvement bound, we mathematically formalize the reliability and stability of the overall training dynamics. Empirically, TOP-D dramatically enhances training stability, sample efficiency, and final performance on mathematical reasoning tasks. More importantly, TOP-D introduces zero additional computational overhead, positioning itself as a promising alternative to the well-established OPD paradigm.
