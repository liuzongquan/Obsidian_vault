---
title: "Does Stronger CLIP Generalization Transfer to Zero-Shot Anomaly Detection?"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01956"
tags: ["TrendAD", "零样本异常检测", "CLIP骨干"]
---

# Does Stronger CLIP Generalization Transfer to Zero-Shot Anomaly Detection?

发现CLIP泛化能力与零样本异常检测性能并不总有正相关，并提出TrendAD增强该趋势。

[阅读原文](https://arxiv.org/abs/2612.01956)

## 内容

arXiv:2612.01956v1 Announce Type: new
Abstract: CLIP-based zero-shot anomaly detection (ZSAD) uses pretrained image-text representations to identify anomalous images and localize defects without training on target-domain data. CLIP offers diverse pretrained backbones, but their AD performance is difficult to assess without target anomaly labels. This motivates selecting backbones with stronger generalization capability, assuming that they also achieve better AD performance. However, existing ZSAD methods have primarily focused on improving AD performance using specific backbones, leaving this assumption largely unexamined. We term this cross-backbone rank correlation the Generalization-AD Trend and show that existing ZSAD methods do not consistently exhibit a positive trend, with some even showing the opposite trend. To address this inconsistency, we propose TrendAD to strengthen this rank correlation while improving AD performance. TrendAD preserves CLIP's global image representation, recovers spatially informative final-layer patch features, and complements them with intermediate-layer features through closed-form orthogonal alignment. It learns only separate text decision axes for anomaly detection and localization through lightweight prompt optimization using our Text-Axis Margin Loss. Across nine CLIP ViT backbones and six AD datasets, TrendAD achieves the highest Spearman rank correlations among the compared methods for anomaly detection (0.85) and localization (0.93) while attaining competitive AD performance. These results suggest that, with TrendAD, public benchmark performance can guide backbone selection in ZSAD without target anomaly labels. Code will be available at https://github.com/jinwwo/TrendAD.
