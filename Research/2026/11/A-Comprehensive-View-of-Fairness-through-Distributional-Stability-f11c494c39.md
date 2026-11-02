---
title: "A Comprehensive View of Fairness through Distributional Stability"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.37061"
tags: ["分布稳定性", "公平性", "Lipschitz"]
---

# A Comprehensive View of Fairness through Distributional Stability

将公平性视为分布稳定性，证明经典公平概念对应特定扰动下的Lipschitz常数，并给出SOCP学习与泛化界。

[阅读原文](https://arxiv.org/abs/2609.37061)

## 内容

arXiv:2609.37061v2 Announce Type: replace-cross
Abstract: We view fairness as a property of distributional stability. Rather than assessing a predictor under a fixed data distribution, we study how its predictions change under perturbations that modify the composition of protected groups. A predictor is fair if it remains stable under such shifts. Under this perspective, several classical notions of fairness arise as stability with respect to specific perturbations, with the associated unfairness gap given by a Lipschitz constant of a prediction-rate functional. This formulation also yields guarantees that hold uniformly over a range of demographic compositions at test time, without requiring knowledge of the deployment distribution. It leads to a learning procedure based on convex combinations of reweighted predictors, formulated as a second-order cone program, for which we establish generalization bounds. Experiments on standard benchmarks illustrate the approach.
