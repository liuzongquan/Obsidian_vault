---
title: "Unified Multi-view Reconstruction and View Synthesis for Scalable Visual Geometry Learning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02440"
tags: ["Uni3D", "多视图重建", "视图合成"]
---

# Unified Multi-view Reconstruction and View Synthesis for Scalable Visual Geometry Learning

论文提出统一多视图重建与视图合成框架 Uni3D，可在无相机标注视频上联合训练并提升两项任务。

[阅读原文](https://arxiv.org/abs/2612.02440)

## 内容

arXiv:2612.02440v2 Announce Type: replace
Abstract: Multi-view visual geometry learning has made rapid progress, but its scalability remains limited by supervision. State-of-the-art reconstruction models typically rely on datasets with geometry and camera annotations, which are costly to obtain, while novel-view synthesis models similarly require calibrated multi-view data, restricting their ability to learn from raw video collections. We present Uni3D, a unified multi-view reconstruction and view synthesis framework for scalable visual geometry learning. Uni3D unifies these two tasks in a single model: a shared visual backbone produces per-view geometry tokens and learnable camera tokens, which are decoded by point and camera heads when 3D supervision is available, and consumed by the view synthesis branch when only video is available. An asymmetric attention mask routes information from reference views to target views, enabling the synthesis branch to be conditioned on cameras predicted by the reconstructor itself. Uni3D can therefore be trained jointly on labeled multi-view reconstruction datasets and unlabeled videos without camera annotations. Experiments show that unified training improves both reconstruction and novel-view synthesis over task-specific models, and that unlabeled videos provide effective supervision for scaling visual geometry learning.
