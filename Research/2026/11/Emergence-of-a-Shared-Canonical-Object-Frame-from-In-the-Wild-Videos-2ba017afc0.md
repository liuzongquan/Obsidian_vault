---
title: "Emergence of a Shared Canonical Object Frame from In-the-Wild Videos"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.30058"
tags: ["规范物体坐标系", "自监督", "SfM"]
---

# Emergence of a Shared Canonical Object Frame from In-the-Wild Videos

仅用含噪SfM相机位姿与16万野外物体视频自监督训练，自发涌现共享规范物体坐标系。

[阅读原文](https://arxiv.org/abs/2606.30058)

## 内容

arXiv:2606.30058v2 Announce Type: replace
Abstract: Comparing object orientations and positions across different instances requires their poses to be expressed in a shared canonical frame. Establishing such frames has traditionally required manual annotation, creating a scaling bottleneck that limits category and instance diversity. We show that a shared canonical frame can instead emerge from self-supervised training on object-centric videos of rigid objects captured in the wild, using only noisy camera poses from Structure-from-Motion. Our key idea is to route all training sequences through a shared geometric bottleneck: a coarse canonical mesh that carries no category-specific detail. By learning dense correspondences from image pixels to this mesh, and estimating per-sequence alignments from noisy SfM geometry, a common canonical frame emerges from multi-view consistency and the semantic priors of the feature extractor, without any canonical pose labels or category conditioning. Trained in a self-supervised manner on ${\sim}160{,}000$ in-the-wild object videos, our method achieves competitive accuracy on category-level pose estimation benchmarks compared to methods that rely on canonical pose supervision. The code and checkpoint are available on \href{https://github.com/Fischer-Tom/Emergent-Canonical-Frame/}{github.com/Fischer-Tom/Emergent-Canonical-Frame/}.
