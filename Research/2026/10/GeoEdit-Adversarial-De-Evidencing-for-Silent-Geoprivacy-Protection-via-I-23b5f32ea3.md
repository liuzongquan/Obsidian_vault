---
title: "GeoEdit: Adversarial De-Evidencing for Silent Geoprivacy Protection via Image Editing"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.26194"
tags: ["GeoEdit", "地理隐私", "对抗编辑"]
---

# GeoEdit: Adversarial De-Evidencing for Silent Geoprivacy Protection via Image Editing

提出GeoEdit对抗去证据框架，用最小图像编辑打断地理推理链，同时保持场景语义。

[阅读原文](https://arxiv.org/abs/2610.26194)

## 内容

arXiv:2610.26194v1 Announce Type: cross
Abstract: Recent efforts have demonstrated the strong capabilities of Multimodal Large Reasoning Models (MLRMs) in geographic reasoning. By jointly analyzing subtle visual cues, these models can infer the locations of photos, thus enabling doxing even by non-expert adversaries. Existing defense methods struggle to balance the shareability of photos with effective protection, and often fail to sufficiently disrupt the implicit geo-evidence chains embedded in scene semantics. To this end, we propose GeoEdit, an adversarial de-evidencing framework for silent geoprivacy protection via image editing. Specifically, we apply minimal edits to high-risk evidence anchors in the image, thereby disrupting the underlying spatial reasoning chains while preserving overall scene semantics. We identify these anchors by combining structured knowledge with adversarially discovered geographic cues. To further navigate the large editing action space, we adopt a learnable policy to iteratively refine editing decisions, distilling successful trajectories into transferable natural-language insights for consistent and efficient editing. Evaluated on LifePhotoBench, GeoEdit achieves strong protection against 6 mainstream MLRMs, outperforming visual perturbation baselines by over 0.59 in image fidelity.
