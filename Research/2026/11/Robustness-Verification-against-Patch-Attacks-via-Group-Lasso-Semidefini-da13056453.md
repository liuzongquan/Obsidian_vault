---
title: "Robustness Verification against Patch Attacks via Group-Lasso Semidefinite Relaxation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.04939"
tags: ["Group-Lasso", "鲁棒性验证", "补丁攻击"]
---

# Robustness Verification against Patch Attacks via Group-Lasso Semidefinite Relaxation

用组稀疏建模补丁攻击并做SDP松弛，Group-Lasso松弛验证通过率达91%。

[阅读原文](https://arxiv.org/abs/2611.04939)

## 内容

arXiv:2611.04939v1 Announce Type: new
Abstract: Robustness verification is essential for ensuring the safety and security of neural networks, but current methods focus heavily on
norm-ball attacks, which do not adequately model typical real-world threats that present physical perturbations, known as patch attacks. A naive approach requires computationally prohibitive enumeration of all possible patch positions. To address the challenge, we propose a novel neural network verification method specialized to the patch-attack threat. Instead of enumerating patch locations, we first model the patch attack with group-wise sparsity and formulate its verification methods as a mixed-integer semidefinite program (MISDP) by applying SDP relaxation to the neural network. We then propose three relaxations, including Group-Lasso relaxation, that remove the integer variables while preserving the sparse, group-wise structure of the original attack, enabling substantially efficient verification. Our empirical analysis demonstrates that the proposed relaxations require less than 3% of the computation time of the original MISDP, while the Group-Lasso relaxation incurs only a 0.34\% average increase in the objective value over the original formulation. Furthermore, Group-Lasso achieves a verified rate of 91%, compared with under 70% for prior methods.
