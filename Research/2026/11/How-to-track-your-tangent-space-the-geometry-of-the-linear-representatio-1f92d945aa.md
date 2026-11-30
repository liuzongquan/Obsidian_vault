---
title: "How to track your tangent space: the geometry of the linear representation hypothesis"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.34986"
tags: ["切空间", "表示几何", "J-lens"]
---

# How to track your tangent space: the geometry of the linear representation hypothesis

分析语言模型激活流形的切空间，发现线性分量主导可解释特征，J-lens依赖离流形投影。

[阅读原文](https://arxiv.org/abs/2611.34986)

## 内容

arXiv:2611.34986v1 Announce Type: cross
Abstract: We examine how local geometry shapes interpretability by studying the tangent structure of the activation manifold of language models: we show that hidden states can be decomposed into linear and multidimensional components by projection onto the tangent space. Using this decomposition, we then show that linear components dominate the interpretable signature of the network. We then perform a similar decomposition of the recently proposed $J$-lens, to concentrate its on-manifold versus off-manifold data. We give a full analytic description of a tangent-native $J$-lens, and show that the normal contribution to the $J$-lens depends on the off-manifold extension of the network: in particular, the workspace readout can be changed arbitrarily subject to mild technical constraints, which could prevent a misaligned network from being detected. Empirically, we show that there is not a simple fix for this: the on-manifold Jacobian shows substantial cancellation in mid-to-late layers, and the $J$-lens outputs materially rely on their off-manifold projection.
