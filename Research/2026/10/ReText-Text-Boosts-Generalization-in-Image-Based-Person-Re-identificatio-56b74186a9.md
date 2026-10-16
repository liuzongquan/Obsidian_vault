---
title: "ReText: Text Boosts Generalization in Image-Based Person Re-identification"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2602.05785"
tags: ["ReText", "行人重识别", "视觉语言模型"]
---

# ReText: Text Boosts Generalization in Image-Based Person Re-identification

提出ReText利用VLM生成文本描述并联合训练，提升跨域行人重识别泛化能力。

[阅读原文](https://arxiv.org/abs/2602.05785)

## 内容

arXiv:2602.05785v2 Announce Type: replace-cross
Abstract: Generalizable image-based person re-identification (Re-ID) aims to recognize individuals across cameras in unseen domains without retraining. While visual features are sensitive to domain shifts, natural language descriptions remain consistent across domains, regardless of lighting changes and other biases. Since well-known multi-camera datasets lack textual descriptions, we update them with captions through a fine-tuned Vision-Language Model (VLM). We propose ReText, a novel method trained with textual supervision to enrich visual features with semantic cues. Besides, inspired by recent findings showing that incorporating single-camera data into training improves generalization, we also adopt this strategy. However, in contrast to such prior works, we exploit not only visual information but also the textual annotations naturally accompanying these samples. Finally, during training, ReText jointly optimizes three tasks: (1) Re-ID, (2) image-text matching, and (3) image reconstruction guided by text. Experiments demonstrate that ReText achieves strong generalization and significantly outperforms state-of-the-art methods on cross-domain Re-ID benchmarks. The expanded multi-camera datasets and VLM weights are publicly available at https://github.com/timmzak/ReText.
