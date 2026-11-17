---
title: "Probing Where Surprise Happens: Localized Violation-of-Expectation Evaluation of Video World Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.18979"
tags: ["VOE评估", "视频世界模型", "V-JEPA"]
---

# Probing Where Surprise Happens: Localized Violation-of-Expectation Evaluation of Video World Models

提出局部化违反预期评估框架，指出全局聚合误差会掩盖或虚报视频世界模型对物理违反的时空判别。

[阅读原文](https://arxiv.org/abs/2611.18979)

## 内容

arXiv:2611.18979v1 Announce Type: new
Abstract: Violation-of-expectation (VOE) benchmarks evaluate intuitive physics in video world models by testing whether physically impossible events produce greater prediction errors than matched possible events. However, conventional VOE evaluations aggregate prediction errors across space and time, making it unclear whether successful discrimination reflects model's understanding of physical violations at the locations and time where they occur. To address this limitation, we introduce localized VOE evaluation, a framework that measures prediction error differences between possible and impossible events within spatial regions and temporal intervals associated with physical violations. We compare global, temporally localized, and spatiotemporally localized evaluations of V-JEPA models pretrained on developmental egocentric videos or large-scale natural video datasets. Our results reveal that global and localized judgments can diverge in both directions: global aggregation can either obscure correct localized discrimination or produce apparent discrimination without corresponding localized evidence. During continued pretraining on developmental egocentric videos, agreement between global and localized judgments changes non-monotonically, while confidence in localized judgments increases despite modest improvements in accuracy. Together, these findings establish localized VOE evaluation as a complementary diagnostic for assessing intuitive physics in video world models and demonstrate that global prediction errors do not necessarily reflect the spatiotemporal evidence of physical violations.
