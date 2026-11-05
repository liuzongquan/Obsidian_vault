---
title: "Trainspotting: Learning Object-Centric 3D Reconstruction from Found Photos"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 71
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.06849"
tags: ["Trainspotting", "3D重建", "维基共享照片"]
---

# Trainspotting: Learning Object-Centric 3D Reconstruction from Found Photos

构建含12,068个物体、31万余张维基共享照片的数据集，揭示前馈重建模型在野生多来源照片上的失效并微调改进。

[阅读原文](https://arxiv.org/abs/2611.06849)

## 内容

arXiv:2611.06849v1 Announce Type: new
Abstract: State-of-the-art feedforward reconstruction models perform poorly on in-the-wild object-centric photo collections. They are trained largely on single-session object captures whose images vary in viewpoint while the object and its environment remain nearly fixed. Public photo archives contain a different form of multi-view data. They hold found photos of the same object or design: photos taken independently by many people across years, environments, cameras, and sometimes physical units. In this work, we introduce Trainspotting, a dataset of 12,068 objects and 311,886 photos from Wikimedia Commons. We reconstruct each object to recover camera poses, multi-view stereo depth, and object masks. We categorize the objects into three regimes: objects fixed at one site, objects that move between sites, and designs shared by many physical units. Evaluating recent feedforward reconstruction models on Trainspotting shows that they fail most severely in the last two regimes. Fine-tuning VGGT-$\Omega$ on Trainspotting significantly improves camera pose, depth, and 3D geometry on held-out objects. We observe similar improvements on the independent NAVI in-the-wild benchmark, which contains photos of each object in different environments. Performance on conventional benchmarks remains largely unchanged.
