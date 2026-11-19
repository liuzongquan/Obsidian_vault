---
title: "Anchoring with Visual Evidence: Explicit Semantic Anchors for Joint Change Detection and Captioning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.24462"
tags: ["ESA", "变化检测", "图像描述"]
---

# Anchoring with Visual Evidence: Explicit Semantic Anchors for Joint Change Detection and Captioning

提出显式语义锚点ESA，将实体存在、时序外观和空间范围作为条件指导遥感变化检测与描述生成，并在两个数据集上验证。

[阅读原文](https://arxiv.org/abs/2611.24462)

## 内容

arXiv:2611.24462v1 Announce Type: new
Abstract: Joint change detection and captioning seeks to localize changes and describe them from bi-temporal remote sensing images. A key challenge is translating dense visual evidence into the semantic conditions that guide description generation. We propose Explicit Semantic Anchors (ESA), a supervised interface that exposes entity presence, temporal appearance variation, and spatial extent. A prediction-guided readout combines visual features and predicted change probabilities, and three factor heads estimate the corresponding anchor activations. These activations guide generation through two complementary routes. The context route maps the three factor activations to three separate memory tokens, one per factor, and appends them to the dense visual memory, while the lexicon route produces an additive vocabulary bias at each decoding step. Dense visual memory remains available for spatial detail and information beyond the explicit factors. Anchor targets are derived from existing images and change annotations, requiring no additional anchor-level language annotation. At inference, all conditions are computed from the input image pair and the model's own predictions. Experiments on LEVIR-MCI and WHU-CDC show strong joint detection and captioning performance, supporting the use of supervised visual attributes as explicit conditions for change description generation.
