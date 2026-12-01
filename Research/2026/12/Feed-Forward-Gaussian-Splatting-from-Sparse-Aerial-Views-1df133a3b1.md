---
title: "Feed-Forward Gaussian Splatting from Sparse Aerial Views"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.19949"
tags: ["AnyCity", "高斯溅射", "航空重建"]
---

# Feed-Forward Gaussian Splatting from Sparse Aerial Views

提出前馈生成框架AnyCity，融合重建与视频特征，从稀疏航拍视图一次前向生成3D高斯场景。

[阅读原文](https://arxiv.org/abs/2605.19949)

## 内容

arXiv:2605.19949v2 Announce Type: replace
Abstract: Reconstructing cities from a few aerial images can reduce repeat flight passes. Fast reconstruction gives survey crews a preliminary model they can use to decide where to take more images before leaving the site. Yet aerial data exhibit pose and evidence imbalance, with elevated views favoring roofs and leaving facades and distant structures weakly constrained. These regions stand to gain most from a video prior, while their geometry is also the hardest to verify from the input views. To address this, we present AnyCity, a feed-forward generative framework that combines reconstruction and video features to produce a single 3D Gaussian scene in one forward pass. Aerial Facade Coupling projects candidate urban surface positions into the input views to guide where and at what scale reconstruction and video features interact. We use 3D reference points on the selected surfaces, together with pixel matches across views, to ground geometric updates in the aerial observations. To isolate the effects of input height and tilt, we introduce AnyCity-Aerial, a benchmark that varies these factors within scenes along parallel and orbiting trajectories and enables comparisons with fixed target views. AnyCity outperforms every tested feed-forward baseline fine-tuned on the same aerial training corpus. Video-guided refinement yields its largest rendering gains in weakly observed regions, where surface geometry is hardest to recover. And constraining the updates with aerial observations improves both novel-view rendering and depth accuracy across the flight altitudes and camera tilts.
