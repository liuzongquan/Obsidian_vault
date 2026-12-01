---
title: "BookNet: Book Image Rectification via Cross-Page Attention Network"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2601.21938"
tags: ["BookNet", "书籍图像矫正", "跨页注意力"]
---

# BookNet: Book Image Rectification via Cross-Page Attention Network

提出首个端到端双页书籍图像矫正框架BookNet，并构建Book3D合成数据集和Book100真实基准。

[阅读原文](https://arxiv.org/abs/2601.21938)

## 内容

arXiv:2601.21938v3 Announce Type: replace
Abstract: Book image rectification presents unique challenges due to its complex geometric distortions from binding constraints, where left and right pages exhibit distinctly asymmetric curvature patterns. However, existing single-page document image rectification methods fail to capture the coupled geometric relationships between adjacent pages in books. In this work, we introduce BookNet, the first end-to-end deep learning framework specifically designed for dual-page book image rectification. BookNet adopts a dual-branch architecture with cross-page attention mechanisms, enabling it to estimate warping flows for both individual pages and the book spread, explicitly modeling how left and right pages influence each other. Moreover, to address the absence of specialized datasets, we present Book3D, a large-scale synthetic dataset for training, and Book100, a comprehensive real-world benchmark for evaluation. Extensive experiments demonstrate that BookNet outperforms existing state-of-the-art methods on book image rectification. Code and dataset are available at https://github.com/Liu-Shaokai/BookNet.
