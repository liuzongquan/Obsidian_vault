---
title: "CLIFF: Continual Learning for Incremental Flake Features in 2D Material Identification"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2508.17261"
tags: ["CLIFF", "持续学习", "二维材料"]
---

# CLIFF: Continual Learning for Incremental Flake Features in 2D Material Identification

提出二维材料薄片层数识别的持续学习框架，冻结主干并按新材料学习提示池与增量头。

[阅读原文](https://arxiv.org/abs/2508.17261)

## 内容

arXiv:2508.17261v4 Announce Type: replace
Abstract: Identifying flakes of the desired thickness is crucial for selecting candidate materials for quantum devices. Automated layer classification from optical microscopy remains challenging because different thicknesses can produce similar optical signatures, and flake appearance varies across materials. As new materials are introduced, a classifier must learn to recognize their layer classes while retaining its ability to identify flakes from previously learned materials. This paper proposes a new Continual-Learning Framework for Flake Layer Classification (CLIFF). The proposed framework freezes the backbone and base head after training on a reference material. For each new material, it learns a material-specific prompt pool, embedding, and delta head. Together, these components predict the material and thickness from the flake crop alone. Training incorporates memory replay with knowledge distillation. CLIFF achieves higher mean accuracy across learning stages, higher final accuracy, and lower average forgetting than naive fine-tuning and Learning-to-Prompt (L2P) across three training seeds on a grouped four-material benchmark.
