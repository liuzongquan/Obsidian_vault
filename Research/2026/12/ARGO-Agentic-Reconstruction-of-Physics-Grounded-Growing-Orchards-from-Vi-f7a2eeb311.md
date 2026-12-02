---
title: "ARGO: Agentic Reconstruction of Physics-Grounded Growing Orchards from Videos"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01946"
tags: ["ARGO", "果园数字孪生", "VLM智能体"]
---

# ARGO: Agentic Reconstruction of Physics-Grounded Growing Orchards from Videos

提出智能体式真实到仿真框架ARGO，从田间视频重建可物理仿真、可随季节生长的果园。

[阅读原文](https://arxiv.org/abs/2612.01946)

## 内容

arXiv:2612.01946v1 Announce Type: new
Abstract: Autonomous orchard robotics is bottlenecked by crop seasonality and complex branch geometry and topology that evolve as plants grow. Real-to-sim digital twins promise a repeatable year-round testbed, yet existing pipelines primarily target structured indoor environments and struggle to recover intricate orchard geometry. To serve as a viable substitute for field trials, an orchard digital twin must jointly capture thin, self-occluding branch geometry, biomaterial physics under contact and load, and phenological growth across the season. However, no existing approach reconstructs observed trees from field data to drive both physical interaction and seasonal evolution. We present ARGO (Agentic Reconstruction of Physics-Grounded Growing Orchards), an agentic real-to-sim framework that reconstructs an orchard row from field video into a simulation-ready scene. ARGO couples vision-language agents with L-TreeSim, a procedural model that represents each observed tree as a parametric axial tree encoding organ topology, geometry, and lifespans. Three agents parse the row layout and initialize each axial tree for refinement, assemble the background, and tune the materials and lighting. From each reconstructed axial tree, L-TreeSim compiles both the visual mesh and a sag-free articulated physics asset governed by Euler-Bernoulli beam theory, while evolving the same structure from dormancy to harvest. On the benchmark orchard video, ARGO substantially outperforms state-of-the-art real-to-sim baselines in layout localization and 3D geometry recovery.
