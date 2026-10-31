---
title: "Orthogonal and Parametrized Multi-Attribute Steering of LLMs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.37517"
tags: ["激活引导", "正交化", "参数化引导"]
---

# Orthogonal and Parametrized Multi-Attribute Steering of LLMs

提出参数化引导与向量正交化方法，解决LLM多属性激活引导相互干扰问题。

[阅读原文](https://arxiv.org/abs/2610.37517)

## 内容

arXiv:2610.37517v2 Announce Type: replace-cross
Abstract: Activation steering offers an effective and efficient way to modify an LLM's behavior at inference time. However, it remains unclear how to apply steering such that the signal is consistently strong and the steering strength has a universally interpretable meaning. We address this first by identifying the most steerable interval for each steering vector and rescaling the steering range accordingly. Building on this, we introduce a more interpretable method for steering, called parameterized steering which instead of pushing activations in a direction, it sets them at the desired trait strength. Next, with multi-trait steering, we find that naively combining vectors causes them to interfere with one another. In response, we develop a method to orthogonalize the vectors; it decouples these traits, allowing a model to exhibit one behavior without inducing the others, thus enabling multiple traits to be steered simultaneously.
