---
title: "Where and How Far: Geometry-Aware Completion for Amodal Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01731"
tags: ["GEODE", "非模态分割", "几何补全"]
---

# Where and How Far: Geometry-Aware Completion for Amodal Segmentation

提出几何感知补全框架GEODE，显式预测遮挡边界，在COCO-A等基准上提升不可见区域分割。

[阅读原文](https://arxiv.org/abs/2612.01731)

## 内容

arXiv:2612.01731v1 Announce Type: new
Abstract: Amodal segmentation, which aims to predict the complete object mask covering both visible and occluded regions, is important for understanding full object structure and spatial extent in complex scenes. Direct amodal prediction is under-constrained, since the visible observation is consistent with many complete shapes. Recent completion-first methods alleviate this ambiguity by synthesizing the whole-object appearance using generative priors, but provide little explicit geometry for where the object could continue and where completion could stop. We observe that occluded regions attach to specific segments of the visible contour and vary widely in extent, so neither uniform nor fixed-range expansion can recover them. This motivates identifying these segments and predicting the complete shape. Guided by this analysis, we propose GEODE, a GEOmetry-aware completion-first framework that makes geometry explicit during both object completion and mask DEcoding through a two-stage proposal-and-anchoring design. During object completion, GEODE generates the whole-object shape jointly with appearance to capture variable extents, and uses the shape to guide appearance synthesis. During mask decoding, it predicts a positive-boundary map marking the visible-contour segments where the object continues behind an occluder and conditions amodal mask prediction on it. Without COCO-A supervision, our completion-only model achieves state-of-the-art zero-shot performance, with the largest gain on KINS invisible mIoU (+14.75pp). Adapted to COCO-A alone, the full GEODE outperforms the previous state of the art on COCO-A and the unseen BSDS-A benchmark by 1.75pp and 2.81pp in invisible mIoU, respectively. Overall, GEODE shows that a generative whole-object proposal and an explicit positive-boundary map provide complementary evidence for recovering occluded objects.
