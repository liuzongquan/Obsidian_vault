---
title: "Scaling to Adapt: Amortized In-Context Dynamics Adaptation in Visual World Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38657"
tags: ["视觉世界模型", "上下文适应", "动力学"]
---

# Scaling to Adapt: Amortized In-Context Dynamics Adaptation in Visual World Models

研究视觉世界模型的摊销上下文动力学适应，发现更多预训练增强固定上下文收益但不保证导航成功。

[阅读原文](https://arxiv.org/abs/2611.38657)

## 内容

arXiv:2611.38657v1 Announce Type: new
Abstract: Changes in dynamics can alter the consequences of an action without being evident from the current observation. Visual world models therefore need to adapt when deployment dynamics differ from those seen during training. We study this adaptation from an amortized perspective: predictive pretraining learns to use a set of world transitions as context to infer dynamics, and deployment reuses this capability with frozen weights. In two controlled environments, we select model sizes and training-data amounts by training loss at fixed compute budgets, then evaluate context benefits on unseen combinations of familiar mechanisms. We find that the minimum observed training loss is well described by a decreasing power law over the fitted compute range. From the smallest to the largest evaluated compute budget, the benefit of 256 context transitions over no context grows by 34.5--75.7 percentage points in prediction accuracy. Additional pretraining can thus strengthen a frozen model's use of fixed context, but lower prediction loss does not guarantee higher navigation success. Our diagnostics suggest that compositional overfitting and limitations in decoding and goal scoring contribute to this gap.
