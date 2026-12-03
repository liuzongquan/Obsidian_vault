---
title: "BRepFacetGen: Reverse Engineering B-Reps By Generative Face Segmentation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03899"
tags: ["BRepFacetGen", "B-Rep", "面分割"]
---

# BRepFacetGen: Reverse Engineering B-Reps By Generative Face Segmentation

提出BRepFacetGen生成式面分割框架，从几何反推CAD B-Rep结构。

[阅读原文](https://arxiv.org/abs/2612.03899)

## 内容

arXiv:2612.03899v1 Announce Type: cross
Abstract: Boundary representations (B-Reps) are fundamental to computer-aided design (CAD), as they encode editable parametric surfaces together with the precise topological structure required by downstream engineering workflows. In contrast, modern 3D generative models produce meshes or implicit fields, leaving a gap between high-quality geometry synthesis and CAD-native representations. Existing reconstruction pipelines treat B-Rep recovery as deterministic segmentation and fitting on discrete samples, despite the inherent ambiguity of CAD-style face decompositions, often resulting in unstable topology recovery. We introduce BRepFacetGen, a generative framework that formulates CAD structure inference as a latent variable problem conditioned on geometry representing continuous surfaces. Our representation couples a pretrained geometry latent set with a geometry-conditioned label latent space that models multiple plausible dense surface segmentations, naturally handling permutation ambiguity and structural non-uniqueness. Joint decoding yields a faceted mesh where each segment maps to a B-Rep face that can be recovered by surface fitting and topology reconstruction. Experiments show improved segmentation and more reliable downstream B-Rep recovery, as well as strong performance in image-conditioned and point-conditioned B-Rep generation.
