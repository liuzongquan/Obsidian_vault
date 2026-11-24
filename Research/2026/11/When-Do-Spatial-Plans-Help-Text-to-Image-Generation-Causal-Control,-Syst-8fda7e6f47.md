---
title: "When Do Spatial Plans Help Text-to-Image Generation? Causal Control, System Utility, and Text Responsiveness"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30514"
tags: ["空间规划", "文生图", "因果控制"]
---

# When Do Spatial Plans Help Text-to-Image Generation? Causal Control, System Utility, and Text Responsiveness

受控研究空间规划对文生图的作用，发现修正位置尺寸提升空间IoU，但匹配算力下直接文本不劣。

[阅读原文](https://arxiv.org/abs/2611.30514)

## 内容

arXiv:2611.30514v1 Announce Type: new
Abstract: A generator can follow a spatial plan, but the benefit of supplying that plan depends on what the model can already do from text. In a controlled study with 18 paired training seeds, correcting predicted positions and sizes improves spatial intersection-over-union by 0.030, yet direct text is non-inferior at matched training compute. In a pretrained generator, a fixed rule layout improves two-object task success over the same text-only adapter by 12.50 percentage points, mostly by separating objects that already appear in the correct order. We then ask whether a more precise instruction can achieve the same separation across conditioning paths. On 288 new task families, adding a minimum-gap instruction improves success by 37.15 points with the text-only adapter, by at most 0.69 points with widely spaced regions, and by 6.94 points with tightly spaced regions. Under tight regions, 230 of 288 baseline images have the correct objects and direction yet miss the required gap, ruling out a high baseline success rate as the sole explanation for the weak text response.
