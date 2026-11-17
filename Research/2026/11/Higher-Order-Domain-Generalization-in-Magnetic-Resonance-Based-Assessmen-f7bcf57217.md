---
title: "Higher-Order Domain Generalization in Magnetic Resonance-Based Assessment of Alzheimer's Disease"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 69
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2601.01485"
tags: ["Extended MixStyle", "阿尔茨海默", "域泛化"]
---

# Higher-Order Domain Generalization in Magnetic Resonance-Based Assessment of Alzheimer's Disease

提出引入偏度与峰度扰动的Extended MixStyle，在NACC训练并跨三个队列测试，macro-F1平均提升2.4个百分点。

[阅读原文](https://arxiv.org/abs/2601.01485)

## 内容

arXiv:2601.01485v3 Announce Type: replace
Abstract: Despite progress in deep learning for Alzheimer's disease (AD) diagnostics, models trained on structural magnetic resonance imaging (sMRI) often do not perform well when applied to new cohorts due to domain shifts from varying scanners, protocols and patient demographics. AD, the primary driver of dementia, manifests through progressive cognitive and neuroanatomical changes like atrophy and ventricular expansion, making robust, generalizable classification essential for real-world use. While convolutional neural networks and transformers have advanced feature extraction via attention and fusion techniques, single-domain generalization (SDG) remains underexplored yet critical, given the fragmented nature of AD datasets. To bridge this gap, we propose Extended MixStyle (EM), a higher-order extension of MixStyle that incorporates skewness and kurtosis into feature-statistic perturbation to mimic diverse distributional variations. Trained on sMRI data from the National Alzheimer's Coordinating Center (NACC; $n=4,647$) to differentiate participants with normal cognition (NC) from those with mild cognitive impairment (MCI) or AD and tested on three unseen cohorts (total $n=3,126$), EM yields enhanced cross-domain performance, with an average numerical gain of 2.4 percentage points in macro-F1 over the 3D U-Net baseline, underscoring its potential for improving cross-cohort generalization in sMRI-based AD classification. The source code is available at https://github.com/zobia111/Extended-Mixstyle.
