---
title: "From Complex Histories to Simple Predictors: Predictive Dimension in Dynamic Graph Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.28090"
tags: ["PreDyG", "动态图学习", "预测维度"]
---

# From Complex Histories to Simple Predictors: Predictive Dimension in Dynamic Graph Learning

定义并估计动态图任务的内在预测维度，据此提出轻量模型PreDyG，仅用代表性复杂基线0.07%的参数量即取得更优预测性能，说明性能饱和由预测维度决定。

[阅读原文](https://arxiv.org/abs/2610.28090)

## 内容

arXiv:2610.28090v1 Announce Type: cross
Abstract: Existing continuous-time graph learning methods rely heavily on complex neural architectures to encode ever-expanding interaction histories. However, the future conditional distribution induced by complex histories can often be characterized by a low-dimensional predictive state manifold, implying that only a few predictive degrees of freedom are essential for future interactions. We therefore argue that continuous-time graph learning should identify low-dimensional states sufficient for future prediction rather than reconstruct the full history. To make this perspective measurable, we define and independently estimate the intrinsic predictive dimension, which quantifies the effective predictive degrees of freedom required by a given task. Specifically, we remove the history-independent marginal from the history-conditioned future distribution, decompose the resulting predictive residual operator, and estimate the minimum effective rank needed to preserve the predictive power of the full history. Experiments across datasets show that model performance saturation is largely determined by the intrinsic predictive dimension. Based on this finding, we propose PreDyG, a lightweight model whose capacity is matched to the intrinsic predictive dimension. PreDyG achieves superior predictive performance with only 0.07\% of the parameters of a representative complex baseline.
