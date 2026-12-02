---
title: "Rev3R: The Geometry of Native Corrections in Frozen Feed-forward 3D Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00823"
tags: ["Rev3R", "冻结3D模型", "测试时校正"]
---

# Rev3R: The Geometry of Native Corrections in Frozen Feed-forward 3D Models

研究冻结前馈3D模型的测试时输入校正，发现引导式有界搜索可大幅降低相机ATE，但独立校正各头会损害3D一致性。

[阅读原文](https://arxiv.org/abs/2612.00823)

## 内容

arXiv:2612.00823v1 Announce Type: new
Abstract: Feed-forward 3D models predict cameras, depth maps, and point maps from the same images, yet independently improved outputs can disagree in 3D. We study test-time input corrections to frozen prediction heads: a bounded residual enters before each original head, and every output is evaluated in one world frame. Three matched measurements organize the result. (i) Capacity: on one registered sixteen-frame segment, GT-guided bounded search lowers camera ATE from $0.3022$ to $0.0512$\,m, while $256$ norm-matched random actions reach at most an $8.33\%$ ATE reduction. (ii) Objective dependence: under one parent, nine scenes, three seeds, and a hard 260-call ceiling, a native depth-plus-closure objective reduces surface Accuracy/Completion errors by $35.23/36.76\%$ using 67 head calls, whereas joint physical correction yields $0.23/0.51\%$. (iii) Non-composition: independently corrected heads raise cross-output 3D consistency error to $2.63\times$ Raw even as all five task errors improve; the depth--pointmap interaction offsets that cost in $13/13$ ETH3D scenes (sign test, $p=2.4\times10^{-4}$). A gain-preserving joint update lowers the ratio to $1.74\times$ while retaining at least $95\%$ of each single-output gain. We derive an exact finite-box certificate for feasible joint-improvement directions and characterize directions that preserve 3D consistency to first order. try of Native Corrections in Frozen 3D Models
