---
title: "Beyond Augmentation: Score-Guided Pathological Prior for EEG-based Depression Detection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.00180"
tags: ["EEG", "抑郁症检测", "分数引导"]
---

# Beyond Augmentation: Score-Guided Pathological Prior for EEG-based Depression Detection

提出分数引导分类框架SGC，用无监督生成网络构建病理先验替代数据增强，在Mumtaz2016和MODMA上验证有效性。

[阅读原文](https://arxiv.org/abs/2606.00180)

## 内容

arXiv:2606.00180v3 Announce Type: replace-cross
Abstract: Deep learning-based Major Depressive Disorder (MDD) detection using Electroencephalography (EEG) is fundamentally constrained by the "small-sample dilemma." Prevailing generative data augmentation methods not only incur heavy computational overhead but also risk introducing synthetic noise, thereby blurring classification boundaries. To challenge the traditional "data quantity first" convention, we propose a novel framework "Beyond Augmentation": Score-Guided Classification (SGC). SGC does not synthesize pseudo-samples; instead, it utilizes an unsupervised generative network architecture to model the structural and statistical anomaly degrees of samples, serving as the core "Pathological Prior". This prior, after robust normalization, is explicitly fused with deep feature representations, thereby precisely guiding the classifier's decision boundary. Furthermore, to dynamically adapt to varying channel configurations, we propose a Cross-Channel Spatial Adaptation module, utilizing a spatial mapping mechanism to effectively resolve the hardware heterogeneity of mismatched channels in multi-center datasets. Extensive experiments on the Mumtaz2016 and high-density MODMA datasets demonstrate the effectiveness and exceptional generalizability of our method under the challenging "zero data augmentation" setting and at "zero sample synthesis cost".
Keywords: Electroencephalography (EEG), Depression Detection, Anomaly Score, Diffusion Models, Few-Shot Learning
