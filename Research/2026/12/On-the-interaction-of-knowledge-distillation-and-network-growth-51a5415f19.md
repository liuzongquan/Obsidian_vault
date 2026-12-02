---
title: "On the interaction of knowledge distillation and network growth"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01595"
tags: ["知识蒸馏", "网络增长", "CIFAR-100"]
---

# On the interaction of knowledge distillation and network growth

用双重差分估计量化知识蒸馏与网络增长的交互，发现增长特异性收益不足一个准确率点。

[阅读原文](https://arxiv.org/abs/2612.01595)

## 内容

arXiv:2612.01595v1 Announce Type: cross
Abstract: Growing a neural network during training by adding neurons or layers can incur an accuracy penalty compared to training the larger network directly. We study whether knowledge distillation mitigates this penalty, and whether its benefit is specific to growth. We formalize two difference-in-differences estimands of the interaction between the two and show that they are confounded by the dependence of the distillation gain on student capacity and training budget. With matched controls on wide residual networks and CIFAR-100 at two scales, the growth-specific interaction remains below one accuracy point. At the small scale, distillation approximately halves the growth penalty, in part through the budget term; at the larger scale, a smaller, growth-specific reduction remains for width growth, with the opposite tendency for depth growth.
