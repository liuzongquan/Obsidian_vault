---
title: "Click3R: Interactive Stereo 3D Reconstruction with Sparse Correspondence Clicks"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.12875"
tags: ["Click3R", "交互式重建", "稀疏点击"]
---

# Click3R: Interactive Stereo 3D Reconstruction with Sparse Correspondence Clicks

提出Click3R，用稀疏跨视角点击为前馈3D重建注入几何约束，纠正常见失败模式。

[阅读原文](https://arxiv.org/abs/2611.12875)

## 内容

arXiv:2611.12875v1 Announce Type: new
Abstract: Despite impressive progress, existing feed-forward large 3D reconstruction models produce a single, irrevocable prediction. When these models fail, there is no mechanism to correct their mistakes. To address this limitation, we introduce Click3R, a framework for interactive geometric correction of feed-forward models using sparse human correspondence clicks. Given an image pair and a small set of cross-view point correspondences provided by a user, Click3R injects geometric constraints into the 3D reconstruction networks through a lightweight point correspondence adapter, enabling the model to resolve ambiguities in challenging scenarios such as repetitive textures, symmetric structures, large viewpoint changes, or textureless regions. To evaluate interactive reconstruction, we curate a challenging benchmark specifically designed to expose failure modes of existing feed-forward 3D reconstruction methods. Experiments show that Click3R reduces reconstruction error with as few as a single correspondence click, improving performance on both standard and our curated benchmarks. Our results highlight that sparse human interaction provides an effective and practical mechanism for correcting geometric reconstruction errors.
