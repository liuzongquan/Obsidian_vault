---
title: "Constraint-Aware Influence Estimation in Deep Constrained Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2607.23388"
tags: ["DIF", "约束学习", "影响力估计"]
---

# Constraint-Aware Influence Estimation in Deep Constrained Learning

提出方向性影响函数DIF，将约束学习最优条件表述为变分不等式，准确预测公平约束CNN的留一重训结果。

[阅读原文](https://arxiv.org/abs/2607.23388)

## 内容

arXiv:2607.23388v4 Announce Type: replace-cross
Abstract: Constrained learning has been increasingly applied to various domains to ensure explicit feasibility requirements due to fairness, safety, robustness, regularization, and physics or logic constraints. Understanding how training samples influence the solution (e.g., learned parameters) of constrained learning is crucial for interpretability and robustness. The classical influence function may become unreliable in constrained settings: data perturbations can reshape both the objective and the feasible region, leading to estimates that violate feasibility. In response, we propose the Directional Influence Function (DIF), a new estimator that explicitly incorporates the constraints into influence estimation. DIF formulates the optimality conditions of constrained learning as a variational inequality (VI) and analyzes how perturbing training data affects this VI. We validate DIF in constrained linear regression and demonstrate that it recovers leave-one-out retraining results, whereas IF and penalty-based IF exhibit significant bias. We further apply DIF to fairness-constrained CNNs, where DIF accurately predicts test loss changes under data removal and aligns closely with actual retraining. Our results establish DIF as an efficient and reliable tool for data attribution in constrained learning.
