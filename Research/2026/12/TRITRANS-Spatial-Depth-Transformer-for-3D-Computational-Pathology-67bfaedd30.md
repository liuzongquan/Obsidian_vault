---
title: "TRITRANS: Spatial-Depth Transformer for 3D Computational Pathology"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38102"
tags: ["TRITRANS", "3D病理", "空间深度Transformer"]
---

# TRITRANS: Spatial-Depth Transformer for 3D Computational Pathology

TRITRANS分解平面内与深度间注意力建模3D病理体积，在两个公开数据集上取得最优整体性能。

[阅读原文](https://arxiv.org/abs/2611.38102)

## 内容

arXiv:2611.38102v1 Announce Type: cross
Abstract: Three-dimensional (3D) histopathology specimens provide complementary morphological cues across tissue depths. Their effective integration requires capturing both intra-plane spatial relationships and inter-depth dependencies. Existing methods typically extend two-dimensional (2D) histopathology whole-slide image (WSI) models to volumetric data, but lack global interactions across the entire 3D volume. To address this limitation, we introduce TRITRANS (\textbf{Tri}age \textbf{Trans}former), a spatial-depth Transformer network for specimen-level diagnosis in 3D computational pathology. TRITRANS factorizes volumetric contextual modeling into two stages. First, the intra-plane Transformer incorporates spatial positional encodings to model relationships among tissue regions within each optical section. Then the inter-depth Transformer incorporates depth positional encodings to capture dependencies across the entire depth range. Experiments using three pre-trained pathology feature extractors on two public 3D pathology datasets against five baselines demonstrate that TRITRANS achieves state-of-the-art overall performance. Further ablation studies validate the effectiveness of the plane-first modeling order, spatial and depth positional encodings, and Transformer-based interaction strategies. These results highlight the value of modeling spatial and cross-depth context for 3D pathology diagnosis.
