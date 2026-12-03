---
title: "A Unified Framework for Open-Set Bengali Handwriting Analysis: Writer Verification, Retrieval, Clustering, and Sequential Multi-Writer Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 71
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04190"
tags: ["孟加拉文", "笔迹分析", "开集识别"]
---

# A Unified Framework for Open-Set Bengali Handwriting Analysis: Writer Verification, Retrieval, Clustering, and Sequential Multi-Writer Segmentation

提出统一深度嵌入框架处理孟加拉文笔迹验证、检索、聚类与多作者分段，并给出开集页面级基线。

[阅读原文](https://arxiv.org/abs/2612.04190)

## 内容

arXiv:2612.04190v1 Announce Type: new
Abstract: Automated handwriting analysis has various uses in forensic and archival processing. However, most frameworks are restricted to closed-set conditions and isolated character or word-level identification. These challenges are especially evident for complex scripts like Bengali (Bangla), where full-document analysis is extremely rare. In this work, we present a unified Deep Embedding Framework executing four offline tasks: writer verification, writer retrieval, unsupervised document clustering, and sequential multi-writer segmentation at the full-page level under zero-shot, open-set protocols. To isolate biometric style from page layout noise, we introduce a Patch-to-Line-to-Page hierarchical integration pipeline that preserves the spatial sequence of human penmanship. Addressing computational bottlenecks, we engineered a highly optimized custom CNN, the Dual-Path Patch Encoder (DPE-Net), and adapted the pretrained FasterNet-T0. Evaluated on a curated dataset of 425 writers, the two encoders offer complementary trade-offs between accuracy and computational cost. To our knowledge, it provides the first open-set, page-level baselines for Bangla writer based document retrieval, and clustering. For page-level verification, FasterNet-T0 and DPE-Net achieved 96.00% and 95.00% accuracy, respectively. In retrieval, they secured 100.00% and 94.20% Top-1 accuracies. For unsupervised clustering, they achieved Adjusted Rand Indices of 0.92 and 0.79 (pairwise accuracies of 98.64% and 96.03%). Finally, we formulate open-set sequential multi-writer segmentation, which detects and orders distinct, previously unseen authors on a single page, and release a 293-page synthesized benchmark for it. Here, FasterNet-T0 achieved 79.38% absolute sequence accuracy, while DPE-Net provided a highly stable Sequence Error Rate of 0.0868.
