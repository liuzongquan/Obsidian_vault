---
title: "Hoeffding Concept Bottleneck Models with Applications to Overhead Images"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.00082"
tags: ["Hoeffding CBM", "概念瓶颈模型", "可解释性"]
---

# Hoeffding Concept Bottleneck Models with Applications to Overhead Images

提出Hoeffding概念瓶颈模型HCBM，用梯度提升树的Hoeffding函数分解实现非线性稀疏概念聚合，在分类和overhead图像目标检测中优于稀疏线性CBM。

[阅读原文](https://arxiv.org/abs/2606.00082)

## 内容

arXiv:2606.00082v2 Announce Type: replace-cross
Abstract: Explainability of deep learning algorithms is critical for computer-vision applications with high-stakes decisions. Concept bottleneck models (CBM) have recently shown promising performance to provide explainable and accurate predictions for classification problems, based on a bottleneck of high-level concepts. Existing CBM methods rely on a linear aggregation of the concept scores to compute predictions. However, a large number of concepts is often used in this linear approach, which undermines explainability and favors information leakage. In general, the underlying relation between concepts and output logits is not linear. Therefore, we introduce Hoeffding Concept Bottleneck Models (HCBM), which build on the Hoeffding functional decomposition of gradient-boosted trees to provide non-linear and sparse aggregations of concept scores, and generate compact predictions using prime implicants. HCBM have strong theoretical properties of robustness to interconcept leakage, and outperform sparse linear CBM in practice, as shown in extensive experiments. Beyond classification, HCBM can be adapted to object detection, and we focus on a challenging case with overhead images to show the high performance of HCBM in these settings.
