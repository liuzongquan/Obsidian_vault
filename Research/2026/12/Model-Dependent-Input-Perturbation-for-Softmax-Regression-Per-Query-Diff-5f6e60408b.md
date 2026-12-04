---
title: "Model-Dependent Input Perturbation for Softmax Regression: Per-Query Differential Privacy and Random In-Context Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05277"
tags: ["输入扰动", "差分隐私", "上下文学习"]
---

# Model-Dependent Input Perturbation for Softmax Regression: Per-Query Differential Privacy and Random In-Context Learning

论文提出模型相关输入扰动MDIP，证明其与logits扰动等价并分析随机上下文学习。

[阅读原文](https://arxiv.org/abs/2612.05277)

## 内容

arXiv:2612.05277v1 Announce Type: new
Abstract: In-Context Learning (ICL) and Differential Privacy (DP) of input are important problems in the field of LLMs, whose foundation is attention and softmax regression. In existing works, the input DP mechanism is not well-studied, and existing works of ICL do not take randomness into consideration. In this paper, we bridge input and output (logits) perturbations, propose Model-Dependent Input Perturbation (MDIP) method and prove that it is equivalent to the output (logits) perturbation method. Meanwhile, we demonstrate that the privacy budget can be diluted by model-internal aggregation approach, by flattening the sensitivities of different members. Furthermore, via MDIP, we extend the deterministic ICL to the random condition and analyze the distribution of the label transformation under Gaussian, Laplace, and general isotropic input noise.
