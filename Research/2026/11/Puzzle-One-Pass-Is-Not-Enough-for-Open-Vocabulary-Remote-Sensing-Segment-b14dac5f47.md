---
title: "Puzzle: One Pass Is Not Enough for Open-Vocabulary Remote Sensing Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.19146"
tags: ["Puzzle", "遥感分割", "迭代重推理"]
---

# Puzzle: One Pass Is Not Enough for Open-Vocabulary Remote Sensing Segmentation

Puzzle是即插即用的迭代重推理框架，利用预测历史与视觉相似性先验提升开放词汇遥感分割。

[阅读原文](https://arxiv.org/abs/2611.19146)

## 内容

arXiv:2611.19146v1 Announce Type: new
Abstract: Open-vocabulary remote sensing image segmentation (OVRSIS) enables the segmentation of unseen classes without additional annotation or retraining. By analyzing the predictions of existing OVRSIS methods, we find that many misclassified patches coexist with visually similar, correctly classified patches of the same class within the same image. Unfortunately, most of these methods stop after a single inference rather than using their predictions to guide further inference. Motivated by this observation, we propose \textbf{Puzzle}, a plug-and-play iterative re-inference framework that combines prediction history with a visual-similarity prior to progressively refine patch-level attention. Puzzle employs a lightweight history-conditioned controller to regulate each patch's contribution as an information source and its reliance on visually similar patches, while an adaptive stopping rule determines when to stop. It keeps the segmentation model frozen and reuses the same controller across different models and datasets without retraining. Extensive experiments demonstrate consistent performance improvements across diverse OVRSIS models and datasets, highlighting the strong transferability of Puzzle. Moreover, Puzzle can further improve the performance of SOTA methods.
