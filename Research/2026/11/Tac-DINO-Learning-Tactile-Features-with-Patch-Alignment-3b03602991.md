---
title: "Tac-DINO: Learning Tactile Features with Patch Alignment"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.12069"
tags: ["Tac-DINO", "触觉感知", "Touch3D"]
---

# Tac-DINO: Learning Tactile Features with Patch Alignment

构建Touch3D触觉数据集与CoMT-Bench，提出GeoTAC提升机器人触觉表征。

[阅读原文](https://arxiv.org/abs/2606.12069)

## 内容

arXiv:2606.12069v2 Announce Type: replace
Abstract: Multisensory perception is essential for robotic manipulation, with tactile sensing providing critical information for fine-grained, contact-rich interactions. Although prior work integrates tactile and spatial signals to improve perception, vision-tactile learning commonly relies on object-level alignment. Addressing this limitation requires systematically aligned 3D vision-tactile data. We develop a data collection system and introduce Touch3D, a dataset comprising 505 real-world objects and 20,025 tactile contacts. Building on this dataset, we establish the Contact-Centric Multimodal Tactile Representation Benchmark (CoMT-Bench), which expands evaluation from object-level retrieval and tactile properties to include patch-level contact evaluation. We further propose Geometry-Relation Distilled Tactile-Centric Cross-Modal Learning (GeoTAC), which explores tactile learning across all multisensory data. In experiments on the Touch3D test set, patch-level alignment improves the average score by 5.32 over object-level alignment, with GeoTAC's geometric supervision improving it by a further 4.48. In robotic manipulation, GeoTAC improves TP by 19.14 and 11.34 over DINOv2 (Vision-only) and DINOv2 (Vision-Tactile), respectively. Project page: https://lihongcs.github.io/tacdino.
