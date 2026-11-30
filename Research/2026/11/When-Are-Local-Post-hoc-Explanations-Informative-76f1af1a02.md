---
title: "When Are Local Post-hoc Explanations Informative?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2508.11441"
tags: ["后验解释", "可解释性", "理论框架"]
---

# When Are Local Post-hoc Explanations Informative?

提出解释信息量理论框架，证明梯度、SHAP等方法在复杂模型上常无信息量。

[阅读原文](https://arxiv.org/abs/2508.11441)

## 内容

arXiv:2508.11441v2 Announce Type: replace-cross
Abstract: Local post-hoc explanation algorithms are widely used to gain insight into the behavior of complex machine learning models. However, theoretical guarantees about such algorithms only exist for simple decision functions, and it is unclear whether and under which assumptions similar results might exist for complex models. In this paper, we introduce a theoretical framework to formalize when an explanation provides information about a decision function. We call an explanation informative if it serves to restrict the prediction behavior of the space of plausible decision functions. With this approach, we show that many popular explanation algorithms are not informative when applied to complex decision functions. For example, gradient and counterfactual explanations are uninformative on the space of differentiable functions, while SHAP and anchor explanations are uninformative on the space of decision trees. Conversely, the same methods become informative on suitably restricted classes of simple functions, such as functions with low gradients and curvatures, or bounded-depth trees.
