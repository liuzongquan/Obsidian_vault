---
title: "E3tereo: Improving Stereo Matching at Depth Boundaries with Learned Geometric Edges"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.33704"
tags: ["E3Stereo", "立体匹配", "深度边界"]
---

# E3tereo: Improving Stereo Matching at Depth Boundaries with Learned Geometric Edges

用视差监督学习几何边缘并预测全分辨率修正，深度边界EPE降9.5%-14.3%，KITTI等指标全面提升。

[阅读原文](https://arxiv.org/abs/2610.33704)

## 内容

arXiv:2610.33704v1 Announce Type: new
Abstract: Depth boundaries remain a major source of error in stereo matching. For IGEV on Scene Flow, geometric edge pixels account for only 6% of evaluated pixels but about half of the total absolute disparity error. Photometric edges can respond to texture changes without corresponding depth discontinuities, making them unreliable cues for boundary refinement. We propose E3Stereo, which learns geometric edges from disparity supervision and combines these boundary cues with the backbone disparity and image details to predict full-resolution disparity corrections. The same edge map also emphasizes boundary errors during training, while joint optimization allows the edge predictor to adapt to disparity refinement. On the Scene Flow dataset, E3Stereo reduces end-point error (EPE) at depth boundaries by 9.5%-14.3% across RAFT-Stereo, IGEV, and MonSter, while also reducing overall EPE. After fine-tuning, our IGEV-based model improves upon IGEV on all eleven reported metrics across ETH3D, KITTI 2012, and KITTI 2015. The source code will be made publicly available upon acceptance.
