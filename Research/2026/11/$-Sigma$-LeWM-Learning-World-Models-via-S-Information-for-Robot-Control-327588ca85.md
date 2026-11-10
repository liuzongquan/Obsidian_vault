---
title: "$\\Sigma$-LeWM: Learning World Models via S-Information for Robot Control"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.12732"
tags: ["LeWM", "世界模型", "机器人控制"]
---

# $\Sigma$-LeWM: Learning World Models via S-Information for Robot Control

在LeWorldModel中加入逆向与反向动力学潜损失，提升世界模型性能与规划效率。

[阅读原文](https://arxiv.org/abs/2611.12732)

## 内容

arXiv:2611.12732v1 Announce Type: cross
Abstract: World models have increasingly been applied as a model-based control method for robotics tasks such as manipulation and locomotion. While early world model architectures relied on decoders to prevent mode collapse and learn a predictable latent space, recent works on world models, such as Joint Embedding Predictive Architecture or LeWorldModel, increasingly aim to learn embeddings without a grounding decoder, utilising only a latent forward dynamics predictor and a stabilising entropy term. In this paper, we set out to demonstrate that the further introduction of two additional latent losses to LeWorldModel, a backward dynamics predictor and an inverse dynamics action predictor, enforces further structure on the latent embedding, leading to further gains in both performance and planning efficiency. These are critical properties for improving the applicability of such methods to real-time model-based control of real-world robots. We demonstrate these gains on standard world model benchmarks and two simulated robot manipulation tasks.
