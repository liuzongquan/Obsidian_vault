---
title: "Jag: Direct Box Prediction for Efficient Visual Grounding"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.13239"
tags: ["Jag", "直接框预测", "视觉定位"]
---

# Jag: Direct Box Prediction for Efficient Visual Grounding

Jag用回归头一次前向直接预测四坐标，定位精度优于基座且延迟更低。

[阅读原文](https://arxiv.org/abs/2610.13239)

## 内容

arXiv:2610.13239v2 Announce Type: replace
Abstract: Visual grounding combines image--language understanding with geometric prediction, yet autoregressive multimodal models often express a box as a coordinate sequence. Sequential decoding adds computation to the multimodal processing needed for localization. Adapting these representations to box geometry offers a route to direct prediction. We present Jag, which adapts a compact pretrained multimodal model for direct continuous box prediction. A lightweight regression head reads the last valid input-token state, conditioned on the image and referring expression, and predicts all four box coordinates together. Geometric supervision jointly adapts the language backbone, visual merger, and regression head, allowing localization losses to shape both the multimodal representations and the coordinate mapping. Inference retains image--language processing and returns the box in one forward pass, without coordinate generation or text parsing. Across benchmarks, Jag consistently improves grounding accuracy over its base model across the observed target sizes and expression groups. Component ablation show that jointly adapting the representations and head substantially improves accuracy over training the head alone. Against existing specialized grounding models, it achieves competitive accuracy with lower single-request latency and GPU memory use. These results show how supervision tailored to the geometric answer can specialize a compact pretrained multimodal model for accurate grounding and efficient direct prediction. Project page: https://xyzzzh.github.io/Jag/
