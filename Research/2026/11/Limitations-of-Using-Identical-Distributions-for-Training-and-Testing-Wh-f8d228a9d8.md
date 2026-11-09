---
title: "Limitations of Using Identical Distributions for Training and Testing When Learning Boolean Functions"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2512.00791"
tags: ["训练测试分布", "布尔函数", "泛化"]
---

# Limitations of Using Identical Distributions for Training and Testing When Learning Boolean Functions

证明在多项式时间学习器与单向函数假设下，训练分布与测试分布一致并非总是最优。

[阅读原文](https://arxiv.org/abs/2512.00791)

## 内容

arXiv:2512.00791v3 Announce Type: replace-cross
Abstract: When the distributions of the training and test data do not coincide, the problem of understanding generalization becomes considerably more complex, prompting a variety of questions. Prior work has shown that, for some fixed learning methods, there are scenarios where training on a distribution different from the test distribution improves generalization. However, these results do not account for the possibility of choosing, for each training distribution, the optimal learning algorithm, leaving open whether the observed benefits stem from the mismatch itself or from suboptimality of the learner. In this work, we address this question. That is, we study whether it is always optimal for the training distribution to be identical to the test distribution when the learner is allowed to be optimally adapted to the training distribution. Surprisingly, when we restrict our attention to efficient learners, i.e., those running in polynomial time, and assume the existence of one-way functions, the answer is negative. In other words, matching the training and test distributions is not always optimal.
