---
title: "Learning What the True Labels Would Teach: Posterior Analytic Class-Incremental Learning with Unlabeled Data"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.20937"
tags: ["PACIL", "类增量学习", "CLIP软标签"]
---

# Learning What the True Labels Would Teach: Posterior Analytic Class-Incremental Learning with Unlabeled Data

提出用标签后验替代硬伪标签的类增量学习框架PACIL，18个设置上平均增量准确率最优。

[阅读原文](https://arxiv.org/abs/2611.20937)

## 内容

arXiv:2611.20937v1 Announce Type: cross
Abstract: In class-incremental learning with unlabeled data, each task brings only class names and unlabeled images, so CLIP's zero-shot predictions replace labels. Existing methods train on hard pseudo-labels, but a wrong one gives the true class zero probability, which self-training often confirms. We argue that each image should carry its label posterior, as an analytic classifier trained on posteriors equals the true-label one in expectation. The zero-shot prediction is not this posterior, as its class proportions confound name bias with true imbalance and it ignores other images. We propose Posterior Analytic Class-Incremental Learning (PACIL), which corrects the class prior with a prior selection rule and refines each distribution by a fixed-prior von Mises-Fisher mixture on whitened features. These soft labels train the classifier and replace labels to select its fusion weight with zero-shot CLIP by closed-form leave-one-out cross-validation. We prove that posterior targets minimize the mean-square gap to the true-label prediction and that their argmax widens this gap only through ambiguous images. The fusion weight selected with soft labels loses at most their distance to the posteriors in expected correct decisions. PACIL has the best average incremental accuracy among methods trained without labels on all 18 settings.
