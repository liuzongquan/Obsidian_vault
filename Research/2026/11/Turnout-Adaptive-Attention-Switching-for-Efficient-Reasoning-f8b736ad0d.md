---
title: "Turnout: Adaptive Attention Switching for Efficient Reasoning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27500"
tags: ["Turnout", "线性注意力", "推理加速"]
---

# Turnout: Adaptive Attention Switching for Efficient Reasoning

提出Turnout，用强化学习策略动态切换全注意力和线性注意力，平衡推理精度与内存。

[阅读原文](https://arxiv.org/abs/2611.27500)

## 内容

arXiv:2611.27500v1 Announce Type: cross
Abstract: Post-hoc transformer linearization replaces the key-value cache of full attention, which grows linearly with generation length, with a fixed size state. This change reduces memory consumption but often hurts accuracy. In reasoning tasks, which require long generations, this effect is especially pronounced. In this work we introduce Turnout, a method that mitigates accuracy loss as a result of linearization, while maintaining its memory-reduction benefits. We apply post-hoc linearization to a pretrained full-attention model, training a linear path through distillation while leaving the original full-attention path unchanged. During response generation, the resulting hybrid model retains both paths and uses a learned policy to control when each layer switches from full to linear attention. We train the policy with reinforcement learning using a reward that balances answer correctness and memory use. Empirical evaluation of our method shows that the learned adaptive policy achieves a better accuracy-efficiency Pareto frontier on reasoning tasks compared to fixed switching and static hybrid baselines.
