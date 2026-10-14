---
title: "Uni-RS: A Spatially Faithful Unified Understanding and Generation Model for Remote Sensing"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2601.17673"
tags: ["Uni-RS", "遥感统一模型", "空间忠实度"]
---

# Uni-RS: A Spatially Faithful Unified Understanding and Generation Model for Remote Sensing

提出面向遥感的统一多模态模型Uni-RS，通过空间布局规划缓解理解与生成间的空间反转诅咒。

[阅读原文](https://arxiv.org/abs/2601.17673)

## 内容

arXiv:2601.17673v2 Announce Type: replace-cross
Abstract: Unified remote sensing multimodal models exhibit a pronounced spatial reversal curse: Although they can accurately recognize and describe object locations in images, they often fail to faithfully execute the same spatial relations during text-to-image generation, where such relations constitute core semantic information in remote sensing. Motivated by this observation, we propose Uni-RS, the first unified multimodal model tailored for remote sensing, to explicitly address the spatial asymmetry between understanding and generation. Specifically, we first introduce explicit Spatial-Layout Planning to transform textual instructions into spatial layout plans, decoupling geometric planning from visual synthesis. We then impose Spatial-Aware Query Supervision to bias learnable queries toward spatial relations explicitly specified in the instruction. Finally, we develop Image-Caption Spatial Layout Variation to expose the model to systematic geometry-consistent spatial transformations. Extensive experiments across multiple benchmarks show that our approach substantially improves spatial faithfulness in text-to-image generation, while maintaining strong performance on multimodal understanding tasks like image captioning, visual grounding, and VQA tasks.
