---
title: "Div3DAfford: Diverse 3D affordance grounding"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28917"
tags: ["Div3DAfford", "3D可供性", "多掩码预测"]
---

# Div3DAfford: Diverse 3D affordance grounding

提出多样化3D可供性定位任务与Div3DAffordNet集合预测模型，并自动合成基准，GED-SIM从0.745降至0.492。

[阅读原文](https://arxiv.org/abs/2611.28917)

## 内容

arXiv:2611.28917v1 Announce Type: new
Abstract: 3D affordance grounding aims to localize 3D regions specified by an interaction query. Existing methods predict a single affordance mask, overlooking the inherent diversity of human-object interactions. We introduce diverse 3D affordance grounding, a new task that requires predicting multiple plausible regions for a given object and affordance query. We then propose Div3DAffordNet, a transformer-based set prediction model capable of generating diverse affordance regions. To address the scarcity of diverse 3D affordance data, we develop an automated pipeline leveraging 2D generative models and 3D reconstruction techniques to synthesize 3D affordances, followed by lightweight human verification (reducing the annotation time by 72X), yielding the Div3DAfford benchmark. Extensive experiments show Div3DAffordNet effectively captures multi-mask affordance regions. Our method achieves the SOTA affordance grounding performance in the multi-mask setting, reducing GED-SIM from 0.745 to 0.492, while maintaining competitive single-mask performance on the standard benchmark of 19.0 mIoU.
