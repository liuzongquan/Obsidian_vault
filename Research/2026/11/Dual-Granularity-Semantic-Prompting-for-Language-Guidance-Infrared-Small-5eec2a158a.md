---
title: "Dual-Granularity Semantic Prompting for Language Guidance Infrared Small Target Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2511.19306"
tags: ["红外小目标", "语言提示", "DGSPNet"]
---

# Dual-Granularity Semantic Prompting for Language Guidance Infrared Small Target Detection

提出DGSPNet，用双粒度语义提示与文本引导注意力增强红外小目标检测，无需推理时标注。

[阅读原文](https://arxiv.org/abs/2511.19306)

## 内容

arXiv:2511.19306v2 Announce Type: replace
Abstract: Infrared small target detection remains challenging due to limited feature representation and severe background interference, resulting in sub-optimal performance. While recent CLIP-inspired methods attempt to leverage textual guidance for detection, they are hindered by inaccurate text descriptions and reliance on manual annotations. To overcome these limitations, we propose DGSPNet, an end-to-end language prompt-driven framework. Our approach integrates dual-granularity semantic prompts: coarse-grained textual priors (e.g., 'infrared image', 'small target') and fine-grained personalized semantic descriptions derived through visual-to-textual mapping within the image space. This design not only facilitates learning fine-grained semantic information but also can inherently leverage language prompts during inference without relying on any annotation requirements. By fully leveraging the precision and conciseness of text descriptions, we further introduce a text-guide channel attention (TGCA) mechanism and text-guide spatial attention (TGSA) mechanism that enhances the model's sensitivity to potential targets across both low- and high-level feature spaces. Extensive experiments demonstrate that our method significantly improves detection accuracy and achieves state-of-the-art performance on three benchmark datasets.
