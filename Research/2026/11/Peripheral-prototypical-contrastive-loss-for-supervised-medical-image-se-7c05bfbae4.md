---
title: "Peripheral prototypical contrastive loss for supervised medical image segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.02305"
tags: ["PPC损失", "医学分割", "边界识别"]
---

# Peripheral prototypical contrastive loss for supervised medical image segmentation

提出外周原型对比损失，聚焦目标边界模糊区域，在噪声标注下仍稳定提升分割性能。

[阅读原文](https://arxiv.org/abs/2611.02305)

## 内容

arXiv:2611.02305v1 Announce Type: new
Abstract: Robust segmentation of biomedical images remains challenging primarily due to ill-defined object boundaries. Although several loss functions have recently been proposed to enhance object boundary recognition, concerns remain about the susceptibility to unstable annotations resulting from boundary ambiguities. Here, we introduce the Peripheral Prototypical Contrastive (PPC) loss, which leverages prototypical contrastive learning to improve boundary recognition and enable stable training even under noisy annotation conditions. The PPC loss utilizes prototype features obtained from local regions near object boundaries, focusing specifically on ambiguous areas that have been challenging for existing approaches. Extensive experiments across multiple datasets demonstrated that the PPC loss consistently improve segmentation performance even under conditions with noisy labels. A newly proposed strategy, which adaptively determines the local region for prototype calculation, enhanced robustness and outperformed existing methods. Our findings indicate the potential of the PPC loss in facilitating scalable and reliable medical image segmentation, including the development of foundation models with imperfect annotations.
