---
title: "Auditing Where Concept Bottleneck Accuracy Comes From on CUB"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.28059"
tags: ["概念瓶颈模型", "CUB审计", "概念泄露"]
---

# Auditing Where Concept Bottleneck Accuracy Comes From on CUB

审计概念瓶颈模型在CUB上的精度来源，发现标注噪声大、类信息多经非局部特征进入概念分数，定位化使可解释性可测量但不保证真实依据。

[阅读原文](https://arxiv.org/abs/2610.28059)

## 内容

arXiv:2610.28059v1 Announce Type: cross
Abstract: Concept Bottleneck Models (CBMs) promise predictions that humans can inspect and correct through concepts such as "curved beak". Yet on CUB-200-2011, their standard benchmark, progress is measured like that of ordinary classifiers: by task and concept accuracy. Neither reveals whether the label is predicted from the exposed concept scores, or whether a concept is supported by visual evidence of that concept rather than by co-occurring features such as cues to the species as a whole. We audit where the accuracy of CBMs and Concept Embedding Models (CEMs) on CUB comes from. The CUB annotations are too noisy to explain it: class-level training labels agree with per-image annotations on only ~82% of image--concept pairs, and classifiers trained on per-image annotations reach only ~37% species accuracy. Leakage probes show that CEM predictions cannot be reconstructed from their concept scores; the missing class information sits in internal embeddings. We identify four design axes through which class information can enter concept scores---receptive field, shared versus concept-specific representations, norm-dependent scoring, and task supervision. An ablation shows that most of it enters through non-local features: restricting a ResNet50 backbone to local BagNet patches lowers the accuracy recoverable from concept scores from 72% to 43%, close to what ground-truth annotations support, while joint training raises it again at the cost of concept accuracy. Localization and occlusion show that locality makes grounding measurable but does not guarantee it: under class-level labels, local concept scores use the head as a proxy for body, wing, and tail concepts, and CEM concept scores barely respond to occluding their supporting part. Task and concept accuracy should thus support, not drive, the evaluation of CBMs, and given the noisy annotations, CUB accuracy gaps should not be overinterpreted.
