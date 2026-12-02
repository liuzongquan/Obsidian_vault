---
title: "uniAtlas: Training-Free Universal Multimodal Atlas Building"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01417"
tags: ["uniAtlas", "医学图谱", "配准"]
---

# uniAtlas: Training-Free Universal Multimodal Atlas Building

提出免训练框架uniAtlas，用配准基础模型从非配对多模态数据联合构建图谱，跨模态Dice达79.1%，优于ANTs的66.3%。

[阅读原文](https://arxiv.org/abs/2612.01417)

## 内容

arXiv:2612.01417v1 Announce Type: new
Abstract: Multimodal atlases provide a common coordinate system for analyzing images acquired with different imaging protocols while retaining a separate intensity image for each modality. However, atlas building often requires costly iterative optimization or dataset-specific network training, which limits its scalability across anatomies and modalities. Existing multimodal atlas building typically requires paired acquisitions. We propose uniAtlas, a training-free framework that uses a registration foundation model to build monomodal and multimodal atlases, and the first approach to jointly construct modality-specific atlases from unpaired multimodal datasets. For multimodal data, uniAtlas registers every image to the atlases of all modalities and updates each atlas only from images of its own modality. This procedure enables atlases to share one anatomical coordinate system, while each atlas keeps the appearance of its modality. Optional instance optimization and segmentation guidance further improve anatomical correspondence while keeping the shared registration model fixed. We evaluate uniAtlas on eight monomodal and multimodal datasets covering brain, abdominal, lung, and knee anatomy across CT and multiple MRI sequences. The jointly built multimodal atlases enable direct cross-modality segmentation transfer without atlas-to-atlas registration, achieving 79.1% mean cross-modality Dice compared to 66.3% for ANTs, and rising to 85.0% with instance optimization and segmentation guidance. For monomodal atlas building, uniAtlas outperforms the strongest baseline by 9.4 Dice points on average. Code is available at https://github.com/ucsdbiag/uniAtlas.
