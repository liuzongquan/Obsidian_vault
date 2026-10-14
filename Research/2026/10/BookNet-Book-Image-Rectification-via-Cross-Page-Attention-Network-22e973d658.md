---
title: "BookNet: Book Image Rectification via Cross-Page Attention Network"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2601.21938"
tags: ["BookNet", "书籍图像矫正", "跨页注意力"]
---

# BookNet: Book Image Rectification via Cross-Page Attention Network

提出首个双页书籍图像矫正框架BookNet，并发布Book3D与Book100数据集。

[阅读原文](https://arxiv.org/abs/2601.21938)

## 内容

arXiv:2601.21938v2 Announce Type: replace
Abstract: Book image rectification presents unique challenges due to its complex geometric distortions from binding constraints, where left and right pages exhibit distinctly asymmetric curvature patterns. However, existing single-page document image rectification methods fail to capture the coupled geometric relationships between adjacent pages in books. In this work, we introduce BookNet, the first end-to-end deep learning framework specifically designed for dual-page book image rectification. BookNet adopts a dual-branch architecture with cross-page attention mechanisms, enabling it to estimate warping flows for both \rev{individual pages and the book spread}, explicitly modeling how left and right pages influence each other. Moreover, to address the absence of specialized datasets, we present Book3D, a large-scale synthetic dataset for training, and Book100, a comprehensive real-world benchmark for evaluation. Extensive experiments demonstrate that BookNet outperforms existing state-of-the-art methods on book image rectification. \rev{Code and dataset are available at https://github.com/Liu-Shaokai/BookNet.
