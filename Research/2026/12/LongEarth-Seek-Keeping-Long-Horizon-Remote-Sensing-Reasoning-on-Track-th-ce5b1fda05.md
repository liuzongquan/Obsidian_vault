---
title: "LongEarth-Seek: Keeping Long-Horizon Remote Sensing Reasoning on Track through Process-Guided Evidence Seeking"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38041"
tags: ["LongEarth", "遥感推理", "长时序"]
---

# LongEarth-Seek: Keeping Long-Horizon Remote Sensing Reasoning on Track through Process-Guided Evidence Seeking

提出过程引导的遥感视觉语言智能体，用双路时间选择与同区域跟踪缓解注意力分散和漂移，并发布LES-Bench。

[阅读原文](https://arxiv.org/abs/2611.38041)

## 内容

arXiv:2611.38041v1 Announce Type: cross
Abstract: Understanding long-term surface change from remote sensing imagery requires identifying critical observations and maintaining coherent reasoning across extended temporal sequences. However, existing approaches face two fundamental challenges: attention dispersion, where sparse but decisive change evidence is diluted by redundant or seasonal observations, and attention drift, where repeated inspections can shift the search away from the target region or the original task. To address these challenges, we propose LongEarth-Seek, a vision-language agent for process-guided active evidence seeking. Specifically, Dual-Path Temporal Selection identifies critical change observations through relation-guided temporal comparisons, distinguishing meaningful transitions from seasonal variations. Same-region Tracking anchors observations across dates to a consistent geographic target, preventing spatial drift during long-horizon evidence seeking. These components are integrated through Process-guided Memory, which maintains verified and unresolved change relations to guide subsequent observations and progressively refine the evolving interpretation. We further introduce LES-Bench, a benchmark covering diverse land-cover types and long-term change dynamics across four progressive reasoning levels. Extensive experiments demonstrate that LongEarth-Seek effectively identifies critical change stages and actively seeks missing observations to refine its interpretation.
