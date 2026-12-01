---
title: "Nav3R: Streaming Scene Reconstruction for Embodied Understanding and Navigation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39285"
tags: ["Nav3R", "流式重建", "具身导航"]
---

# Nav3R: Streaming Scene Reconstruction for Embodied Understanding and Navigation

提出Nav3R将流式场景重建转为受控记忆，在HM3D ObjectNav上成功率从65.4%升至69.0%，并提升SPL。

[阅读原文](https://arxiv.org/abs/2611.39285)

## 内容

arXiv:2611.39285v1 Announce Type: new
Abstract: Embodied understanding and navigation require persistent spatial memory to identify observed objects and guide actions across changing viewpoints. Learned streaming reconstruction can maintain such memory, but its geometry must be accurate enough for downstream use, and persistent reconstruction errors and irrelevant geometry can disrupt policy decisions. We present Nav3R, which converts streaming scene reconstruction into controlled memory for embodied understanding and navigation. A separate geometric-hint branch conditions causal streaming reconstruction on depth, validity, and confidence; offline hints come from sparse-view priors, while online deployment uses sensor depth directly. Geometrically consistent updates are admitted to a bounded memory that protects goal evidence, a fine-tuned point backbone proposes verified goal clusters, and a gate inserts a cluster into the frozen MTU3D policy only when it is persistent and more confident than the policy's own candidates. On held-out HM3D and 27 external sequences, the six-channel reconstruction front end reduces all six aggregate errors. For Embodied Understanding, pre-registered confirmations on new episodes raise the category-level overlap between designated and observed goal surfaces by 2.66 points on fixed trajectories and by 3.69 points during active exploration. On all 1,000 HM3D ObjectNav-v2 validation episodes, Nav3R raises success at the standard 0.10 m criterion from 65.4% to 69.0% (+3.60 points, 95% CI [+1.71,+5.77]) and SPL by 1.47 points. Current-scene controls remove both gains. Direct accumulation of noise-free simulator depth, a privileged geometric reference, matches Nav3R in navigation (69.4%) but designates more goal surface, so Nav3R attains about half of the reference understanding gain. These results support current-scene geometry as useful memory for embodied understanding and navigation under a frozen policy.
