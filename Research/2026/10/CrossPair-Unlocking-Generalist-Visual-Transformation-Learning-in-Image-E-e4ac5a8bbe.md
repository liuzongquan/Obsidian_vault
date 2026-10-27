---
title: "CrossPair: Unlocking Generalist Visual Transformation Learning in Image Editors"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.34333"
tags: ["CrossPair", "示例驱动编辑", "视觉变换迁移"]
---

# CrossPair: Unlocking Generalist Visual Transformation Learning in Image Editors

让多模态图像编辑器从一对示例迁移多种视觉变换，构建Transform-360K数据集并提升编辑方向一致性。

[阅读原文](https://arxiv.org/abs/2610.34333)

## 内容

arXiv:2610.34333v1 Announce Type: new
Abstract: Language models switch tasks from demonstrations, but vision still often relies on separate systems for restoration, editing, and stylization. A before--after example offers a shared instruction only if the transferable change can be separated from the scene that demonstrates it. We introduce CrossPair, which adapts a pretrained multimodal image editor to transfer diverse transformations from one exemplar pair. Exemplar-before, exemplar-after, and query images take fixed roles in its native VLM and VAE pathways: the VLM extracts operation semantics, while the VAE retains fine appearance and structure. A training-only, change-aware DINOv3 objective aligns feature-change directions across content-distinct scenes, guiding the output to follow the demonstrated relation without an inference-time encoder. We construct Transform-360K by grouping filtered pairs from conditional representations, restoration, editing, virtual try-on, and stylization under shared transformations. On Relation252K-derived seen and held-out transformations, \method improves target agreement and edit-direction similarity over released systems. Ablations show that the semantic and visual exemplar routes are complementary and that DINO relation alignment further strengthens transfer; Transform-360K training also improves aggregate held-out-operation scores.
