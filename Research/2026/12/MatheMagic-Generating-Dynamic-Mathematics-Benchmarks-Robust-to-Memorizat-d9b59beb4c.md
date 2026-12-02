---
title: "MatheMagic: Generating Dynamic Mathematics Benchmarks Robust to Memorization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2510.05962"
tags: ["MatheMagic", "动态基准", "抗记忆"]
---

# MatheMagic: Generating Dynamic Mathematics Benchmarks Robust to Memorization

提出MatheMagic动态算术基准，测试时随机改变数字与运算符含义，揭示模型依赖标准算术。

[阅读原文](https://arxiv.org/abs/2510.05962)

## 内容

arXiv:2510.05962v2 Announce Type: replace
Abstract: Conducting contamination-free evaluation of mathematical capabilities can be difficult for two reasons: models may memorize a test set once it is made public, and mathematical benchmarks are prone to overfitting due to having limited diversity of symbols and rules, coupled with closed-ended answers. We propose to leverage these shortcomings as useful features to construct a dynamic, counterfactual benchmark--to both reveal overfitting and measure reasoning over arithmetic. We demonstrate this via MatheMagic, which generates arithmetic test instances with the interpretations of numbers and operators altered, yet has automatically verifiable answers. Instances are randomly seeded and constructed at test time to evaluate a model's induction or deduction ability, offering stability, extensibility, comparability, and robustness to overfitting. Our experiments find that models solve deduction more easily than induction, but they revert to standard arithmetic. Further, math-adapted models are less flexible at following unfamiliar arithmetic rules, and fine-tuning on induction tasks generalizes poorly.
