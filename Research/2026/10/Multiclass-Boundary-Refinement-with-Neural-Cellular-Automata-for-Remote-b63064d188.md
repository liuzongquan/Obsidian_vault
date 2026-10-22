---
title: "Multiclass Boundary Refinement with Neural Cellular Automata for Remote Sensing Land Cover Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 68
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.30007"
tags: ["神经细胞自动机", "边界精修", "遥感分割"]
---

# Multiclass Boundary Refinement with Neural Cellular Automata for Remote Sensing Land Cover Segmentation

提出边界精修神经细胞自动机BRNCA，将二分类rNCA推广到多类概率单纯形，平均BIoU提升2.36点。

[阅读原文](https://arxiv.org/abs/2610.30007)

## 内容

arXiv:2610.30007v1 Announce Type: new
Abstract: Semantic segmentation of remote sensing imagery often places class boundaries a few pixels away from where they truly lie, and this position error is concentrated in the thin band measured by Boundary IoU (BIoU). We treat boundary refinement as the iterated application of a small learned local rule: the Boundary Refinement Neural Cellular Automaton (BRNCA), that starts from the class probabilities of a frozen, pre-trained segmenter and corrects them cell by cell. We generalise the binary rNCA to the multiclass case by keeping the visible channels on the probability simplex through an Aitchison (log-space) update and by adding free hidden channels. The best configuration improves the mean BIoU over the base segmenter by 2.36 points (from 46.63 to 48.99). The gain is concentrated on the irregular woodland class (+8.5 points BIoU); this suggests that position error is correlated with the fractal dimension of the class boundaries.
