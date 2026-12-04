---
title: "Dr. SAM3: Towards Generalizable Text-Prompted 3D Medical Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.06248"
tags: ["Dr. SAM3", "文本提示分割", "医学影像"]
---

# Dr. SAM3: Towards Generalizable Text-Prompted 3D Medical Segmentation

提出仅改训练与推理而不改架构的Dr. SAM3医学体积分割，MedSegFM平均语义Dice 77.8，跨CT强度转换精度仅变化2.1 Dice点。

[阅读原文](https://arxiv.org/abs/2612.06248)

## 内容

arXiv:2612.06248v1 Announce Type: new
Abstract: Text-prompted medical segmentation offers a simple interface: name a target and obtain its mask. However, even strong benchmark accuracy does not guarantee transfer: existing models, including medical adaptations of SAM3, degrade on external datasets or when computed tomography (CT) scans are preprocessed differently. We introduce Dr. SAM3, which adapts SAM3 to medical volumes by changing only its training and inference, not its architecture: training is rebalanced toward under-represented modalities and rare targets, and the model segments each slice independently or adds mask propagation between slices. On MedSegFM, the public five-modality benchmark used for training, the slice-wise model leads the evaluated models using public medical training data, with 77.8 mean semantic Dice and 40.5 mean instance F1. Without further fine-tuning, it attains the highest Dice among all evaluated text-prompted models on external CT and magnetic resonance datasets, and it segments organs in positron emission tomography, where training provides labels only for lesions, far more accurately than every baseline. Its accuracy changes by only 2.1 Dice points across three CT intensity conversions, whereas baselines adapted on the same data lose up to 37.0.
