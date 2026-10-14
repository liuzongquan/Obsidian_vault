---
title: "Rethinking Activation Functions: Reducing Bias Can Improve Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.14500"
tags: ["激活偏置", "激活函数", "学习动态"]
---

# Rethinking Activation Functions: Reducing Bias Can Improve Learning

研究发现激活偏置加速初期损失下降但导致过冲，降低偏置可获更低最终损失，大模型上趋势一致。

[阅读原文](https://arxiv.org/abs/2610.14500)

## 内容

arXiv:2610.14500v1 Announce Type: cross
Abstract: Many widely used activation functions, including ReLU, GELU, Swish, and Sigmoid, produce predominantly positive outputs, resulting in a nonzero post-activation mean that we term activation bias. Despite its ubiquity, the effect of activation bias on learning dynamics remains poorly understood. Using controlled models, we show that activation bias accelerates initial loss reduction but is accompanied by overshooting, non-smooth trajectories, and a steeper loss landscape. This early advantage also coincides with the model's use of task-relevant information encoded in the activation bias component. In contrast, reducing activation bias slows initial learning but ultimately yields a lower final loss. Experiments on larger vision and language models exhibit a similar pattern: smaller activation bias is associated with better late-stage performance. Thus, this seemingly minor property can substantially redirect learning and warrants explicit consideration in future activation function design.
