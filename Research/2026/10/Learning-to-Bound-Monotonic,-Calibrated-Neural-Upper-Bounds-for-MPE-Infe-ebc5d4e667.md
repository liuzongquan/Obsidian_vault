---
title: "Learning to Bound: Monotonic, Calibrated Neural Upper Bounds for MPE Inference"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.39305"
tags: ["MPE推理", "神经上界", "分支定界"]
---

# Learning to Bound: Monotonic, Calibrated Neural Upper Bounds for MPE Inference

提出L2B用校准神经网络预测MPE搜索的单调可采纳上界，降低计算成本并加速分支定界。

[阅读原文](https://arxiv.org/abs/2610.39305)

## 内容

arXiv:2610.39305v1 Announce Type: cross
Abstract: Probabilistic graphical models (PGMs) compactly encode structured joint distributions, but Most Probable Explanation (MPE), which finds the highest-probability assignment to unobserved variables, remains computationally intractable in large, densely structured models. Anytime systematic search, such as branch-and-bound (B&B), is a popular approach, but its efficiency depends on tight admissible upper bounds that are often prohibitively expensive to compute using classical methods like Mini-Bucket Elimination (MBE). We introduce Learning to Bound (L2B), a data-driven framework that amortizes bound computation cost by training a neural predictor. L2B targets two key properties required for effective search bounds: admissibility, which is achieved via statistical calibration techniques, and progressive tightening as evidence accumulates, which is enforced through structural architectural constraints that ensure monotonicity by construction. Across challenging benchmarks, L2B delivers tighter, monotonic bounds at orders-of-magnitude lower cost on every PGM family, and yields measurable improvements when integrated with branch-and-bound on high-treewidth instances.
