---
title: "Learning Administrative Boundary-Aware Location Encoders via Reverse Geocoding"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.24306"
tags: ["位置编码器", "反向地理编码", "行政区边界"]
---

# Learning Administrative Boundary-Aware Location Encoders via Reverse Geocoding

论文提出用反地理编码文本作为自监督信号学习行政区边界感知的位置编码器，并提出 RevGeoRQ 架构提升下游地理预测表现。

[阅读原文](https://arxiv.org/abs/2610.24306)

## 内容

arXiv:2610.24306v2 Announce Type: replace-cross
Abstract: Location encoders learn compact representations of latitude--longitude coordinates for downstream geospatial prediction tasks. Existing approaches are pretrained using continuous or naturally occurring supervision, such as imagery, climate variables, or species distributions, and therefore do not explicitly capture administrative boundaries or place names, despite their strong influence on many real-world geospatial phenomena. We introduce, to our knowledge, the first method for learning administrative boundary-aware location encoders, using reverse-geocoded text as a self-supervised training signal. Our approach can be applied to existing location encoder architectures and consistently improves their downstream performance. We further introduce RevGeoRQ, a custom architecture tailored to reverse-geocoding supervision, which yields additional gains and exceeds contemporary location encoders on several downstream tasks. Finally, the use of human-interpretable reverse-geocoded strings and residual-quantized semantic IDs provides a more interpretable representation of geographic location than existing approaches. Code and model weights to be released soon.
