---
title: "Unsupervised Evaluation of Deep Audio Embeddings for Music Structure Analysis"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.27218"
tags: ["音乐结构分析", "音频嵌入", "无监督评测"]
---

# Unsupervised Evaluation of Deep Audio Embeddings for Music Structure Analysis

无监督评测九个通用音频预训练模型在音乐结构边界检索上的表现，CBM分割算法最有效。

[阅读原文](https://arxiv.org/abs/2603.27218)

## 内容

arXiv:2603.27218v3 Announce Type: replace-cross
Abstract: Music Structure Analysis (MSA) aims to uncover the high-level organization of musical pieces. State-of-the-art methods are often based on supervised deep learning, but these methods are bottlenecked by the need for heavily annotated data and inherent structural ambiguities. In this paper, we propose an unsupervised evaluation of nine open-source, generic pre-trained deep audio models, on MSA. For each model, we extract barwise embeddings and segment them using three unsupervised segmentation algorithms (Foote's checkerboard kernels, spectral clustering, and Correlation Block-Matching (CBM)), focusing exclusively on boundary retrieval. Our results demonstrate that modern, generic deep embeddings generally outperform traditional spectrogram-based baselines, but not systematically. Furthermore, our unsupervised boundary estimation methodology generally yields stronger performance than recent linear probing baselines. Among the evaluated techniques, the CBM algorithm consistently emerges as the most effective downstream segmentation method. Finally, we highlight the artificial inflation of standard evaluation metrics and advocate for the systematic adoption of ``trimming'', or even ``double trimming'' annotations to establish more rigorous MSA evaluation standards.
