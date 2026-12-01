---
title: "Fix4D: Repurposing Video Generative Priors for 4D Tracking Refinement"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41273"
tags: ["Fix4D", "4D跟踪", "视频生成先验"]
---

# Fix4D: Repurposing Video Generative Priors for 4D Tracking Refinement

提出Fix4D，复用视频生成先验在潜空间修正已有4D轨迹，降低动态点误差。

[阅读原文](https://arxiv.org/abs/2611.41273)

## 内容

arXiv:2611.41273v1 Announce Type: new
Abstract: Feed-forward 4D reconstruction methods recover geometry and motion from monocular video, but their trajectories can start at inaccurate 3D positions and underestimate displacement, especially during rapid articulation and object manipulation. We introduce Fix4D, which repurposes video generative priors to refine existing 4D trajectories rather than predict them anew. Coarse trajectories supply point identities, first-frame geometry, and subsequent displacements, providing a structured reference for correcting placement and motion errors. Conditioned on these trajectories and the observed RGB video, Fix4D jointly predicts corrections to both components in the native latent space of a frozen video autoencoder. Source-indexed representations preserve point identities, while projection-guided feature fusion connects them to spatiotemporal RGB evidence. The decoded corrections update the coarse trajectories in a single deterministic forward pass. We further adapt the refiner for association and overlap correction at chunk handovers in long videos. Trained only on 4RC proposals, a single Fix4D model reduces average dynamic-point error across four tracking backbones without retraining, including on entirely held-out datasets, and achieves state-of-the-art 4D tracking performance on both general-scene and hand-object interaction benchmarks. Even from static trajectory inputs, Fix4D recovers missing motion, improving tracking beyond geometry correction alone, while informative coarse motion yields further gains. Project page: https://batfacewayne.github.io/Fix4D.io/
