---
title: "Beyond Image-Text Pairs: Aligning Semantic Changes for Fine-Grained Visual Understanding"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.32817"
tags: ["SDA损失", "图文对齐", "VarFamily-40K"]
---

# Beyond Image-Text Pairs: Aligning Semantic Changes for Fine-Grained Visual Understanding

提出语义差异对齐损失与VarFamily-40K数据，提升VLM组合理解与分类表现。

[阅读原文](https://arxiv.org/abs/2611.32817)

## 内容

arXiv:2611.32817v2 Announce Type: replace
Abstract: Image-text alignment serves as a foundation for modern vision-language models (VLMs), yet prevailing training paradigms provide limited supervision for learning how semantic changes correspond across modalities. To address this limitation, we propose a post-training method that learns cross-modal semantic change correspondences through controlled visual and textual variations. Specifically, we introduce a Semantic Difference Alignment (SDA) loss which can align the directions of corresponding visual and textual representation changes. We combine our proposed SDA with pairwise sigmoid matching to jointly learn image-text correspondences and cross-modal semantic changes, encouraging more fine-grained and discriminative visual representations. To support this learning, we construct VarFamily-40K, a dataset of image-text pairs with controlled cross-modal semantic variations. Experiments demonstrate consistent improvements in compositional understanding and downstream classification performance, alongside further gains on multimodal tasks when the adapted visual encoder is integrated into VLMs.
