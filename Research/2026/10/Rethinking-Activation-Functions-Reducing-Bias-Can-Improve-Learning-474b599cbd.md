---
title: "Rethinking Activation Functions: Reducing Bias Can Improve Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.14500"
tags: ["激活偏置", "激活函数", "学习动态"]
---

# Rethinking Activation Functions: Reducing Bias Can Improve Learning

研究激活偏置对学习动态的影响，发现其加速初期损失下降但伴随过冲与非平滑轨迹，减小激活偏置虽减慢初期学习却获得更低最终损失，在较大视觉与语言模型上呈类似规律。

[阅读原文](https://arxiv.org/abs/2610.14500)

## 内容

arXiv:2610.14500v1 Announce Type: cross
Abstract: Many widely used activation functions, including ReLU, GELU, Swish, and Sigmoid, produce predominantly positive outputs, resulting in a nonzero post-activation mean that we term activation bias. Despite its ubiquity, the effect of activation bias on learning dynamics remains poorly understood. Using controlled models, we show that activation bias accelerates initial loss reduction but is accompanied by overshooting, non-smooth trajectories, and a steeper loss landscape. This early advantage also coincides with the model's use of task-relevant information encoded in the activation bias component. In contrast, reducing activation bias slows initial learning but ultimately yields a lower final loss. Experiments on larger vision and language models exhibit a similar pattern: smaller activation bias is associated with better late-stage performance. Thus, this seemingly minor property can substantially redirect learning and warrants explicit consideration in future activation function design.
