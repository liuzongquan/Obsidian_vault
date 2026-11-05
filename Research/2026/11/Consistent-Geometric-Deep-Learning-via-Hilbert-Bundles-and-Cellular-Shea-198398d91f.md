---
title: "Consistent Geometric Deep Learning via Hilbert Bundles and Cellular Sheaves"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.06395"
tags: ["HilbNets", "几何深度学习", "层叠"]
---

# Consistent Geometric Deep Learning via Hilbert Bundles and Cellular Sheaves

提出HilbNets几何深度学习框架，用希尔伯特丛与细胞层叠实现无穷维信号卷积。

[阅读原文](https://arxiv.org/abs/2605.06395)

## 内容

arXiv:2605.06395v3 Announce Type: replace-cross
Abstract: Modern deep learning architectures increasingly contend with sophisticated signals that are natively infinite-dimensional, such as time series, probability distributions, or operators, and are defined over irregular domains. Yet, a unified learning theory for these settings has been lacking. To start addressing this gap, we introduce a novel convolutional learning framework for possibly infinite-dimensional signals supported on a manifold. Namely, we use the connection Laplacian associated with a Hilbert bundle as a convolutional operator, and we derive filters and neural networks, dubbed as \textit{HilbNets}. We make HilbNets and, more generally, the convolution operation, implementable via a two-stage sampling procedure. First, we show that sampling the manifold induces a Hilbert Cellular Sheaf, a generalized graph structure with Hilbert feature spaces and edge-wise coupling rules, and we prove that its sheaf Laplacian converges in probability to the underlying connection Laplacian as the sampling density increases. Notably, this result is a generalization to the infinite-dimensional bundle setting of the Belkin \& Niyogi \cite{BELKIN20081289} convergence result for the graph Laplacian to the manifold Laplacian, a theoretical cornerstone of geometric learning methods. Second, we discretize the signals and prove that the discretized (implementable) HilbNets converge to the underlying continuous architectures and are transferable across different samplings of the same bundle, providing consistency for learning. Finally, we validate our framework on synthetic and real-world tasks. Overall, our results broaden the scope of geometric learning as a whole by lifting classical Laplacian-based frameworks to settings where the signal at each point lives in its own Hilbert space.
