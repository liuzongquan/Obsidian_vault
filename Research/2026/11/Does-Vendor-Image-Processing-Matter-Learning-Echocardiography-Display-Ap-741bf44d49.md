---
title: "Does Vendor Image Processing Matter? Learning Echocardiography Display Appearance from Native Beamspace Data"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 68
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.00184"
tags: ["超声心动图", "波束域", "厂商处理"]
---

# Does Vendor Image Processing Matter? Learning Echocardiography Display Appearance from Native Beamspace Data

用小型CNN从原生波束域数据复现GE超声显示风格，测试MAE较最优点映射降低43%。

[阅读原文](https://arxiv.org/abs/2611.00184)

## 内容

arXiv:2611.00184v1 Announce Type: cross
Abstract: Most echocardiography datasets contain vendor-processed images, but processing is often undocumented and may affect model performance and robustness. To address this, we train a small convolutional neural network to reproduce General Electric display appearance from native beamspace brightness-mode ultrasound, using 8 406 recordings from 605 unique patients. The beamspace CNN reduces test mean absolute error by 43% over the optimal pointwise brightness map, outperforms an equivalent Cartesian CNN and runs in real time on a CPU. Across the EchoXFlow and CAMUS datasets, unfiltered training followed by filtered evaluation yields the lowest mean Dice for every class, suggesting filtering may be useful as augmentation when evaluation data are filtered or their processing is unknown. Code and pretrained weights: https://github.com/Ahus-AIM/EchoAppearance
