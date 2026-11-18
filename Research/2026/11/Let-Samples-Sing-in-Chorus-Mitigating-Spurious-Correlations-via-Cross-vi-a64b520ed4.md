---
title: "Let Samples Sing in Chorus: Mitigating Spurious Correlations via Cross-view Consensus"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22668"
tags: ["CHORD", "去偏", "跨视图共识"]
---

# Let Samples Sing in Chorus: Mitigating Spurious Correlations via Cross-view Consensus

提出多视图跨视图共识去偏框架CHORD，无需偏置标注，在视觉、语言、语音与医学影像七个基准提升最差组准确率。

[阅读原文](https://arxiv.org/abs/2611.22668)

## 内容

arXiv:2611.22668v1 Announce Type: new
Abstract: Deep models often rely on spurious correlations that fail on underrepresented groups. Existing methods either correct human-specified bias attributes or infer unknown biases from the learned representation space. However, annotated attributes may differ from the shortcuts actually used by a model, while a single representation provides incomplete and potentially noisy evidence. Our key insight is that a bias obscured in one feature space may be clearer in another. In this work, we propose CHORD (Cross-view Harmonic Outlier Reversal for Debiasing), a multi-view framework that allows samples to "sing in chorus" across diverse representation spaces to achieve robust cross-view consensus. CHORD aggregates aggregates within-class partitions in each view, which is a proxy for specifying candidate biases, to debias the target representation and classifier without bias supervision. Experiments on seven benchmarks across vision, language, speech, and medical imaging show consistent improvements in worst-group accuracy. Code and checkpoints are available at https://github.com/davelee-uestc/chord\_debiasing\_public .
