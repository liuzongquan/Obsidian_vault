---
title: "AcouSplat: Feed-Forward Acoustic Gaussian Fields for Novel-View Binaural Synthesis"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03694"
tags: ["AcouSplat", "双耳合成", "声学高斯"]
---

# AcouSplat: Feed-Forward Acoustic Gaussian Fields for Novel-View Binaural Synthesis

提出AcouSplat前馈声学高斯场，从稀疏观测合成新视角双耳音频。

[阅读原文](https://arxiv.org/abs/2612.03694)

## 内容

arXiv:2612.03694v1 Announce Type: cross
Abstract: Novel-view acoustic synthesis (NVAS) generates binaural audio at unseen listener poses from sparse observations. Existing explicit acoustic representations often require scene-specific optimization, while the contribution of scene geometry to acoustic synthesis remains poorly understood. We introduce AcouSplat, a novel framework that constructs visually grounded acoustic Gaussian fields in a feed-forward manner without optimizing the Gaussian representation separately for each scene. Depth-anchored primitives encode learned acoustic attributes and are queried through splatting-style compositing and spatial aggregation to produce listener-conditioned scene features. These features guide a transfer-function decoder that transforms observed audio into the target binaural signal. By varying geometric conditioning while maintaining a shared decoder and synthesis pipeline, we systematically investigate the contribution of explicit scene geometry. Experiments on SoundSpaces-NVAS, Replay-NVAS, and RWAVS demonstrate strong performance against state-of-the-art NVAS baselines, achieving leading results in magnitude reconstruction and binaural level accuracy. Controlled evaluations reveal consistent gains from scene-aligned Gaussian fields on synthetic environments, additional improvements on real-world recordings, and the conditions under which simpler geometric conditioning remains competitive. Our results show the effectiveness of feed-forward Gaussians for novel-view acoustic synthesis and provide insight into the role of explicit geometry in spatial audio modeling. Project page: cyberiada.github.io/AcouSplat/
