---
title: "DINO-KNN: Training-Free Multiclass In-Context Segmentation via Nearest Neighbors"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28127"
tags: ["DINO-KNN", "上下文分割", "最近邻"]
---

# DINO-KNN: Training-Free Multiclass In-Context Segmentation via Nearest Neighbors

用冻结DINOv3特征kNN投票实现免训练多类上下文分割，R=15时mIoU 56.2。

[阅读原文](https://arxiv.org/abs/2611.28127)

## 内容

arXiv:2611.28127v1 Announce Type: new
Abstract: In-context segmentation (ICS) segments a target image given a few annotated reference images. Recent training-free methods built on frozen foundation models segment one class at a time and gain little from additional references. We study the multiclass, multi-reference setting and ask how far a simple joint decision rule can go. We introduce DINO-KNN, which stores every labeled reference patch of a frozen DINOv3 encoder in a single memory and labels each target patch by a distance-weighted vote of its k nearest neighbors. All classes are predicted in a single pass, with one label per pixel, without training or a mask decoder. We evaluate on eight datasets, four natural and four medical, with R=1 to 15 reference images and three reference seeds. DINO-KNN achieves the best average mIoU at every R; it is the best method on six of the eight datasets from R=3 and on seven of the eight from R=7. Its accuracy continues to grow with the number of references, from 37.8 mIoU at R=1 to 56.2 at R=15, while the strongest baseline, INSID3, rises from 36.1 to 42.9. DINO-KNN is also 2.1x faster than INSID3. The code will be made public.
