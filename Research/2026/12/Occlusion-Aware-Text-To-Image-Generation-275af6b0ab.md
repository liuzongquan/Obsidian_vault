---
title: "Occlusion-Aware Text-To-Image Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.03488"
tags: ["实例归属崩塌", "遮挡生成", "布局注意力"]
---

# Occlusion-Aware Text-To-Image Generation

指出密集场景文生图存在实例归属崩塌，用布局感知注意力偏置与非模态平衡损失改善计数准确性，并发布OverlapDepth-45K。

[阅读原文](https://arxiv.org/abs/2607.03488)

## 内容

arXiv:2607.03488v2 Announce Type: replace
Abstract: Text-to-image diffusion models fail to generate correct object counts in dense scenes, where overlapping instances collapse into indistinguishable structures despite appearing visually plausible. We identify this as instance ownership collapse: tokens from overlapping objects interact freely through attention, while heavily occluded instances receive weak supervision due to their small visible areas. We address this through layout-aware attention biases that softly bias token interactions toward region-consistent grouping and suppress cross-instance leakage, paired with an amodal-balanced loss that amplifies gradients for occluded objects based on their occlusion level. To enable systematic evaluation, we introduce OverlapDepth-45K, a benchmark of densely overlapping scenes with amodal supervision. Our approach substantially improves count accuracy and prevents instance merging while preserving image quality. Project page: https://bachngoh.github.io/AIBL
