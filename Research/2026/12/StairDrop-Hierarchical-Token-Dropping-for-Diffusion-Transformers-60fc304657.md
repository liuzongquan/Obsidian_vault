---
title: "StairDrop: Hierarchical Token Dropping for Diffusion Transformers"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41748"
tags: ["StairDrop", "Token丢弃", "扩散Transformer"]
---

# StairDrop: Hierarchical Token Dropping for Diffusion Transformers

提出分层Token丢弃StairDrop，ImageNet 256上以一半训练算力达到FID 1.96，区间引导下达1.47。

[阅读原文](https://arxiv.org/abs/2611.41748)

## 内容

arXiv:2611.41748v1 Announce Type: new
Abstract: Diffusion transformers generate high-quality images, but training them is expensive, since every block processes every image token. Token dropping reduces this cost by letting only part of the tokens through the middle of the network during training, and existing methods do so in a single step: tokens are dropped at one depth and restored at another. Inspired by how a U-Net contracts and then expands its resolution, we propose StairDrop, which reduces the number of participating tokens step by step as the network goes deeper, keeps a small set of them through a sparse core, and then restores them step by step on the way out, so that participation along depth forms a staircase. Controlled studies on SiT-B/2 show that the intermediate level improves generation, and from them we propose guidelines for dividing depth among the stages, which we follow on SiT-XL/2. On ImageNet 256x256, StairDrop matches the FID of 1.96 reported for the one-level method SPRINT with classifier-free guidance, using half of its training compute, and with interval guidance it reaches FID 1.47, lower than every token-dropping method we compare with.
