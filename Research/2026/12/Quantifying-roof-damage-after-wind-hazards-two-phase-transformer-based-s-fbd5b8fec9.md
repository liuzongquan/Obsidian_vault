---
title: "Quantifying roof damage after wind hazards: two-phase transformer-based segmentation of post-event aerial imagery"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40103"
tags: ["屋顶损伤", "Mask2Former", "风灾评估"]
---

# Quantifying roof damage after wind hazards: two-phase transformer-based segmentation of post-event aerial imagery

用两阶段Mask2Former分割灾后航拍屋顶，输出受损面积与比例，Joplin误差6.66%。

[阅读原文](https://arxiv.org/abs/2611.40103)

## 内容

arXiv:2611.40103v1 Announce Type: new
Abstract: Regional-scale quantification of roof damage after wind hazards is time-sensitive and critical for decision making, but indistinct roof boundaries and occlusion often complicate damage measurement from post-event imagery. Conventional building-by-building surveys take weeks to months, while state-of-the-art automated image analysis mostly assigns one damage label per building, which identifies damaged buildings without measuring the extent of roof damage. This study presents a two-phase semantic segmentation framework that measures roof damage from post-event aerial imagery alone: one Mask2Former model delineates the roof footprint, and the other one labels every roof pixel as intact, damaged, tarp-covered, or shadowed, yielding the damaged roof area and the damage ratio (damaged portion within the roof) per image tile. For the 2011 Joplin tornado dataset, the predicted damage ratio deviated from manual annotation by 6.66% on average, and 43 of 47 image tiles with fully damaged roofs were correctly identified despite visually indistinct roof-debris boundaries. This deviation was 1.5 to 2 times as large for 3 alternatives: a single-phase model lost destroyed roofs that resemble debris, CLIPSeg struggled with tree shadows, and U-Net++ broke roofs into fragments. Fine-tuning with fewer than 100 labeled image tiles adapted the framework to Hurricane Melissa (2025) imagery from Jamaica with different building styles and reduced the error in damaged roof area by 87%. This work advances image-based roof assessment from building-level damage detection to pixel-level damage quantification, which supports rapid regional-scale recovery decisions and provides a basis transferable to other hazards and structures.
