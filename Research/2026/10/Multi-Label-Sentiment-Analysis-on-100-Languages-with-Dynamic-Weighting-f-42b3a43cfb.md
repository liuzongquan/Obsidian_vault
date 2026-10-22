---
title: "Multi-Label Sentiment Analysis on 100 Languages with Dynamic Weighting for Label Imbalance"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 72
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2008.11573"
tags: ["多标签情感分析", "标签不平衡", "100语言"]
---

# Multi-Label Sentiment Analysis on 100 Languages with Dynamic Weighting for Label Imbalance

提出动态类别加权缓解多标签情感分析标签不平衡，单一模型在三种语言的9项指标中7项取得当时最佳。

[阅读原文](https://arxiv.org/abs/2008.11573)

## 内容

arXiv:2008.11573v2 Announce Type: replace-cross
Abstract: We investigate cross-lingual sentiment analysis, which has attracted significant attention due to its applications in various areas including market research, politics and social sciences. In particular, we introduce a sentiment analysis framework in multi-label setting as it obeys Plutchik's wheel of emotions. We introduce a novel dynamic weighting method that balances the contribution from each class during training, unlike previous static weighting methods that assign non-changing weights based on their class frequency. Moreover, we adapt the focal loss that favors harder instances from single-label object recognition literature to our multi-label setting. Furthermore, we derive a method to choose optimal class-specific thresholds that maximize the macro-f1 score in linear time complexity. Through an extensive set of experiments, we show that our method obtains the state-of-the-art performance in 7 of 9 metrics in 3 different languages using a single model compared to the common baselines and the best-performing methods in the SemEval competition. We publicly share our code for our model, which can perform sentiment analysis in 100 languages, to facilitate further research.
