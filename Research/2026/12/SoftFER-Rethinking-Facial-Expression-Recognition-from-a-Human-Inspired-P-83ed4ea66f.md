---
title: "SoftFER: Rethinking Facial Expression Recognition from a Human-Inspired Perspective"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 71
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04568"
tags: ["SoftFER", "软标签", "AffectNet+"]
---

# SoftFER: Rethinking Facial Expression Recognition from a Human-Inspired Perspective

SoftFER在保留硬标签目标下引入多情绪软标签监督与局部人脸证据，AffectNet+八类准确率64.25%。

[阅读原文](https://arxiv.org/abs/2612.04568)

## 内容

arXiv:2612.04568v1 Announce Type: new
Abstract: Facial Expression Recognition (FER) is commonly formulated as a single-label classification problem, even though facial expressions often convey several plausible emotions simultaneously. This formulation discards information about competing emotions that may better reflect how people perceive facial expressions. We introduce SoftFER, a human-inspired FER framework that uses the multi-emotion soft-labels of AffectNet+ without replacing the conventional categorical objective. Our first component, Compatibility-Weighted Soft-Label Supervision (CWS), learns from an auxiliary soft-label head while reducing contradictory soft supervision according to its agreement with the hard label. Our second component, Soft-Label-Guided Local Facial Evidence (LFE), uses the predicted soft-label structure to estimate expression ambiguity, weight landmark-guided facial regions, and selectively refine the primary FER prediction through a protected residual correction. SoftFER reaches 64.25% accuracy on the full eight-class AffectNet+ evaluation with only a small parameter increase over POSTER++, and improves the retrained backbone across multiple AffectNet+ subsets and four external FER datasets. Detailed ambiguity analysis further shows that the local branch provides its strongest validation gain on highly ambiguous samples. These results suggest that modeling multi-emotion soft-labels that have been shown through human evaluation to better reflect facial-expression perception can complement one-hot FER supervision and provide a useful signal for when local facial evidence should influence recognition. The code will be made publicly available upon publication.
