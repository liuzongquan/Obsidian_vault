---
title: "Assessing feature scorer results on high-dimensional datasets with t-SNE"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.39009"
tags: ["t-SNE", "特征评分", "可视化"]
---

# Assessing feature scorer results on high-dimensional datasets with t-SNE

提出加权t-SNE可视化特征评分器结果，并用轮廓系数辅助比较九种评分方法。

[阅读原文](https://arxiv.org/abs/2610.39009)

## 内容

arXiv:2610.39009v1 Announce Type: cross
Abstract: While vast literature on high-dimensional data visualization is available, there are not many works regarding the visualization of feature scorers and their results. Feature scorers are algorithms that assign numerical importance to each feature of multi-dimensional datasets. These importance scores can be used in several applications, such as feature selection, knowledge discovery, and machine learning interpretability. There are several feature scorers to choose from, and often no single metric or ground truth is available to guarantee the quality of their results. In this scenario, visualization can become valuable to support the decision of which method to choose and how good its results are. For this goal, this work presents "weighted t-SNE." It modifies the relationship between data points in the embedded 2D space to reflect the importance of each dimension of the original datasets as assessed by a feature scorer. This research discusses how to implement weighted t-SNE, proposes the silhouette coefficient as a numerical evaluation of the results, and shows several examples of its use in practice. Synthetic and real-world tabular datasets are used in the experiments together with nine feature scorers, ranging from Mutual Information to neural networks. Each feature scorer produces unique visualizations, and weighted t-SNE can be used to compare and choose the one that better suits a given dataset and task. Weighted t-SNE can also visually show the importance of features learned by machine learning models and help us see how they are organizing the data, increasing their interpretability.
