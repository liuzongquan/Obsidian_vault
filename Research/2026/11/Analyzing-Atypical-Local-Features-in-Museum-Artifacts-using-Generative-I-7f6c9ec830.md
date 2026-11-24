---
title: "Analyzing Atypical Local Features in Museum Artifacts using Generative Image Inpainting"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28549"
tags: ["生成式修复", "博物馆文物", "区域特征"]
---

# Analyzing Atypical Local Features in Museum Artifacts using Generative Image Inpainting

用排除目标区域的LoRA修复模型重建文物局部，以重建难度发现区域性视觉特征。

[阅读原文](https://arxiv.org/abs/2611.28549)

## 内容

arXiv:2611.28549v1 Announce Type: new
Abstract: This study proposes a method for analyzing local visual features in museum artifacts that may appear atypical or unexpected. Objects in the same category often share a similar overall shape, while local details such as patterns, decorations, and facial expressions may reflect regional or cultural characteristics. We use the appearance distribution learned by an image generation model as a reference for what is generally expected within an artifact category. For each target region, we exclude images from that region and fine-tune a generative model using only images from the remaining regions. We then mask selected parts of artifact images from the target region and ask the region-excluded model to complete them. If the completed result differs greatly from the original image, the masked part may contain features that are difficult to predict from the appearance learned from other regions. We measure this difference using LPIPS and treat it as reconstruction difficulty for the generative model. We conduct experiments on images of kokeshi dolls, drums, and masks from the collection of the National Museum of Ethnology. For each category, we select several target regions, build region-excluded LoRA models, and perform inpainting on predefined local parts. The results show that typical shapes and simple decorations are often reconstructed consistently, whereas some region-specific colors, patterns, cord arrangements, and painted details are replaced with more common appearances. These results suggest that region-excluded inpainting can serve as an exploratory tool for finding region-specific local visual features in museum artifact images.
