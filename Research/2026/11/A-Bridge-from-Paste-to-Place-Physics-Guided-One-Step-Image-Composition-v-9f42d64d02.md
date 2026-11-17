---
title: "A Bridge from Paste to Place: Physics-Guided One-Step Image Composition via Object-Scene Interaction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.09387"
tags: ["Paste2Place", "图像合成", "物理引导"]
---

# A Bridge from Paste to Place: Physics-Guided One-Step Image Composition via Object-Scene Interaction

Paste2Place用物理引导流模型实现一步物体插入，并发布8.6万对P2P-Data数据集。

[阅读原文](https://arxiv.org/abs/2611.09387)

## 内容

arXiv:2611.09387v2 Announce Type: replace
Abstract: Realistic image composition makes a pasted object appear naturally present in a scene while preserving the pasted layout and fine foreground and background details. Reference-based insertion methods preserve overall object identity but can alter pose and fine details, often at substantial computational cost. Foreground harmonization and shadow generation address individual aspects of this task, but neither alone ensures natural integration. An efficient, unified solution remains an open challenge, and large-scale, high-quality datasets and benchmarks for this task are lacking. To address these challenges, we introduce Paste2Place, an end-to-end, physics-guided flow-based model that learns a direct latent bridge from pasted inputs to realistic composites, guided by image-space corrections analytically derived from predicted physical components of object and scene appearance changes. To support training and evaluation, we introduce P2P-Data with 86K manually reviewed synthetic and real-scene training pairs, including dense physical annotations from our Blender rendering and validation pipeline for the synthetic subset. P2P-Bench combines paired compositions and manually pasted inputs from collected images into 1.5K examples for evaluating composition under user-chosen placements. Extensive qualitative and quantitative experiments demonstrate that Paste2Place achieves substantial advantages in image composition quality and inference speed across diverse scenarios.
