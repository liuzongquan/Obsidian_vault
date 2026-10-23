---
title: "Post-Hoc Feature Selection Layer for Neural Networks Interpretability"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.31420"
tags: ["特征选择层", "可解释性", "表格数据"]
---

# Post-Hoc Feature Selection Layer for Neural Networks Interpretability

提出事后特征选择层，在不改变原模型架构与参数的前提下学习特征重要性，并与Integrated Gradients、DeepLIFT等解释方法对比。

[阅读原文](https://arxiv.org/abs/2610.31420)

## 内容

arXiv:2610.31420v1 Announce Type: cross
Abstract: The interpretability of complex neural networks remains a critical challenge, especially for models already deployed in high-stakes domains. To address this, we adapted the Feature Selection Layer (FSL) to optimize feature weights post-training, a variant we term post-hoc FSL. Our approach reframes the FSL as a lightweight, trainable module that integrates with already frozen pre-trained models on tabular datasets to highlight the features the original model considers most important. This post-hoc FSL learns feature relevance by fine-tuning its weights based on the original model's learned outputs. Crucially, this process is non-invasive, operating without altering the original model's architecture or its learned parameters. We conducted our experiments using both statistical and visual metrics, including accuracy, F1 score, recall, precision, weighted t-SNE and silhouette score, and also analyzed the stability of the post-hoc FSL on high-dimensional synthetic and real-world tabular datasets. We compared the post-hoc FSL feature weighting method using these metrics against the original embedded FSL and other post-hoc interpretability methods, such as Integrated Gradients, Noise Tunnel, DeepLIFT, Gradient SHAP, and Feature Ablation. Experimental results demonstrate that the post-hoc FSL feature weighting method successfully identified relevant features across the different datasets, maintaining the predictive power of the original neural network while enhancing its interpretability.
