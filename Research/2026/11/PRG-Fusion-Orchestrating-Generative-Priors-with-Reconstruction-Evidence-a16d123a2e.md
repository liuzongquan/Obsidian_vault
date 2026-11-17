---
title: "PRG-Fusion: Orchestrating Generative Priors with Reconstruction Evidence for Driving View Synthesis"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.06948"
tags: ["PRG-Fusion", "驾驶视图合成", "3DGS"]
---

# PRG-Fusion: Orchestrating Generative Priors with Reconstruction Evidence for Driving View Synthesis

PRG-Fusion按重建可靠性分区调度3DGS、LiDAR与视频先验，Waymo新轨迹合成达SOTA。

[阅读原文](https://arxiv.org/abs/2609.06948)

## 内容

arXiv:2609.06948v2 Announce Type: replace
Abstract: Synthesizing photorealistic driving videos along specified trajectories is essential for scalable closed-loop simulation. However, reconstructed scenes exhibit spatially varying degradation under viewpoint shifts, while generative refinement can alter reliable content and introduce geometric inconsistencies. We propose \mbox{\textbf{PRG-Fusion}}, a framework for driving view synthesis that uses reconstruction evidence to orchestrate generative priors across regions. Our key insight is that reconstruction reliability and available support should jointly determine how previously unseen regions are generated and reliable content is preserved. We derive pixel-wise Preserve, Repair, and Generate (PRG) labels from reconstruction evidence to distinguish reliable appearance, degraded but supported content, and regions with insufficient support. At inference, these labels serve as a unified routing policy for region-aware spatiotemporal synthesis, orchestrating 3DGS appearance preservation, LiDAR-guided structural correction, and video-prior-driven content completion across Preserve, Repair, and Generate regions, respectively. We then follow a two-stage training paradigm, first establishing geometric control from sparse LiDAR projections and subsequently learning appearance control from dense 3DGS renderings. Extensive experiments on Waymo demonstrate that \mbox{\textbf{PRG-Fusion}} achieves state-of-the-art overall performance in novel trajectory video synthesis, with superior visual quality and geometric fidelity while maintaining competitive view consistency under large trajectory shifts. Our project page is available at https://pre-cici.github.io/PRG-Fusion/
