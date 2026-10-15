---
title: "On the Dynamics of Delayed Generalization in Linear Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2602.08302"
tags: ["延迟泛化", "线性模型", "支持向量"]
---

# On the Dynamics of Delayed Generalization in Linear Models

证明在线性模型加指数尾损失的梯度下降训练中也能出现延迟泛化，并刻画三阶段超平面动力学。

[阅读原文](https://arxiv.org/abs/2602.08302)

## 内容

arXiv:2602.08302v3 Announce Type: replace-cross
Abstract: Delayed generalization, where training accuracy becomes nearly perfect substantially before test accuracy, has often been studied in the context of the depth and compositional structure of deep networks. In this paper, we ask whether delayed generalization can occur in simpler settings. We show that it can arise in a linear model trained with gradient descent and an exponential-tail loss on linearly separable data. We characterize the finite-time hyperplane dynamics into three phases: a population phase, a support vector dominated unlearning phase and a generalization phase. The convergence of the residual beyond the maximum-margin direction is sufficient for the unlearning phase to begin. In the support vector dominated phase, we characterize the hyperplane dynamics. The time scale in these dynamics causes delayed generalization. We validate our theory through controlled experiments varying population and support-vector distributions, and further verify the predicted bias behavior in a deep model with a single output neuron on MNIST. Our results provide a unified characterization of the asymptotic and finite-time dynamics underlying delayed generalization in linear models.
