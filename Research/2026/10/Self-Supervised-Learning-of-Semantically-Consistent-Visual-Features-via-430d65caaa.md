---
title: "Self-Supervised Learning of Semantically Consistent Visual Features via a Simple 3D Prior"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.16988"
tags: ["自监督学习", "语义对应", "3D先验"]
---

# Self-Supervised Learning of Semantically Consistent Visual Features via a Simple 3D Prior

提出自监督方法，利用对比学习与分布匹配学习拓扑复杂类别的语义一致视觉特征。

[阅读原文](https://arxiv.org/abs/2610.16988)

## 内容

arXiv:2610.16988v1 Announce Type: new
Abstract: Visual features extracted from vision models like DINOv2 or Stable Diffusion enable high quality semantic correspondence between images. However, such features exhibit documented limitations that hinder accurate correspondence estimation such as the inability to disambiguate the left from right for categories exhibiting symmetries or repeated parts. Previous attempts to improve these features rely on using supervised data such as annotated keypoint pairs or camera pose information, or make restrictive topological assumptions, such as modelling the object of interest as a 3D sphere. We introduce a new self-supervised approach that allows us to learn features for topologically complex object categories using a simple prior. Instead of relying on an expensive instance-level analysis by synthesis pipeline, our approach makes use of contrastive learning and distribution matching at the global dataset-level to learn the coarse shape and appearance of a category. Combined with additional geometric losses, this enables us to replicate the global and local statistics of visual features which match those that are extracted from real images. Quantitative results are presented across several challenging object categories, demonstrating the effectiveness of our approach.
