---
title: "OCCAM: Improved Single-Cell Representation Learning and Perturbation Effect Prediction"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.21959"
tags: ["OCCAM", "单细胞表示", "扰动预测"]
---

# OCCAM: Improved Single-Cell Representation Learning and Perturbation Effect Prediction

提出基于MLP的Occam框架融合去噪细胞表示与基因交互、文本、蛋白序列特征，在跨上下文少样本扰动效应预测与双扰动组合上优于对比模型。

[阅读原文](https://arxiv.org/abs/2611.21959)

## 内容

arXiv:2611.21959v1 Announce Type: cross
Abstract: Predicting the effects of genetic perturbations requires models that generalize beyond observed cell contexts and gene combinations. We introduce Occam, a multilayer perceptron (MLP) framework for representation learning and perturbation-effect prediction. Occam combines cell representations learned through denoising with gene interaction, text, and protein-sequence features. It achieves the highest aggregate representation scores for perturbation information and cell-type preservation with batch integration. In cross-context few-shot prediction, a perturbation and a cell context are each observed during training, but never together. Occam better captures the measured response patterns for these unobserved combinations than four retrained competitors or direct transfer of the same perturbation's measured effects from other training cell lines. Without fine-tuning, Occam best distinguishes perturbations among the evaluated models and simple baselines in cell lines held out from predictor training, across seen and unseen assays. Predicting expression levels accurately in these settings remains challenging. For double perturbations, which target two genes simultaneously, Occam composes learned single-gene responses to better capture the combined response and reduce expression error compared with competing models and summed single-gene effects. These gains extend to both strongly additive and weakly additive responses. Together, these results support simple MLPs for cell representation learning and perturbation-effect prediction across contexts and gene combinations.
