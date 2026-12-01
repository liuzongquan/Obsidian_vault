---
title: "Memory-Augmented Scene Understanding and Exploration for Open-World Aerial Object-Goal Navigation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38564"
tags: ["空中目标导航", "八叉树记忆", "UAV"]
---

# Memory-Augmented Scene Understanding and Exploration for Open-World Aerial Object-Goal Navigation

OctMem-Agent用自适应八叉树记忆与指令引导记忆查询，在UAV-ON上成功率提升7.5%。

[阅读原文](https://arxiv.org/abs/2611.38564)

## 内容

arXiv:2611.38564v1 Announce Type: cross
Abstract: Aerial object-goal navigation (Aerial ObjectNav) requires an Unmanned Aerial Vehicle (UAV) to navigate to target objects in large-scale outdoor environments using only visual observations and high-level object descriptions, without detailed step-by-step instructions. Existing approaches rely on local observations or short-term history, lacking comprehensive scene understanding and effective spatial exploration strategies, which constrains their navigation capability in complex aerial scenarios. To address these challenges, we propose \textbf{OctMem-Agent}, an octree memory-augmented framework for Aerial ObjectNav. Specifically, we introduce an Adaptive Octree Memory Representation that incrementally aggregates RGB-D observations into a hierarchical 3D representation, capturing both explored regions and unexplored frontiers across large-scale aerial environments. We further propose a Instruction-Guided Memory Query module that extracts task-relevant scene and exploration tokens through instruction-modulated queries. By integrating these tokens with visual observations and language instructions, OctMem-Agent achieves comprehensive scene understanding and effective spatial exploration for target localization. Extensive experiments on the Aerial ObjectNav benchmark UAV-ON demonstrate that our method achieves a significant 7.5\% improvement in success rate over existing methods, validating the effectiveness of our design.
