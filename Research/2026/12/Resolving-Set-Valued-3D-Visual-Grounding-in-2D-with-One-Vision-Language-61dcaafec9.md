---
title: "Resolving Set-Valued 3D Visual Grounding in 2D with One Vision-Language Model Call"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02382"
tags: ["集合值3D定位", "SAM3", "单次VLM调用"]
---

# Resolving Set-Valued 3D Visual Grounding in 2D with One Vision-Language Model Call

用一次LoRA-VLM调用输出结构化定位记录并结合冻结SAM3，SURPRISE3D上A25提升12.87点。

[阅读原文](https://arxiv.org/abs/2612.02382)

## 内容

arXiv:2612.02382v1 Announce Type: new
Abstract: Name-free 3D visual grounding identifies objects from descriptions of their function, spatial relations, or viewpoint without explicitly naming their categories. Unlike conventional single-object grounding, a description may refer either to all instances of a kind or to specific instances among others of the same kind. Most existing methods predict a single object and rely on scarce 3D-language supervision. We show that set-valued grounding can instead be resolved in 2D, without learning in 3D. Our framework uses a single call to a LoRA-adapted vision-language model to produce a structured grounding record containing free-text object names, a selection mode (one instance, several specific instances, or all instances of the named kinds), and image points identifying the intended instances. The model learns from image-space targets derived from 3D annotations, without a 3D loss or access to the scene's category list. A frozen video segmenter, SAM3, tracks the named objects across views, while fixed multi-view geometry lifts their masks onto the scene mesh. The predicted mode and points then determine the final set of instances. On SURPRISE3D, our framework achieves 36.85 A25, 22.85 A50, and 23.80 mIoU, establishing the highest reported results across all three metrics and exceeding the best published A25 by 12.87 points. It also outperforms an end-to-end baseline using the same two models by 7.98 A25 points. An oracle analysis identifies 2D segmentation as the dominant remaining bottleneck and shows that, given correct upstream predictions and masks, the fixed 3D stage recovers almost every target. Code is available at https://github.com/yathAg/set-valued-3dvg.
