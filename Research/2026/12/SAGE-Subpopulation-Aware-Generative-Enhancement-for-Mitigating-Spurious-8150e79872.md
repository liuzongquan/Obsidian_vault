---
title: "SAGE: Subpopulation-Aware Generative Enhancement for Mitigating Spurious Correlations"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.01051"
tags: ["SAGE", "生成式增强", "伪相关"]
---

# SAGE: Subpopulation-Aware Generative Enhancement for Mitigating Spurious Correlations

提出两阶段生成式增强框架SAGE，用聚类子标签生成针对性合成数据，在Waterbirds等数据上提升最差组准确率最多7.7点。

[阅读原文](https://arxiv.org/abs/2609.01051)

## 内容

arXiv:2609.01051v2 Announce Type: replace-cross
Abstract: Spurious correlations pose a significant challenge to the robustness of modern machine learning. The inherent imbalance in dataset distributions often leads traditional Empirical Risk Minimization (ERM) models to rely on majority spurious attributes for classification, resulting in poor performance on minority groups. This problem becomes particularly challenging when the spurious attributes are unavailable. Existing group-label-free methods often upsample minority groups or misclassified real training examples; repeating the same instances can reduce effective diversity and encourage overfitting. To mitigate these spurious correlations from a data-centric perspective in the absence of prior knowledge, we introduce Subpopulation-Aware Generative Enhancement (SAGE), a two-stage generative augmentation framework. Using cluster-derived sub-labels and class labels, we fine-tune a conditional generative model and text encoder, generating targeted synthetic data to fill underrepresented regions in the training set and construct a balanced validation set for last-layer reweighting. We experimentally show that SAGE achieves 89.5%, 85.7%, and 79.1% worst-group accuracy on Waterbirds, CelebA, and MetaShift, respectively, outperforming the best group-label-free baselines by up to 7.7 percentage points.
