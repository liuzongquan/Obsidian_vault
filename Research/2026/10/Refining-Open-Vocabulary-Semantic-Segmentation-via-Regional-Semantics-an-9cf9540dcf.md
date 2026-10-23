---
title: "Refining Open-Vocabulary Semantic Segmentation via Regional Semantics and Visual Prototypes"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.30623"
tags: ["开放词表分割", "CLIP", "视觉原型"]
---

# Refining Open-Vocabulary Semantic Segmentation via Regional Semantics and Visual Prototypes

改造CLIP视觉编码器注意力并引入视觉原型，缓解模态差距提升分割。

[阅读原文](https://arxiv.org/abs/2610.30623)

## 内容

arXiv:2610.30623v1 Announce Type: new
Abstract: Contrastive Language-Image Pre-training (CLIP) has shown superior performance in the image-level open-vocabulary classification task, benefiting from its powerful alignment of visual features and text embeddings. However, dense prediction tasks require models to perform pixel-level predictions, necessitating modifications to CLIP for region-text alignment. In this paper, we adjust the attention layers within the vanilla visual encoder of CLIP. With a novel attention calculation method for selective attention features, the model retains more regional semantic information. To further mitigate the negative impact of the modality gap, we introduce additional visual prototypes to refine the original predictor solely based on text embeddings. Specifically, patch features with confident predictions are selected to form an additional auxiliary memory-based classifier for more accurate prediction. We further integrate an optimizable feature extractor with an exponential moving average updating strategy to enhance prediction quality. Extensive experiments on $5$ semantic segmentation datasets demonstrate the effectiveness of our method.
