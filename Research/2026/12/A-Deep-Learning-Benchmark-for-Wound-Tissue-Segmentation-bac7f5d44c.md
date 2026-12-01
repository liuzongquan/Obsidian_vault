---
title: "A Deep Learning Benchmark for Wound Tissue Segmentation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39948"
tags: ["伤口组织分割", "公开数据集", "编码器骨干"]
---

# A Deep Learning Benchmark for Wound Tissue Segmentation

发布568张像素级标注伤口组织数据集并基准37种配置，发现编码器骨干为主导因素。

[阅读原文](https://arxiv.org/abs/2611.39948)

## 内容

arXiv:2611.39948v1 Announce Type: cross
Abstract: Pixel-level classification of wound tissue types -granulation, slough/fibrin, and necrosis- is a clinically important yet understudied problem, and progress has been hampered by the absence of large, publicly available annotated datasets. We introduce a clinical dataset of 568 pixel-annotated RGB images collected from Cigli Training and Research Hospital (Bakircay University), which we publicly release and, to our knowledge, is the largest publicly available dataset for intra-wound tissue segmentation. Building on this resource, we present a systematic benchmark of 37 configurations spanning 9 segmentation architectures, 12 encoder backbones from six families, and 3 pretrained weight strategies, evaluated under a strictly controlled protocol to isolate architectural effects. Our key finding is that the encoder backbone is the dominant performance driver. Vision Transformer backbones (MiT series) outperform all CNN families regardless of segmentation architecture choice, while pretrained weights play a secondary role. We also provide a benchmark for wound region segmentation (background/skin/wound) across 29 configurations with varying architectures, backbones and pretrained weights. This second task is performed on a publicly available dataset consisting 2760 images. We further offer deployment recommendations covering accuracy-efficiency trade-offs for clinical settings. The dataset is available at https://collab.amatis.tr/en.
